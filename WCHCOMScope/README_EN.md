# WCHCOMScope

> 中文版：[README.md](README.md)

A Windows **serial oscilloscope** for capturing and displaying multi-channel waveforms over a PC serial port. Version **v1.1.0.0**.

## Features

- Local serial port capture, reusing the program's own port enumeration and opening logic
- Built-in oscilloscope frame decoder: **1–15 channels**, with `fixed 16-bit` or `float 32-bit` decoding modes
- Live waveform plotting with configurable horizontal span (10 – 1,000,000 points)
- Raw byte-stream recording with `.dat` import / export
- Built-in mock device (`mock`): generates standard frame data without any hardware, useful for debugging and demos
- **JSON CLI interface**: scriptable control of the serial port, chart and data reads, suitable for automated testing and AI agents

## Archive Contents

| File | Description |
|---|---|
| `WCHCOMScope.exe` | Main program; double-click for the GUI, or launch with arguments to enable the CLI |
| `CLI.md` | CLI reference manual (commands, JSON protocol, exit codes, examples) |

## Quick Start

1. Extract `WCHCOMScope.zip` (extract to the current folder is recommended).
2. Double-click `WCHCOMScope.exe` to open the GUI, or launch it from a command line with arguments.
3. GUI flow: select port and baud rate → open the port → start capture → watch the waveform; use the record / export function to save data.
4. Hardware-free check: run `mock /on` in the CLI to start the mock device, then `read /timeout 3000` to fetch data.

### Single-shot CLI queries

```bat
COMScope.exe /status /pretty
COMScope.exe /ports
```

### Pipe session example (one process completes a capture)

```bat
(
  echo ports
  echo open /port COM3 /baud 115200 /data 8 /stop 1 /parity none
  echo start
  echo read /timeout 3000
  echo stop
  echo close
  echo /exit
) | COMScope.exe /pipe > result.json
```

> In session mode the process exit code is always 0; check `ok` / `code` in each JSON line to determine success.
> For the full command list, JSON fields and caveats, see `CLI.md` inside the archive.

## State Lifetime (must read for scripting)

| State | Lifetime |
|---|---|
| Serial port open / close | Process-local; the port closes when the process exits |
| Capture running | Starts with `start`; stops with `stop` / `close` / process exit |
| Mock device | Starts with `mock /on`; stops with `mock /off` / `close` / process exit |
| CLI receive capture buffer | Cleared by `read`; also cleared by `clear` / `close` |
