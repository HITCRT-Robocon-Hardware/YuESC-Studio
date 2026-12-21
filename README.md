# YuESC Studio

通过 J-Link 有线或 Power Debugger 无线连接 YuESC 电调，查看实时波形、调试闭环并导出 CSV 录波。

**[下载 Windows x64 便携版](https://github.com/HITCRT-Robocon-Hardware/YuESC-Studio/raw/refs/heads/main/downloads/YuESC-Studio-Windows-x64.zip)** · [使用说明](GUIDE.md) · [SHA-256 校验文件](downloads/YuESC-Studio-Windows-x64.zip.sha256)

当前版本 **1.0.6**，压缩包约 52.6 MiB。无线连接确认停机后请求 250 Hz 波形上报，采用分块读取，可查看近期缺帧率和上行吞吐。已内置 xPack OpenOCD 0.12.0-7，[许可与对应源码](GUIDE.md#openocd-许可与对应源码)随使用说明提供。便携包不含电调固件，运行上位机不会自动烧录。

## 快速开始

1. 下载上方 ZIP，完整解压到空文件夹。保留 `_internal`、`openocd` 和 `licenses` 目录，双击 `YuESC Studio.exe`。无需安装 Python。
2. 无线连接请按[配对与接线说明](GUIDE.md#power-debugger-无线连接)准备 Power Debugger，确认发射端接口 2 使用 WinUSB。无需另装 OpenOCD。有线连接需另装 [SEGGER J-Link 软件及驱动](https://www.segger.com/downloads/jlink/)。
3. 初次连接时断开主电，保持逻辑供电和 CAN 静默，在顶部选择探针并点击「连接电调」。在设备概览核对型号、标定结果和实际限值。

> 本机 250 Hz 无线静态采样三轮各约一分钟，稳定段未见缺帧。1000 Hz 下曾出现明显缺帧，尚未验证无线心跳和停机。请勿通过无线带电驱动或标定。标定和闭环使能可能驱动电机，先阅读[操作说明](GUIDE.md#电机标定)，做好固定、防护和现场急停准备。通信中断时请勿依赖软件停机。

## 点击连接后没有数据

查看波形区中央的失败原因。若找不到 OpenOCD，请重新完整解压新版 ZIP，并检查安全软件隔离记录。若工具已启动，请查看本次连接日志。详见[连接排查](GUIDE.md#点击连接后没有数据)。

## 更新与校验

退出旧版，将新版完整解压到空目录，避免混用不同版本的依赖。下载后如需校验，在压缩包所在目录打开 PowerShell，执行以下命令并对照上方校验文件。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\YuESC-Studio-Windows-x64.zip
```

第三方组件的许可说明在 `licenses` 和 `openocd/distro-info/licenses` 目录。
