# General ISP Release Tools

> 中文版：[README.md](README.md)

A collection of WCH **firmware release tools** used to generate / publish ISP upgrade programs (Update Software Publish Tool) for different chip families. The archive contains **20** sub-archives, one per chip family; each sub-archive holds a standalone executable.

## Supported Chip Families

| Sub-archive | Program version |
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

> Covers CH32F / CH32H / CH32L / CH32M / CH32V / CH32X and CH54x–CH66x families. The
> `CH32H41x` package targets H41x-series chips such as CH32H417 / CH32H415.

## Features

- Generate ISP firmware upgrade packages / release programs for the target chip family
- Intended for mass-production programming, on-site field upgrades and firmware version releases
- One tool per family, avoiding accidental use of the wrong upgrade program

## How to Use

1. Extract `通用ISP发布工具.zip` to obtain 20 `MCUUpdateReleaseTool_<family>.zip` files.
2. Based on the target chip, extract **only the matching family** archive (e.g. use `MCUUpdateReleaseTool_CH32H41x.zip` for CH32H417).
3. Run the extracted `UpdateSoftwarePublishTool_<family>.exe` (a few packages use slightly different names, e.g. `UpdSoftPubTool_CH32V20x.exe`).
4. Import the upgrade firmware / configuration in the UI, generate the release package and deliver it through your release process.

> Note: tools for different families are **not interchangeable**. Before upgrading, verify that the chip model and Flash size match the tool, and keep the power supply stable throughout the upgrade.
