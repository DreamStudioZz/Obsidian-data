---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Inference"
github: "https://github.com/llm-d/llm-d"
stars: "4.1k+"
license: "Apache-2.0"
date_added: 2026-12-11
---

# 📦 llm-d

> **一句话简介**：由 Red Hat、Google Cloud、IBM Research、CoreWeave 与 NVIDIA 联合发起的 **CNCF Sandbox 云原生分布式大模型推理调度框架**，基于 Kubernetes Gateway API Inference Extension（GAIE）与 **[[vLLM]]** 深度协同，提供 Prefix-Cache 感知路由、基于 NIXL 的 Prefill/Decode 异构分离与 SLO 感知弹性伸缩。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/llm-d/llm-d) |
| **技术栈** | Go / Python / Kubernetes / Gateway API (GAIE) / vLLM / NIXL (RDMA) / Helm |
| **许可证** | Apache-2.0 License |
| **相关关联** | 关联专题: [[vLLM]], [[SGLang]], [[Mooncake]], [[LMCache]], [[FlashInfer]] |

---

## 🚀 核心特性与亮点

1. **GAIE + Endpoint Picker（EPP）智能推理路由层**：
   - 将推理流量从传统 K8s 盲目轮询（Round-Robin）升级为状态感知调度：L7 Gateway Proxy 拦截请求并咨询 **EPP**，实时抓取各 [[vLLM]] 实例的等待队列深度（`vllm:num_requests_waiting`）与 KV Cache 利用率（`vllm:kv_cache_usage_perc`），经“Filter → Score → Pick”管线精准派发。
2. **双模全局 Prefix-Cache 亲和路由**：
   - 针对 Agent 与多轮对话中高达 88% 的前缀缓存读取场景，提供两种级联策略：
     - **近似模式**：在 EPP 内通过滚动哈希链轻量估算各副本缓存热度，零外部依赖；
     - **精确模式**：实时订阅 [[vLLM]] Pod 发布的 **ZMQ KV-Cache 事件**，维护集群全局精确 Block 索引，将共享系统提示或长历史请求稳定路由至缓存命中的热节点，大幅压低 TTFT。
3. **基于 NVIDIA NIXL 的 Prefill / Decode（P/D）异构分离**：
   - 利用 LeaderWorkerSet（LWS）把计算密集型 Prefill 与显存带宽受限型 Decode 拆至独立硬件池，通过 **NIXL**（封装 UCX over InfiniBand/RoCE RDMA、AWS EFA 等）高速传输计算完毕的 KV Cache；若目标 Decode 节点本地已存在对应前缀块，可自动跳过冗余传输。
4. **在线延迟预测与 Workload Variant Autoscaler（WVA）**：
   - 集成基于 XGBoost 的在线延迟预测器守护 TPOT / TTFT SLO，并结合 WVA 与 KEDA 依据实时流量与硬件性价比在多模型变体/量化版本间动态扩缩容，同时提供兼容 OpenAI Batch API 的异步批量推理网关。
5. **与同类工具对比**：
   - **相比于单机引擎 [[vLLM]] / [[SGLang]]**：vLLM 与 SGLang 解决单节点/单实例内的 PagedAttention 与 RadixAttention；`llm-d` 作为 CNCF 治理的 K8s 原生控制面，专门解决跨几十上百台 GPU 节点的多副本全局前缀调度、P/D 跨节点分离与云原生 SLO 治理（官方报告面向重上下文 Agent 工作流可带来 5×–10× 成本优化）。

---

## 🛠️ 快速上手与配置

### 1. 环境准备与 GAIE CRD 安装

```bash
git clone https://github.com/llm-d/llm-d.git
cd llm-d
source guides/env.sh

# 安装 Kubernetes Gateway API Inference Extension (GAIE) CRD
kubectl apply -f https://github.com/kubernetes-sigs/gateway-api-inference-extension/${GAIE_URL}/v1-manifests.yaml
```

### 2. Helm 部署路由与 EPP（支持 Prefix Cache 与 P/D 分离）

```bash
# 如启用 P/D 分离拓扑，先安装支持 DisaggregatedSet 的 LeaderWorkerSet
helm upgrade --install lws oci://registry.k8s.io/lws/charts/lws \
  --version=${LWS_VERSION} \
  --namespace lws-system --create-namespace \
  --set enableDisaggregatedSet=true

# 安装 llm-d Router 与 EPP
helm install ${GUIDE_NAME} ${ROUTER_STANDALONE_CHART} \
  -f guides/recipes/router/base.values.yaml \
  -f guides/optimized-baseline/router/optimized-baseline.values.yaml \
  -n ${NAMESPACE} --version ${ROUTER_CHART_VERSION}
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：生产级 Kubernetes GPU 集群部署大规模 [[vLLM]] 服务、长系统提示与多轮工具调用频繁的 Agent 推理中台、需要严格隔离 Prefill 突刺与保障 Decode TPOT SLA 的多租户云原生 AI 平台；
- **潜在不足 / 局限性**：架构涉及 Gateway API、GAIE、LWS 及 RDMA/NIXL 等云原生与底层网络组件，运维复杂度显著高于单机 `docker run` 部署，适合具备成熟 K8s 平台工程能力的团队；
- **个人评估结论**：**强烈建议引入架构参考与生产评估**——背靠 CNCF 与多巨头联合维护，已确立 K8s 分布式推理的事实标准蓝图，详见实践沉淀 [[云原生分布式大模型推理路由与 PD 分离架构：基于 CNCF llm-d 与 vLLM 的 EPP 前缀缓存亲和与 NIXL RDMA 传输实战]]。
