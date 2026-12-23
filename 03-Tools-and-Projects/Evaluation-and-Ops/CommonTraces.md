---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Evaluation-and-Ops"
github: "https://github.com/MonliH/commontraces"
stars: "Trending (HN Top)"
license: "CC0-1.0 (Traces)"
date_added: 2026-12-23
---

# 📦 CommonTraces

> **一句话简介**：开源编程智能体真实执行轨迹（Open Traces）众包计划与端侧隐私脱敏 CLI 工具，支持从 Claude Code、Codex、[[Pi-Agent|Pi]] 与 [[OpenCode]] 本地日志中三层脱敏清洗密钥和 PII，将真实工程会话轨迹贡献至 CC0 公共域以反哺开源大模型后训练。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/MonliH/commontraces)（官网：[commontraces.org](https://commontraces.org)） |
| **技术栈** | Python CLI（轻量单文件内核） / Gitleaks (v8.30.1) / `commontraces-redactor` (72M 本地 CPU PII 模型) / CC0 Public Domain |
| **许可证** | CC0 Public Domain（贡献轨迹数据完全开放公共域） |
| **相关关联** | 关联专题: [[OpenCode]], [[Pi-Agent]], [[TRL]], [[Open-R1]], [[Distilabel]] |

---

## 🚀 核心特性与亮点

1. **填补开源编码模型“真实轨迹数据鸿沟”**：
   - 闭源实验室依托海量真实用户 Agent 交互轨迹持续迭代长程规划与工具纠错能力，而开源社区长期匮乏真实多轮编码会话数据；`CommonTraces` 建立 CC0 公共域开放数据集，供开源模型微调与 RL 后训练无限制使用。
2. **多主流 CLI 编码智能体统一采集**：
   - 原生支持解析 Claude Code、Codex、Pi、OpenCode 等主流终端智能体的本地历史会话轨迹（涵盖工具调用、报错回溯与修复完整过程）。
3. **三层端侧本地隐私脱敏流水线（先清洗、后匿名上传）**：
   - **第一层（确定性正则规则）**：本地替换 API Keys、Token、密码、Cookie、邮箱、手机号、公网 IP 与本机用户名路径；
   - **第二层（Gitleaks 密钥扫描）**：首次运行自动拉取并经 SHA-256 校验 `Gitleaks v8.30.1` 二进制，按行业标准规则拦截硬编码凭据；
   - **第三层（72M 本地 CPU 上下文脱敏模型）**：运行 `jonathanli/commontraces-redactor` 轻量端侧模型识别上下文隐含人名与地址并替换为一致占位符，支持免注册匿名上传。
4. **与同类工具对比**：
   - **相比于 [[Distilabel]] / [[Open-R1]]**：后两者侧重合成数据生成与模型蒸馏训练流水线；`CommonTraces` 则切入最上游的**真实世界（In-the-Wild）人类-Agent 协同轨迹采集与合规脱敏基建**，为开源后训练管线提供稀缺的真实纠错分布。

---

## 🛠️ 快速上手与配置

```bash
# 克隆仓库并运行本地单文件 Python 脱敏 CLI（具体命令参数详见仓库 README）
git clone https://github.com/MonliH/commontraces.git
cd commontraces

# 按仓库指引在本地完成三层脱敏审查后再决定是否匿名提交，
# 企业内部亦可复用其本地脱敏管线构建私有微调轨迹库
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：① 开源大模型微调与智能体强化学习研究者获取真实 CC0 编码轨迹样本；② 企业研发效能团队借鉴其“正则 + Gitleaks + 本地小模型”三段式脱敏管线，合规收集内部工程师与 AI 协同日志用于私有模型精调。
- **潜在不足 / 局限性**：项目处于 2026 年 12 月刚启动的高速建设初期，任何自动化脱敏工具均无法保证 100% 剔除专有业务逻辑上下文，涉及涉密或商业代码仓的会话在上传公共域前仍须严格人工复核或仅限内部闭环使用。
- **个人评估结论**：**极富远见的开源 AI 数据基础设施**。即便企业因合规不向公共域上传数据，其“先本地三层去敏再落盘 Agent Execution Traces”的工程架构也非常值得直接复用到企业内部 SFT/RL 数据飞轮建设中。
