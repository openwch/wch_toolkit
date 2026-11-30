# WCH Toolkit

> English version: [README_EN.md](README_EN.md)

## 工具索引

| 工具 | 目录 | 说明 | 版本 |
|---|---|---|---|
| WCHCOMScope | [WCHCOMScope/](WCHCOMScope/README.md) | 串口示波器：多路波形解析 / 实时绘图 / 原始字节录制 / JSON CLI | v1.1.0.0 |
| ISP DLL 演示程序 | [WCHISPDLL_AppDemo_V4.70/](WCHISPDLL_AppDemo_V4.70/README.md) | ISP 下载 DLL 调用示例（含 CH55x ISP DLL、CH343PT 串口 DLL） | V4.70 |
| MCU IAP 上位机 | [WCHMcuIAP_WinAPP/](WCHMcuIAP_WinAPP/README.md) | 通过串口配合 Bootloader 进行 IAP 在线升级 | v1.6.0.0 |
| 触摸按键工具 | [WCHTouchKeyTool_Setup/](WCHTouchKeyTool_Setup/README.md) | 触摸按键参数配置、灵敏度调试与数据监控（安装包） | — |
| 通用 ISP 发布工具 | [通用ISP发布工具/](通用ISP发布工具/README.md) | 20 个芯片系列的固件升级发布工具合集 | 2.1–2.5 |

## 目录结构

```
wch_toolkit/
├── README.md                       # 本文件：仓库总览与工具索引（中文）
├── README_EN.md                    # 英文版
├── WCHCOMScope/
│   ├── README.md                   # 工具说明（中文）
│   ├── README_EN.md                # 工具说明（英文）
│   └── WCHCOMScope.zip             # 原始发布包
├── WCHISPDLL_AppDemo_V4.70/
│   ├── README.md
│   ├── README_EN.md
│   └── WCHISPDLL_AppDemo_V4.70.zip
├── WCHMcuIAP_WinAPP/
│   ├── README.md
│   ├── README_EN.md
│   └── WCHMcuIAP_WinAPP.zip
├── WCHTouchKeyTool_Setup/
│   ├── README.md
│   ├── README_EN.md
│   └── WCHTouchKeyTool_Setup.zip
└── 通用ISP发布工具/
    ├── README.md
    ├── README_EN.md
    └── 通用ISP发布工具.zip
```

## 添加新工具

1. 在根目录新建以工具名命名的文件夹；
2. 将原始发布包放入该文件夹；
3. 参照现有工具编写该文件夹内的 `README.md`（中文）和 `README_EN.md`（英文），并在两份文档顶部互相添加跳转链接；
4. 在本文件的「工具索引」和「目录结构」中补充条目。
