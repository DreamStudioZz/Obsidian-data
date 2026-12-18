---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Agents"
github: "https://github.com/openai/plugins"
stars: "11.3k+"
license: "Per-Plugin (Mixed)"
date_added: 2026-12-18
---

# 📦 OpenAI-Plugins

> **一句话简介**：OpenAI 官方开源的 **Codex 插件生态与标准 Manifest 参考仓库**，定义了 `.codex-plugin/plugin.json` 清单规范、伴生能力面（Skills / MCP / App / Agents / Commands / Hooks）以及面向个人与 API Key 用户的双轨应用市场分发机制。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/openai/plugins) |
| **技术栈** | JSON Manifest / Agent Skills (`SKILL.md`) / MCP (`.mcp.json`) / Codex App |
| **许可证** | 各插件目录独立声明（如 Figma 等遵循对应开发协议，无根目录单一协议） |
| **相关关联** | 关联专题: [[Gemini-Skills]], [[ECC]], [[Superpowers]], [[FastMCP]] |

---

## 🚀 核心特性与亮点

1. **标准化的 Codex 插件目录与 Manifest 契约**：
   - 每个插件置于 `plugins/<name>/` 下，必须包含 `.codex-plugin/plugin.json` 描述元信息、界面展示（`interface`）、能力声明（`capabilities`）与默认提示词（`defaultPrompt`）；
   - 支持灵活组合 `skills/`、`.app.json`、`.mcp.json`、插件级 `agents/`、`commands/`、`hooks.json` 与 `assets/`，实现“技能 + 工具 + 钩子 + UI 元数据”的一体化打包分发。
2. **双轨市场路由机制（ChatGPT 账号 vs API Key）**：
   - 通过 `.agents/plugins/marketplace.json` 面向标准 Codex 用户提供 `openai-curated` 官方精选市场；
   - 针对纯 API Key 登录场景单独提供 `.agents/plugins/api_marketplace.json`，实现不同鉴权模型下插件安装策略（`AVAILABLE` / `ON_INSTALL`）的精细隔离。
3. **高含金量生产级官方示例矩阵**：
   - 涵盖设计转代码（`plugins/figma`：`use_figma`、Code to Canvas、Code Connect 与设计系统规则）、知识协同（`plugins/notion`）、全端开发工作流（`plugins/build-ios-apps`、`plugins/build-macos-apps`、`plugins/build-web-apps`、`plugins/expo`）以及部署与媒体生成（`plugins/netlify`、`plugins/remotion`、`plugins/google-slides`）。
4. **与同类工具对比**：
   - **相比于松散的 `.claude/skills/` 单文件拷贝**：通过 `plugin.json` + `.mcp.json` + `hooks.json` 将静态提示词升级为带认证策略、能力边界与端到端工作流的完整应用单元；
   - **相比于 [[Gemini-Skills]]**：`Gemini-Skills` 侧重遵循 `agentskills.io` 的跨客户端 API 知识注入，而 `OpenAI-Plugins` 则偏重面向 Codex 生态的商业 SaaS/平台工作流集成规范。

---

## 🛠️ 快速上手与配置

```json
// plugins/figma/.codex-plugin/plugin.json 核心结构示例
{
  "name": "figma",
  "version": "2.0.20",
  "skills": "./skills/",
  "apps": "./.app.json",
  "interface": {
    "displayName": "Figma",
    "category": "Creativity",
    "capabilities": ["Interactive", "Read", "Write"],
    "defaultPrompt": [
      "Inspect a Figma design and implement it in code",
      "Create Code Connect templates for my components"
    ]
  }
}
```

```bash
# 本地克隆并参照 plugins/<name> 与 .agents/plugins/marketplace.json 构建企业内部 Codex 插件市场
git clone https://github.com/openai/plugins.git
ls plugins/
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：基于 OpenAI Codex 构建企业内部研发插件市场、需要将内部设计系统/CI/CD/工单系统统一打包为“Skills + MCP + Hooks”交付给研发团队的平台工程团队；
- **潜在不足 / 局限性**：部分第三方集成插件（如 `figma`、`notion`）受各自厂商开发者条款约束，企业二次分发前需核对子目录 `plugin.json` 中的 `license` 字段；
- **个人评估结论**：**Codex 生态与插件打包规范必看官方范本**，建议平台团队直接借鉴其 Manifest 与双市场配置设计企业内部插件体系。
