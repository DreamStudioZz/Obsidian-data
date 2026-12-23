---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Agents"
github: "https://github.com/kalil0321/reverse-api-engineer"
stars: "7.8k+"
license: "MIT"
date_added: 2026-12-23
---

# 📦 Reverse-API-Engineer

> **一句话简介**：将任意网站隐藏的私有 HTTP 接口自动逆向为强类型、可运行 API 客户端的开源 CLI（`rae`）与智能体工作流，结合隐身浏览器 HAR 抓包与 MCP 驱动自动化分析，一键输出 Python、TypeScript、Go 等多语言 SDK。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/kalil0321/reverse-api-engineer) |
| **技术栈** | Python (`rae` CLI) / Playwright (Stealth) / HAR / Playwright MCP & [[Chrome-DevTools-MCP]] / Claude & [[OpenCode]] & Cursor SDK |
| **许可证** | MIT License |
| **相关关联** | 关联专题: [[Chrome-DevTools-MCP]], [[Browser-Use]], [[Stagehand]], [[OpenCode]] |

---

## 🚀 核心特性与亮点

1. **隐身浏览器驱动 + HAR 全量流量归档**：
   - 支持人工手动浏览录制与基于 Playwright MCP / [[Chrome-DevTools-MCP]] 的全自主探索两种模式，内置反检测补丁与随机视口配置，将交互过程中的请求头、Cookie、Body 与响应完整落盘为标准 HAR（HTTP Archive）文件，支持离线反复重分析而无需重复访问目标站点。
2. **智能体去噪与鉴权链路逆向**：
   - 自动过滤图片、字体、静态资源与第三方分析埋点噪音，精准锁定核心业务 JSON/GraphQL 端点，并自动梳理 Cookie、CSRF Token、分页游标与登录态刷新逻辑。
3. **多语言强类型 SDK 一键生成**：
   - 原生支持输出带类型注解、完整 `README` 与可运行示例的 Python、TypeScript、JavaScript、Go、C#、PHP、Ruby 与 PowerShell 客户端代码，直接取代脆弱的网页爬虫脚本。
4. **与同类工具对比**：
   - **相比于 [[Browser-Use]] / [[Stagehand]]**：`Browser-Use` 与 `Stagehand` 侧重每次任务都启动真实浏览器模拟 UI 点击与页面抽取，运行成本高且速度慢；`Reverse-API-Engineer` 则是一次性把网页交互背后的数据契约“编译”为轻量纯 HTTP API 客户端，后续调用可完全脱离浏览器实现毫秒级高并发执行。

---

## 🛠️ 快速上手与配置

```bash
# 推荐使用 uv 全局安装 CLI（或直接 uvx reverse-api-engineer 免安装运行）
uv tool install reverse-api-engineer

# 或使用 pip 安装
pip install reverse-api-engineer

# 启动交互式逆向工程向导（支持 manual 抓包与 auto MCP 自主模式）
rae
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：对接缺乏官方开放 API 的内部老旧 Web 后台、SaaS 数据高频定时采集、以及将脆弱的 Playwright UI 自动化迁移为稳定高速的后端协议调用。
- **潜在不足 / 局限性**：面对强动态 JS 混淆签名（如复杂 WASM/反调试前端加密参数）或严格 WAF 人机校验站点仍需人工辅助断点分析；务必仅用于授权系统或合规数据边界，严禁突破未授权访问控制。
- **个人评估结论**：**极高工程杠杆的“浏览器转 API”效率神器**。将“一次性 AI 逆向”与“长期确定性 HTTP 客户端运行”解耦，能把长期数据采集与系统集成成本降低一个数量级。
