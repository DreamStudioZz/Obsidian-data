---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Agents"
github: "https://github.com/cloudflare/cloudflare-os"
stars: "12.0k+"
license: "Apache-2.0"
date_added: 2026-12-18
---

# 📦 Cloudflare-OS

> **一句话简介**：Cloudflare 开源的内部全员 AI 生产力操作系统（基于 Cloudflare Workers / `workerd`），以**“每用户沙箱私有微应用 Gadgets + 模拟执行与异步批量审批安全层 Gatekeepers”**重构企业级软件交付与人机协同范式。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/cloudflare/cloudflare-os) |
| **技术栈** | TypeScript / Cloudflare Workers (`wrangler` + `workerd`) / Cap'n Web RPC / Blueprints |
| **许可证** | Apache-2.0 |
| **相关关联** | 关联专题: [[Kitesurf]], [[Security-Audit-Skill]], [[TrueForge]], [[E2B]] |

---

## 🚀 核心特性与亮点

1. **Gadgets 范式：用“每用户隔离微应用”取代传统多租户 SaaS**：
   - 在 Cloudflare OS 中，用户生成的不再是静态文档，而是专属的独立可执行微应用（**Gadget**）——例如专属幻灯片编辑器、白板或 GitHub Issue 看板；
   - 每个 Gadget 运行在独立的 Cloudflare Workers 隔离沙箱中（默认私有，支持受控分享，也可从 **Blueprints** 模板实例化），用户可随时让 Agent 直接修改其源码而无需担心安全漏洞波及他人数据。
2. **Gatekeepers：突破性的“模拟执行 + 异步批量审批”能力安全层**：
   - **Cap'n Web 能力代理**：每个外部服务（GitHub、Google Docs 等）对应独立的 Gatekeeper Worker，封装 OAuth、窄权限边界与完整动作审计日志；
   - **解决同步 HITL 阻塞痛点**：传统人机协同遇到高危写操作就挂起等待，导致用户被迫开启危险的 `--dangerously-skip-permissions`；Gatekeeper 在需要审批时**先在本地向 Agent 返回“模拟执行成功”的结果**，让 Agent 无阻塞推进后续链路并排队写操作，人类稍后随时回来**一键批量批准或拒绝**。
3. **Cloudflare 内部全员大规模实战验证**：
   - 已被 Cloudflare 内部从工程到销售的大量员工用于日常办公与自动化任务，定位并非“开箱即用的通用 SaaS”，而是供各企业 Fork 定制为“*Your Company* OS”的参考底座。
4. **与同类工具对比**：
   - **相比于传统 [[Dify]] / [[Open-WebUI]]**：不仅提供对话工作流，更把前端生产力工具本身变成由 Agent 实时生成、按用户隔离的 Workers 动态微应用（Gadgets）；
   - **相比于 [[TrueForge]]**：`TrueForge` 偏向通用无服务器/容器侧模型与 MCP 编排底座，而 `Cloudflare-OS` 依托 `workerd` 边缘沙箱与 Cap'n Web 原语展示了下一代企业内部 AI 工作台的安全交互范式。

---

## 🛠️ 快速上手与配置

```bash
# 前置依赖：Node.js 与 pnpm
git clone https://github.com/cloudflare/cloudflare-os.git
cd cloudflare-os

# 本地启动完整栈（基于 wrangler 与 workerd 运行于 http://localhost:8787，仅供本地体验非生产）
pnpm install
pnpm run-local
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：重度使用 Cloudflare Workers 生态的企业研发/IT 团队，希望探索内部非技术人员也能安全用 Agent 自制“微应用（Gadget）”且兼顾企业级 OAuth 与审计合规的平台架构；
- **潜在不足 / 局限性**：当前开源的 v2 版本处于早期快速重构阶段（Early Access），官方明确本地 `run-local` 非生产模式，且架构深度依赖 Cloudflare Workers / `workerd` 生态，迁移至传统纯内网 K8s 环境改造成本较高；
- **个人评估结论**：**极富启发性的下一代 Agent OS 架构标杆**，强烈建议即便不直接部署，也务必深入研究其 **Gatekeepers 乐观模拟异步审批** 与 **Gadgets 沙箱隔离** 设计思想。
