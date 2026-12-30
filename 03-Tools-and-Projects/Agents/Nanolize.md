---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Agents"
github: "https://github.com/NVlabs/nanolize"
stars: "4.5k+"
license: "Apache-2.0"
date_added: 2026-12-30
---

# 📦 Nanolize

> **一句话简介**：NVIDIA Research（`NVlabs`）开源的**代码库洁净室反膨胀框架**，通过四角色分离与**严格测试防火墙**驱动编码智能体在隔离沙箱中从零重写臃肿仓库，在 100% 通过冻结行为测试的前提下平均缩减 **45%–60%+** 代码体积与 Token 开销。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/NVlabs/nanolize) |
| **技术栈** | Python 3.11+ / Git Worktree / bubblewrap (`bwrap`) / MCP / Claude Code & Codex & Antigravity |
| **许可证** | Apache-2.0 |
| **相关关联** | 关联专题: [[Ponytail]], [[Codewhale]], [[Superpowers]], [[ECC]], [[Andrej-Karpathy-Skills]] |

---

## 🚀 核心特性与亮点

1. **四角色解耦 + 硬性测试防火墙（Anti-Cheat Firewall）**：
   - **Controller Agent**：根据当前运行状态动态决策下一步重写或排障动作；
   - **Author Agent**：在完全隔离的新 Git Worktree / 空白工作区（支持 `bwrap` 容器隔离）中**零拷贝从头重写**代码，杜绝原仓库冗余架构与历史包袱传染；
   - **测试防火墙（Firewall）**：物理阻断 Author Agent 查看或修改测试套件，从根源上防止 AI 为了“凑过测试”而删减断言、硬编码样例或弱化边界校验；
   - **确定性非 AI 验证器（Deterministic Verifier）**：完全由常规脚本而非大模型执行测试判定，确保客观可复现。
2. **冻结行为基线（Frozen Behavioral Checks）**：
   - 重写启动前，先对原仓库补充并强化行为输出与回归测试集，将其“冻结”为不可变验收契约；所有重写产物必须 100% 通过该冻结基线方可收口。
3. **跨语言支持与显著 Token 经济学收益**：
   - 原生支持 **Python、C、C++、Rust、Go、JavaScript 与 TypeScript**；基准实测显示（含 `llama.cpp`、`Detectron2` 等典型项目切片重构），重写后代码体积平均缩减 **45%–60%+**（特定场景最高近 95%），大幅降低后续编程 Agent 读取代码库的上下文 Token 消耗。
4. **与同类工具对比**：
   - **相比于 [[Ponytail]]**：`Ponytail` 聚焦日常开发与 PR 阶段的代码防膨胀审查（增量修剪）；`Nanolize` 则是针对已严重熵增的存量模块/代码库执行**洁净室（Clean-Room）推倒重写**，治理力度更彻底。

---

## 🛠️ 快速上手与配置

```bash
# 环境要求：Python 3.11+、Git 以及兼容的编程智能体客户端
uv tool install --python 3.12 git+https://github.com/NVlabs/nanolize.git
```

```text
# 在干净的 Git 仓库旁通过编码智能体触发交互式 Nanolize 任务
# 1. Claude Code / MCP 客户端：
/nanolize:nanolize path/to/repo

# 2. Codex CLI：
$nanolize path/to/repo

# 3. 无人值守批量流水线模式（保留全量范围特性）：
/nanolize:nanolize path/to/repo scope=all unattended=on
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：经历多轮 AI 堆砌或多人快速原型迭代后充斥过度抽象、死代码与遗留兼容逻辑的 SDK、CLI 工具或独立微服务模块周期性瘦身；或在引入新功能前清理核心子系统以降低后续 Coding Agent 维护成本。
- **潜在不足 / 局限性**：洁净室重写的安全性高度依赖“冻结行为基线”的覆盖完整度——未被测试覆盖的隐式性能契约、日志格式或异常边角在重写过程中可能丢失；不适合直接对强耦合数据库状态且缺乏完备集成测试的巨型单体应用全量盲跑。
- **个人评估结论**：**极高工程价值的范式级工具**（Apache-2.0，★ 4.5k+）。它给出了“用 AI 治理 AI 制造的代码膨胀”的标准答案：隔离写者与测试、冻结验收标准、用确定性验证替代大模型自我表扬。
