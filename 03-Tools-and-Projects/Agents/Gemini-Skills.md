---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Agents"
github: "https://github.com/google-gemini/gemini-skills"
stars: "6.0k+"
license: "Apache-2.0"
date_added: 2026-12-18
---

# 📦 Gemini-Skills

> **一句话简介**：Google 官方开源的 **Gemini API / SDK / CLI 跨端 Agent Skills 知识包**，遵循 `agentskills.io` 开放标准，实证将编码智能体按最新最佳实践生成 Gemini API 代码的准确率提升至 **87%（Gemini 3 Flash）与 96%（Gemini 3.1 Pro）**。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/google-gemini/gemini-skills) |
| **技术栈** | Agent Skills (`SKILL.md`) / Python & TypeScript SDK / Gemini CLI / WebRTC & WebSocket |
| **许可证** | Apache-2.0 |
| **相关关联** | 关联专题: [[OpenAI-Plugins]], [[MattPocock-Skills]], [[gstack]], [[Superpowers]] |

---

## 🚀 核心特性与亮点

1. **精准解决模型“训练截止期与 API 演进滞后”痛点**：
   - 模型在预训练后无法感知最新发布的模型代号、Thought Signatures（思维签名流转）或新版 SDK（如 Interactions API / Decisions API）规范，容易生成已废弃接口或错误参数；
   - `gemini-skills` 通过按需挂载轻量上下文与 **Deprecated Model Guardrails（废弃模型护栏）**，直接消除幻觉调用。
2. **覆盖六大核心多模态与 Agent 能力域**：
   - `gemini-api-dev`：覆盖 Interactions API、校准决策 `Decisions API`（`gemini-decision-2`）、图像生成编辑（`gemini-nano-banana-3`）、音乐生成（`lyria-4`）、语音转写与声音复刻及 Python/TS SDK；
   - `gemini-embeddings-rag`：专精 `gemini-embedding-2` / `gemini-embedding-001`、File Search 向量库、元数据过滤与引用溯源；
   - `gemini-live-api-dev` / `gemini-omni-flash-api` / `genie-4-live-world` / `gemini-api-cli`：涵盖 **Gemini Live 1 / Duplex 1** 实时音视频流、WebRTC/WebSocket 临时令牌、视频延展及 **Genie 4** 交互式 3D 世界仿真与 Shell CLI 脚本化。
3. **全面跨客户端无缝兼容**：
   - 一次编写遵循 `agentskills.io` 规范，官方提供开箱即用的跨工具安装路径，同时支持 Antigravity（`agy`）、Claude Code、Cursor、OpenAI Codex、Vercel `skills.sh` 与 Context7 CLI。
4. **与同类工具对比**：
   - **相比于常规 MCP 文档查询工具**：Skill 以渐进式披露（Progressive Disclosure）直接内嵌最佳实践决策树与防踩坑约束，Token 税更低且无需反复发起外部检索；
   - **相比于 [[MattPocock-Skills]] / [[gstack]]**：后者聚焦通用软件工程纪律（TDD、Code Review），`Gemini-Skills` 则聚焦**官方 SDK 知识保鲜与最新多模态接口防错**，两者天然互补。

---

## 🛠️ 快速上手与配置

```bash
# 方式 1：使用 Vercel skills CLI 交互式按需安装
npx skills add google-gemini/gemini-skills --list
npx skills add google-gemini/gemini-skills --skill gemini-api-dev

# 方式 2：使用 Antigravity CLI / Claude Code / Codex 插件安装
agy plugin install https://github.com/google-gemini/gemini-skills
# 或在 Claude Code 中执行:
# /plugin marketplace add google-gemini/gemini-skills
# /plugin install gemini-skills@gemini-skills
```

```bash
# 方式 3：Cursor 与 Context7
# Cursor: /add-plugin google-gemini/gemini-skills
npx ctx7 skills install /google-gemini/gemini-skills gemini-embeddings-rag
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：团队在生产或原型中接入 Gemini Interactions / Live Duplex / File Search RAG / Lyria 等新 API，需要确保 AI 编程助手不写错 SDK 签名或调用过期模型；
- **潜在不足 / 局限性**：官方 README 明确声明该项目属开发者生态工具，不纳入官方商业产品 SLA 保障及 Google 开源漏洞赏金计划；Vertex AI 专属技能已迁移至 `google/skills` 仓库；
- **个人评估结论**：**Gemini 技术栈研发团队必装基础技能包**，也是观察“以官方 Skill 消除 API 知识滞后”范式的最佳工业样例。
