---
tags:
  - ai-practice
  - engineering
  - architecture
domain: "上下文管理"
difficulty: "中等"
date_added: 2026-12-01
---

# 💡 编程智能体跨会话持久化记忆架构：基于 Claude-Mem 的生命周期 Hook 捕获、Observer 压缩与 SQLite FTS5 + Chroma 混合召回实战

> **核心摘要**：针对终端编程智能体每次新开会话即“失忆”、重复踩相同历史坑点、直接拼接原始对话日志导致上下文迅速膨胀以及手工维护 `CLAUDE.md` 严重滞后的四大痛点，基于 **[[Claude-Mem]]** 构建“生命周期钩子无感捕获 + Bun 后台异步 Worker + Observer 结构化压缩 + SQLite FTS5 与 Chroma 混合检索”的跨会话工程记忆闭环。

---

## 🎯 业务/技术背景与痛点

在多天、跨周演进真实软件工程项目时，无状态编程智能体（Blank Slate）会导致严重的协作割裂：

1. **跨会话失忆与重复试错**：
   - 新开一个编码会话后，Agent 无法得知昨天为何放弃方案 A 而改用方案 B、某个第三方库存在什么隐蔽版本缺陷，往往重复踩入已被修复过的坑。
2. **原始日志全量回灌撑爆 Context Window**：
   - 直接将过往会话的完整工具输出（如大段 `grep` 结果、测试栈追踪和文件内容）塞入新会话提示词，会急剧抬高 Token 成本并引发“中间迷失（Lost in the Middle）”注意力退化。
3. **静态 `CLAUDE.md` 维护滞后**：
   - 依靠人工在每次提交后手写更新项目记忆文档极易遗漏细节，几天后文档便与真实代码演进脱节。

---

## 🏗️ 架构设计与解决方案

采用 **[[Claude-Mem]]** 的事件驱动异步记忆管道，在不打断主推理流的前提下完成“捕获 -> 压缩 -> 索引 -> 按需注入”闭环：

```mermaid
flowchart TD
    H["Agent 生命周期 Hooks<br/>SessionStart / UserPromptSubmit / PostToolUse / Stop"] -->|"异步非阻塞上报"| W["Bun 后台 Worker 服务 (Port 37777)"]
    W -->|"轻量模型提炼"| O["Observer 压缩管线<br/>过滤噪音并分类为 bugfix / decision / feature"]
    O -->|"结构化写入"| S1["SQLite + FTS5<br/>~/.claude-mem/claude-mem.db 精确全文索引"]
    O -->|"向量化嵌入"| S2["Chroma 向量库<br/>语义相似度检索"]
    S1 & S2 -->|"mem-search 混合召回"| I["新会话 SessionStart 注入 & 项目 CLAUDE.md 时间线同步"]
```

### 核心设计原则：
1. **生命周期 Hook 零侵入采集与自动拉起**：
   - 借助编码框架原生暴露的 Hook 点拦截关键工具调用与用户指令；通过启动期 `ensure-launcher.cjs` 自动核验并编译后台服务，确保客户端升级或路径迁移后钩子依然可靠触发。
2. **Observer 异步压缩替代原始日志堆砌**：
   - 将主编码模型与后台记忆整理职责分离，由 Worker 调用独立 Observer 模型把冗长操作流浓缩为高信噪比“观察条目（Observations）”，实现极低 Token 开销的跨会话传递。
3. **双引擎混合检索与可降级存储**：
   - 本地 SQLite 3（启用 FTS5 扩展）保障精确文件名、错误码与符号名的关键词命中，**[[Chroma]]** 承担跨概念语义召回；在低配设备或高并发场景下可一键降级为纯 FTS5 模式，兼顾检索精度与资源占用。

---

## 💻 关键配置与生产调优模板

### 1. 正确的插件挂载与健康检查流程

```bash
# 1. 在 Claude Code 内通过插件市场安装（禁止仅用 npm install -g，否则无法挂载生命周期 Hooks）
/plugin marketplace add thedotmack/claude-mem
/plugin install claude-mem

# 2. 重启会话后检查后台 Worker 健康状态（默认端口 37777，多用户环境为 37700 + UID % 100）
curl -s http://localhost:37777/api/health
```

### 2. `~/.claude-mem/settings.json` 与资源受限降级配置

```json
{
  "workerPort": 37777,
  "observer": {
    "enabled": true,
    "categories": ["bugfix", "decision", "feature", "architecture"]
  },
  "search": {
    "fts5Enabled": true,
    "vectorSearchEnabled": true
  }
}
```

```bash
# 当本地 Chroma 向量进程内存占用过高或嵌入延迟敏感时，切换为纯 SQLite FTS5 轻量模式：
export CLAUDE_MEM_DISABLE_VECTOR_SEARCH=true
```

---

## ⚠️ 生产环境踩坑与避坑指南

1. **坑点 1：误用 `npm install -g claude-mem` 导致记忆完全不生效**
   - **原因**：全局 npm 安装仅拉取命令行/库文件，不会向 Claude Code 注入 `SessionStart`、`PostToolUse` 等生命周期 Hook 清单，后台 Observer 永远收不到事件。
   - **避坑方案**：严格通过 `/plugin marketplace add thedotmack/claude-mem` 与 `/plugin install claude-mem` 安装，或从源码执行完整 `npm run build && npm run worker:start` 并核验插件 Hook 注册路径。
2. **坑点 2：忽略 `37777` 端口未鉴权暴露风险**
   - **原因**：`Claude-Mem` 的本地后台 Worker HTTP 接口与 Web Viewer UI 默认运行在本地 `37777`（或偏移端口）且通常不带鉴权；若在多人共享开发机或将本地端口错误转发到 `0.0.0.0` / 公网，将直接泄露代码与会话记忆。
   - **避坑方案**：确保 Worker 仅绑定 `127.0.0.1` 回环地址；在多人共享服务器中依赖 `37700 + (UID % 100)` 用户隔离端口并配合本机防火墙禁止跨网段访问该端口。
3. **坑点 3：Chroma 后台驻留内存飙升或旧记忆污染新分支上下文**
   - **原因**：长期高频开发同一仓库会积累数千条观察记录，若向量检索阈值过宽或并发开启过多重型工具，会引起本地内存抖动或召回已废弃架构的过期决策。
   - **避坑方案**：在轻量机器或纯代码符号检索场景启用 `CLAUDE_MEM_DISABLE_VECTOR_SEARCH=true` 退化为零额外内存占用的 SQLite FTS5；定期通过 Web Viewer UI（`http://localhost:37777`）审阅并清理已失效的历史架构决策条目。

---

## 🔗 关联项目与引用
- 相关工具: [[Claude-Mem]], [[Chroma]], [[T3-Code]], [[Superpowers]], [[Letta]]
- 参考资料 / 原文链接: [thedotmack/claude-mem GitHub](https://github.com/thedotmack/claude-mem)
