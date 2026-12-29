---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Agents"
github: "https://github.com/vercel-labs/agent-browser"
stars: "57k+"
license: "Apache-2.0"
date_added: 2026-12-29
---

# 📦 agent-browser

> **一句话简介**：Vercel Labs 开源的 **Rust 原生 AI 智能体浏览器自动化 CLI**，通过将网页压缩为带确定性短引用（`@e1`、`@e2`）的交互式无障碍树快照，彻底取代臃肿原始 HTML 与脆弱 CSS 选择器，并支持切换超轻量 **Lightpanda** 无头引擎。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/vercel-labs/agent-browser) |
| **技术栈** | Rust / Chrome DevTools Protocol (CDP) / Chrome for Testing / Lightpanda |
| **许可证** | Apache-2.0 |
| **相关关联** | 关联专题: [[Stagehand]], [[Browser-Use]], [[Agent-Desktop]], [[Kitesurf]], [[Chrome-DevTools-MCP]] |

---

## 🚀 核心特性与亮点

1. **交互式快照与 `@e1` 确定性引用机制**：
   - 传统网页代理常因注入整页 HTML 或巨型无障碍树而耗尽上下文；`agent-browser snapshot -i` 会自动过滤噪音节点，只返回可交互元素与紧凑引用标签（如 `- textbox "Email" [ref=e1]`、`- button "Sign In" [ref=e3]`）；
   - 智能体无需手写复杂 XPath 或 CSS Selector，直接执行 `fill @e1`、`click @e3` 即可完成精准操作，大幅降低幻觉率与 Token 成本。
2. **Rust 原生单一 CLI 契约**：
   - 以原生 Rust 二进制封装页面打开、快照提取、表单填充、点击、URL 校验与会话清理等全套操作，可直接作为 Bash 工具或 `SKILL.md` 规范接入任意编码智能体（Claude Code、Cursor、[[Goose]] 等），无需额外维护重量级 Python/Node Playwright MCP 服务。
3. **双引擎架构（Chromium CDP + Lightpanda）**：
   - 默认通过 CDP 驱动 Chrome for Testing 保证完整现代 Web 兼容性；
   - 在高频文本抓取或低资源容器场景下，可通过 `--engine lightpanda` 无缝切换至跳过图形渲染的 **Lightpanda** 浏览器引擎，实现极速冷启动与极低内存开销。
4. **与同类工具对比**：
   - **相比于 [[Browser-Use]]**：`Browser-Use` 侧重视觉截图与 Python 多步自主编排；`agent-browser` 主打**极简纯文本快照 + Rust CLI 低延迟执行**，更适合终端编码代理在开发/测试闭环中高频自检网页；
   - **相比于 [[Stagehand]]**：`Stagehand` 提供 TypeScript SDK 与 Zod 结构化抽取原语；`agent-browser` 则是零框架绑定的命令行原子工具，跨语言、跨 Agent 通用性更强。

---

## 🛠️ 快速上手与配置

```bash
# 1. 安装 CLI（npm / Homebrew / npx 零安装直跑）
npm install -g agent-browser
# 或 macOS: brew install agent-browser

# 2. 下载内置浏览器内核 (Linux 可附加 --with-deps 安装系统依赖)
agent-browser install
```

```bash
# 3. 典型智能体操作闭环：打开页面 -> 提取交互快照 -> 基于 @ref 填表与点击
agent-browser open https://example.com/login
agent-browser snapshot -i
# 输出示例:
# - textbox "Email" [ref=e1]
# - textbox "Password" [ref=e2]
# - button "Sign In" [ref=e3]

agent-browser fill @e1 "dev@example.com"
agent-browser fill @e2 "secret-pass"
agent-browser click @e3
agent-browser get url
agent-browser close
```

```bash
# 4. 切换 Lightpanda 超轻量无头引擎以加速批处理与降低内存占用
agent-browser --engine lightpanda open https://example.com
agent-browser --engine lightpanda snapshot -i
agent-browser --engine lightpanda close
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：编码智能体修改前端代码后自动拉起浏览器回归验证、表单登录与 E2E 交互路径冒烟测试、文档站点与结构化 Web 内容轻量采集。
- **潜在不足 / 局限性**：基于无障碍树与语义快照的策略在面对重度 Canvas/WebGL 游戏、无语义 `<div>` 堆砌的遗留页面或强反爬图形验证码站点时定位能力会下降；`--engine lightpanda` 对部分极复杂前端 SPA 特性兼容性仍需实际站点验证。
- **个人评估结论**：**强烈建议作为编码智能体的默认浏览器工具链**（Apache-2.0，★ 57k+）。与 [[Agent-Desktop]] 共享“Ref 快照契约”设计哲学，是将浏览器操作 Token 成本压低一个数量级的标杆工具。
