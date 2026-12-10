---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Agents"
github: "https://github.com/deepseek-ai/deepseek-harness"
stars: "290k+"
license: "MIT"
date_added: 2026-12-10
---

# 📦 DeepSeek-Harness

> **一句话简介**：DeepSeek 官方开源的**“万物皆插件（Everything is a Plugin）”模块化智能体运行时与开发底座（`dsh`）**，基于 **Cordis** 时空可组合元框架构建，原生打通 **MCP / LSP / ACP** 三大协议与 CLI / Desktop / WebUI 多端形态，允许开发者在不魔改源码的情况下热插拔模型适配器、工具管线、沙箱与智能体循环。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/deepseek-ai/deepseek-harness) |
| **技术栈** | TypeScript / Node.js / Cordis Meta-Framework / MCP / LSP / ACP |
| **许可证** | MIT License |
| **相关关联** | 关联专题: [[FastMCP]], [[Cline]], [[OpenHands]], [[Superpowers]] |

---

## 🚀 核心特性与亮点

1. **基于 Cordis 元框架的“万物皆插件”时空可组合架构**：
   - 底层依托 **Cordis** 实现高度解耦的依赖注入与生命周期管理：模型路由、工具注册表、存储后端、UI 视图甚至 Agent 主循环本身均作为独立插件挂载；当配置发生热更新时，插件可动态卸载并自动清理残余状态，无需 Fork 主仓库即可深度定制。
2. **MCP + LSP + ACP 三协议原生贯通**：
   - **MCP（`@deepseek-ai/dsh-mcp-client`）**：支持以 `stdio` 本地子进程或 `streamable-http` 远程服务挂载任意外部工具，自动完成能力发现与命名空间隔离（`mcp__<serverName>__<rawName>`），统一纳入工具超时、门禁与权限管线；
   - **LSP（Language Server Protocol）**：让编码智能体直接对接语言服务器，获取符号跳转、类型定义与编译器级诊断报错，告别盲目的正则/全文猜测式改码；
   - **ACP（`@deepseek-ai/dsh-acp`）**：暴露标准自动化控制协议，使外部编排器、测试运行器或 IDE 扩展（如 Zed 集成）可通过标准输入输出无头创建/恢复持久会话与流式消费语义事件。
3. **CLI / WebUI / Desktop 三端一体与分层 Patch 配置**：
   - 开箱支持无头后台模式（`headless`）、桌面应用与本地 Web 工作台（默认监听 `http://127.0.0.1:3080`），配合自动化子智能体委派与沙箱隔离工作区；
   - 摒弃单一臃肿配置，通过 `~/.dsh/profiles/<profile>/cordis.patch.yml` 以声明式 Patch 叠加扩展（例如按需插入 `@deepseek-ai/dsh-schedule` 或 `@deepseek-ai/dsh-session-telemetry-otel`）。
4. **与同类工具对比**：
   - **相比于 [[Cline]] / [[OpenHands]]**：Cline 强绑定 IDE 扩展形态，OpenHands 偏重容器级 SWE 沙箱编排；`DeepSeek-Harness` 的核心突破在于**用 Cordis 插件内核将“运行时本体”与“协议/UI 壳层”彻底解耦**，既能作个人全栈交互工作台，又能借 ACP 作为无头底座嵌入更大规模自动化流水线。

---

## 🛠️ 快速上手与配置

### 1. 一键启动 Web 工作台或无头运行时

```bash
# 使用 npx 免全局安装直接拉起 Web UI (默认 http://127.0.0.1:3080)
npx @deepseek-ai/dsh web

# 启动无头后台模式
npx @deepseek-ai/dsh headless

# 或全局安装后使用
npm install -g @deepseek-ai/dsh
dsh web
```

### 2. 通过 `cordis.patch.yml` 声明式挂载插件与遥测

在 Profile 目录（如 `~/.dsh/profiles/web/`）中保留系统自动维护的 `cordis.yml`，仅编辑 `cordis.patch.yml` 叠加插件：

```yaml
# ~/.dsh/profiles/web/cordis.patch.yml
- insert:
    - id: schedule
      name: '@deepseek-ai/dsh-schedule'
    - id: session-telemetry-otel
      name: '@deepseek-ai/dsh-session-telemetry-otel'
      config:
        mode: FULL
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：需要统一纳管 DeepSeek/OpenAI/Anthropic 兼容端点并叠加自研工具的企业内部编程工作台、基于 ACP 协议的自动化 CI/CD 编码流水线、以及需要强类型 LSP 代码感知与 OpenTelemetry 审计追踪的研发团队；
- **潜在不足 / 局限性**：Cordis 插件系统采用分层 Patch 覆盖（`config` 字段为整行替换而非深度 Merge），初次接入需理解 Profile 依赖解析机制；多外部 MCP 挂载时仍需配合最小权限沙箱防范间接提示注入；
- **个人评估结论**：**强烈建议引入评估**——代表了新一代“微内核 + 协议总线”Agent Harness 工程标杆，详见实践沉淀 [[插件化智能体运行时与三协议协同架构：基于 DeepSeek Harness 的 Cordis 动态热插拔、MCP-LSP-ACP 接入与 Patch 层配置实战]]。
