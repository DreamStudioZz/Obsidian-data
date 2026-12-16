---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Agents"
github: "https://github.com/affaan-m/ECC"
stars: "300k+"
license: "MIT"
date_added: 2026-12-16
---

# 📦 ECC

> **一句话简介**：由 Affaan Mustafa 开源的 **跨生态编程智能体 Harness 性能优化与安全防御系统**（原 Everything Claude Code），通过 Manifest 选择性装配、跨工具目录适配、生命周期 Hook 护栏、`AgentShield` 安全扫描与模块化 `SKILL.md` 体系，将裸露的 AI 编程助手升级为生产级受控工程系统。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/affaan-m/ECC) |
| **技术栈** | Node.js / Markdown (`SKILL.md` & `AGENTS.md`) / Rust Control Plane (v2.0+) / MCP |
| **许可证** | MIT |
| **相关关联** | 关联专题: [[Superpowers]], [[Context-Mode]], [[Security-Audit-Skill]], [[OpenCode]], [[Plannotator]] |

---

## 🚀 核心特性与亮点

1. **跨 Harness 统一工程层与 Manifest 选择性装配**：
   - 以根目录 `AGENTS.md` 作为单一事实源，兼容映射 Claude Code（`.claude/`）、Cursor（`.cursor/`）、Codex（`.codex/`）、[[OpenCode]]（`.opencode/`）、Gemini CLI、Zed 与 GitHub Copilot 等多种宿主机；
   - 提供 `install-plan.js` 与 `install-apply.js` 清单式安装管线，允许团队按目标技术栈（如 Next.js、Django、Spring Boot）精确裁剪所需规则、子智能体与技能包，避免全量注入引发上下文膨胀与指令噪声。
2. **结构化工程闭环与成本感知模型路由**：
   - 固化 `plan -> test -> implement -> review -> verify -> remember -> improve` 七阶段研发工作流，将单一长上下文拆分为 planner、architect、code-reviewer、security-reviewer、build-error-resolver 等专用子智能体；
   - 在 `agentic-engineering` 技能中内置模型分层路由策略：窄范围机械修改调度轻量模型（Haiku），常规实现调度主力模型（Sonnet），架构设计与复杂排错调度旗舰模型（Opus）。
3. **运行时生命周期 Hook 防火墙与 `AgentShield` 安全扫描器**：
   - **Pre-Tool / Execution Hooks**：自动拦截 `git commit --no-verify` 等绕过门禁的高危命令；扫描提示词与输出中的 `sk-`、`ghp_`、`AKIA` 等硬编码凭证防泄漏；锁定 `.eslintrc`、`biome.json`、`.ruff.toml` 等质检配置文件防止 Agent 擅自降低校验标准；并支持通过 **Hookify** YAML+Markdown 规则自定义正则拦截器；
   - **`AgentShield` (`npx ecc-agentshield scan`)**：独立 CLI / GitHub Action 安全审计器，专门排查 MCP Server 权限过宽、Hook 注入漏洞、提示词注入路径与硬编码密钥；启用 `--opus` 时可拉起红队 / 蓝队 / 审计员三智能体流水线执行对抗式深度安全扫描。
4. **与同类工具对比**：
   - **相比于 [[Superpowers]]**：`Superpowers` 强在严格的“规范驱动 + Git Worktree + TDD 红绿重构”单兵研发闭环；`ECC` 体量更庞大，侧重跨多款 IDE/CLI Harness 的统一适配层、多语言框架生态 Skill 集、`AgentShield` 配置审计与持久化运行控制平面（v2.0+ 引入本地 Rust Daemon 雏形）；
   - **相比于 [[Security-Audit-Skill]]**：Cloudflare 的 `Security-Audit-Skill` 专注对业务代码库执行六阶段漏洞审计；`AgentShield` 专注审计**智能体自身的 Hook、MCP 与权限配置面**，两者在研发安全链路中呈上下游互补。

---

## 🛠️ 快速上手与配置

### 1. 在 Claude Code 中通过插件市场安装

```bash
# 添加 ECC 插件市场并安装核心插件
/plugin marketplace add https://github.com/affaan-m/ECC
/plugin install ecc@ecc
```

### 2. 使用 `AgentShield` 体检本地 Agent 与 MCP 安全配置

```bash
# 扫描当前仓库及本地 .claude / .cursor / MCP 配置中的安全隐患
npx ecc-agentshield scan

# 启用多智能体（红队/蓝队/审计员）深度对抗审计模式
npx ecc-agentshield scan --opus
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：团队内部同时混用 Claude Code、Cursor、Codex 与 [[OpenCode]] 等多种编程代理，希望沉淀一套跨工具复用、支持权限隔离、防密钥外泄且可纳入 CI 安全门禁的研发基建模板。
- **潜在不足 / 局限性**：仓库包含数百个技能与规则模块，若不经 Manifest 选择性安装而盲目全量引入，反而会严重挤占上下文窗口；同时引入第三方社区 Hook 脚本前仍需结合 `AgentShield` 完成离线代码审计。
- **个人评估结论**：**建议作为研发团队 AI Coding Harness 参考基线引入**——尤其是其 Hook 防 Linter 篡改机制与 `AgentShield` 配置审计工具具有极高的即时落地价值，详见 [[编程智能体 Harness 优化与纵深安全防御架构：基于 ECC 的 Manifest 选择性装配、生命周期钩子与 AgentShield 多智能体审计实战]]。
