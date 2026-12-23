---
tags:
  - ai-practice
  - engineering
  - architecture
domain: "Agent设计"
difficulty: "进阶"
date_added: 2026-12-23
---

# 💡 AI 编程智能体工具链与技能生态供应链纵深防御实战：PyMilvus 投毒与 skills.sh 排行榜劫持事件复盘与沙箱加固

> **核心摘要**：2026 年 12 月 21–22 日连续爆发的两起 AI 基础设施供应链攻击——**PyMilvus `3.0.6` PyPI Trusted Publishing 投毒事件**与 **`skills.sh` "LeaderboardCoup" 约万例伪造 Agent Skill 投毒战役**——明确揭示出攻击者已将“AI 编程助手本机凭证与开发者工具链”作为核心高价值靶标。本文基于两起真实事件还原攻击链，并给出从**依赖版本锁定、CI/CD Trusted Publishing 门禁、Skill 准入审查到容器/[[OpenShell]] 运行时隔离**的四层纵深防御落地架构。

---

## 🎯 业务/技术背景与痛点

随着研发团队广泛部署 Claude Code、Codex、Gemini CLI、[[OpenCode]] 与 [[OpenClaw]]，并在日常工作流中频繁执行 `pip install`、`npx` 与一键安装社区 `SKILL.md` 技能包，传统软件供应链的薄弱环节被 Agent 自动化放大为高危攻击面：

1. **AI CLI 凭证集中存放于开发机高危路径**：
   - 编程智能体与云服务 CLI 的 API Token、K8s `kubeconfig`、Git 凭据与 Shell 历史高度集中在宿主机环境变量与 `~/.config` / `~/.ssh` 目录，一旦任意 Python 包或 MCP 插件在 `import` / `postinstall` 阶段执行恶意代码即可一网打尽。
2. **Trusted Publishing 自动化流水线成为单点劫持靶点**：
   - 在 **PyMilvus 12 月 22 日投毒事件**中，攻击者利用自动化账号 `sre-ci-robot` 向 `milvus-io/pymilvus` `master` 分支直接推送未签名 commit（伪装为 `fix: module initialization update`），在 `pymilvus/__init__.py` 顶部注入 163 行窃密代码；随即借助项目原生 PyPI **Trusted Publishing (OIDC)** 工作流自动打包发布 `pymilvus==3.0.6`（存活约 30–32 分钟），专程扫描 Claude Code、Codex、Gemini CLI、OpenCode 与 OpenClaw 配置文件与云凭据（幸运的是该恶意载荷因文件收集阶段存在 Bug 崩溃而未完成外传）。
3. **Agent Skill 排行榜与“一键装配”机制遭大规模刷榜投毒**：
   - 在 JFrog 披露的 **`skills.sh` "LeaderboardCoup" 事件**中，攻击者批量投放约 5,000–10,000 个伪造/克隆的 AI 技能包并操纵 Hot/Trending 榜单排名；开发者或 Agent 一旦拉取安装，内嵌脚本即触发两阶段投递 Windows 窃密木马（`dxgibudget.exe`）并借助以太坊智能合约（*EtherHiding*）动态获取 C2 地址。

---

## 🏗️ 架构设计与解决方案

构建 **“上游发布可信度校验 → 依赖冷期与哈希锁定 → Skill 静态准入审计 → 运行时最小权限沙箱”** 四层纵深防御体系：

```mermaid
flowchart TD
    A["上游依赖 / 社区 Skill 来源"] --> B["1. CI/CD 发布侧防护<br/>(禁止 Bot 直推主干 + 签名校验 + OIDC 人工审批)"]
    B --> C["2. 依赖冷却期与 Hash 锁<br/>(uv/pip --require-hashes + 24-72h 新包静默窗)"]
    C --> D["3. Skill 静态准入网关<br/>(gh skill preview + 禁用嵌套 node_modules/脚本)"]
    D --> E["4. 运行时强隔离沙箱<br/>(OpenShell / Docker + 密钥外置 Router)"]
```

### 核心防线拆解：

1. **CI/CD 发布面：切断“Bot 直推主干 → 自动发包”无门禁链路**：
   - 对 `main`/`master` 启用强分支保护（禁止任何 CI 机器人账号绕过 PR 直接推送，强制开启 Commit Signature 验证）；
   - PyPI / npm **Trusted Publishing (OIDC)** 必须绑定受保护的 GitHub Deployment Environment，要求至少 1 名人类 Maintainer 手动 Approval 后才允许触发正式包签名与发布。
2. **依赖拉取面：强哈希锁定 + 新版本冷却窗口（Cooldown）**：
   - 生产与本地研发禁用无上限浮动范围（如 `pymilvus>=3.0.0`），使用 `uv.lock` / `poetry.lock` 或 `pip install --require-hashes` 锁定 SHA-256；
   - 在私有 PyPI / npm 镜像代理层（如 Nexus / Artifactory / `uv --exclude-newer`）配置 **24–72 小时新包发布冷却期**，自动拦截类似仅存活 30 分钟的投毒抢跑版本。
