# WCH Toolkit

> 中文版：[README.md](README.md)

## Tool Index

| Tool | Directory | Description | Version |
|---|---|---|---|
| WCHCOMScope | [WCHCOMScope/](WCHCOMScope/README_EN.md) | Serial oscilloscope: multi-channel waveform decoding / live plotting / raw byte recording / JSON CLI | v1.1.0.0 |
| ISP DLL Demo | [WCHISPDLL_AppDemo_V4.70/](WCHISPDLL_AppDemo_V4.70/README_EN.md) | ISP programming DLL call example (includes the CH55x ISP DLL and CH343PT serial DLL) | V4.70 |
| MCU IAP Host App | [WCHMcuIAP_WinAPP/](WCHMcuIAP_WinAPP/README_EN.md) | In-application firmware upgrade over a serial port with the on-chip bootloader | v1.6.0.0 |
| Touch Key Tool | [WCHTouchKeyTool_Setup/](WCHTouchKeyTool_Setup/README_EN.md) | Touch-key parameter configuration, sensitivity tuning and data monitoring (installer) | — |
| General ISP Release Tools | [通用ISP发布工具/](通用ISP发布工具/README_EN.md) | Firmware release tool collection for 20 chip families | 2.1–2.5 |

## Directory Structure

```
wch_toolkit/
├── README.md                       # Chinese overview and tool index
├── README_EN.md                    # this file: English overview and tool index
├── WCHCOMScope/
│   ├── README.md                   # tool documentation (Chinese)
│   ├── README_EN.md                # tool documentation (English)
│   └── WCHCOMScope.zip             # original release archive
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

## Adding a New Tool

1. Create a folder in the repository root named after the tool;
2. Place the original release archive inside that folder;
3. Write `README.md` (Chinese) and `README_EN.md` (English) in the folder, following the existing tool docs, and add cross-links at the top of both files;
4. Add an entry to the "Tool Index" and "Directory Structure" sections above.
