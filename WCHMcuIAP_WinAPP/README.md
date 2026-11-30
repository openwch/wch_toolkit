# WCHMcuIAP_WinAPP

> English version: [README_EN.md](README_EN.md)

沁恒（WCH）MCU **IAP（In-Application Programming）在线升级** Windows 上位机程序，版本 **v1.6.0.0**（厂商标识：http://wch.cn）。

## 主要功能

- 通过串口与目标 MCU 通信，配合芯片内部 Bootloader / IAP 程序完成固件在线更新
- 支持固件文件加载、下载、校验等 IAP 升级流程
- 适用于产品出厂后的现场固件升级与维护

## 压缩包内容

| 文件 | 版本 | 说明 |
|---|---|---|
| `WCHMcuIAP_WinAPP.exe` | v1.6.0.0 | IAP 升级上位机主程序（单文件，绿色免安装） |

## 使用说明

1. 解压 `WCHMcuIAP_WinAPP.zip`，双击 `WCHMcuIAP_WinAPP.exe` 运行。
2. 用 USB 转串口线连接 PC 与目标板，选择正确串口与波特率。
3. 使目标 MCU 进入 IAP / Bootloader 模式（通常由 BOOT 引脚或上位机命令触发）。
4. 在界面中加载待升级的固件文件，执行下载并按提示完成校验。
5. 升级完成后复位芯片，切换回正常运行模式。

## 与 ISP 工具的区别

| | IAP（本工具） | ISP（见 `WCHISPDLL_AppDemo_V4.70`） |
|---|---|---|
| 依赖 | 芯片内已烧录 IAP / Bootloader 程序 | 芯片出厂 Bootloader，无需预先烧录 |
| 用途 | 产品在线升级、现场维护 | 首次烧录、空白芯片下载、刷机恢复 |

> 提示：IAP 是否能用取决于目标芯片中是否已运行配套 IAP 程序，且升级过程中不要断电。
