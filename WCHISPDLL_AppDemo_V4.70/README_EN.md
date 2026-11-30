# WCHISPDLL_AppDemo V4.70

> 中文版：[README.md](README.md)

A WCH **DLL call example for ISP programming**, version **V4.70**. Intended for integrating ISP programming into your own host application, or for verifying how the ISP DLL API is called.

## Features

- `WCHISPToolDemo.exe` demonstrates the ISP DLL call flow (connect to chip, read / write Flash, verify, reset and run, etc.)
- `WCH55xISPDLL.dll` is the ISP communication dynamic-link library for WCH MCUs
- `CH343PT.DLL` provides low-level support for CH34x / CH910x USB-to-serial chips

## Archive Contents

| File | Version | Description |
|---|---|---|
| `WCHISPToolDemo.exe` | v4.7.0.0 | ISP tool demo program (main executable) |
| `WCH55xISPDLL.dll` | v4.0.0.0 | WCH MCU ISP dynamic-link library |
| `CH343PT.DLL` | v1.60 | CH34x / CH910x serial DLL (vendor: WCH.CN) |

## How to Use

1. Extract `WCHISPDLL_AppDemo_V4.70.zip`; keep all three files in the **same directory** (the exe loads the DLLs from the current directory at runtime).
2. Connect the target board over USB (an onboard CH34x / CH910x serial port or an ISP-capable USB interface) and install the corresponding USB driver.
3. Run `WCHISPToolDemo.exe`, select the serial port, follow the prompts to enter ISP mode, then erase, download and verify.
4. For secondary development, use the call sequence in `WCHISPToolDemo.exe` as a reference and link against `WCH55xISPDLL.dll` and `CH343PT.DLL`.

## Typical Use Cases

- ISP firmware programming and verification for CH55x and other WCH MCUs
- API reference for adding ISP programming to host software
- Starting point for production / assembly-line tooling

> Note: ISP success depends on the target chip being in its ISP boot state. Check the BOOT pin and power-on sequencing requirements first.
