---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Agents"
github: "https://github.com/ChromeDevTools/chrome-devtools-mcp"
stars: "63k+"
license: "BSD-3-Clause"
date_added: 2026-12-22
---

# 📦 Chrome-DevTools-MCP

> **一句话简介**：Chrome DevTools 团队官方维护的 **浏览器运行时调试与性能诊断 MCP Server**，基于 CDP 与 Puppeteer 让编程智能体直接录制性能 Trace、读取 CrUX 现场数据并调试控制台报错。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/ChromeDevTools/chrome-devtools-mcp) |
| **技术栈** | TypeScript / Node.js / Chrome DevTools Protocol (CDP) / Puppeteer / CrUX / MCP |
| **许可证** | BSD-3-Clause（2026 年 12 月由 Apache-2.0 切换） |
| **相关关联** | 关联专题: [[Browser-Use]], [[Stagehand]], [[Kitesurf]], [[NVIDIA-NOCA]], [[UI-UX-Pro-Max-Skill]] |

---

## 🚀 核心特性与亮点

1. **深度性能 Trace 与 CrUX 现场指标闭环**：
   - 支持直接驱动 DevTools Performance 面板录制真实页面加载与交互 Trace，自动提取长任务（Long Tasks）、主线程阻塞与 Core Web Vitals 瓶颈；
   - 可无缝拉取 Chrome User Experience Report（CrUX）真实用户性能数据，让优化建议有真实线上基线支撑。
2. **源码映射级调试与网络全观测**：
   - 支持捕获带 Source Map 还原的 Console 异常堆栈、实时审查与过滤 Network 请求/响应头及状态码、抓取页面截图与 DOM 快照，并执行 Lighthouse / 无障碍（a11y）审计。
3. **灵活的会话附着与精简模式**：
   - 支持 `--autoConnect` 直接接入开发者本地已登录状态的 Chrome 实例，省去重复登录繁琐流程；
   - 提供 `--slim` 与 `--headless` 启动参数，面向轻量任务裁剪暴露的工具数量以节省 Context Token。
4. **与同类工具对比**：
   - **相比于 [[Browser-Use]] / [[Stagehand]]**：`Browser-Use` 与 `Stagehand` 专长于通用 Web 任务自动化与自适应表单数据抽取；`Chrome-DevTools-MCP` 则专注**前端工程调试、性能剖析与运行时排错**，定位高度专业化；
   - **相比于 [[Kitesurf]]**：`Kitesurf` 主打无 Chromium 的 Cloudflare Wasm 边缘轻量渲染与并发；`Chrome-DevTools-MCP` 依托完整原生 Chrome 内核，提供最权威的渲染与性能诊断保真度。

---

## 🛠️ 快速上手与配置

```json
// 标准 MCP 客户端配置（mcp.json / claude_desktop_config.json / Cursor）
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": ["-y", "chrome-devtools-mcp@latest"]
    }
  }
}
```

```json
// 精简无头模式（适合节省 Token 或后台自动化验证）
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": [
        "-y",
        "chrome-devtools-mcp@latest",
        "--slim",
        "--headless"
      ]
    }
  }
}
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：前端开发“改代码 → 自动开页验渲染 → 查 Console/Network 报错 → 优化 LCP/INP 性能 Trace”的端到端自愈调试闭环；全栈开发自动复现本地接口联调故障。
- **潜在不足 / 局限性**：依赖完整 Chrome/Chromium 运行环境，全量工具模式下页面 DOM 与 Trace 数据返回体量较大，需警惕长会话中的上下文占用；高并发抓取场景不如 [[Crawl4AI]] 或 [[Kitesurf]] 轻量。
- **个人评估结论**：**前端/全栈 AI 编码标配工具**。建议日常开发挂载并优先尝试 `--slim` 模式以平衡诊断深度与 Token 开销。
