---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Inference"
github: "https://github.com/JustVugg/colibri"
stars: "54k+"
license: "Apache-2.0"
date_added: 2026-12-02
---

# 📦 Colibri

> **一句话简介**：纯 C 编写的**零 Python 运行时分层 MoE 推理引擎**，将硬件拓扑打通为 `VRAM -> System RAM -> NVMe SSD` 三级内存层次，把稠密骨干常驻内存并将数百 GB 稀疏专家按需从 NVMe 流式加载，结合 MLA 57x 压缩与 `.coli_kv` 磁盘持久化，让普通消费级 PC/工作站也能离线运行 744B 级前沿 MoE 大模型。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/JustVugg/colibri) |
| **技术栈** | Pure C (`c/colibri.c`, `c/glm53.c`) / CUDA / Vulkan / CPU SIMD / NVMe `pread` |
| **许可证** | Apache-2.0 |
| **相关关联** | 关联专题: [[KTransformers]], [[llama.cpp]], [[BitNet]], [[DeepEP]], [[FlashMLA]], [[vLLM]] |

---

## 🚀 核心特性与亮点

1. **纯 C 零运行时依赖与模型专用高速执行路径**：
   - 运行时完全脱离 Python 与重型深度学习框架，核心逻辑直接沉淀在 `c/colibri.c`、`c/glm53.c` 等轻量化 C 源码中，针对 GLM-5.2（744B）与 GLM-5.3-Flash（321B）等前沿 MoE 家族提供专用 C 算子通路；
   - 启动阶段自动评测本机 RAM 带宽、CPU 指令集、CUDA/Vulkan 显存以及磁盘介质（NVMe / SSD / HDD），原地编译本机最优二进制并推荐适配模型。
2. **VRAM → RAM → NVMe 三级分层流式卸载**：
   - **常驻骨干层（Resident Backbone）**：仅将 Attention、Embedding 与共享专家等必经稠密权重（例如 744B GLM-5.2 int4 量化后约 9.9 GB）常驻系统 RAM 或 GPU VRAM；
   - **按需流式路由专家（Streamed Routed Experts）**：将高达 ~370 GB 的稀疏路由专家保留在 NVMe SSD 上，推理时仅在 Router 命中后通过 `pread` 动态拉取，支持异步批处理（`PIPE=1`）与跨层前瞻预取（`PILOT=1`）掩盖 I/O 延迟。
3. **每层 LRU 缓存与 `.coli_usage` 自学习钉住**：
   - 每层内置独立 LRU 专家缓存，避免热点专家重复换入换出；
   - 跨会话持续记录路由激活热图至 `.coli_usage` 文件，在下次启动时自动将高频核心专家钉入内存，模型在同一业务域越用越快。
4. **MLA 极简压缩与 `.coli_kv` 零重预填充持久化**：
   - 原生落地多头潜在注意力（MLA），将每个 Token 的 KV 状态从常规 32,768 floats 压缩至 **576 floats**（约 57× 压缩率），并支持 `kv16.h` / `KV8` 半精度钳位；
   - 支持将压缩后的会话 KV 状态序列化保存为 `.coli_kv`，重启后直接恢复上下文，无需重新 Prefill 冗长历史。
5. **与同类工具对比**：
   - **相比于 [[KTransformers]]**：`KTransformers` 主打 `GPU VRAM + 大容量 Host DDR5 RAM` 双层卸载，通常仍需要数百 GB 主机内存承载全量专家；`Colibri` 进一步向下引入 **NVMe SSD 流式层**，在仅 ~25 GB RAM 的消费级笔记本上也能强行跑通 700B+ 模型；
   - **相比于 [[llama.cpp]]**：`llama.cpp` 通用性极强但在超大 MoE 磁盘 `mmap` 场景下缺乏针对性的 Router 前瞻预取、`.coli_usage` 热点钉住与 `.coli_kv` MLA 持久化机制。

---

## 🛠️ 快速上手与配置

### 1. 克隆仓库与硬件自测引导安装

```bash
# 1. 克隆仓库（前置依赖：Git、Python 3.10+ 仅用于引导脚本、GCC/Clang 及高速 NVMe 磁盘）
git clone https://github.com/JustVugg/colibri.git
cd colibri

# 2. 启动硬件自测、后端编译与模型引导下载（支持断点续传）
# Linux / macOS:
./start-here.sh
# Windows:
START-HERE.bat
```

### 2. 常用 CLI 启动与控制命令

```bash
# 手动指定加速后端（cuda / vulkan / cpu）与独立高速 NVMe 模型目录
./start-here.sh --backend cuda --dir /mnt/nvme1/colibri-models

# 列出所有支持模型并评估本机硬件是否适配与预估 tok/s
./start-here.sh --list

# 指定模型 ID 并跳过交互确认自动启动
./start-here.sh --model <MODEL_ID> --yes

# 后台服务状态检查与停止（Windows 使用 c\coli.cmd）
c/coli status
c/coli stop
```

### 3. 本地 OpenAI 兼容端点对接

启动后默认暴露交互式 Web UI（`http://127.0.0.1:8000/`）与兼容 OpenAI/Anthropic 协议的本地接口：

```python
from openai import OpenAI

client = OpenAI(base_url="http://127.0.0.1:8000/v1", api_key="colibri-local")
resp = client.chat.completions.create(
    model="glm-5.2",
    messages=[{"role": "user", "content": "分析这份系统架构的并发瓶颈"}]
)
print(resp.choices[0].message.content)
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：硬件显存与内存受限（如 24–64 GB RAM + 单卡或无独显）、但需要离线隐私测试/批处理 300B–744B 级开源 MoE 模型，或对长会话重启零 Prefill 恢复有刚需的个人工作站与边缘节点；
- **潜在不足 / 局限性**：吞吐直接受限于 NVMe SSD 顺序/随机读带宽与可用 RAM 容量，单盘入门配置下 744B 模型仅约 `0.05–0.1 tok/s`（极慢，适合离线异步而非实时交互），需多盘 NVMe 并行或大内存命中热专家才能达到数 tok/s；
- **个人评估结论**：**值得引入作为本地超大 MoE 离线推理与存储分层架构研究标杆**，生产低延迟并发服务仍建议优先选用 [[vLLM]] / [[SGLang]] 或 [[KTransformers]]。
