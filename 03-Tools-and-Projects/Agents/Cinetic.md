---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Agents"
github: "https://github.com/Leonxlnx/cinetic"
stars: "7.7k+"
license: "MIT"
date_added: 2026-12-23
---

# 📦 Cinetic

> **一句话简介**：面向 Claude Code 与 Codex 的代码驱动视频导演与动效制作技能库（`cinetic-studio`），整合 Remotion 与 FFmpeg 渲染管线，让编程智能体通过编写可复现代码自动完成分镜策划、动画编排、音频配乐与产品发布宣传片导出。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/Leonxlnx/cinetic) |
| **技术栈** | Agent Skills (`SKILL.md`) / Node.js (v22+) / TypeScript / Remotion / FFmpeg (v6+) |
| **许可证** | MIT License（外部字体/音效素材遵循各自开源许可如 SIL OFL / CC BY） |
| **相关关联** | 关联专题: [[Hyperframes]], [[Anthropic-Skills]], [[UI-UX-Pro-Max-Skill]], [[Agentic-Awesome-Skills]] |

---

## 🚀 核心特性与亮点

1. **全流程代码化电影级动效工作流（Cinetic Studio v3）**：
   - 将复杂的产品发布片（Launch Film）拆解为受约束的导演指令与模块化组件模板，让编程智能体先确定视觉节奏、镜头语言与转场时序，再生成可版本化维护的声明式动画代码。
2. **基于 Remotion + FFmpeg 的确定性无头渲染**：
   - 依托 Node.js v22+、Remotion（自动托管无头 Chromium 逐帧渲染）与 FFmpeg（`libx264` / `ffprobe`）实现像素级精准可控的高帧率视频导出，彻底避免纯端到端视频生成模型文字乱码、UI 扭曲与无法局部微调的顽疾。
3. **跨编程智能体零门槛装配**：
   - 标准化的 `npx skills add` 一行安装即可赋予 Claude Code、Codex 等编码工具“产品级宣传视频导演”能力。
4. **与同类工具对比**：
   - **相比于 [[Hyperframes]]**：两者均属于“HTML/React 代码驱动视频渲染”赛道（Programmatic Video），`Cinetic` 更聚焦以 `cinetic-studio` Skill 形态直接注入产品发布片分镜与电影感运镜规范，开箱即可面向 SaaS/开源项目生成宣发片。

---

## 🛠️ 快速上手与配置

```bash
# 1. 确保环境已安装 Node.js (v22+) 与 FFmpeg (v6+)
# Windows: winget install OpenJS.NodeJS.LTS Gyan.FFmpeg
# macOS:   brew install node ffmpeg

# 2. 安装 Cinetic Studio 技能（推荐）
npx skills add Leonxlnx/cinetic --skill cinetic-studio

# 或安装经典 Remotion 套件版技能
npx skills add Leonxlnx/cinetic --skill cinetic
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：开源项目与 SaaS 产品发布会 Demo 视频自动化制作、功能更新 Changelog 动态短视频生成、以及需要结合真实 UI 组件代码高精度展示交互流程的场景。
- **潜在不足 / 局限性**：重度依赖本地 Node.js 与 FFmpeg/Chromium 渲染资源，长视频 CPU 渲染耗时较长；外部引用的字体与音效素材需留意各自许可条款。
- **个人评估结论**：**独立开发者与 AI 产品团队的高性价比宣发利器**。用“代码确定性渲染”绕开生成式视频不可控缺陷，是 Agent Skills 向多媒体生产力延伸的代表性作品。
