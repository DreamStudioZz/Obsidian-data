---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Agents"
github: "https://github.com/thedotmack/claude-mem"
stars: "110k+"
license: "Apache-2.0"
date_added: 2026-12-01
---

# 📦 Claude-Mem

> **一句话简介**：面向 Claude Code、Codex、OpenClaw 与 Gemini 等编程智能体的**跨会话持久化记忆与上下文压缩插件**，通过生命周期 Hook 自动无感捕获工程操作，经由后台 Observer 提炼压缩后写入 **SQLite FTS5 + Chroma** 混合存储，并在新会话启动时精准注入历史项目上下文。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/thedotmack/claude-mem) |
| **技术栈** | TypeScript / Bun / Node.js / SQLite (FTS5) / Chroma / Lifecycle Hooks |
| **许可证** | Apache-2.0 |
| **相关关联** | 关联专题: [[Chroma]], [[Superpowers]], [[Letta]], [[Graphiti]], [[OpenClaw]] |

---

## 🚀 核心特性与亮点

1. **全自动生命周期 Hook 无感捕获**：
   - 直接挂载于编程智能体的标准生命周期事件（`SessionStart`、`UserPromptSubmit`、`PostToolUse`、`Stop`、`SessionEnd`），自动拦截文件读写、命令执行与决策过程，无需开发者手工记笔记或反复复述背景；
   - 内置 `ensure-launcher.cjs` 启动守卫，在插件市场安装路径隔离的情况下按需自动编译并拉起后台监听服务。
2. **后台 Worker + Observer 智能压缩流水线**：
   - 通过独立后台 HTTP Worker（由 Bun 驱动，默认端口 `37777` 或基于 `37700 + (UID % 100)` 分配，支持 `http://localhost:37777` 实时 Web 视图）异步处理采集事件，**完全不阻塞主智能体响应循环**；
   - 引入轻量级 **Observer** 模型将冗长的原始终端日志与工具输出过滤、分类（如 `bugfix`、`feature`、`decision`）并提炼为紧凑的结构化“观察条目（Observations）”，避免直接堆砌原始日志撑爆上下文窗口。
3. **SQLite FTS5 + Chroma 混合检索与渐进式注入**：
   - 主存储落盘至本地 `~/.claude-mem/claude-mem.db`（SQLite 3 + **FTS5** 全文检索扩展），保证毫秒级关键词精确命中与零外部数据库依赖；
   - 协同 **[[Chroma]]** 向量数据库支持 `mem-search` 语义检索，同时自动生成/同步轻量级项目级 `CLAUDE.md` 活动时间线索引，并支持在资源受限环境下关闭向量检索以纯 FTS5 运行。
4. **与同类工具对比**：
   - **相比于手工维护静态 `CLAUDE.md`**：静态文档极易随代码演进迅速过时；`Claude-Mem` 随每次会话自动增量沉淀决策与踩坑记录；
   - **相比于云端记忆平台（[[Mem0]] / [[Graphiti]]）**：`Claude-Mem` 专为终端编码工作流深度定制，开箱即用原生生命周期钩子，所有会话轨迹与 SQLite 数据完全本地驻留，隐私与延迟优势明显。

---

## 🛠️ 快速上手与配置

### 1. 通过 Claude Code 插件市场安装（推荐）

```bash
# 在 Claude Code 会话中执行（务必使用插件安装以自动挂载 Hooks）
/plugin marketplace add thedotmack/claude-mem
/plugin install claude-mem

# 安装完成后重启 Claude Code，即可通过本地 Web UI 验证运行状态
curl http://localhost:37777/api/health
```

### 2. 源码构建与低开销降级配置

```bash
# 源码手动构建与拉起后台 Worker
git clone https://github.com/thedotmack/claude-mem.git
cd claude-mem
npm install && npm run build
npm run worker:start

# 若本地内存敏感，可禁用 Chroma 向量检索，仅保留 SQLite FTS5 全文召回
export CLAUDE_MEM_DISABLE_VECTOR_SEARCH=true
# 核心配置自动生成于：~/.claude-mem/settings.json
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：长期维护同一中大型代码库、需要频繁跨天/跨会话切换上下文、希望让编程助手记住过往“为何这样改架构”与历史排错结论的个人或工程团队；
- **潜在不足 / 局限性**：若误用 `npm install -g` 全局安装而未通过插件市场挂载，会导致生命周期 Hook 无法生效；同时后台开启 [[Chroma]] 向量索引会带来一定的本地内存开销，且默认 `37777` 本地 HTTP 端口不带强认证，仅建议在受信任本机环境使用；
- **个人评估结论**：**强烈建议引入**作为终端编程智能体的记忆外挂层，生产环境中建议结合 `~/.claude-mem/settings.json` 精细控制压缩模型与按需切换纯 FTS5 模式。
