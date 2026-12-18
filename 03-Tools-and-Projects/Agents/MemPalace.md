---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Agents"
github: "https://github.com/MemPalace/mempalace"
stars: "60.9k+"
license: "MIT"
date_added: 2026-12-18
---

# 📦 MemPalace

> **一句话简介**：本地优先（Local-first）的**原文级（Verbatim）AI 长记忆与 MCP 检索系统**，借鉴古希腊“记忆宫殿（Wings / Rooms / Halls / Drawers）”空间隐喻组织对话档案，默认内置 ChromaDB 与可插拔存储后端，支持零云端 API 调用的本地记忆持久化。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/MemPalace/mempalace) |
| **技术栈** | Python / ChromaDB / SQLite & Rust Exact / Milvus / Qdrant / pgvector / MCP |
| **许可证** | MIT |
| **相关关联** | 关联专题: [[Mem0]], [[Claude-Mem]], [[Graphiti]], [[Hindsight]], [[Chroma]] |

---

## 🚀 核心特性与亮点

1. **坚持原文存储（Verbatim Storage），拒绝“总结式信息失真”**：
   - 不同于多数依赖 LLM 定期抽取事实或摘要压缩的记忆方案，MemPalace 原封不动保存原始对话与文档碎片，避免高频摘要带来的细节丢失与高昂 API Token 费用；
   - 尤其针对 Claude Code 会话默认 30 天过期的问题，提供 Auto-Save Hook 实现跨会话零数据外泄留存。
2. **记忆宫殿四层空间索引模型**：
   - 将庞杂语料映射为 `Wings`（按人/项目划分）→ `Rooms`（具体领域主题）→ `Halls`（事实/事件/偏好等记忆类型走廊）→ `Drawers`（原文存储抽屉），检索时可按空间域精确过滤而非全局盲搜。
3. **高度可插拔的六大检索后端矩阵**：
   - 默认零配置内置嵌入式 [[Chroma]]；同时通过 `mempalace/backends/base.py` 抽象契约支持 `sqlite_exact`（NumPy 精确计算）、`rust_exact`（原生 Rust 向量扫描）、`milvus`、`qdrant` 与 `pgvector`，并提供 `ghcr.io/mempalace/mempalace` 多架构 Docker 镜像。
4. **行业实证争议与理性认知（工程避坑）**：
   - 项目宣传在 LongMemEval 取得 **96.6% R@5（Raw Mode，零 API）** 与 **100% Hybrid**，但社区独立代码审计指出：96.6% R@5 实为直接调用底层 ChromaDB 基线跑出的结果，反而启用其额外的房间分类或 AAAK 压缩格式时召回率会下降，且 100% Hybrid 含针对基准题型的正则补丁；
   - **真正有价值的工程启示**：在众多场景下，**原文存储 + 朴素高质量向量召回**往往比复杂的 LLM 抽取/压缩记忆管线更稳健且零成本。
5. **与同类工具对比**：
   - **相比于 [[Mem0]] / [[Graphiti]]**：`Mem0` 与 `Graphiti` 强项在于动态实体关系抽取与状态更新冲突消解，但重度依赖 LLM 调用成本；`MemPalace` 则胜在纯本地离线、原文无损留存与零持续 API 开销。

---

## 🛠️ 快速上手与配置

```bash
# 方式 1：推荐通过 uv / pipx 隔离安装 CLI（避免全局 Python 依赖冲突）
uv tool install mempalace
mempalace init ~/projects/myapp

# 方式 2：通过 Skills CLI 引导编码助手自动完成 MCP 挂载
npx skills add MemPalace/mempalace
```

```bash
# 切换高性能本地 Rust 精确向量后端或服务端向量库
export MEMPALACE_BACKEND=rust_exact
# 或 MEMPALACE_BACKEND=qdrant MEMPALACE_QDRANT_URL=http://localhost:6333
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：注重隐私、不愿将全部聊天与研发历史送往第三方记忆云 API 的本地开发者；需要为 Claude Code / Cursor 快速挂载免费、无损原文检索 MCP 工具的个人或小团队；
- **潜在不足 / 局限性**：社区对其早期的基准营销数据及衍生仿冒站点（注意官方唯一域名为 `mempalaceofficial.com`）存在安全与口径争议；对于需要时序事实覆盖（例如“用户地址变更后废除旧地址”）的场景，仍不如 [[Graphiti]] 等时序图谱记忆精准；
- **个人评估结论**：**去伪存真后颇具实用价值的本地原文记忆底座**，建议直接将其当作“本地多后端 MCP 向量档案库”使用，生产中以原始语义检索为主、谨慎评估启用实验性压缩层。
