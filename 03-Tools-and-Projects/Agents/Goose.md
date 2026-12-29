---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Agents"
github: "https://github.com/aaif-goose/goose"
stars: "55k+"
license: "Apache-2.0"
date_added: 2026-12-29
---

# 📦 Goose

> **一句话简介**：原由 Block 开源、现托管于 Linux Foundation 旗下 Agentic AI Foundation（AAIF）的 **Rust 本地优先自主工程智能体平台**，支持 85+ 模型提供商与本地直连推理、70+ MCP 扩展、交互式 MCP Apps UI、YAML Recipes 定时工作流与 ACP 客户端解耦协议。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/aaif-goose/goose) |
| **技术栈** | Rust / MCP / MCP Apps (Sandboxed iframe) / ACP (JSON-RPC 2.0) / YAML Recipes |
| **许可证** | Apache-2.0 |
| **相关关联** | 关联专题: [[OpenCode]], [[Aider]], [[Claude-Code-Best-Practice]], [[Codewhale]], [[FastMCP]] |

---

## 🚀 核心特性与亮点

1. **模型中立与内置本地推理（85+ Providers + Built-in Local）**：
   - 支持 Anthropic、OpenAI、Google Gemini、OpenRouter、Amazon Bedrock 等超过 85 家模型后端，同时允许直接在 Goose 内部运行本地开源权重模型，无需强制额外部署外部推理网关（如 [[Ollama]]）。
2. **MCP 全生态扩展与交互式 MCP Apps**：
   - 作为 [[FastMCP|MCP]] 最早期的核心践行者之一，内置 70+ 社区扩展（数据库、浏览器、CI/CD、代码仓等）；
   - 原生支持 **MCP Apps**，允许 MCP Server 在 Goose Desktop 中通过受沙箱隔离的 `iframe` 渲染按钮、表单与数据可视化组件，将对话式交互扩展为富交互微应用。
3. **ACP（Agent Client Protocol）与多端协同**：
   - 在工具层 MCP 之外，采用基于 JSON-RPC 2.0（`goose-acp` Crate / Streamable HTTP `/acp`）的 **ACP** 协议标准化“前端客户端 ↔ Agent 运行时”边界，使桌面客户端、终端 TUI 与第三方 IDE 可无缝接入同一个 Goose 实例并同步权限确认流。
4. **便携式 YAML Recipes 与 Adversary 安全监督模式**：
   - 支持将多步工程任务声明为可版本控制的 YAML **Recipes**（含模型绑定、`max_turns`、输入输出契约、子 Recipe 嵌套及 Cron 定时调度）；
   - 内置 **Adversary Mode**（独立审查子进程实时监控工具调用异常）、提示词注入检测与 `PreToolUse` 细粒度拒绝规则，降低长程自主执行与外部网页注入风险。
5. **与同类工具对比**：
   - **相比于 [[OpenCode]] / [[Aider]]**：后两者极度聚焦终端编码与 Git Diff 编辑效率；`Goose` 则同时承担**通用桌面级自动化助手 + 工程 CI Recipe 编排器 + MCP Apps 容器**角色，企业跨端协议标准化程度更高。

---

## 🛠️ 快速上手与配置

```bash
# 1. macOS / Linux 安装 CLI
curl -fsSL https://github.com/aaif-goose/goose/releases/download/stable/download_cli.sh | bash

# 2. macOS 安装桌面端 (Homebrew Cask)
brew install --cask block-goose
```

```bash
# 3. 初始化模型与扩展配置，并启动项目会话
goose configure
cd /path/to/your-project
goose session
```

```yaml
# 示例：便携式自动化 Recipe (daily-review.yaml)
version: "1.0.0"
title: "PR Diff Security & Quality Review"
description: "对指定分支变更执行自动化安全与回归检查"
instructions: |
  检查最近提交的 Git Diff，重点识别硬编码密钥、未校验输入与缺失单测。
extensions:
  - type: builtin
    name: developer
settings:
  max_turns: 20
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：需要将常规研发运维流程（每日站会前代码审查、定时巡检、数据清理）沉淀为 YAML Recipes 并在本机/CI 复用，或计划基于 MCP Apps 与 ACP 协议构建企业内部统一桌面助手的团队。
- **潜在不足 / 局限性**：功能边界涵盖桌面端、TUI、Recipes 与多协议扩展，整体配置项与安全策略调优门槛略高于纯极简终端工具；高并发远程沙箱仍需配合容器或虚拟机环境。
- **个人评估结论**：**强烈建议跟踪与试点引入**（Apache-2.0，★ 55k+）。Linux Foundation（AAIF）的治理背书加上 ACP + MCP Apps 双标准布局，使其具备极强的企业级长期演进稳定性。
