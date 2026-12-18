---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Agents"
github: "https://github.com/truefoundry/trueforge"
stars: "7.2k+"
license: "MIT"
date_added: 2026-12-18
---

# 📦 TrueForge

> **一句话简介**：由 TrueFoundry 开源的**厂商中立生产级 Agent Harness（MIT）**，开箱即用整合会话持久化、Daytona 按需隔离沙箱、远程 MCP（含 OAuth）、上下文压缩卸载、人工审批流与 Chat UI / TypeScript SDK，可无缝从本地 SQLite 扩展至 K8s 分布式集群。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/truefoundry/trueforge) |
| **技术栈** | TypeScript / Node.js (>=24) / SQLite & Postgres + Redis / Daytona / MCP |
| **许可证** | MIT |
| **相关关联** | 关联专题: [[DeepAgents]], [[E2B]], [[Mastra]], [[CopilotKit]], [[Bifrost]] |

---

## 🚀 核心特性与亮点

1. **完整解耦的“LLM → 生产级智能体”运行时 Harness**：
   - 模型层中立兼容 OpenAI、Anthropic、Google Gemini 及任意 OpenAI 兼容端点，通过自带 YAML Catalog 预设一键接管模型、MCP Server、Git 托管的 `SKILL.md` 技能包与沙箱配置；
   - 对外同时暴露三套消费接口：**开箱即用 Chat UI**、**HTTP API + TypeScript SDK（`@truefoundry/trueforge-sdk`）** 以及**可嵌入前端组件的 UI SDK（`@truefoundry/trueforge-ui`）**。
2. **Sandbox as a Tool & 密钥零入箱隔离**：
   - 默认集成 **Daytona** 临时沙箱（按需拉起、用完即毁），仅在 Agent 确需执行代码或处理文件时分配；核心凭证与敏感密钥始终保留在 Harness 侧而不注入沙箱环境，大幅收缩代码执行逃逸面。
3. **内置高阶上下文工程与人机协同检查点**：
   - 原生支持子智能体（Subagents）、**延迟工具加载（Deferred Tool Loading）**、**Code Mode**、大体积工具结果自动卸载（Large-result Offloading）以及长会话上下文压缩（Compaction）；
   - 原生支持工具执行人工审批（Approvals）、向用户反问澄清以及会话内 Generative UI 渲染与 MCP OAuth 授权。
4. **单机零配置到多副本生产平滑演进 + 公开对比基准**：
   - **Local Mode**：`npx @truefoundry/trueforge@latest` 单进程 + SQLite 一键体验；**Hosted Mode**：切换 Postgres + Redis，提供 Docker Compose、Helm Chart 与 Railway 部署模板；
   - 仓库内附可复现 `benchmark/` 套件，联合 blind LLM judge 在跨 PM（Jira）、CRM（Salesforce）与文件系统的多 MCP 联合任务上直接对比 **Claude Managed Agents（CMA）** 与 **[[DeepAgents]]**（宣称同等准确率下成本更低）。
5. **与同类工具对比**：
   - **相比于 Claude Managed Agents**：MIT 完全开源可自托管，不绑定单一模型供应商，支持企业私有云 VPC 部署；
   - **相比于 [[DeepAgents]] / [[LangGraph]]**：`TrueForge` 不只提供编排 SDK，而是连带提供完整控制面、Chat UI、MCP OAuth 代理与 Daytona 沙箱对接的“拎包入住”运行时底座。

---

## 🛠️ 快速上手与配置

```bash
# 本地单机快速启动（仅限 localhost 评估体验，数据存储于本地 SQLite）
npx @truefoundry/trueforge@latest
```

```typescript
// 通过 @truefoundry/trueforge-sdk 以编程方式驱动会话与轮次（参考官网文档）
import { TrueForgeClient } from '@truefoundry/trueforge-sdk';
// 支持配置 catalog 中的模型、MCP 服务器、skills 与 Daytona 沙箱后发起异步会话与事件流订阅
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：希望快速拥有类似 Claude Managed Agents 能力、但受限于数据合规或成本需要**私有化自托管**且兼顾多模型路由、MCP 鉴权与代码沙箱的企业 AI 平台团队；
- **潜在不足 / 局限性**：要求 Node.js `>= 24` 环境；沙箱执行目前主要深度绑定 Daytona（其余沙箱适配器仍在扩展中），且本地模式无鉴权严禁直接暴露公网；
- **个人评估结论**：**自托管 Agent Harness 赛道的强力 MIT 候选**，建议直接拉取其 `benchmark/` 与 Hosted Helm 部署方案做 POC 验证。
