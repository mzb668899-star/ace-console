# ACE Console · 支持九号，极核，等彩屏仪表固件调试台

> 让真固件跑在假车上：QEMU 仿真 ARM 仪表 + 假 AP 注入 nbbus + 原生 macOS 实时仪表窗口。

**TG 交流群**：[https://t.me/acecar9](https://t.me/acecar9)

![ACE Console 截图](docs/screenshot.png)

ACE Console 是一个面向多品牌彩屏仪表的固件调试台。它把仪表固件放进 QEMU 的
BES2600 机器模型里运行，用一套「假 AP」通过 rpmsg / nbbus 把车速、电量、胎压、来电、音乐、
OTA 等属性推进固件；固件按真实逻辑驱动 LVGL 界面，调试台再把 854×480 显存实时抓出来显示，
并提供一组按钮去改每一个能改的值。

支持九号、极核等多品牌彩屏仪表固件；文中统一以「彩屏固件 / 彩屏仪表」称呼。

- **画面是固件自己画的**，不是重绘的 UI；
- **按钮走的是真车同一条路**：假 AP 的 `nbbus setprop`；
- **属性编码全部在仿真中实测**，不是猜的。

> **本程序仅用于固件调试，不包含任何固件。** 仓库里没有固件镜像、OTA 包或符号表，需要你自备并自行导入。

---

## 特性

- **真固件渲染**：直接读 PSRAM 里的 LVGL 显存（854×480，BGR888），实测 11–20 fps
- **全量 VCU 控制**：113 个位字段 + 23 个直接写入项，带位宽校验和越界夹紧
- **车辆 / 蓝牙 / OTA 注入**：车速、档位、电量、续航、里程、胎压、胎温、来电、音乐、OTA 进度
- **多固件热切换**：目录导入或 厂商 OTA `payload_*.bin` 解包，下拉框切换后自动重启仿真
- **原生 macOS 窗口**（AppKit，无浏览器依赖）+ 可选网页界面
- **A7 syslog 实时终端**：走 rpmsg，ERROR/WARN 高亮
- **动态演示**：18 秒一键演示、充电动画、1.3 Hz 转向灯
- **纯标准库后端**：Python 3.9+，不需要 pip 安装任何依赖

## 工作原理

```
┌────────────────┐   rpmsg / nbbus    ┌─────────────────────────┐
│    fake AP     │ ─────────────────► │  QEMU bes2600 (Cortex-A7)│
│  fake_ap.py    │ ◄───────────────── │  彩屏仪表固件            │
└───────┬────────┘      syslog        └───────────┬─────────────┘
        │ nbbus setprop                          │ LVGL 渲染
        │                                        ▼
        │                          PSRAM 0x38378740（854×480 BGR888）
        │                                        │
┌───────▼────────┐      HTTP 127.0.0.1:8766     │ mmap 直读
│ live_console.py│ ◄────────────────────────────┘
│  (Python)      │ ────────────────────────────► ACEConsole（AppKit 原生窗口）
└────────────────┘      /api/*  /fb.raw
```

- `qemu/bes2600.c` 是 BES2600 的最小机器模型：CPU、16 MB PSRAM、rpmsg chardev、monitor；
- `run_with_ap.sh` 负责把 QEMU 和假 AP 拉起来，并建立共享内存与 socket；
- `live_console.py` 提供 HTTP API、注入队列、固件管理与 OTA 流程；
- `console_app/main.swift` 是原生窗口：直接 mmap PSRAM 取帧，按钮全部走后端 API。

## 快速开始

### 依赖

| 依赖 | 说明 |
|---|---|
| macOS（Apple Silicon 实测） | 原生窗口是 arm64 AppKit |
| Python 3.9+ | 只用标准库 |
| QEMU（BES2600 机器模型） | 见下方「构建 QEMU」；默认 `~/qemu_dl/qemu-11.1.3/build/qemu-system-arm` |
| Xcode Command Line Tools | 仅重编原生窗口时需要 `swiftc`；也可直接用浏览器界面 |

### 1. 准备固件

本仓库不带固件。准备一套彩屏仪表镜像（4 个文件）：

```
nuttx_a7_psram_xip.bin   # A7 主段（XIP）
nuttx_a7.bin             # A7 次段
nuttx_ap.bin             # AP 固件
nuttx_ota.bin            # OTA 镜像
```

后端按以下顺序找镜像目录，命中条件是目录里有 `nuttx_a7_psram_xip.bin`：

```
<根>/out  →  <根>  →  <根>/build/release/out  →  <根>/build/release
```

### 2. 启动

```bash
git clone https://github.com/mzb668899-star/ace-console.git
cd ace-console/emu
./debug_console.sh
```

`debug_console.sh` 会：编译原生窗口（首次或源码更新时）→ 拉起后端与仿真 → 打开窗口。
**关窗口 = 后端和仿真一起退出。**

没有默认固件时，窗口照常打开（LCD 黑屏、终端为空），从界面导入即可。

### 3. 加固件

- 界面「固件镜像（多固件调试）」→「导入固件…」：
  - 选**目录**：需含 `out/nuttx_a7_psram_xip.bin`；
  - 或选 **厂商 OTA `payload_*.bin`**：自动解密拆包到 `emu/imported/`。
- 下拉框选中 →「应用并重启」。

也可以命令行指定：

```bash
E80=/path/to/firmware_root ./debug_console.sh
./debug_console.sh --fw /path/to/firmware_root
```

### 只用浏览器 / 只连已有仿真

```bash
python3 live_console.py                    # 起仿真 + HTTP + 自动开浏览器
python3 live_console.py --port 8799        # 换端口（原生窗口固定 8766）
python3 live_console.py --no-launch        # 仿真已在别处运行，只开界面
```

## 界面速览

| 区域 | 作用 |
|---|---|
| 手把按键 | 滚轮上/下/按下、返回、长按、自定义键、Auto 键 |
| 动态仿真 | 一键演示、停止、充电动画 |
| 固件镜像 | 刷新列表 / 导入固件 / 应用并重启 |
| VCU 状态位 | 转向灯、灯光、TCS、能量回收、READY、边撑、安全锁等 |
| 行驶 | 车速、功率、E/A 档、P 驻车、功率量程 |
| 车辆数据 | 电量、续航、总里程、本次里程、时间 |
| 蓝牙 | 胎压/胎温、气温、来电、音乐 |
| 设备信息 | VIN/SN/PN（`emu/device.json`）、固件版本、MD5 校验 |
| 右侧 | LCD 实时画面 + A7 syslog |

## HTTP API

| 方法 | 路径 | 说明 |
|---|---|---|
| GET | `/` | 网页调试台 |
| GET | `/fb.raw` | 一帧显存（854×480×3，BGR）；无固件/无画面时 503 |
| GET | `/api/info` | 属性初值、位宽表、固件信息、设备信息 |
| GET | `/api/fw/list` | 当前固件根与可调试固件列表 |
| GET | `/api/poll?off=N` | 增量拉 syslog（含仿真状态、OTA 进度） |
| POST | `/api/set` | 注入属性，如 `{"current_speed":450}` |
| POST | `/api/restart` / `/api/stop` | 启动 / 停止仿真 |
| POST | `/api/timesync` | `{"on":false}` 关闭自动对时 |
| POST | `/api/ota` / `/api/ota_cancel` | 起 / 取消 OTA 演示 |
| POST | `/api/fw/import` / `/api/fw/select` | 导入 / 切换固件 |

### 属性编码（实测）

| 语义 | 属性 | 编码 |
|---|---|---|
| 车速 km/h | `current_speed`、`real_current_speed` | ×10 |
| 功率 kW | `current_power` | ×1000 |
| 续航 km | `remaining_mileage` | ×10 |
| 总里程 km | `rid_mil_total` | ×1000 |
| 胎压 bar | `front/rear_wheel_tire_pressure_value` | ÷0.02（并置 `*_device_status=2`） |
| 胎温 ℃ | `front/rear_wheel_temperature_value` | +40 |
| 气温 ℃ | `weather_forecast_tempreature` | +50 |
| 时间 | `current_time_hms` | `h<<16｜m<<8｜s` |
| 档位 | `gear_state` | 仅 0（E）/ 3（A） |

## 目录结构

```
.
├── emu/
│   ├── debug_console.sh          # 主入口：编译 + 起后端 + 开窗口
│   ├── live_console.py           # 后端：HTTP + 仿真启停 + 注入 + 固件管理
│   ├── console_app/main.swift    # 原生 AppKit 窗口源码
│   ├── fakeap/                   # 假 AP：rpmsg 服务端、nbbus 属性表
│   ├── qemu/                     # BES2600 机器模型源码与构建脚本
│   ├── tools/                    # 反汇编、符号、帧缓冲、属性表生成等工具
│   ├── machine.py run_a7.py ...  # Unicorn 机器模型与地址拟合研究脚本
│   ├── device.json               # 界面显示的 VIN/SN/PN（示例值，自行修改）
│   └── imported/                 # OTA 解包目录（运行时生成）
├── tft_fw_tool.py             # OTA payload 解密/拆包（导入固件时使用）
├── docs/
│   ├── screenshot.png
│   ├── 使用教程.md               # 更详细的逐块说明与排错
│   └── a7-loadmap.md             # A7 镜像装载地址与验证过程
└── README.md
```

## 构建 QEMU 机器模型

`qemu/` 里是 BES2600 的最小机器模型（`bes2600.c`）与构建脚本，基于 QEMU 11.1.3：

```bash
cd emu/qemu
cat README.md          # 详细的构建步骤与依赖
./patch_and_build.sh   # 打补丁并编译
```

产物默认放到 `~/qemu_dl/qemu-11.1.3/build/qemu-system-arm`；也可以用 `QEMU_BIN` 指向别处。

## 已知限制

- 原生窗口的 API 地址固定 `127.0.0.1:8766`；换端口只能用网页版；
- 转向灯闪烁由调试台代劳（0.38 s 翻转，约 1.3 Hz），固件本身不做闪烁定时；
- 功率环量程依赖 VCU 上报；车辆模型参数（总重、滚阻、风阻、效率）是假设值；
- `machine.py` / `run_a7.py` 等研究脚本需要 `unicorn`、`capstone`，调试台主链不需要；
- 只验证过 macOS + arm64，其他平台需要自行适配原生窗口（网页版跨平台）。

## 免责声明

本项目是非官方的个人研究与调试工具，与任何整车 / 仪表厂商无关。
仓库不包含任何固件、OTA 包或厂商私有数据；请只使用你**自己拥有或获得授权**的设备与固件。
文中出现的商标归其各自所有者。

## License

[MIT](LICENSE)
