---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Evaluation-and-Ops"
github: "https://github.com/anthropics/oss-scanner"
stars: "2.1k+"
license: "Apache-2.0"
date_added: 2026-12-24
---

# 📦 OSS-Scanner

> **一句话简介**：Anthropic 官方开源的**开放源代码项目 AI 安全漏洞扫描与协同披露接入仓库**，通过 PR 提交 `project.yaml` 与 `Dockerfile` 在离线隔离虚拟机中自动构建并调用前沿模型深度审计代码安全缺陷，上线两个月已促成 594 个开源项目修复超 2.1 万个漏洞。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/anthropics/oss-scanner) |
| **技术栈** | YAML (`project.yaml`) / Docker / Isolated Offline VM / GitHub PR Workflow / Claude Security Auditing |
| **许可证** | Apache-2.0 |
| **相关关联** | 关联专题: [[Security-Audit-Skill]], [[Garak]], [[Promptfoo]], [[OpenShell]] |

---

## 🚀 核心特性与亮点

1. **声明式构建接入 + 离线隔离 VM 沙箱审计**：
   - 开源维护者无需自行搭建复杂基础设施，只需向 `anthropics/oss-scanner` 提交包含 `project.yaml` 与可复现构建 `Dockerfile` 的 Pull Request，即可将项目纳入托管审计队列，所有构建与代码分析均在**完全断网的隔离虚拟机**中完成。
2. **大规模实战验证的真实修复吞吐**：
   - 根据 Anthropic 于 2026 年 12 月披露的双月进展报告，该体系已在 **594 个注册开源项目**中累计促成维护者修复 **21,337 个安全缺陷**（其中 **4,378 个为高危或严重级别**），显著压缩了从发现到补丁落地的周期。
3. **跨传统静态分析的语义级漏洞挖掘与修复建议**：
   - 与仅匹配 AST 模式规则的传统 SAST 工具不同，基于大模型的推理审计能够跨文件追踪认证绕过、不安全反序列化、竞态条件等复杂业务逻辑缺陷，并附带低回归率的修复补丁建议。
4. **引发行业关注的“维护者分诊（Triage）吞吐”工程启示**：
   - 报告同时披露累计生成了超过 85,000 份自动化审计报告——如何构建高信噪比去重、独立证伪与维护者友好型披露流，成为 AI 安全扫描器走向成熟的下一道必答题。
5. **与同类工具对比**：
   - **相比于 [[Security-Audit-Skill]]**：`Cloudflare Security-Audit-Skill` 侧重本地编码智能体通过多阶段对抗自证伪在提交前审己代码；`OSS-Scanner` 则是 Anthropic 面向整个开源社区提供的中心化、托管式离线 VM 批量安全扫描接入管道。

---

## 🛠️ 快速上手与配置

```bash
# 1. Fork 并克隆 anthropics/oss-scanner 仓库
git clone https://github.com/anthropics/oss-scanner.git
cd oss-scanner

# 2. 按仓库规范新增项目目录，编写可复现离线构建的 Dockerfile 与 project.yaml
# （包含仓库地址、主分支、语言构建命令及安全联系人配置）

# 3. 本地验证 Docker 镜像可无外网顺利编译测试，再提交 PR 等待审核合并
docker build -t my-oss-project-audit .
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：具有一定社区规模、缺乏专职 AppSec 团队的中大型开源项目接入免费安全体检；同时其 `project.yaml + Dockerfile` 的离线隔离构建契约非常适合企业内部构建统一的 CI 安全审计平台时直接参考。
- **潜在不足 / 局限性**：海量自动化 AI 报告容易给小型开源项目维护者带来巨大的 Triage 审查压力；内部工程落地类似架构时，建议叠加类似 [[Security-Audit-Skill]] 的多阶段独立证伪门禁以压低误报率。
- **个人评估结论**：**开源基础设施安全治理的重要里程碑**。既验证了大模型发现深层漏洞的实战能力，也提醒团队在引入 AI 审计工具时必须同步建设自动化降噪与验证闭环。
