# YuESC Studio

通过 J-Link 有线或 Power Debugger 无线连接 YuESC 电调，查看实时波形、调试闭环并导出 CSV 录波。

**[下载 Windows x64 便携版](https://github.com/HITCRT-Robocon-Hardware/YuESC-Studio/raw/refs/heads/main/downloads/YuESC-Studio-Windows-x64.zip)** · [使用说明](GUIDE.md) · [SHA-256 校验文件](downloads/YuESC-Studio-Windows-x64.zip.sha256)

当前版本 **1.0.9**，压缩包约 52.6 MiB。无线停机确认后，支持 WB16 的固件默认使用 1000 Hz 压缩采样，旧版 v9 使用 250 Hz，有线保留原精度。支持双段机械 Iq 手输（配套 IQL1 固件最低 1 A）、单圈补偿结果显示及匹配新版固件的标准板母线过流设置（默认 60 A，范围 1–100 A）。已内置 xPack OpenOCD 0.12.0-7，[许可与对应源码](GUIDE.md#openocd-许可与对应源码)随使用说明提供。便携包不含电调固件，运行上位机不会自动烧录。

## 快速开始

1. 下载上方 ZIP，完整解压到空文件夹。保留 `_internal`、`openocd` 和 `licenses` 目录，双击 `YuESC Studio.exe`。无需安装 Python。
2. 无线连接请按[配对与接线说明](GUIDE.md#power-debugger-无线连接)准备 Power Debugger，确认发射端接口 2 使用 WinUSB。无需另装 OpenOCD。有线连接需另装 [SEGGER J-Link 软件及驱动](https://www.segger.com/downloads/jlink/)。
3. 初次连接时断开主电，保持逻辑供电和 CAN 静默，在顶部选择探针并点击「连接电调」。在设备概览核对型号、标定结果和实际限值。

启动默认选中 Power Debugger 无线，需要手动连接。有线请切换到 J-Link。支持 12 KiB 和 16 KiB 上行缓冲区，升级 12 KiB 固件前请先更新上位机。「诊断 → 保护与通信」可以查看缓冲区峰值、无线读取重试和恢复次数。

> 无线读取重试已通过离线故障回放，实机录波期间没有触发重试。尚未验证带电干扰下的恢复、可靠停机或 100 A 跳闸。请勿通过无线带电驱动或标定。Keil Debug 和 Studio 不可同时占用同一无线探针。标定和闭环使能可能驱动电机，先阅读[操作说明](GUIDE.md#电机标定)，做好固定、防护和现场急停准备。通信中断时请勿依赖软件停机。

## 点击连接后没有数据

查看波形区中央的失败原因。若找不到 OpenOCD，请重新完整解压新版 ZIP，并检查安全软件隔离记录。若工具已启动，请查看本次连接日志。详见[连接排查](GUIDE.md#点击连接后没有数据)。

## 更新与校验

退出旧版，将新版完整解压到空目录，避免混用不同版本的依赖。下载后如需校验，在压缩包所在目录打开 PowerShell，执行以下命令并对照上方校验文件。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\YuESC-Studio-Windows-x64.zip
```

第三方组件的许可说明在 `licenses` 和 `openocd/distro-info/licenses` 目录。
