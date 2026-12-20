# YuESC Studio

通过 J-Link RTT 连接 YuESC 电调，查看实时波形、标定电机、调试闭环并导出 CSV 录波。

**[下载 Windows x64 便携版](https://github.com/HITCRT-Robocon-Hardware/YuESC-Studio/raw/refs/heads/main/downloads/YuESC-Studio-Windows-x64.zip)** · [使用说明](GUIDE.md) · [SHA-256 校验文件](downloads/YuESC-Studio-Windows-x64.zip.sha256)

当前版本 **1.0.2**，压缩包约 49.5 MiB。此仓库只分发桌面程序和使用文档。便携包不含电调固件，运行上位机不会自动烧录。

## 快速开始

1. 下载上方 ZIP，完整解压到空文件夹。保留 `_internal` 和 `licenses` 目录，双击 `YuESC Studio.exe`。无需安装 Python。
2. 连接实物前安装 [SEGGER J-Link 软件及驱动](https://www.segger.com/downloads/jlink/)。在 J-Link Software and Documentation Pack 下选择 Windows 64-bit Installer。仅安装 USB 驱动可能缺少 JLink.exe。退出其他占用探针的工具。
3. 初次连接时断开主电，保持逻辑供电和 CAN 静默，点击「连接电调」。在设备概览核对型号、标定结果和实际限值。

> 标定和闭环使能可能驱动电机。先阅读[操作说明](GUIDE.md#电机标定)，做好固定、防护和现场急停准备。通信中断时请勿依赖软件停机。

## 点击连接后没有数据

在确认框点「是 / Yes」。1.0.2 会在波形区中央保留失败原因。缺少 JLink.exe 时可打开官方下载页，探针程序启动后可在失败提示下查看本次连接日志。详见[连接排查](GUIDE.md#点击连接后没有数据)。

## 更新与校验

退出旧版，将新版完整解压到空目录，避免混用不同版本的依赖。下载后如需校验，在压缩包所在目录打开 PowerShell，执行以下命令并对照上方校验文件。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\YuESC-Studio-Windows-x64.zip
```

第三方组件的许可说明随软件放在 `licenses` 目录。
