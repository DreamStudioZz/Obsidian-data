---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Inference"
github: "https://github.com/axolotl-ai-cloud/axolotl"
stars: "12.7k+"
license: "Apache-2.0"
date_added: 2026-11-25
---

# 📦 Axolotl

> **一句话简介**：社区事实标准的声明式大模型微调与后训练对齐框架，通过单一 YAML 配置文件即可统一驱动数据预处理、SFT/LoRA/QLoRA、DPO/ORPO 偏好对齐及基于 vLLM 加速的 GRPO 强化推理训练。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/axolotl-ai-cloud/axolotl) |
| **技术栈** | Python / PyTorch / Hugging Face Transformers / PEFT / TRL / FSDP / DeepSpeed / vLLM |
| **许可证** | Apache-2.0 |
| **相关关联** | 关联专题: [[LLaMA-Factory]], [[TRL]], [[Unsloth]], [[veRL]], [[DeepSpeed]] |

---

## 🚀 核心特性与亮点

1. **声明式 YAML 全生命周期驱动（Config-Driven）**：
   - 彻底告别为不同模型、不同对齐算法反复编写和维护 PyTorch 训练脚本的繁琐工作；
   - 通过单一 `.yaml` 文件集中定义基座模型、数据集格式（Alpaca/ShareGPT/DPO/Completion）、超参数、Packing 策略与分布式后端，天然保障科研与生产实验的可复现性。
2. **全谱系微调与后训练对齐支持**：
   - **监督微调与高效适配**：支持全参数微调、LoRA、QLoRA（4-bit）及 LoRA+；
   - **偏好对齐算法矩阵**：原生支持 **DPO**、**ORPO**、**IPO** 与 **KTO**；
   - **强化学习推理（GRPO）**：深度集成 Hugging Face TRL 的 `GRPOTrainer`，支持自定义可验证 Python 奖励函数，并内置 **vLLM** 独立推理服务模式提升 Rollout 吞吐。
3. **高效数据预处理与吞吐加速**：
   - 提供独立的 `axolotl preprocess` 阶段，提前完成分词与 **Sample Packing（序列打包）** 并缓存为 Arrow 格式，避免昂贵多卡 GPU 在数据清洗阶段空转；
   - 原生支持 FlashAttention、FSDP（含 FSDP2 参数 CPU 卸载）与 DeepSpeed ZeRO，覆盖从单卡 24GB 消费级显卡到多机多卡 70B+ 模型集群。
4. **广泛的模型与硬件生态兼容性**：
   - 开箱即用支持 Llama、Qwen、Mistral、Gemma、Phi 等 100+ 主流开源模型架构及多模态变体，无缝衔接 Hugging Face Hub 与本地私有权重。
5. **与同类工具对比**：
   - **相比于 LLaMA-Factory**：LLaMA-Factory 提供了非常友好的 WebUI 零代码交互界面，适合快速可视化试错；Axolotl 更侧重 Git 版本化的纯 YAML 配置工程化、CLI 自动化流水线与复杂 FSDP2 / vLLM-GRPO 集群调优；
   - **相比于 Unsloth**：Unsloth 主打单卡极致 Triton 手写内核加速与极低显存微调；Axolotl 强在多卡大规模分布式扩展（FSDP/DeepSpeed）与统一涵盖 SFT/DPO/GRPO 的工业级配置管理。

---

## 🛠️ 快速上手与配置

### 1. 安装与 CLI 核心工作流

```bash
# 安装 Axolotl（建议在 CUDA 环境下使用 PyTorch 对应版本）
pip install axolotl

# 第一步：离线预处理并缓存数据集，避免训练期 CPU 瓶颈
axolotl preprocess config.yaml

# 第二步：启动单机或分布式训练
axolotl train config.yaml
# 或使用 Accelerate 启动多卡 FSDP 训练
accelerate launch -m axolotl.cli.train config.yaml
```

### 2. QLoRA + FSDP2 多卡微调与 GRPO 关键 YAML 示例

```yaml
# qlora_fsdp2.yaml：70B 级模型多卡高效微调核心片段
base_model: meta-llama/Llama-3.1-70B-Instruct
model_type: LlamaForCausalLM
tokenizer_type: AutoTokenizer

load_in_4bit: true
adapter: qlora
lora_r: 64
lora_alpha: 128
lora_target_linear: true

datasets:
  - path: ./processed_dataset
    type: arrow
sequence_len: 4096
sample_packing: true
pad_to_sequence_len: true

micro_batch_size: 1
gradient_accumulation_steps: 4
learning_rate: 0.0002
bf16: true

fsdp:
  - full_shard
  - auto_wrap
fsdp_config:
  fsdp_version: 2
  offload_params: true
  state_dict_type: FULL_STATE_DICT
  transformer_layer_cls_to_wrap: LlamaDecoderLayer
  reshard_after_forward: true
```

```bash
# GRPO 强化学习跨卡分离加速（GPU 0 专职 vLLM Rollout，GPU 1 专职策略梯度更新）
CUDA_VISIBLE_DEVICES=0 axolotl vllm-serve grpo_config.yaml
CUDA_VISIBLE_DEVICES=1 axolotl train grpo_config.yaml
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：
  - 团队需要通过 Git 管理微调配置、将模型 SFT -> DPO -> GRPO 纳入 CI/CD 自动化训练流水线的工程环境；
  - 需要在多卡服务器或集群上利用 FSDP2 / DeepSpeed 微调中大型开源模型（32B/70B）；
  - 需要结合自定义规则奖励函数与 vLLM 加速进行领域推理模型（GRPO）后训练的研发任务。
- **潜在不足 / 局限性**：
  - YAML 配置项极为庞大，不同后端（DeepSpeed vs. FSDP2、SFT vs. DPO/GRPO）之间的参数组合约束较复杂，错误组合容易在运行期才暴露；
  - 环境依赖底层 `flash-attn`、`bitsandbytes`、`vllm` 与 `torch` 版本强耦合，生产部署建议固化 Docker 镜像。
- **个人评估结论**：**建议引入生产栈（status/evaluating）**。Axolotl 是将大模型微调从“手工作坊实验脚本”推向“声明式可复现工程流水线”的核心基础设施之一。
