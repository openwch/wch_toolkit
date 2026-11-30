# 通用 ISP 发布工具

> English version: [README_EN.md](README_EN.md)

沁恒（WCH）**固件升级发布工具**合集，用于为不同芯片系列生成 / 发布 ISP 升级程序（Update Software Publish Tool）。压缩包内含 **20 个**按芯片系列划分的子压缩包，每个子包解压后是一个独立的可执行程序。

## 支持的芯片系列

| 子压缩包 | 程序版本 |
|---|---|
| `MCUUpdateReleaseTool_CH32F103.zip` | 2.4 |
| `MCUUpdateReleaseTool_CH32F20x.zip` | 2.4 |
| `MCUUpdateReleaseTool_CH32H41x.zip` | 2.5 |
| `MCUUpdateReleaseTool_CH32L103.zip` | 2.5 |
| `MCUUpdateReleaseTool_CH32M00x.zip` | 2.3 |
| `MCUUpdateReleaseTool_CH32M10x.zip` | 2.3 |
| `MCUUpdateReleaseTool_CH32V00x.zip` | 2.5 |
| `MCUUpdateReleaseTool_CH32V103.zip` | 2.4 |
| `MCUUpdateReleaseTool_CH32V20x.zip` | 2.5 |
| `MCUUpdateReleaseTool_CH32V30x.zip` | 2.5 |
| `MCUUpdateReleaseTool_CH32V4x7.zip` | 2.1 |
| `MCUUpdateReleaseTool_CH32X03x.zip` | 2.4 |
| `MCUUpdateReleaseTool_CH54x.zip` | 2.4 |
| `MCUUpdateReleaseTool_CH55x.zip` | 2.4 |
| `MCUUpdateReleaseTool_CH56x.zip` | 2.5 |
| `MCUUpdateReleaseTool_CH57x.zip` | 2.5 |
| `MCUUpdateReleaseTool_CH58x.zip` | 2.5 |
| `MCUUpdateReleaseTool_CH59x.zip` | 2.5 |
| `MCUUpdateReleaseTool_CH64x.zip` | 2.4 |
| `MCUUpdateReleaseTool_CH66x.zip` | 2.4 |

> 涵盖 CH32F / CH32H / CH32L / CH32M / CH32V / CH32X 以及 CH54x–CH66x 系列，其中
> `CH32H41x` 包适用于 CH32H417 / CH32H415 等 H41x 系列芯片。

## 主要功能

- 按目标芯片系列生成 ISP 升级固件包 / 发布程序
- 供量产烧录、售后现场升级、固件版本发布等流程使用
- 每个系列独立发布，避免误用其他系列的升级程序

## 使用说明

1. 解压 `通用ISP发布工具.zip`，得到 20 个 `MCUUpdateReleaseTool_<系列>.zip`。
2. 根据目标芯片型号，**只解压对应系列**的子压缩包（例如 CH32H417 选 `MCUUpdateReleaseTool_CH32H41x.zip`）。
3. 运行解压出的 `UpdateSoftwarePublishTool_<系列>.exe`（个别包内文件名略有差异，如 `UpdSoftPubTool_CH32V20x.exe`）。
4. 按工具界面导入升级固件 / 配置信息，生成发布包并按发布流程交付。

> 注意：不同系列的工具**不可混用**。升级前请确认芯片型号、Flash 容量与工具匹配，并保
> 持升级过程供电稳定。
