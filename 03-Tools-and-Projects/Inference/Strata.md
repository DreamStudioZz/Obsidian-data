---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Inference"
github: "https://github.com/Niko1221/Strata"
stars: "57.8k+"
license: "MIT"
date_added: 2026-12-09
---

# 📦 Strata

> **一句话简介**：MIT 协议开源的跨平台 C++ **消费级异构 MoE 本地推理引擎与桌面运行时**，通过 `VRAM -> System RAM -> NVMe` 三级分层卸载与热点专家路由，在 12GB+ 显存的普通桌面设备上流畅运行 125B+ 参数规模 MoE 大模型（如 `Qwen3.8-Flash-Next`），并同时暴露 OpenAI 与 Anthropic 兼容本地 API 及 MCP 集成。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/Niko1221/Strata) |
| **技术栈** | C++ / CUDA (NVIDIA) / HIP (AMD) / SYCL (Intel Arc) / Metal (Apple Silicon) / MoE Tiered Offloading |
| **许可证** | MIT |
| **相关关联** | 关联专题: [[Colibri]], [[KTransformers]], [[llama.cpp]], [[Ollama]], [[vLLM]], [[SGLang]] |

---

## 🚀 核心特性与亮点

1. **全异构消费级硬件后端覆盖**：
   - 不再局限于单一 CUDA 生态，底层同时提供针对 **NVIDIA (CUDA)**、**AMD (HIP)**、**Intel Arc (SYCL)** 与 **Apple Silicon (Metal)** 的原生低层执行路径，完整覆盖 Windows、Linux 与 macOS 桌面工作站。
2. **VRAM → RAM → NVMe 三级分层与 MoE 热点专家路由**：
   - 针对 125B+ 级稀疏混合专家模型（如 `Qwen3.8-Flash-Next`、DeepSeek/Qwen MoE 系列），避免朴素逐层卸载造成的严重带宽瓶颈：将高频命中的“热点（Hot）专家”与稠密骨干常驻 GPU VRAM，其余专家池分布于系统内存（32GB–64GB RAM）与 NVMe SSD，按路由激活状态动态调度。
3. **OpenAI & Anthropic 双协议兼容网关 + 视觉/MCP 原生扩展**：
   - 本地服务默认监听 `http://127.0.0.1:8080`，同时提供 OpenAI 规范（`/v1/chat/completions`）与 Anthropic Messages 规范（`/v1/messages`）接口，可零改动直连 Claude Code、[[Cline]] 等本地编程智能体；
   - 可选加载 `strata-vision` 图像编码器实现本地多模态理解，并支持原生 Model Context Protocol (MCP) 工具上下文接入。
4. **与同类工具对比**：
   - **相比于 [[Colibri]]**：`Colibri` 主打纯 C 零依赖与极致的 744B 级单机极限运行（如 `.coli_usage` 自学习钉住与 `.coli_kv` 磁盘持久化）；`Strata` 更强调**跨 Windows/macOS/Linux 桌面体验与四大家 GPU 后端（CUDA/HIP/SYCL/Metal）覆盖**，内置 `strata launch` / `strata connect` 自动配置本地开发工具与 Anthropic `/v1/messages` 双协议端点。
   - **相比于 [[Ollama]] / [[llama.cpp]]**：`Ollama` 与 `llama.cpp` 通用模型覆盖面最广；`Strata` 则针对百亿至千亿级大型 MoE 模型的消费级异构内存分层与“开箱即用直连编程智能体”做了深度优化。

---

## 🛠️ 快速上手与配置

### 1. 一键安装 CLI 与本地运行时

```bash
# Linux / macOS
curl -fsSL --connect-timeout 15 --max-time 120 https://github.com/Niko1221/Strata/releases/latest/download/install.sh -o install.sh && sh install.sh
```

```powershell
# Windows (PowerShell)
irm -TimeoutSec 120 https://github.com/Niko1221/Strata/releases/latest/download/install.ps1 | iex
```

### 2. 启动配置向导与本地双协议服务

```bash
# 交互式检测本机 VRAM/RAM 并拉取适配的 MoE 模型
strata launch

# 自动把本地编码工具/Agent 对接至 Strata 本地端点
strata connect
```

启动后即可直接向本地 OpenAI 或 Anthropic 兼容端点发起请求：

```bash
# OpenAI 兼容接口
curl http://127.0.0.1:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"qwen3.8-flash-next","messages":[{"role":"user","content":"Hello Strata"}]}'

# Anthropic Messages 兼容接口 (可直接作为 Claude Code 本地后端)
curl http://127.0.0.1:8080/v1/messages \
  -H "Content-Type: application/json" \
  -d '{"model":"qwen3.8-flash-next","max_tokens":512,"messages":[{"role":"user","content":"Review this diff"}]}'
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：希望在单张 12GB+ 消费级独显（含 AMD / Intel Arc）或 Mac 工作站上离线跑通 125B 级强力 MoE 模型、并将其作为 Claude Code / [[Cline]] 私有化低成本底座的个人开发者与安全敏感研发团队；
- **潜在不足 / 局限性**：虽然突破了显存容量墙，但冷专家换入与跨 PCIe/NVMe 调度仍受制于宿主机内存通道带宽（建议至少配置 32GB–64GB 双通道系统内存与 PCIe 4.0 NVMe），高并发多用户吞吐场景仍应选用 [[vLLM]] 或 [[SGLang]]；
- **个人评估结论**：**建议引入评估**——特别是其原生暴露 `/v1/messages` 端点与多厂商 GPU 后端支持，极大降低了本地编码智能体脱离云端 API 的门槛。
