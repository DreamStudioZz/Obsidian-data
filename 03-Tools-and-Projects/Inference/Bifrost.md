---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Inference"
github: "https://github.com/maximhq/bifrost"
stars: "10.2k+"
license: "Apache-2.0"
date_added: 2026-12-03
---

# 📦 Bifrost

> **一句话简介**：由 Maxim AI 开源的 **Go 语言高性能 AI 网关**，集 LLM 统一路由、MCP（Model Context Protocol）代理与 Agent-to-Agent（A2A）治理于一体，以 `<200 µs` 亚毫秒核心转发开销、Virtual Key 预算管控、语义缓存及 **MCP Code Mode** 成为替代传统 Python 网关的生产级底座。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/maximhq/bifrost) |
| **技术栈** | Go (1.24+) / Goroutines / SQLite / OpenAI-Compatible API / MCP / Starlark |
| **许可证** | Apache-2.0 |
| **相关关联** | 关联专题: [[LiteLLM]], [[RouteLLM]], [[Semantic-Router]], [[FastMCP]], [[vLLM]], [[SGLang]] |

---

## 🚀 核心特性与亮点

1. **Go 原生并发架构与亚毫秒转发开销**：
   - 基于 Go 1.24+ 协程复用打造，在 5,000 RPS 压测下网关自身增加的转发延迟低于 **200 µs（0.2 ms）**；
   - 据官方基准测试（`maximhq/bifrost-benchmarking`，500 RPS 同硬件对比 [[LiteLLM]]），吞吐量提升约 **9.5×**，P99 尾延迟降低约 **54×**，稳态内存占用减少约 **68%**，彻底消除 Python 异步事件循环高并发排队毛刺。
2. **LLM + MCP + A2A 三合一治理平面**：
   - **LLM Gateway**：单 OpenAI 兼容端点统一接管 10,000+ 模型（OpenAI、Anthropic、AWS Bedrock、Google Vertex 等），内置加权负载均衡、自动故障转移（Failover）与指数退避重试；
   - **MCP Gateway**：集中纳管本地 `stdio` 与远程 MCP Server，在网关层统一完成鉴权、RBAC 权限控制与调用审计（P50 ~12ms / P95 ~38ms / P99 ~103ms）；
   - **Virtual Keys 预算与速率熔断**：支持为不同业务线或 Agent 签发 `x-bf-vk` / `Bearer vk_...` 虚拟密钥，强制绑定 `budget.max_usd` 费用上限、RPM/TPM 限流及允许访问的模型白名单。
3. **语义缓存（Semantic Cache）与 `MCP Code Mode`**：
   - **Semantic Cache 插件**：基于嵌入向量相似度阈值（如 `threshold: 0.82`）与 TTL 缓存高频重复语义查询（通过请求头 `x-bf-cache-key` 触发），直接命中回放省去上游推理开销；
   - **`MCP Code Mode`**：当 Agent 挂载大量 MCP Server 时，自动将多轮串行工具调用折叠为本地 Starlark/Python 脚本执行，并在 `binding_level: "server"` 模式下仅通过 `listToolFiles` 暴露紧凑 `.pyi` 类型存根，大幅削减工具 Schema 占用的上下文 Token。
4. **与同类工具对比**：
   - **相比于 [[LiteLLM]]**：`LiteLLM` 生态成熟、Python 扩展上手极快，但在高并发压测下常受限于 GIL/事件循环阻塞导致 P99 飙升且内存占用偏高；`Bifrost` 以 Go 单二进制/容器提供数量级更低的尾延迟，且原生自带 MCP 网关与 `MCP Code Mode`；
   - **相比于 [[RouteLLM]] / [[Semantic-Router]]**：`RouteLLM` 专注强弱模型成本路由，`Semantic-Router` 专注向量空间意图分流；`Bifrost` 更侧重全链路高并发网关代理、虚拟密钥治理与统一 MCP 编排。

---

## 🛠️ 快速上手与配置

### 1. 一键本地启动（NPX / Docker）

```bash
# 方式一：使用 NPX 极速拉起网关与内置 Web UI（默认监听 http://localhost:8080）
npx -y @maximhq/bifrost

# 指定声明式配置目录启动
npx -y @maximhq/bifrost -app-dir ./my-bifrost-config

# 方式二：Docker 容器化部署
docker run -p 8080:8080 maximhq/bifrost
```

### 2. 统一 OpenAI SDK 与 MCP 客户端接入

```python
from openai import OpenAI

# 任意 OpenAI 兼容客户端仅需切换 base_url 并传入 Bifrost Virtual Key
client = OpenAI(
    base_url="http://localhost:8080/v1",
    api_key="vk_your_bifrost_virtual_key",
)

resp = client.chat.completions.create(
    model="openai/gpt-4o",
    messages=[{"role": "user", "content": "总结本周线上 P99 延迟异常排查结论"}],
)
print(resp.choices[0].message.content)
```

```json
{
  "mcpServers": {
    "bifrost-gateway": {
      "url": "http://localhost:8080/mcp",
      "headers": {
        "Authorization": "Bearer vk_your_bifrost_virtual_key"
      }
    }
  }
}
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：高并发（数百至数千 RPS）AI 应用网关、需要统一管控多团队 API Key 预算与防刷（防类似 ARTEX 公网密钥收割攻击）、以及挂载大量 MCP Server 急需收口鉴权与压缩工具 Schema 的企业级 Agent 平台；
- **潜在不足 / 局限性**：社区与周边生态插件沉淀相较老牌 [[LiteLLM]] 仍处于快速追赶期；开启 `semanticCache` 需额外配置嵌入模型并显式携带 `x-bf-cache-key` 请求头，且不建议开启工具调用响应缓存（`cache_tool_call_responses: false`）以免命中过期外部状态；
- **个人评估结论**：**强烈建议引入**作为高并发 LLM 与 MCP 生产流量收口网关的首选替换或新建方案。
