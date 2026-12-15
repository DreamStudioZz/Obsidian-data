---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Evaluation-and-Ops"
github: "https://github.com/cloudflare/security-audit-skill"
stars: "80k+"
license: "MIT"
date_added: 2026-12-15
---

# 📦 Security-Audit-Skill

> **一句话简介**：由 Cloudflare 开源的编码智能体多阶段代码安全审计 Skill 与确定性编排 Harness，通过“拓扑定界 $\rightarrow$ 分域狩猎 $\rightarrow$ 独立子智能体对抗证伪 $\rightarrow$ Schema 校验与报告”六阶段流水线，将 Claude Code、Codex 等编程助手转化为低误报、聚焦真实信任边界越权的安全审计员。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/cloudflare/security-audit-skill) |
| **技术栈** | Node.js 18+ (零依赖 `.cjs` 编排脚本) / Markdown Agent Skills / Git |
| **许可证** | MIT License |
| **相关关联** | 关联专题: [[Promptfoo]], [[Superpowers]], [[Guardrails]], [[DeepEval]], [[Plannotator]] |

---

## 🚀 核心特性与亮点

1. **六阶段确定性编排与对抗式证伪（Adversarial Disproof）**：
   - **Phase 1（测绘与定界）**：梳理代码库拓扑、组件边界与工作单元切片，预估耗时与资源消耗并向开发者确认执行范围；
   - **Phase 2（独立只读分域狩猎）**：派发隔离的只读子智能体分领域深挖（鉴权/授权、数据隔离、Web 协议、供应链及 LLM 提示词注入等），要求聚焦具体的**信任边界穿越（Trust Boundary Crossing）**；
   - **Phase 3（候选生成）**：将潜在线索归档为含初步攻击路径的结构化候选记录；
   - **Phase 4（独立对抗证伪）**：拉起**全新的独立验证子智能体**，其唯一目标就是设法**推翻**候选漏洞；若调用链上游或中间件已存在有效缓解控制，则自动剔除或降级为一般性加固提示，从架构上根治 AI 审计高误报顽疾；
   - **Phase 5（沙箱复现与 Schema 校验合并）**：可选在沙箱内验证高危漏洞可利用性，并由 `.cjs` 脚本执行严格 JSON Schema 校验与跨分片去重合并；
   - **Phase 6（交付报告）**：输出分级清晰的 `FINAL-REPORT.md`，涵盖验证后的攻击路径、影响评估、修复代码建议与待确认清单。
2. **多粒度安全工作流开箱即用**：
   - 同时支持**全量代码库深度审计**、**基于 `main` 分支的 PR/Diff 增量安全评审**以及**仓库级威胁建模文档（Threat Model）自动生成**。
3. **零重型依赖，原生适配多款 CLI Agent**：
   - 仅依赖 Node.js 18+ 与 Git，无需部署复杂 SAAS 扫描器后端，即可接入具备子智能体能力的 **Claude Code、OpenAI Codex、OpenCode 与 [[Pi-Agent]]**。
4. **与同类工具对比**：
   - **相比于 [[Promptfoo]]**：`Promptfoo` 侧重对运行中的大模型应用/Agent 端点发起黑盒红队对抗（越狱、提示注入、PII 泄露）；`Security-Audit-Skill` 侧重**源码级白盒静态逻辑与信任边界审计**，两者在研发上线前可完美串联。

---

## 🛠️ 快速上手与配置

### 1. 通过 Skills CLI 一键安装

在目标代码仓库根目录执行（需 Node.js >= 18）：

```bash
# 为 Claude Code 安装 security-audit skill
npx skills add https://github.com/cloudflare/security-audit-skill --skill security-audit -a claude-code
```

*(也可直接将仓库中的 `skills/security-audit` 目录手动复制至对应 Agent 的本地 skills 目录)*

### 2. 在编程 Agent 会话中触发审计任务

```text
# 场景一：全仓深度安全审计（工具会先估算范围与成本并请求确认）
"security audit this codebase"

# 场景二：发布前针对主干分支的 PR / 分支安全评审
"security review of this branch against main"

# 场景三：为当前项目生成系统性威胁模型文档
"write a threat model file for this repository"
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：大量引入 AI 辅助生成代码导致逻辑漏洞风险上升的团队、高频迭代服务的上线前 PR 安全门禁、以及缺乏专职 AppSec 工程师的中小研发团队做常态化代码自检。
- **潜在不足 / 局限性**：深度六阶段全仓审计会并发拉起多个只读/验证子智能体，Token 消耗与耗时明显高于普通单轮提问（但官方在执行前会主动展示 scope 预估供确认）；针对大型企业核心业务仍需配合传统 SAST/DAST 与人工渗透复核。
- **个人评估结论**：**强烈建议引入生产实践**——“独立子智能体对抗式证伪 + JSON Schema 硬校验”是当前 AI 代码安全审计领域极具参考价值的工程范式，详见 [[对抗式多阶段代码安全审计智能体架构：基于 Cloudflare Security-Audit-Skill 的信任边界测绘、独立证伪与零误报闭环实战]]。
