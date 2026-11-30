# WCHISPDLL_AppDemo V4.70

> English version: [README_EN.md](README_EN.md)

沁恒（WCH）ISP 下载 **DLL 调用示例程序**，版本 **V4.70**。适合需要把 ISP 烧录功能集成到自有上位机、或验证 ISP DLL 接口调用方式的场景。

## 主要功能

- 通过 `WCHISPToolDemo.exe` 演示 ISP DLL 的调用流程（连接芯片、读 / 写 Flash、校验、复位运行等）
- 使用 `WCH55xISPDLL.dll` 作为 WCH MCU 的 ISP 通信动态库
- 使用 `CH343PT.DLL` 提供 CH34x / CH910x 系列 USB 转串口芯片的底层支持

## 压缩包内容

| 文件 | 版本 | 说明 |
|---|---|---|
| `WCHISPToolDemo.exe` | v4.7.0.0 | ISP 工具演示程序（主程序） |
| `WCH55xISPDLL.dll` | v4.0.0.0 | WCH MCU ISP 动态链接库 |
| `CH343PT.DLL` | v1.60 | CH34x / CH910x 串口 DLL（厂商：WCH.CN） |

## 使用说明

1. 解压 `WCHISPDLL_AppDemo_V4.70.zip`，三个文件需放在**同一目录**（exe 运行时会按当前目录加载 DLL）。
2. 用 USB 线连接目标板（板载 CH34x / CH910x 串口或支持 ISP 的 USB 接口），并安装对应的 USB 驱动。
3. 双击 `WCHISPToolDemo.exe`，选择串口 / 端口，按提示进入 ISP 模式后进行擦除、下载、校验等操作。
4. 二次开发时以 `WCHISPToolDemo.exe` 的调用顺序为参考，链接 `WCH55xISPDLL.dll` 与 `CH343PT.DLL`。

## 适用场景

- CH55x 等 WCH MCU 的 ISP 固件烧录与验证
- 上位机软件集成 ISP 下载能力的接口参考
- 量产 / 产线工具的二次开发基础

> 提示：ISP 能否成功取决于目标芯片是否处于 ISP 引导状态，请先确认 BOOT 引脚 / 上电时序的要求。
