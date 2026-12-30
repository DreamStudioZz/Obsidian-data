---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Agents"
github: "https://github.com/pbakaus/impeccable"
stars: "131k+"
license: "Apache-2.0"
date_added: 2026-12-30
---

# 📦 Impeccable

> **一句话简介**：由 Paul Bakaus 开源的**前端设计词汇与防“AI Slop”质量门控技能套件**，通过 24 个全流程设计命令与确定性反模式规则，将专业 UI/UX 排版、配色、无障碍与边界容错约束注入 16+ 主流编程智能体。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/pbakaus/impeccable) |
| **技术栈** | Markdown Skills / Node.js CLI (`npx impeccable`) / CSS & Frontend Design Systems |
| **许可证** | Apache-2.0 |
| **相关关联** | 关联专题: [[UI-UX-Pro-Max-Skill]], [[Addy-Osmani-Agent-Skills]], [[MattPocock-Skills]], [[OpenCode]] |

---

## 🚀 核心特性与亮点

1. **24 个覆盖前端设计全周期的专属子命令**：
   - **立项与设计规范沉淀（Planning / Setup）**：`init` 通过上下文追问生成 `PRODUCT.md`；`document` 将视觉系统固化为 `DESIGN.md`；`shape` 预研布局与功能结构；
   - **精细化审美微调（Steer & Refine）**：提供 `polish`、`bolder`、`quieter`、`distill`、`colorize`、`typeset`、`layout`、`animate`、`delight`、`overdrive` 等精确词汇，避免笼统地对 Agent 说“做得更好看”；
   - **评审与交付加固（Review & Finish）**：`critique` 输出启发式 UX 评分，`audit` 核查可访问性与响应式技术质量，`harden`、`clarify`、`adapt`、`optimize` 与 `onboard` 补齐空状态、错误边界、国际化溢出与渲染性能。
2. **确定性反模式检测，根治“AI Slop”套路脸**：
   - 显式拦截 LLM 生成前端时的高频审美陈词滥调（如默认 Inter 字体堆砌、泛滥的紫蓝渐变背景、多层无意义嵌套卡片与对比度不达标配色），以确定性检查规则兜底视觉一致性。
3. **单一信源跨 16+ 智能体运行时分发**：
   - 同一套设计词典与手册可一键编译部署至 Claude Code、Cursor、Codex CLI、GitHub Copilot、Gemini CLI、[[OpenCode]]、[[Pi-Agent]]、[[Hermes-Agent]] 等 16+ 工具的原生技能目录（如 `.claude/skills/`、`.cursor/`、`.agents/`）。
4. **与同类工具对比**：
   - **相比于 [[UI-UX-Pro-Max-Skill]]**：两者均专注提升 Agent 前端设计品味，但 `Impeccable` 将操作拆解为 `init` → `document` → `typeset/layout` → `critique/audit` → `harden` 的 24 个原子命令并强调反模式规则校验，更适合在既有项目中分阶段调用审查与打磨。

---

## 🛠️ 快速上手与配置

```bash
# 在项目根目录运行安装器，自动检测并写入当前使用的 Agent 技能目录
npx impeccable install
```

```text
# 典型前端开发协作流（以 Claude Code / Cursor 为例）
1. /impeccable init       # 梳理产品定位并生成 PRODUCT.md
2. /impeccable document   # 固化设计系统、色彩与字体规范到 DESIGN.md
3. (让 Agent 正常实现页面组件)
4. /impeccable audit      # 审查响应式、无障碍与技术规范问题
5. /impeccable harden     # 补全异常态、长文案溢出与空状态体验
6. /impeccable polish     # 交付前终审与视觉细节打磨
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：独立开发者快速构建 SaaS 产品、中大型前端团队希望阻止 AI 助手破坏既有设计规范（Design System）、或对已有 AI 生成原型做系统性 UX/无障碍重构。
- **潜在不足 / 局限性**：属于提示词工程与前端审查规则层，不能替代真实的浏览器端视觉截图回归（如结合 [[agent-browser]] 或 Playwright 截图验证效果更佳）；在高度定制化的工业设计系统下需配合团队私有 `DESIGN.md` 覆盖默认偏好。
- **个人评估结论**：**强烈建议在前端项目引入**（Apache-2.0，★ 131k+）。它把模糊的“高级感”拆解成了 Agent 可执行的工程词汇与检查清单，是消除 AI 前端同质化的极佳底座。
