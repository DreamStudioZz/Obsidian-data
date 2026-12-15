---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "RAG-and-Data"
github: "https://github.com/onyx-dot-app/onyx"
stars: "33.8k+"
license: "MIT / Enterprise Dual"
date_added: 2026-12-15
---

# 📦 Onyx

> **一句话简介**：开源企业级 Agentic RAG 知识中枢与 AI 搜索平台（原 Danswer），基于 FastAPI + Next.js 15 + Vespa 混合检索引擎与 50+ 权限感知连接器，提供多步 Deep Research 与支持 OAuth / ACL 权限透传的原生 MCP Server，是企业内网数据接入外部编码与办公智能体的统一安全底座。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/onyx-dot-app/onyx) |
| **技术栈** | Python (FastAPI) / Next.js 15 + React 18 / Vespa (Vector + BM25) / PostgreSQL / Redis / MinIO |
| **许可证** | 双许可：社区核心版（CE）为 **MIT License**；`ee/` 企业版高级特性（SSO、高阶 RBAC、审计分析）为 Onyx Enterprise License |
| **相关关联** | 关联专题: [[RAGFlow]], [[Open-WebUI]], [[Kotaemon]], [[Dify]], [[FastMCP]] |

---

## 🚀 核心特性与亮点

1. **Vespa 驱动的工业级混合检索与 50+ 企业连接器**：
   - 原生支持 Slack、Confluence、GitHub、Jira、Google Drive、Notion 等 **50+ 数据源同步连接器**；
   - 底层采用 **Vespa** 统一承载稠密向量（Dense Vector）与 BM25 稀疏关键字（Sparse Lexical）双路索引，结合交叉编码器重排，解决企业内部专有名词、错误码与语义模糊查询难以兼顾的痛点。
2. **Agentic RAG 与多步 Deep Research**：
   - 支持查询意图改写拆解、多步递归检索、长篇深度研报合成，并支持启用隔离代码执行沙箱与外部实时搜索工具（Serper/Brave/Exa）进行内外部事实验证。
3. **ACL 权限感知的原生 Streamable HTTP + OAuth MCP Server**：
   - 官方 Docker Compose 栈内置 `mcp_server` 容器，统一暴露 `/mcp/` 端点；
   - Claude Code、Codex、[[Cline]] 或 [[LangGraph]] 工作流只需经 OAuth 登录认证一次，即可直接查询全公司已索引的混合知识库，且 **ACL 访问控制列表严格透传**，确保用户绝不会越权召回无权限查看的私有文档。
4. **与同类工具对比**：
   - **相比于 [[RAGFlow]]**：`RAGFlow` 在复杂 PDF/表格/扫描件视觉版面解析上尤为突出；`Onyx` 的核心壁垒在于 **50+ 开箱即用 SaaS 企业连接器 + Vespa 混合索引 + OAuth/ACL 权限原生透传的 MCP 桥接能力**；
   - **相比于 [[Open-WebUI]]**：`Open-WebUI` 偏重私有模型统一聊天客户端与轻量本地知识库；`Onyx` 定位为重连接器同步与组织权限治理的企业级统一知识搜索中台。

---

## 🛠️ 快速上手与配置

### 1. 一键部署 Docker Compose 全家桶

```bash
curl -fsSL https://raw.githubusercontent.com/onyx-dot-app/onyx/main/deployment/docker_compose/install.sh > install.sh
chmod +x install.sh && ./install.sh
```

### 2. 开启内置 MCP Server（`.env` 配置）

在部署目录 `.env` 中启用 MCP 服务并启动容器：

```env
# 需配置可解析域名（本地测试可用 http://localhost:3000，生产建议 HTTPS 以支持 OAuth 发现）
WEB_DOMAIN=https://onyx.example.com
MCP_SERVER_ENABLED=true
```

```bash
docker compose up -d --force-recreate
```

### 3. 将企业知识库挂载至编码智能体（以 Codex CLI 为例）

```bash
# 添加 Onyx MCP Server 地址并完成 OAuth 授权登录（申请 read:search 权限）
codex mcp add onyx --url https://onyx.example.com/mcp/
codex mcp login onyx
codex mcp list
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：需要将 Confluence、Jira、GitHub Wiki 与 Slack 历史沉淀安全接入团队 AI 编程助手（Claude Code / Codex / Cline）、且对文档级权限隔离（ACL）与操作可审计有硬性要求的中大型研发团队。
- **潜在不足 / 局限性**：完整部署依赖 Vespa、PostgreSQL、Redis 与对象存储（MinIO/SeaweedFS），内存与容器运维门槛显著高于单机轻量化工具（如 [[AnythingLLM]] 或 [[Chroma]]）；SSO 与高阶 RBAC 位于 `ee/` 企业许可目录下。
- **个人评估结论**：**企业级连接器与 MCP 统一知识桥接优选方案**——用一个受 OAuth + ACL 管控的 `/mcp/` 端点取代各 Agent 分别挂载十几个零散 SaaS MCP 的碎片化做法，可显著降低 Token 浪费与权限泄露面。
