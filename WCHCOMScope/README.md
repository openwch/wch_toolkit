# WCHCOMScope

> English version: [README_EN.md](README_EN.md)

Windows 平台的**串口示波器**工具，用于通过 PC 串口采集并显示多路波形数据。程序版本 **v1.1.0.0**。

## 主要功能

- 本机串口数据采集，复用程序自身的串口枚举与打开逻辑
- 内置示波器帧协议解析：支持 **1–15 通道**，解析模式为 `fixed 16-bit` 或 `float 32-bit`
- 实时波形绘制，横轴点数可配置（10 – 1,000,000）
- 原始字节流录制，支持 `.dat` 文件导入 / 导出
- 内置模拟设备（`mock`）：无需硬件即可产生标准帧数据，方便调试与演示
- **JSON CLI 接口**：可脚本化控制串口、图表与数据读取，适合自动化测试和 AI Agent 调用

## 压缩包内容

| 文件 | 说明 |
|---|---|
| `WCHCOMScope.exe` | 主程序，双击运行 GUI；带参数启动则启用 CLI 能力 |
| `CLI.md` | CLI 参考手册（命令、JSON 协议、退出码、示例） |

## 快速上手

1. 解压 `WCHCOMScope.zip`（建议直接“解压到当前文件夹”）。
2. 双击 `WCHCOMScope.exe` 打开 GUI，或在命令行带参数启动。
3. GUI 用法：选择串口与波特率 → 打开串口 → 启动采集 → 观察波形；需要存盘时使用录制 / 导出功能。
4. 无硬件验证：在 CLI 中执行 `mock /on` 开启模拟设备，再 `read /timeout 3000` 取数。

### CLI 单次查询示例

```bat
COMScope.exe /status /pretty
COMScope.exe /ports
```

### CLI 管道会话示例（一次进程完成采集）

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

> 会话模式下进程退出码恒为 0，是否成功请逐行检查 JSON 中的 `ok` / `code`。
> 完整命令清单、JSON 字段与注意事项见压缩包内的 `CLI.md`。

## 状态生命周期（脚本开发必读）

| 状态 | 生命周期 |
|---|---|
| 串口打开 / 关闭 | 进程内；进程退出即关闭串口 |
| 采集运行中 | `start` 起，`stop` / `close` / 进程退出停 |
| 模拟设备 | `mock /on` 起，`mock /off` / `close` / 进程退出停 |
| CLI 接收捕获缓冲 | `read` 取走即清空，`clear` / `close` 亦清空 |
