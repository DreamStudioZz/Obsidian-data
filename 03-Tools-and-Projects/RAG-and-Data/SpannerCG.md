---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "RAG-and-Data"
github: "https://github.com/cloudspannerecosystem/spannercg"
stars: "4.1k+"
license: "MIT"
date_added: 2026-12-29
---

# 📦 SpannerCG

> **一句话简介**：Google Cloud 开源的企业级 **Spanner 代码图谱索引器与 MCP 服务器**，将跨仓库符号定义、调用链与依赖拓扑写入 Cloud Spanner Graph（或本地 Docker Spanner Omni），让编码智能体无需本地建图即可按需查询，最高削减 **50% Token** 与 **65% 工具调用**。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/cloudspannerecosystem/spannercg) |
| **技术栈** | TypeScript / Cloud Spanner Graph (ISO GQL) / Spanner Omni (Docker) / SCIP / MCP |
| **许可证** | MIT |
| **相关关联** | 关联专题: [[Codebase-Memory-MCP]], [[Graphify]], [[Claude-Context]], [[Context-Mode]] |

---

## 🚀 核心特性与亮点

1. **CI 建图与开发端消费彻底分离（Split-Responsibility Architecture）**：
   - 平台/CI 团队在流水线中运行 `spannercg census`、`spannercg index` 与 `spannercg sync` 集中维护最新图谱；
   - 一线开发者无需在笔记本上重跑全仓索引，其编程智能体直接通过 MCP 工具（如 `spannercg_list_repos`、`spannercg_explore`）实时检索跨仓库调用链与影响面。
2. **SCIP 编译器验证级图谱精度**：
   - 除默认语法符号提取外，支持直接导入编译器/LSP 产出的 **SCIP（Source Code Indexing Protocol）** 索引文件，将启发式文本猜想升级为经过类型解析验证的精确方法重写、接口实现与跨模块引用边。
3. **Cloud Spanner 企业版与 Spanner Omni 本地双后端**：
   - **企业共享模式**：利用 Cloud Spanner Graph（基于关系表映射标准 ISO GQL 图查询语言）支撑全组织级多仓统一拓扑；源码本身仍留在本地或 CI 环境，仅结构元数据入库并受 **CMEK 客户托管密钥**与区域数据驻留策略保护；
   - **零成本本地开发模式**：通过 Docker / Podman 启动 **Spanner Omni Developer Edition** 容器，无需 GCP 账号或计费即可单机离线运行。
4. **显著的上下文降本提效**：
   - 针对 Coding Agent 在多轮任务中将 40%–60% Token 耗费在盲目 `grep` 与反复重读整文件的通病，用精准图谱查询直达核心代码片段，实测可减少最高 **50% Token 消耗**与 **65% 工具调用轮次**。
5. **与同类工具对比**：
   - **相比于 [[Codebase-Memory-MCP]]**：`Codebase-Memory-MCP` 主打纯 C 零依赖单机极速建图，极度适合个人单仓本地开发；`SpannerCG` 则专为**大型企业跨仓库共享图谱、CI 集中同步与 SCIP 编译器级类型边**而生。

---

## 🛠️ 快速上手与配置

```bash
# 1. 全局安装 CLI（支持接入 Cloud Spanner 或本地 Spanner Omni）
npm install -g @google-cloud/spannercg

# 2. 初始化配置（云端模式需先执行 gcloud auth application-default login）
spannercg setup
```

```bash
# 3. 在 CI 或目标仓库中生成配置并提交 SCIP 精确索引
cd /path/to/your-repo
spannercg census
spannercg index --scip path/to/index.scip
git add spannercg.json && git commit -m "spannercg: onboard to shared graph"
```

```bash
# 4. 为主流编程智能体一键挂载 SpannerCG MCP 插件
# Google Antigravity
agy plugin install https://github.com/cloudspannerecosystem/spannercg/plugin

# Claude Code
claude plugin marketplace add cloudspannerecosystem/spannercg
claude plugin install spannercg@spannercg

# 通用 MCP 客户端
spannercg connect
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：跨微服务/多 Git 仓库强耦合的中大型研发团队、希望由平台工程团队在 CI 统一维护高精度代码图谱而前端开发机保持 Zero-Index 零负担的组织。
- **潜在不足 / 局限性**：云端共享后端绑定 Google Cloud Spanner 生态，非 GCP 团队需通过本地 Docker Spanner Omni 或自行评估基础设施迁移成本；图谱精度上限高度依赖仓库语言能否在 CI 顺畅产出高质量 SCIP 索引。
- **个人评估结论**：**企业级编程智能体基础设施的标杆思路**（MIT，★ 4.1k+）。把“代码索引”从个人开发机的重复算力损耗中解放出来，转化为 CI/CD 产出的组织级共享知识服务。
