---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Evaluation-and-Ops"
github: "https://github.com/Ray-lea/Argus"
stars: "45k+"
license: "AGPL-3.0"
date_added: 2026-12-31
---

# 📦 Argus

> **一句话简介**：基于 Rust 与 Zed 同源 **GPUI Kit** 构建的 Windows 10/11 极速系统与硬件遥测器，提供 <750ms 冷启、30 天资源历史回溯、GPU/NPU 进程级监控及可选本地只读 `--mcp` 接口，助力本地大模型与 Agent 性能排障。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/Ray-lea/Argus) |
| **技术栈** | Rust / GPUI Kit (GPU-Accelerated UI) / Win32 & NT APIs / MCP |
| **许可证** | AGPL-3.0 |
| **相关关联** | 关联专题: [[llama.cpp]], [[Ollama]], [[FastMCP]] |

---

## 🚀 核心特性与亮点

1. **GPUI 硬件加速与极低监控开销**：
   - 全量 Rust 直接调用 Win32/NT 原生系统接口并通过 **GPUI** 将界面渲染卸载到 GPU，官方实测冷启动 <750ms、标签切换与进程排序 <50ms，避免在本地推理满载时任务管理器自身卡死。
2. **30 天历史回溯 + GPU / NPU 进程级观测**：
   - 打破 Windows 原生任务管理器仅保留 60 秒曲线的局限，默认在本地持久化保存 **30 天**进程级资源日志；`v0.10.0+` 进一步强化对 **NPU** 与 GPU 算力、核心绑核规则（CPU Affinity）、主板/SSD SMART 温控与电源功耗的追踪。
3. **内置只读本地 MCP 服务（`get_process_history`）**：
   - 默认关闭以保障本地隐私，通过 `--mcp` 开启只读 MCP 接口后，本地 AI 助手可直接调用 `get_process_history` 等工具检索任意时间窗内指定进程的 CPU、内存、磁盘、网络、GPU 与 NPU 历史曲线，自动定位“昨晚后台跑量化/索引为何突然掉帧或 OOM”。
4. **文件锁拖拽定位与网络端口秒查**：
   - 支持直接将锁死文件拖入窗口定位占用句柄，以及一键查询 TCP/UDP 端口占用进程并终止连接，高频替代 Sysinternals 多件套。
5. **与同类工具对比**：
   - **相比于 Windows 原生 Task Manager / Process Explorer**：具备 30 天本地历史、GPUI 流畅度、NPU 细分指标以及原生面向 AI 排障的只读 MCP 接口；但目前仅面向 Windows 10/11 平台。

---

## 🛠️ 快速上手与配置

```powershell
# 1. 通过 Windows 官方包管理器安装 Argus
winget install -e --id Ray-lea.Argus

# 2. 或使用 Cargo 从源码构建
git clone https://github.com/Ray-lea/Argus.git
cd Argus
cargo build --release
```

```json
// 3. 在本地 MCP 客户端中以只读模式接入 Argus 历史遥测（按实际安装路径调整）
{
  "mcpServers": {
    "argus-telemetry": {
      "command": "argus.exe",
      "args": ["--mcp"]
    }
  }
}
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：Windows 开发机同时运行本地大模型（[[Ollama]] / [[llama.cpp]] / ComfyUI）、Docker 与多开 IDE 时的 GPU/NPU 瓶颈排查；以及为本地运维/编码 Agent 提供只读系统诊断上下文。
- **潜在不足 / 局限性**：仅支持 Windows 10/11，无法跨平台覆盖 Linux 服务器集群；部分底层温度与硬件传感器读取需手动启用特权内核传感器服务；采用 **AGPL-3.0** 许可，二次封装为网络服务前需评估合规要求。
- **个人评估结论**：**值得 Windows 端本地 AI 开发者引入评估（Evaluating）**（AGPL-3.0，★ 45k+）。30 天本地回溯与只读 MCP 的结合，恰好填补了桌面端本地推理观测的空白。
