---
tags:
  - ai-practice
  - engineering
  - architecture
domain: "本地部署加速"
difficulty: "进阶"
date_added: 2026-12-11
---

# 💡 云原生分布式大模型推理路由与 PD 分离架构：基于 CNCF llm-d 与 vLLM 的 EPP 前缀缓存亲和与 NIXL RDMA 传输实战

> **核心摘要**：针对生产环境中 Agent 工作流高达 88% 输入 Token 依赖前缀缓存复用、但传统 Kubernetes 轮询负载均衡频繁击穿单机 KV Cache 且长 Prompt Prefill 严重阻塞解码延迟（TPOT）的痛点，基于 CNCF **[[llm-d]]** 与 **[[vLLM]]** 构建“GAIE + EPP 全局前缀缓存亲和路由 + LeaderWorkerSet NIXL RDMA Prefill/Decode 分离 + Workload Variant Autoscaler 弹性伸缩”的云原生分布式推理架构。

---

## 🎯 业务/技术背景与痛点

随着企业级编程与多步骤自主 Agent 成为大模型推理绝对主力（最新生产遥测表明约 88% 的输入 Token 属于前缀缓存读取），单机推理引擎在多节点 Kubernetes 集群扩容时面临三大结构性劣化：

1. **盲目负载均衡击穿 Automatic Prefix Caching（APC）**：
   - 标准 K8s `Service` 的轮询或随机连接分发会把同一条多轮 Agent 会话或共享超长 System Prompt 的请求打散到不同 [[vLLM]] Pod 上，导致重复计算 Prefill，TTFT（首字延迟）与 GPU 算力浪费成倍飙升。
2. **Prefill 与 Decode 混部引发的队头阻塞（Head-of-Line Blocking）**：
   - 长上下文（如数十万 Token 代码库注入）的 Prefill 阶段属于重度计算密集型，一旦与对延迟极度敏感的 Decode 阶段共享同一组 GPU 卡，正在流式输出的用户会遭遇明显卡顿与 TPOT SLA 违约。
3. **传统 CPU/GPU 显存指标难以驱动推理扩缩容**：
   - GPU 利用率在内存带宽受限的 Decode 阶段经常看似“打不满”，传统 HPA 无法识别排队长度与 KV Cache 压力，导致高峰期雪崩或低峰期算力闲置。

---

## 🏗️ 架构设计与解决方案

引入 **[[llm-d]]** 作为 Kubernetes 集群级智能推理控制面，依托 **Gateway API Inference Extension（GAIE）** 与 **Endpoint Picker（EPP）** 解耦路由决策与执行节点，并在底层按需开启 **Prefill / Decode（P/D）异构分离**：

```mermaid
flowchart LR
    U["Agent / 客户端推理请求"] --> GW["L7 Gateway Proxy<br/>(GAIE 协议入口)"]
    GW -->|"咨询调度决策"| EPP["EPP (Endpoint Picker)<br/>Filter → Score → Pick"]
    EPP -.->|"实时抓取队列与 KV 指标<br/>+ 订阅 ZMQ KV-Cache 事件"| P1["Prefill Worker 池 (vLLM)<br/>(算力密集 / 计算首段 KV)"]
    EPP -.->|"前缀缓存热度索引"| D1["Decode Worker 池 (vLLM)<br/>(带宽优化 / 自回归生成)"]
    GW -->|"1. 路由至缓存温节点或 Prefill 池"| P1
    P1 -->|"2. 经 NIXL (UCX / RDMA / EFA)<br/>流式传输 KV Cache"| D1
    D1 -->|"3. 本地命中块跳过传输 → 低抖动流式输出"| U
```

### 核心设计原则：
1. **双模 Prefix-Cache 亲和调度（Approximate vs Precise）**：
   - **近似索引模式**：EPP 内置轻量级滚动哈希链估算各副本缓存驻留状态，适合快速上线、零额外数据面耦合；
   - **精确索引模式**：EPP 直接订阅 [[vLLM]] Pod 发布的 **ZMQ KV-Cache 实时事件流**，精准掌握每个 Token Block 所在的物理副本，实现集群级高命中率亲和分发。
