---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Agents"
github: "https://github.com/0x0funky/agent-sprite-forge"
stars: "7k-14k+"
license: "MIT"
date_added: 2026-12-31
---

# 📦 agent-sprite-forge

> **一句话简介**：将 AI 编码智能体技能（Skills）与**确定性 Python 图像处理及数值质检门禁**深度结合的 2D 游戏动画资产锻造框架，自动完成角色基准锁定、序列帧抽取、去背配准与 Godot/Aseprite/WebGL 引擎级打包。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/0x0funky/agent-sprite-forge) |
| **技术栈** | Agent Skills (`SKILL.md`) / Python 3.10+ (`numpy`, `Pillow`, `scipy`) / FFmpeg 5.1+ |
| **许可证** | MIT |
| **相关关联** | 关联专题: [[Impeccable]], [[UI-UX-Pro-Max-Skill]], [[CLI-Anything]] |

---

## 🚀 核心特性与亮点

1. **Master Still 身份锚定 + 零额外生图 API 成本**：
   - 第一阶段由 `master_still.py` 引导 Agent 生成候选角色立绘，经人工确认后将尺寸、风格与比例基线固化至 `master.json`，锁死后续所有动作的一致性；
   - 依托宿主机既有 AI CLI 订阅（Claude Code、Codex、Grok、Antigravity）驱动 `video2dsprite` 生成待机、行走、奔跑、攻击、跳跃与受击动作片段，无需单独购买昂贵的第三方图像生成 API Key。
2. **确定性 Python 数值质检门禁（Numeric Quality Gates）**：
   - 彻底抛弃“让多模态大模型自己看图说合格”的主观抽查，由本地 Python 流水线精确计算每帧包围盒面积占比、脚部可见性、画幅边缘裁切与步幅速度一致性；
   - 任何门禁不通过时自动向生成循环回传量化修正参数，直至满足引擎接入标准。
3. **工业级序列帧后处理与多引擎打包**：
   - 自动执行软抠图（Soft-Matte Keying）生成干净透明通道、逆向对齐配准（Inverse Registration）、无缝循环区间优选、重定时（Retiming）与像素调色板量化；
   - 直接输出标准 `animation.json` 图集、Aseprite 工程兼容结构、Godot `SpriteFrames` 以及 WebGL 可运行小游戏资产包。
4. **与同类工具对比**：
   - **相比于纯提示词类设计技能库（如 [[Impeccable]]）**：`agent-sprite-forge` 证明了垂直生成领域“**LLM 负责创意探索 + 确定性 Python 数值脚本充当物理质检与修整门禁**”的混合架构有效性，显著降低生成式资产的可用率损耗。

---

## 🛠️ 快速上手与配置

```bash
# 方式一：作为 Claude Code 插件安装
claude plugin marketplace add 0x0funky/agent-sprite-forge --sparse .claude-plugin
claude plugin install agent-sprite-forge@agent-sprite-forge

# 方式二：通用 CLI 环境安装（需 Python 3.10+ 与 FFmpeg 5.1+）
git clone https://github.com/0x0funky/agent-sprite-forge.git
cd agent-sprite-forge
python -m pip install "numpy>=1.26" "Pillow>=10.1" "scipy>=1.11"

# 注册技能至指定 Agent 宿主（支持 codex / grok / agents）
python tools/install_skills.py --apply --host codex
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：独立游戏开发者与小团队快速孵化 2D 横版/RPG 角色序列帧、自动化构建可玩 Web 互动原型；以及作为“生成式 AI + 确定性数值质检门禁”范式的工程参考样本。
- **潜在不足 / 局限性**：强依赖宿主宿环境中的 FFmpeg（需含 `libvpx-vp9` 与 `libx264` 编码器）及现有编码 Agent 的图像/视频生成工具调用能力；复杂多部件换装或高精度骨骼绑定仍需专业美术微调。
- **个人评估结论**：**游戏原型团队与 Agent 工具链架构师值得重点研究（Evaluating）**（MIT，★ 7k–14k+）。其 `master.json` 锚定与 Python 数值门禁回环设计极具跨领域借鉴意义。
