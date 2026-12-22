---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Agents"
github: "https://github.com/NVIDIA/NOCA"
stars: "6.3k+"
license: "Apache-2.0"
date_added: 2026-12-22
---

# 📦 NVIDIA-NOCA

> **一句话简介**：NVIDIA Research 开源的 **Open Computer Agent（NOCA）** 框架，采用 Operator Host、[[OpenShell]] 沙箱与隔离目标机三层信任边界架构，在 8000/8001/8002 端口暴露 OS、浏览器与终端三大 HTTPS 控制器实现安全可控的全能电脑操控。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/NVIDIA/NOCA) |
| **技术栈** | Go CLI (`noca`) / Python ([[PydanticAI]]) / [[OpenShell]] / Docker / [[Browser-Use]] & CDP / Windows UIA & AT-SPI & macOS AX |
| **许可证** | Apache-2.0 |
| **相关关联** | 关联专题: [[OpenShell]], [[PydanticAI]], [[Browser-Use]], [[Agent-Desktop]], [[Agent-S]], [[UI-TARS]] |

---

## 🚀 核心特性与亮点

1. **严格的三层信任边界分离（Zero Credential Exposure）**：
   - **Operator Host**：运行 Go 编写的 `noca` CLI 与统一 Model Router，**独自保管所有 LLM API 密钥**并负责编排底层环境；
   - **Agent Sandbox**：运行基于 [[PydanticAI]] 的 Python 智能体内核，受 [[OpenShell]] / Docker 运行时强策略约束，仅能访问授权的 Host 中继与目标机控制器端口，**零宿主机文件权限、零模型密钥接触**；
   - **Target Machine**：独立的物理机、VM（如 Multipass）或桌面容器，在受控目标账户下实际承载桌面、浏览器与终端会话。
2. **三位一体 HTTPS 控制器（Ports 8000 / 8001 / 8002）**：
   - **Computer Controller (`:8000`)**：融合屏幕视觉观测与跨平台原生无障碍树（Windows UI Automation、Linux AT-SPI、macOS Accessibility）精准操控键鼠；
   - **Browser Controller (`:8001`)**：集成 [[Browser-Use]] 与 Chrome DevTools Protocol 接管多标签页导航、DOM 交互与文件下载；
   - **Terminal Controller (`:8002`)**：提供异步 Bash / PowerShell 命令执行与目标文件读写探查。
3. **内置可验证分发与统一规划/通用模型路由**：
   - 官方安装脚本内置 `checksums.txt` 校验，支持按 `noca/planning`（强推理规划）与 `noca/general`（高频执行）拆分配置不同模型路由以优化延迟与成本。
4. **与同类工具对比**：
   - **相比于 [[Agent-Desktop]]**：`Agent-Desktop` 专注于本机 OS 无障碍树快速解析与 Ref 快照契约，轻量无后端；`NVIDIA-NOCA` 则是一整套包含密钥代理、[[OpenShell]] 沙箱与远程目标机隔离的企业级安全控制面；
   - **相比于 [[Agent-S]] / [[UI-TARS]]**：后者偏重学术侧多模态 GUI 规划或专用视觉模型微调，`NOCA` 将 GUI、Browser 与 Terminal 三通道统一在可审计的 HTTPS 微服务契约之下，工程落地安全边界更清晰。

---

## 🛠️ 快速上手与配置

```bash
# 1. 在 Operator Host（Linux amd64/arm64, macOS arm64 或 Windows WSL2）安装 noca CLI
NOCA_TAG=v0.0.1
curl -fsSL "https://github.com/NVIDIA/NOCA/releases/download/$NOCA_TAG/install.sh" | NOCA_INSTALL_VERSION="$NOCA_TAG" sh
export PATH="$HOME/.local/bin:$PATH"
noca version

# 2. 注册模型 Provider 并配置 planning / general 路由
noca router provider create --name my-provider --type nvidia
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：企业内部跨系统 RPA 自动化、需要同时串联本地桌面软件 + 浏览器后台 + Shell 脚本的复杂运维任务，以及必须防范 Prompt 注入导致 API Key 泄露或宿主机提权的高安全环境。
- **潜在不足 / 局限性**：三层拓扑（Host + Sandbox + Target VM）部署与网络端口连通配置较单机 CLI 工具更重，适合中重度生产/测试基础设施而非个人临时小脚本；当前仍处于早期快速迭代期（`v0.0.x`）。
- **个人评估结论**：**企业级 Computer-Use Agent 安全架构参考标杆**。即便不直接全套采用其 CLI，其“Router 保管密钥 + 沙箱跑推理 + 目标机三大受控端点执行”的三层解耦设计也极值得内化借鉴。
