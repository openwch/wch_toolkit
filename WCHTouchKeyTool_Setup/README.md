# WCHTouchKeyTool Setup

> English version: [README_EN.md](README_EN.md)

沁恒（WCH）**触摸按键调试 / 配置工具**安装包，压缩包约 15.5 MB。

## 主要功能

- 用于 WCH 触摸按键（Touch Key）系列 MCU / 触摸感应方案的参数配置与调试
- 典型能力包括：按键灵敏度调节、阈值设置、实时触摸数据观察与可视化、参数导出等
- 便于在硬件调试阶段快速评估触摸按键的响应与抗干扰表现

## 压缩包内容

| 文件 | 说明 |
|---|---|
| `WCHTouchKeyTool_Setup.exe` | 自解压安装程序（约 16.2 MB），运行后按向导安装到 PC |

## 使用说明

1. 解压 `WCHTouchKeyTool_Setup.zip`。
2. 双击 `WCHTouchKeyTool_Setup.exe`，按安装向导完成安装。
3. 用 USB 线连接触摸按键评估板 / 目标板，安装必要的串口驱动。
4. 启动已安装的 TouchKeyTool，选择串口并连接设备，即可进行参数配置与数据监控。

> 注意：该压缩包使用 **AES 加密压缩**，Windows 资源管理器可直接解压；若使用第三方解压软件，请选
> 用支持 AES 的版本（如较新的 7-Zip / WinRAR），否则会提示 "unsupported compression method 95"。