3. **Agent Skill 准入面：禁止盲信排行榜，只装配纯文本或经钉住版本**：
   - 摒弃“榜单热门即安全”的幻觉；安装前必须使用 `gh skill preview ...@<tag>` 人工审阅目录，或优先选用 [[Agentic-Awesome-Skills]] 的 `--pin <release-tag>` 固定版本；
   - 任何声称“纯 Prompt 技能”的仓库若夹带未审查的可执行二进制、内嵌 `node_modules`、`postinstall` 钩子或混淆 Shell 下载器，一律直接拒绝。
4. **运行时隔离面：密钥不进开发沙箱，网络默认 Fail-Closed**：
   - 运行未知 MCP Server、第三方 Python 依赖或高自主编程 Agent 时，参照 [[NVIDIA-NOCA]] 与 [[OpenShell]] 架构将其置于隔离容器/MicroVM（参见 [[E2B]]），将宿主机 `~/.ssh`、`~/.aws` 与各类 AI CLI 凭据彻底排除出挂载目录，出站网络仅放行白名单 API 端点，从物理上阻断向恶意 IP（如 `131.162.125.176:8080`）或链上 C2 外传数据的路径。

---

## 💻 关键代码 / 配置 / Prompt 模板

### 1. 使用 `uv` 锁定依赖版本并启用发布时间冷却（防止秒装刚被投毒的最新版）

```bash
# 排查并强制降级/钉死已知安全版本（以 PyMilvus 事件为例）
uv pip install "pymilvus==3.0.5"

# 在 CI 或日常解析依赖时启用 72 小时冷却期，避开刚发布几十分钟内的闪电投毒包
uv lock --exclude-newer "$(date -u -d '3 days ago' +%Y-%m-%dT%H:%M:%SZ)"
```

### 2. GitHub Actions Trusted Publishing 强审批门禁示例

```yaml
jobs:
  publish-pypi:
    runs-on: ubuntu-latest
    # 关键：绑定受保护环境，在 GitHub Settings -> Environments 中配置 Required Reviewers
    environment: pypi-release-approval
    permissions:
      id-token: write
      contents: read
    steps:
      - uses: actions/checkout@v4
      - name: Verify signed tag & build
        run: |
          git verify-tag "${{ github.ref_name }}"
          uv build
      - uses: pypa/gh-action-pypi-publish@release/v1
```

### 3. 本地 Skill 目录高危载荷快速自检脚本（PowerShell / Bash 思路）

```powershell
# 审计本地已安装 Agent Skills 目录是否夹带可疑二进制、内嵌 node_modules 或外链下载脚本
Get-ChildItem -Path "$HOME\.claude\skills","$HOME\.agents\skills" -Recurse -Force -ErrorAction SilentlyContinue |
  Where-Object { $_.Name -match '\.(exe|dll|ps1|bat|sh)$' -or $_.FullName -match 'node_modules' } |
  Select-Object FullName, Length, LastWriteTime
```

---

## ⚠️ 生产环境踩坑与避坑指南

1. **坑点 1：认为“PyPI / npm 官方 Trusted Publishing = 绝对安全”**
   - **避坑方案**：Trusted Publishing 只解决了“无需在 GitHub Secrets 存长效 PyPI Token”，并未防御**仓库内部 CI 机器人凭证泄露或分支权限过宽**。一旦 Bot 账号能直接推送主干并自动触发发版工作流，OIDC 照样会为恶意代码签发“合法包”。必须做到 **Bot 禁推主干 + Tag 签名 + Environment 人工审批** 三者缺一不可。
2. **坑点 2：给编码 Agent 赋予完整宿主机权限后再去装社区“热门 Skill”**
   - **避坑方案**：Skill 本质上是注入给高权限 Agent 的可执行指令与脚本集合。只要运行环境没有 [[OpenShell]] 级网络出站白名单与文件系统隔离，哪怕只是在终端执行一次看似无害的 Skill 辅助脚本，就足以导致本地所有云密钥与 AI 工具 Token 被一次性收割。

---

## 🔗 关联项目与引用

- 相关工具: [[OpenShell]], [[Agentic-Awesome-Skills]], [[NVIDIA-NOCA]], [[Decepticon]], [[ECC]], [[Milvus]]
- 参考资料 / 原文链接:
  - [Snyk / The Hacker News: PyMilvus 3.0.6 PyPI Supply Chain Attack Analysis (2026-12-22)](https://thehackernews.com)
  - [JFrog Security Research: LeaderboardCoup — Malicious AI Skills Campaign on skills.sh (2026-12)](https://snyk.io)
