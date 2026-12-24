---
tags:
  - ai-practice
  - engineering
  - architecture
domain: "Agent设计"
difficulty: "进阶"
date_added: 2026-12-24
---

# 💡 无权重修改的智能体 Harness 自动进化与双层递归优化架构：基于 Google Harness2 的 Propose-Probe-Compose 与跨任务经验蒸馏实战

> **核心摘要**：当模型能力固定后，决定 Agent 在真实业务中成败的往往是外围的 Harness（提示词、护栏、工具描述、技能与记忆）；然而人工调优既脆弱又难以覆盖未知长尾场景。基于 **[[Harness2]]** 的双层递归框架，可将 8 类 Harness 运行时资产文件化，并通过无标准答案的 `Propose–Probe–Compose` 行为对比与跨任务经验库沉淀，实现智能体脚手架的自动化持续进化。

---

## 🎯 业务/技术背景与痛点

无论是自研编码智能体还是企业流程 Agent，团队在工程化迭代期普遍会撞上一堵墙：

1. **手工维护 `CLAUDE.md` / Skills / Guardrails 陷入“打地鼠”困境**：
   - 工程师针对某个 Bad Case 修改系统提示词或工具描述后，往往会无意中破坏其他场景的表现，且团队经验分散在零散文档中难以系统化验证。
2. **开放世界任务缺少运行时标准答案（Ground Truth）**：
   - 传统静态评测或微调依赖明确的标答与奖励函数（如 [[TRL]] / [[veRL]] 的 RLVR）；但在真实开放任务中，运行当下并不存在标准答案，传统基于标答打分的调优链路直接失效。
3. **重训练微调成本高、迭代周期长**：
   - 为修补一个工具调用习惯或上下文防膨胀策略而重新训练/部署模型权重，算力开销与运维门槛都过于沉重。

---

## 🏗️ 架构设计与解决方案

采用 **8 资产文件化建模 + 任务级 `Propose–Probe–Compose` + Harness 级经验迁移** 双层递归闭环：

```mermaid
flowchart TD
    H["8 类可编辑 Harness 资产<br/>(System Prompts / Guardrails / Memory / Tool Guidance<br/>Subagents / Skills / Scripts / Plugins)"] --> EXEC["执行器运行任务<br/>(如 OpenCode / Codex)"]
    EXEC --> TR["收集执行轨迹 Transcripts"]

    subgraph T["1. 任务级递归 (Task-Level: 无标准答案)"]
        TR --> PROPOSE["Propose: 诊断失败点并生成候选修改"]
        PROPOSE --> PROBE["Probe: 同一任务并行/串行试跑多版本"]
        PROBE --> COMPOSE["Compose: 基于执行轨迹行为对比合成更优版本"]
    end

    COMPOSE -->|"反哺当前任务交付"| H
    COMPOSE -->|"抽象泛化通用规则"| LIB["2. Harness 级递归<br/>持久化经验优化库 (Improvement Library)"]
    LIB -->|"迁移至全新未见任务"| H
```

### 核心工程方案拆解：

1. **将外围脚手架解构为 8 个可版本化文件模块**：
   - 不再把智能体配置视作一块铁板，而是显式拆分为 **System Prompts、Guardrails、Memory、Tool Guidance、Subagents、Skills、Scripts 与 Plugins**，使“优化 Agent”等价于“受控地对这 8 类文件做 Diff 演进”。
2. **任务级递归：免标准答案的 `Propose–Probe–Compose`**：
   - **Propose**：分析完整工具调用与思考轨迹（Transcript），定位冗余探索、参数幻觉或护栏缺口并提出改写提案；
   - **Probe**：以 `k` 路并行或串行预算在同一个当前任务上实际试跑候选脚手架；
   - **Compose**：不对答案做硬比对，而是对比不同候选版本在**行为稳定性、报错恢复速度、工具调用精准度**上的差异，择优融合为更稳健的 Harness。
3. **Harness 级递归：跨任务通用经验蒸馏**：
   - 将单次任务试探中发现的通用反模式（例如“大型仓库先查调用图再读文件”、“工具参数校验失败后的标准自愈提示”）抽离具体业务细节，写入持久化优化库，持续赋能后续未知新任务——在工程定位上恰好补齐了静态规则集 [[ECC]] / [[Superpowers]]“只靠人工编写”的短板。

---

## 💻 关键代码 / 配置 / 接入流程

### 1. 环境初始化与零凭证本地闭环验证

```bash
# 克隆 Harness2 并创建 Python 3.12+ 独立虚拟环境
git clone https://github.com/google-research/harness2.git
cd harness2
uv venv --python 3.12 .venv
source .venv/bin/activate
uv pip install -e .

# 运行免 API Key 确定性 Demo（验证 k=2 路 Propose-Probe-Compose 递归链路）
harness2-demo --output runs/demo --k 2
```

### 2. 接入外部执行器（OpenCode / Codex）跑批演化实验

```bash
# 通过 YAML 指定待测任务基准（如 JobBench / LAB / WorkBuddy-Bench）、
# 执行器模型（如 Gemini / GLM）与反思改进模型（Improver Model）及预算参数 k
harness2-run --config configs/your_experiment.yaml --output runs/experiment_output
```

---

## ⚠️ 生产环境踩坑与避坑指南

1. **坑点 1：直接把 `Propose–Probe–Compose` 挂载到实时在线用户请求路径**
   - **避坑方案**：单次任务开启 `k` 路 Probe 试探会成倍增加 LLM 调用延迟与 Token 账单；正确用法是在**离线基准测试、夜间失败任务复盘池或高价值复杂长程任务**中运行递归演化，将收敛后的 8 类 Harness 文件作为版本化制品发布到线上。
2. **坑点 2：缺少隔离沙箱导致 Probe 试跑污染真实工作区**
   - **避坑方案**：多路 Probe 并行修改文件或执行脚本时极易产生状态踩踏；务必为每个 Probe 实例分配独立临时目录、Git Worktree 或容器沙箱（可结合 [[OpenShell]] / Docker），确保行为对比的纯净与可复现。

---

## 🔗 关联项目与引用

- 相关工具: [[Harness2]], [[ECC]], [[Superpowers]], [[OpenCode]], [[DeepAgents]], [[DSPy]], [[OpenShell]]
- 参考资料 / 原文链接:
  - [google-research/harness2](https://github.com/google-research/harness2)
