---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Agents"
github: "https://github.com/thesysdev/openui"
stars: "11k+"
license: "MIT"
date_added: 2026-12-10
---

# 📦 OpenUI

> **一句话简介**：由 Thesys 开源的**生成式 UI（Generative UI）开放标准与全栈运行时**，通过自研流式紧凑领域语言 **OpenUI Lang** 替代冗长的 JSON 载荷，显著降低 Token 消耗与首包延迟（TTFT），让大模型能以流式方式在 React、Vue、Svelte、SwiftUI 与 Jetpack Compose 等多端原生渲染交互式图表、表单与仪表盘。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/thesysdev/openui) |
| **技术栈** | TypeScript / OpenUI Lang DSL / React 19 / Vue / Svelte / Angular / SwiftUI / Jetpack Compose |
| **许可证** | MIT License |
| **相关关联** | 关联专题: [[CopilotKit]], [[AG-UI]], [[LangGraph]] |

---

## 🚀 核心特性与亮点

1. **OpenUI Lang：流式优先的紧凑型 UI 领域语言**：
   - 传统生成式 UI 让 LLM 直接吐出深层嵌套 JSON，不仅括号/键名浪费大量输出 Token，且半截 JSON 极难平滑增量渲染；
   - **OpenUI Lang** 专为流式解析与高信息密度设计，大幅压缩语法冗余，降低模型输出开销与 **TTFT（Time-To-First-Token）**，实现组件随 Token 生成逐节点平滑浮现。
2. **框架无关内核（`lang-core`）与全端原生渲染绑定**：
   - 核心解析器、提示词生成器与流式状态机收敛于 `lang-core`，向上提供 **React（`@openuidev/react-ui` / `react-lang` / `react-headless`）、Vue、Svelte、Angular** 以及移动端 **SwiftUI（iOS）/ Jetpack Compose（Android）** 一等支持。
3. **Schema 自动派生提示词与多渠道生态适配**：
   - 开发者通过 `createLibrary` 注册允许渲染的组件白名单（如 `Stack`、`Metric`、`Chart`），框架自动为模型生成精准的组件契约提示词；内置 LangChain / LangGraph 集成、Slack/Discord/Teams 渠道适配器以及适配 Cursor/Claude Code 的 Agent Skill。
4. **与同类工具对比**：
   - **相比于 [[CopilotKit]] / [[AG-UI]]**：`AG-UI` 侧重前后端双向事件与状态同步传输协议，`CopilotKit` 聚焦应用内 Co-Agent 联动；`OpenUI` 则直击**模型输出侧的 UI 表达协议压缩与跨 Web/Native 组件树流式渲染标准**，两者在生产中可互补集成。

---

## 🛠️ 快速上手与配置

### 1. 使用 CLI 一键脚手架启动全栈 GenUI 应用（需 Node.js >= 20）

```bash
npx @openuidev/cli@latest create --name genui-chat-app
cd genui-chat-app

# 配置模型 API Key（如 OpenAI）
echo "OPENAI_API_KEY=sk-your-key-here" > .env
npm run dev
```

### 2. 在现有 React 19 项目中注册 OpenUI Lang 组件库

```bash
npm install @openuidev/react-ui @openuidev/react-lang @openuidev/react-headless
```

```typescript
import "@openuidev/react-ui/styles/index.css";
import { createLibrary } from "@openuidev/react-lang";
import { Chart, Metric, Stack } from "./components";

export const library = createLibrary({
  root: "Stack",
  components: [Stack, Metric, Chart],
});
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：BI 数据分析助手（动态生成多维图表与 KPI 卡片）、复杂业务工单/表单引导智能体、以及同时覆盖 Web 与 iOS/Android 原生端的多端生成式界面产品；
- **潜在不足 / 局限性**：React 运行时对前端栈版本要求较新（需 `react >= 19.0.0`、`zustand ^4.5.5`、`zod ^3.25.0` 或 `^4.0.0`），存量 React 18 老项目直接嵌入存在一定升级改造成本；
- **个人评估结论**：**值得持续跟踪与重点原型验证**——用专用紧凑 DSL 替代 JSON 传输 UI 描述是降低 GenUI 延迟与 Token 成本的正确方向。
