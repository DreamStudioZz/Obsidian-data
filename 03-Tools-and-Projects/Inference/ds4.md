---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Inference"
github: "https://github.com/antirez/ds4"
stars: "24.3k+"
license: "MIT"
date_added: 2026-12-21
---

# 📦 ds4

> **一句话简介**：Redis 创始人 Salvatore Sanfilippo（antirez）用纯 C 打造的**专精型端侧 MoE 本地推理引擎**（DwarfStar 4），通过**非对称 2/8-bit 混合量化**与 **NVMe SSD 专家流式卸载**，让消费级 96–128GB Apple Silicon Mac 与 CUDA/ROCm 工作站流畅运行 DeepSeek V4 / V4.1 Flash 等巨量开源 MoE 模型。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/antirez/ds4) |
| **技术栈** | Pure C / Apple Metal / CUDA / ROCm / Direct I/O SSD Streaming |
| **许可证** | MIT |
| **相关关联** | 关联专题: [[Colibri]], [[KTransformers]], [[llama.cpp]], [[BitNet]], [[vLLM]] |

---

## 🚀 核心特性与亮点

1. **极简纯 C 单目标设计（零 Python / 通用框架包袱）**：
   - 不追求大而全地兼容数百种模型结构，而是将权重加载、内存映射、KV 状态管理与算子路径专为 DeepSeek MoE 家族（如 DeepSeek V4 Flash、V4.1 Flash 及 DeepSeek PRO）深度手工调优；
   - 原生提供 Apple Metal、NVIDIA CUDA 与 AMD ROCm 后端支持，并支持多卡张量/流水线并行与连续批处理。
2. **非对称混合量化配方（Asymmetric Mixed-Quantization）**：
   - 针对 MoE 模型“总参数巨大（如 ~284B）但单 Token 激活比例小”的结构特征，仅将体积占比最高的**路由稀疏专家（Routed MoE FFN）**极度压缩至 `IQ2_XXS` / `Q2_K`（2-bit 级别）；
   - 同时将决定模型智力与路由准确性的 **Attention 投影层、Router 门控、Shared Experts 与输出头**保留在 `Q8_0` 或 `F16` 高精度，实现 96–128GB 本地内存下的近前沿推理可用性。
3. **SSD 流式卸载与推理预算精细控制**：
   - 支持 `--ssd-streaming` 模式：在内存中维持有界活跃专家缓存，未命中专家通过 Direct I/O / 原生高速路径从 NVMe SSD 按需流式换入，从而在有限物理内存下腾出大块空间供 32K+ 长上下文 KV Cache 使用；
   - 提供 `--think-level <1-100>`（及 `--think` / `--think-max`）参数精准调控思考链深度，并暴露兼容 OpenAI 协议的本地 HTTP 服务（`ds4-server`）。
4. **与同类工具对比**：
   - **相比于 [[llama.cpp]]**：`llama.cpp` 通用性强且生态完备，但面对特定超大型 MoE 架构时在专用打包布局（如页面对齐表与极简非对称配方）和 SSD 专家流式缓存协同上不如 `ds4` 极致紧凑；
   - **相比于 [[Colibri]]**：两者同属纯 C + NVMe 分层卸载路线，`Colibri` 侧重 GLM-5.x（744B 级）与 `.coli_kv` 会话持久化，`ds4` 则围绕 DeepSeek V4 家族、Metal/CUDA/ROCm 多后端与非对称 2/8-bit 量化打造最优开发者端侧体验。

---

## 🛠️ 快速上手与配置

```bash
# 1. 克隆仓库并编译（macOS 默认编译 Metal 后端）
git clone https://github.com/antirez/ds4.git
cd ds4
make

# 2. 使用官方脚本拉取适配 ds4 专用打包格式的模型权重
./download_model.sh ds41f-q2
```

```bash
# 3. 启动本地 OpenAI 兼容服务端（开启 NVMe SSD 流式卸载与 32K 上下文）
./ds4-server \
  -m gguf/DeepSeek-V4.1-Flash-1214-IQ2_XXS-Q2_K-imatrix.gguf \
  --ssd-streaming \
  --ctx 32768

# 若在外部目录启动，使用 --chdir /path/to/ds4 定位内核依赖；
# Linux/NVIDIA 或 AMD 环境可附加 --cuda 或 --rocm 标志。
```

```python
# 4. 像常规本地网关一样对接编程助手或 Python 客户端
from openai import OpenAI

client = OpenAI(base_url="http://127.0.0.1:8080/v1", api_key="ds4-local")
resp = client.chat.completions.create(
    model="deepseek-v4.1-flash",
    messages=[{"role": "user", "content": "分析当前异步任务队列的背压控制缺陷"}]
)
print(resp.choices[0].message.content)
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：配备 96GB–128GB 统一内存的 Apple Silicon Mac 工作站、或拥有高速 NVMe + 桌面级 GPU 的开发者本地环境，用于高隐私代码辅助、离线深度推理与本地 Agent 后端；
- **潜在不足 / 局限性**：高度专精于特定 MoE 权重布局（常规通用 GGUF 往往无法直接复用，需配套专用量化打包权重）；多租户高并发线上 API 仍应使用 [[vLLM]] 或 [[SGLang]]；
- **个人评估结论**：**端侧大模型工程师必读必测的标杆级作品**，完美示范了“窄场景专用 C 引擎 + 非对称 MoE 量化”对通用基础设施的降维提效。