2. **基于 NIXL 的异构 P/D 分离与冗余跳过优化**：
   - 通过 LeaderWorkerSet（LWS）将 Prefill Worker 与 Decode Worker 部署于不同规格或并行策略的 GPU 池；计算完的 KV Cache 经 NVIDIA **NIXL**（RDMA/UCX/Libfabric）点对点零拷贝传给 Decode 节点。若目标 Decode 节点因历史请求已驻留前缀缓存块，则跳过该部分 KV 传输。
3. **SLO 预测流控与 WVA 异构弹性伸缩**：
   - 利用基于 XGBoost 的在线延迟预测器评估当前队列是否会击穿 TPOT 目标并实施准入流控；同时以 Workload Variant Autoscaler（WVA）联合 KEDA 动态平衡成本与吞吐。

---

## 💻 关键代码 / 配置 / Prompt 模板

### 1. 部署 GAIE CRD 与支持分离拓扑的 LeaderWorkerSet

```bash
# 1. 安装 Kubernetes Gateway API Inference Extension CRD
kubectl apply -f https://github.com/kubernetes-sigs/gateway-api-inference-extension/${GAIE_URL}/v1-manifests.yaml

# 2. 部署启用 DisaggregatedSet 的 LeaderWorkerSet Operator
helm upgrade --install lws oci://registry.k8s.io/lws/charts/lws \
  --version=${LWS_VERSION} \
  --namespace lws-system --create-namespace \
  --set enableDisaggregatedSet=true
```

### 2. Helm Values 开启 Prefix-Cache 亲和评分与 NIXL P/D 分离

```yaml
router:
  epp:
    replicas: 2
    # 启用前缀缓存亲和过滤与 P/D 分离调度处理器
    plugins:
      - name: prefix-cache-affinity-filter
      - name: disagg-profile-handler
        config:
          enabledStages: ["prefill", "decode"]

modelServer:
  disaggregation:
    enabled: true
    role: "prefill" # 分别部署 prefill 与 decode 专属工作池
    kvTransfer:
      mechanism: "nixl" # 通过 NIXL 抽象 InfiniBand / RoCE RDMA 或 EFA 传输 KV Cache
```

---

## ⚠️ 生产环境踩坑与避坑指南

1. **坑点 1：未具备高速 RDMA/RoCE 网络即盲目开启 P/D 分离导致跨机 KV 传输反成瓶颈**
   - **避坑方案**：P/D 分离高度依赖高带宽低延迟互联（如 InfiniBand、RoCEv2 或 AWS EFA）；若集群仅运行普通千兆/万兆 TCP 以太网，应优先开启 **EPP Prefix-Cache 亲和路由 + 单池 Chunked Prefill**（即 `llm-d` Optimized Baseline 模式），避免网络拷贝延迟反噬 TTFT。
2. **坑点 2：EPP 单副本部署成为调度单点或指标抓取延迟过高**
   - **避坑方案**：生产环境务必配置 `router.epp.replicas >= 2` 保证高可用；若选用 ZMQ 精确 KV 事件订阅，需监控 EPP 内存占用与事件消费积压，防止突发长上下文并发时路由层自身出现排队延迟。
3. **坑点 3：多模型或 LoRA/量化变体混跑时路由与扩缩容策略未对齐**
   - **避坑方案**：参考官方 `guides/` 目录下针对不同模型规模（如 MoE 与百亿级模型）及硬件厂商（NVIDIA/AMD/TPU）的基准 Values 清单，联合 WVA 为不同 SLO 等级流量划分独立的模型变体池。

---

## 🔗 关联项目与引用
- 相关工具: [[llm-d]], [[vLLM]], [[SGLang]], [[Mooncake]], [[LMCache]], [[FlashInfer]]
- 参考资料 / 原文链接: [llm-d/llm-d GitHub](https://github.com/llm-d/llm-d) | [llm-d Official Docs](https://llm-d.ai/)
