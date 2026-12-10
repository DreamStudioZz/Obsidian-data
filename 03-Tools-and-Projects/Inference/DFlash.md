---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Inference"
github: "https://github.com/z-lab/dflash"
stars: "6.3k+"
license: "MIT"
date_added: 2026-12-10
---

# 📦 DFlash

> **一句话简介**：由 Z Lab（`z-lab` / `jianc99`）开源的**基于块扩散模型（Block Diffusion）的极速并行投机解码框架**，突破传统自回归 Draft 模型必须逐 Token 串行猜测的瓶颈，在单次前向传递中并行生成整块候选 Token 并保持目标模型输出完全无损，已在 **[[SGLang]]** 等主流推理引擎原生落地，实测最高可带来 **6× 以上解码加速**。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/z-lab/dflash) |
| **技术栈** | Python / PyTorch / Block Diffusion / SGLang / vLLM / MLX |
| **许可证** | MIT License |
| **相关关联** | 关联专题: [[SGLang]], [[vLLM]], [[FlashMLA]], [[llama.cpp]] |

---

## 🚀 核心特性与亮点

1. **Block Diffusion 并行起草：打破 Draft 阶段自回归串行墙**：
   - 传统投机解码（如 EAGLE 系列）依赖轻量自回归草稿模型，每生成 $K$ 个候选 Token 仍需串行执行 $K$ 次前向传递，限制了并行度与延迟下限；
   - **DFlash** 引入轻量级 **块扩散（Block Diffusion）草稿模型**，利用动态卷积与候选路径选择机制，在**单次前向传递（Single Forward Pass）内一次性并行生成整块未来候选 Token**，彻底消除 Draft 阶段串行等待。
2. **锚定目标模型隐藏上下文特征的高接受率**：
   - 草稿扩散过程直接以目标大语言模型提取的深层隐藏状态（Hidden Context Features）作为条件输入，使并行起草出的 Token 块与主模型概率分布高度对齐，在保证严格**数学无损输出**的前提下获得显著优于传统方案的 Token 接受率（实测跨任务可实现 **6×+** 加速，亦成为近期获得 4500 万美元融资的 Agent 推理优化公司 Inco AI 的核心底座之一）。
3. **原生集成 [[SGLang]] 并覆盖 `SpecForge` 训练闭环**：
   - **SGLang** 已原生内置 `--speculative-algorithm DFLASH` 引擎开关，同时支持 vLLM、Transformers 与 Apple Silicon MLX；
   - 配套 `sgl-project/SpecForge` 提供完整的草稿模型训练与导出链路，Hugging Face 上已开放覆盖 Qwen、GLM、Llama、Gemma 的即插即用草稿权重（如 `incoai/Qwen3.8-27B-DFlash2`、`incoai/GLM-5.3-DFlash2`）。
4. **与同类工具对比**：
   - **相比于 EAGLE-3 / 常规 Draft Model 投机解码**：EAGLE 仍受制于草稿步长的串行步数放大开销；`DFlash` 将 Draft 模型从“逐字接龙”升级为“整块扩散并行吐出”，在长思维链（CoT）推理与编码 Agent 高延迟敏感场景中展现出更大的加速上限。

---

## 🛠️ 快速上手与配置

### 1. 在 SGLang 中一键开启 DFlash 块扩散投机解码

```bash
python3 -m sglang.launch_server \
    --model-path Qwen/Qwen3.8-27B \
    --speculative-algorithm DFLASH \
    --speculative-draft-model-path incoai/Qwen3.8-27B-DFlash2 \
    --speculative-num-draft-tokens 8
```

### 2. 核心启动参数说明

| 参数 | 作用说明 |
| :--- | :--- |
| `--speculative-algorithm DFLASH` | 指定启用块扩散并行投机解码算法 |
| `--speculative-draft-model-path` | 指向对应目标模型的 DFlash / DFlash2 草稿权重（本地目录或 Hugging Face Repo） |
| `--speculative-num-draft-tokens` | 指定每步并行起草与验证的 Block Size（或使用 `--speculative-dflash-block-size`） |

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：面向推理模型（Long-CoT）与编程智能体的低延迟在线推理集群、单用户或低并发高吞吐编码助手后端，以及希望在不牺牲一丝一毫模型精度的前提下压低 Decode TCO 的私有化 GPU 服务；
- **潜在不足 / 局限性**：草稿模型与目标基座模型存在强绑定关系，更换或微调主模型权重后需同步匹配或基于 `SpecForge` 重新蒸馏训练对应的 DFlash2 Draft 权重；极高 Batch Size 满载计算受限场景下投机验证的算力收益会边际递减；
- **个人评估结论**：**强烈建议引入评估**——Block Diffusion 与 Speculative Decoding 的结合是 2026 年底推理引擎解码加速最亮眼的范式突破之一，详见实践沉淀 [[块扩散并行投机解码推理加速架构：基于 DFlash 与 SGLang 的单步多 Token 块生成与无损高吞吐部署实战]]。
