# WCHTouchKeyTool Setup

> 中文版：[README.md](README.md)

Installer for the WCH **Touch Key debugging / configuration tool**. The archive is about 15.5 MB.

## Features

- Parameter configuration and debugging for WCH touch-key MCUs / capacitive sensing solutions
- Typical capabilities include sensitivity tuning, threshold setting, live touch data viewing and plotting, and parameter export
- Useful for quickly evaluating touch-key response and noise immunity during hardware bring-up

## Archive Contents

| File | Description |
|---|---|
| `WCHTouchKeyTool_Setup.exe` | Self-extracting installer (about 16.2 MB); run it and follow the wizard to install on the PC |

## How to Use

1. Extract `WCHTouchKeyTool_Setup.zip`.
2. Run `WCHTouchKeyTool_Setup.exe` and complete the installation wizard.
3. Connect the touch-key evaluation board / target board over USB and install the required serial driver.
4. Launch the installed TouchKeyTool, select the serial port and connect to the device to configure parameters and monitor data.

> Note: this archive uses **AES-encrypted compression**. Windows Explorer can extract it directly; if you use a third-party archiver, make sure it supports AES (e.g. a recent 7-Zip / WinRAR), otherwise you will see "unsupported compression method 95".
