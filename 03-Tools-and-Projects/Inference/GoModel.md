---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Inference"
github: "https://github.com/ENTERPILOT/GoModel"
stars: "1.5k+"
license: "MIT"
date_added: 2026-12-16
---

# 📦 GoModel

> **一句话简介**：由 Enterpilot 开源的 **极简高性能 Go 语言（1.27+）AI 网关与控制平面**，以约 19–20 MB Distroless 容器体积、1 秒冷启动、~2.3 ms P50 转发延迟及 >4,350 req/s 吞吐量，为追求极致部署密度的团队提供替代 [[LiteLLM]] 的轻量级统一大模型网关。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/ENTERPILOT/GoModel) |
| **技术栈** | Go (1.27+) / Distroless Container / OpenAI & Anthropic API / MCP / Prometheus / OpenTelemetry |
| **许可证** | MIT（核心开源版；另提供 GoModel Pro 企业商业版） |
| **相关关联** | 关联专题: [[LiteLLM]], [[Bifrost]], [[RouteLLM]], [[Semantic-Router]], [[vLLM]], [[Ollama]] |

---

## 🚀 核心特性与亮点

1. **极致轻量二进制与亚 7ms P99 转发性能**：
   - 基于 Go 原生高并发模型打造，打包后 Distroless 镜像仅约 **19–20 MB**，冷启动约 **1 秒**，压测峰值内存仅约 **83 MB RAM**；
   - 在官方公开可复现基准套件（`ai-gateway-reproducible-benchmark`）同 Mock 后端对比中，录得 **p50 ~2.3 ms / p99 ~6.9 ms** 网关开销与 **>4,350 req/s** 持续吞吐，消除了 Python 多 Worker 架构在高并发下的内存膨胀与尾延迟毛刺。
2. **40+ 厂商统一协议与企业级韧性调度**：
   - 单个接入点同时兼容 **OpenAI 与 Anthropic API 协议**，现有应用只需替换 `base_url` 即可无缝接入 OpenAI、Anthropic、Google Gemini/Vertex AI、AWS Bedrock、Azure OpenAI、DeepSeek、Groq、xAI、Cohere、[[Ollama]]、[[vLLM]] 与 OpenRouter 等 40+ 上游；
   - 内置**熔断器（Circuit Breaker）**、实时健康探活、指数退避重试、自动 Failover 容灾切换以及轮询/成本优先负载均衡。
3. **成本治理、缓存加速、MCP 代理与全链路可观测**：
   - 支持**精确匹配缓存与语义缓存（Semantic Cache）**及上游原生 Prompt Caching 透传；
   - 提供托管虚拟 API Key、层级化用户路径、RPM/TPM/预算金额限流、请求/响应 Guardrail 插件以及 **MCP（Model Context Protocol）网关代理**；
   - 内置可视化 Admin Dashboard（`/admin/dashboard`）提供实时日志与成本估算，同时原生导出 Prometheus 指标与 OpenTelemetry 链路追踪。
4. **与同类工具对比**：
   - **相比于 [[LiteLLM]]**：`LiteLLM` 在 Python 生态集成度与社区插件广度上占优，但镜像重、高并发内存占用大且冷启动慢；`GoModel` 更适合 K8s Serverless、边缘节点或高吞吐微服务统一出口；
   - **相比于 [[Bifrost]]**：两者同属高性能 Go AI 网关替代阵营——`Bifrost` 亮点在于独有的 Starlark `MCP Code Mode` 工具折叠与更低的微秒级基线宣传；`GoModel` 主打极简配置分层（`Defaults -> config.yaml -> .env -> Env Vars`）、开箱即用的轻量 Admin 面板与可复现基准测试套件，两者均值得纳入生产网关 PoC 对比。

---

## 🛠️ 快速上手与配置

### 1. 一分钟 Docker 拉起网关与 Admin 控制台

```bash
# 直接运行官方 Distroless 镜像并持久化数据卷
docker run --rm -p 8080:8080 \
  -v gomodel_data:/app/data \
  enterpilot/gomodel

# 控制台地址: http://localhost:8080/admin/dashboard
# 统一 API 端点: http://localhost:8080/v1
```

### 2. 声明式 `config.yaml` 配置示例

```yaml
server:
  port: "8080"
  base_path: ""
  master_key: "your-master-api-key"

providers:
  openai:
    api_key: "sk-..."
  anthropic:
    api_key: "sk-ant-..."
  ollama:
    base_url: "http://host.docker.internal:11434"
```

```bash
# 挂载本地 config.yaml 启动（亦可通过仓库 docker compose --profile app up -d 拉起全套监控栈）
docker run --rm -p 8080:8080 \
  -v $(pwd)/config/config.yaml:/app/config/config.yaml \
  -v gomodel_data:/app/data \
  enterpilot/gomodel
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：希望把 LLM 代理层缩减为轻量 Sidecar 或边缘微服务的 Go/云原生团队；需要以最小内存成本同时兼容 OpenAI 与 Anthropic SDK、并落地预算熔断与自动 Failover 的平台工程团队。
- **潜在不足 / 局限性**：项目尚处于快速成长期（Star 量级约 1.5k+），生态适配速度与企业 SSO（OIDC）/高阶智能压缩等部分能力划归商业版 *GoModel Pro*，生产引入前需对照开源版功能清单与需求边界。
- **个人评估结论**：**值得持续观察并纳入轻量网关压测对比**——极简镜像体积与清晰的 YAML/环境变量分层治理非常契合云原生运维习惯。
