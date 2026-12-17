---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Inference"
github: "https://github.com/vllm-project/vllm-ascend"
stars: "3.3k+"
license: "Apache-2.0"
date_added: 2026-12-17
---

# 📦 vllm-ascend

> **一句话简介**：由 vLLM 社区与生态共建的**华为昇腾（Huawei Ascend）NPU 官方硬件插件**，遵循 vLLM Hardware Pluggable RFC 架构实现核心引擎解耦，无需 Fork 上游代码即可在 Atlas 800I A2/A3 等昇腾集群上原生跑通高吞吐 Transformer、MoE 大规模专家并行（EP）及多模态推理。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/vllm-project/vllm-ascend) |
| **技术栈** | Python 3.12 / CANN 9.2.1 / PyTorch 2.13 + TorchNPU / vLLM Plugin ABI |
| **许可证** | Apache-2.0 |
| **相关关联** | 关联专题: [[vLLM]], [[SGLang]], [[LMDeploy]], [[veRL]], [[LLaMA-Factory]] |

---

## 🚀 核心特性与亮点

1. **遵循 RFC #11162 的硬件插件解耦范式**：
   - 不再通过维护臃肿的下游 Fork 分支魔改 [[vLLM]] 核心调度器，而是以标准 Python 硬件插件形态对接 vLLM 主干版本（稳定版如 `v0.30.0.post2` 紧随上游 `v0.30.0` / `main` 对齐 `v0.35.0`），极大降低跨版本同步与上游特性漂移成本。
2. **全栈算力与大规模 MoE 专家并行支持**：
   - 覆盖 Atlas 800I A2/A3、Atlas 300I Duo 及 950PR/950DT 系列硬件；
   - 支持标准密集 Transformer、大规模 MoE（含 Large-Scale Expert Parallelism）、Embedding 以及多模态视觉语言模型推理。
3. **打通训练-强化学习-评测全生态链路**：
   - 官方已联合验证并与 [[LLaMA-Factory]]、[[veRL]]、[[TRL]] 及 GPUStack 等上下游框架打通，将昇腾 NPU 上推理引擎直接作为 RLHF/GRPO 强化学习 Rollout 采样端与模型微调评估服务底座。
4. **与同类工具对比**：
   - **相比于早期硬编码魔改版推理框架**：插件化方案使开发者可无缝享受 [[vLLM]] V1 引擎持续迭代的 PagedAttention、前缀缓存与 OpenAI 兼容 API 规范；
   - **相比于原生 MindIE**：具备更高的社区开放度与和 PyTorch/vLLM 生态（如 [[LiteLLM]]、[[SGLang]] 路由、[[veRL]]）即插即用的兼容优势。

---

## 🛠️ 快速上手与配置

### 1. 环境依赖基线（Linux + 昇腾 NPU）

```text
# 推荐稳定版本基线（参考 v0.30.0.post2 发布矩阵）
- 硬件平台: Atlas 800I A2 / A3 / 300I Duo / 950PR & 950DT
- 系统软件: Linux + Python 3.12 + CANN 9.2.1
- 深度学习栈: PyTorch == 2.13.0+cpu + TorchNPU + 同版本 vLLM
```

### 2. 官方镜像 / 插件化部署流程参考

```bash
# 1. 拉取官方对齐版本的 vllm 与 vllm-ascend（版本需与 vLLM 主干严格一致）
git clone -b v0.30.0 https://github.com/vllm-project/vllm-ascend.git

# 2. 按官方文档准备 CANN 环境变量并启动 OpenAI 兼容推理服务
source /usr/local/Ascend/ascend-toolkit/set_env.sh
vllm serve <model_path> --tensor-parallel-size 4 --trust-remote-code
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：面向国产化信创与非 NVIDIA GPU 集群的私有化大模型推理部署、万亿/千亿级 MoE 模型在 Atlas 800I A2/A3 上的大吞吐服务化，以及基于 [[veRL]] 的昇腾 NPU 强化学习后训练（Post-training）Rollout 加速；
- **潜在不足 / 局限性**：对 CANN、TorchNPU 与 vLLM 的三方版本号对齐要求极为严格（小版本错配易触发算子 ABI 异常），生产上线务必严格锁定官方 Release 矩阵或直接使用官方 Docker 镜像；
- **个人评估结论**：**国产算力基础设施团队必选评估底座**，其硬件插件接口设计也是跨芯片推理适配的标杆工程范本。
