---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Agents"
github: "https://github.com/google-research/harness2"
stars: "33k+"
license: "Apache-2.0"
date_added: 2026-12-24
---

# 📦 Harness2

> **一句话简介**：Google Cloud AI Research 开源的 **双层递归智能体 Harness 自动优化框架（Harness²）**，无需微调模型权重，即可将系统提示词、护栏、记忆与技能等 8 类运行时脚手架文件在无标准答案的开放环境中自动演化并跨任务沉淀复用。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/google-research/harness2) |
| **技术栈** | Python (3.12 / 3.13) / `uv` / YAML & JSON Configs / [[OpenCode]] & Codex Executors |
| **许可证** | Apache-2.0 |
| **相关关联** | 关联专题: [[ECC]], [[Superpowers]], [[OpenCode]], [[DeepAgents]], [[Anthropic-Skills]] |

---

## 🚀 核心特性与亮点

1. **将 Agent Harness 拆解为 8 类可编程编辑文件**：
   - 框架把影响智能体表现的外围上下文脚手架明确建模为 8 个模块化文件：**System Prompts（系统提示词）、Guardrails（安全护栏）、Memory（记忆）、Tool Guidance（工具使用指南）、Subagents（子智能体定义）、Skills（技能）、Scripts（脚本）与 Plugins（插件）**，实现在不修改底层大模型权重的前提下系统性提升执行成功率。
2. **任务级递归（Task-Level Recursion：`Propose–Probe–Compose`）**：
   - **Propose**：基于智能体执行轨迹（Execution Transcripts）提出对 Harness 文件的靶向修改方案；
   - **Probe**：在当前活跃任务上并行或串行试运行多个候选改版；
   - **Compose**：通过不同运行轨迹之间的**行为对比（Behavioral Contrasts）**自动合成更优 Harness——全程**无需 Ground-Truth 标准答案**，天然适配开放世界（Open-World）未知任务。
3. **Harness 级跨任务递归（Harnessing-Level Recursion）**：
   - 将单次任务中验证有效的脚手架改进抽象泛化并写入持久化经验库（Improvement Library），让智能体在面对全新、未见过的任务时持续迁移历史工程经验。
4. **原生评测基准与无凭证本地演示**：
   - 集成 *JobBench*、*LAB* 与 *WorkBuddy-Bench* 等专业智能体评测集，支持挂载 [[OpenCode]]、Codex 等真实执行器，并内置零 API Key 即可跑通的确定性本地 Demo。
5. **与同类工具对比**：
   - **相比于人工维护的 [[ECC]] / [[Superpowers]] / [[Andrej-Karpathy-Skills]]**：上述项目依赖人类工程师手工总结规则与 `SKILL.md`；`Harness2` 则将“Prompt / Skill / Guardrail 调优”本身自动化、算法化，用执行轨迹对比闭环替代手工盲调。

---

## 🛠️ 快速上手与配置

```bash
# 1. 克隆仓库并使用 uv 配置 Python 3.12 环境
git clone https://github.com/google-research/harness2.git
cd harness2
uv venv --python 3.12 .venv
source .venv/bin/activate
uv pip install -e .

# 2. 运行零 API Key 的本地确定性 Demo（验证递归编排链路）
harness2-demo --output runs/demo --k 2

# 3. 使用 YAML 配置执行正式基准评测与自动演化
harness2-run --config configs/your_experiment.yaml --output runs/experiment_output
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：面向复杂长程任务（如软件工程、桌面办公评测、企业内部流程自动化）的 Agent 系统研发团队，用于自动化发现 Prompt/工具说明/护栏盲区并沉淀团队级 Harness 最佳实践。
- **潜在不足 / 局限性**：`Propose–Probe–Compose` 在任务级需要以并行或串行 `k` 路试探（Rollout）换取质量提升，推理 Token 成本与执行耗时成倍放大，更适合离线基准演化、高价值任务或夜间自动蒸馏，而非毫秒级在线请求路径。
- **个人评估结论**：**Harness Engineering 范式跃迁的关键代表**（Apache-2.0，33k+ Stars）。将“人工调提示词”升级为“无真值对比反馈的脚手架自动编译”，与 [[DSPy]] 偏重静态 Prompt 声明式编译形成强互补。
