---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Inference"
github: "https://github.com/ai-dynamo/dynamo"
stars: "8.8k+"
license: "Apache-2.0"
date_added: 2026-12-24
---

# 📦 Dynamo

> **一句话简介**：NVIDIA 开源的**数据中心级分布式分离式推理编排与控制平面（NVIDIA Dynamo）**，架设于 [[vLLM]]、[[SGLang]] 与 [[TensorRT-LLM]] 之上，通过前缀/KV 感知路由、`KVBM` 块管理与 `NIXL` 高速传输实现跨节点与异构硬件的 Prefill-Decode 分离加速。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/ai-dynamo/dynamo) |
| **技术栈** | Python / Rust / Kubernetes Operator & Helm / NATS / [[vLLM]] / [[SGLang]] / [[TensorRT-LLM]] / NIXL (NCCL/UCX/RDMA) |
| **许可证** | Apache-2.0 |
| **相关关联** | 关联专题: [[vLLM]], [[SGLang]], [[TensorRT-LLM]], [[llm-d]], [[Mooncake]], [[LMCache]] |

---

## 🚀 核心特性与亮点

1. **多推理引擎统一控制平面（Prefill / Decode 物理分离）**：
   - 不重复造单卡推理轮子，而是作为上层调度与控制平面统一纳管 [[vLLM]]、[[SGLang]] 与 [[TensorRT-LLM]] Worker，将计算密集的 **Prefill** 阶段与显存带宽敏感的 **Decode** 阶段拆分至独立 GPU 池独立扩缩容。
2. **前缀与 KV-Cache 感知智能路由（Frontend Router）**：
   - 提供兼容 OpenAI API 的分布式 Frontend，实时感知各 Worker 上的前缀哈希与 KV Cache 驻留分布，把共享系统提示或长上下文多轮对话请求精准路由至热缓存节点，减少重复预填充计算。
3. **`KVBM` + `NIXL` 多级 KV Cache 编排与零拷贝跨节点交接**：
   - **KVBM（KV Cache Block Manager）** 负责跨 GPU/Host 内存池管理 KV 块；**NIXL（NVIDIA Inference Xfer Library）** 底层封装 NCCL、UCX 与 RDMA/RoCE 网络传输，使 Prefill 节点计算生成的 KV 状态能够低延迟直达异构 Decode 节点。
4. **支撑跨厂商异构硬件分离式推理（GB300 + Cerebras CS-3）**：
   - 2026 年 12 月 NVIDIA 与 Cerebras 公布的战略联合参考架构即采用 **Dynamo** 作为编排中枢：由 NVIDIA GB300 NVL72 承担高算力并行 Prefill，再通过 `KVPortal` / RDMA 将 KV Cache 交接至 Cerebras CS-3 晶圆级系统执行超高带宽 Decode（开放模型达 1,600 tokens/s/user）。
5. **与同类工具对比**：
   - **相比于 [[llm-d]]**：`llm-d` 深度绑定 Kubernetes Gateway API Inference Extension（GAIE）与 [[vLLM]]，走 CNCF 云原生 K8s 标准化路线；`Dynamo` 则同时覆盖 NVIDIA 原生软硬件全栈（TRT-LLM / SGLang / vLLM + NIXL + Dynamo K8s Operator / NATS 事件网格）及多形态异构算力加速。

---

## 🛠️ 快速上手与配置

```bash
# 1. 启动预构建的 Dynamo SGLang 或 vLLM 运行时容器（需 NVIDIA Container Toolkit）
docker run --gpus all --network host --rm -it nvcr.io/nvidia/ai-dynamo/sglang-runtime:latest
# 或 vLLM 运行时: nvcr.io/nvidia/ai-dynamo/vllm-runtime:latest

# 2. 启动 Dynamo Frontend（本地快速测试使用 --discovery-backend file 免除 etcd 依赖）
python3 -m dynamo.frontend --discovery-backend file

# 3. 在另一终端启动推理 Worker（以 SGLang 后端为例）
python3 -m dynamo.sglang --model-path Qwen/Qwen3-0.6B --discovery-backend file

# 4. 健康检查与 OpenAI 兼容接口调用
curl -sf http://localhost:8000/health && echo "OK"
curl http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model": "Qwen/Qwen3-0.6B", "messages": [{"role": "user", "content": "Hello, Dynamo!"}]}'
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：多机多卡推理集群、长上下文 Agent/RAG 工作负载（Prefill 与 Decode 算力/显存配比失衡）、追求极致 TTFT/TPOT SLA 隔离的大规模推理中台，以及部署于 Kubernetes + Helm（`dynamo-platform`）的生产推理平台。
- **潜在不足 / 局限性**：完整生产栈引入了 NATS 事件网格、KVBM 与 RDMA/NIXL 网络调优，单机单卡或小规模部署属于过度设计（单机直接用 [[SGLang]] 或 [[vLLM]] 即可）。
- **个人评估结论**：**大规模分离式推理的核心基础设施之一**。随着 2026 年底 GB300 与异构晶圆级 Decode 协同方案落地，Dynamo 已成为观察下一代推理系统架构演进的必看样本。
