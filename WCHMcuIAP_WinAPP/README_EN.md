# WCHMcuIAP_WinAPP

> 中文版：[README.md](README.md)

A Windows host application for WCH MCU **IAP (In-Application Programming)** firmware upgrades, version **v1.6.0.0** (vendor string: http://wch.cn).

## Features

- Communicates with the target MCU over a serial port and works with the on-chip bootloader / IAP firmware to update firmware in place
- Supports the full IAP flow: load firmware file, download, verify
- Designed for field firmware upgrades and maintenance after product release

## Archive Contents

| File | Version | Description |
|---|---|---|
| `WCHMcuIAP_WinAPP.exe` | v1.6.0.0 | Main IAP upgrade host program (single file, no installation required) |

## How to Use

1. Extract `WCHMcuIAP_WinAPP.zip` and run `WCHMcuIAP_WinAPP.exe`.
2. Connect the PC and target board with a USB-to-serial cable, then select the correct serial port and baud rate.
3. Put the target MCU into IAP / bootloader mode (normally triggered by a BOOT pin or a host command).
4. Load the firmware image in the UI, run the download and complete verification as prompted.
5. Reset the chip after the upgrade to return to normal operation.

## IAP vs. ISP

| | IAP (this tool) | ISP (see `WCHISPDLL_AppDemo_V4.70`) |
|---|---|---|
| Requirement | An IAP / bootloader program must already be programmed into the chip | Uses the factory bootloader; no pre-programming needed |
| Purpose | In-field upgrades, product maintenance | First-time programming, blank-chip download, recovery |

> Note: IAP works only if the matching IAP program is already running on the target chip. Do not power off during the upgrade.
