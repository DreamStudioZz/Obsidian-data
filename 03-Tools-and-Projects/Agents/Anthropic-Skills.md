---
tags:
  - ai-tool
  - open-source
  - status/adopted
category: "Agents"
github: "https://github.com/anthropics/skills"
stars: "200k+"
license: "Mixed (Apache-2.0 / Skill-specific)"
date_added: 2026-12-22
---

# 📦 Anthropic-Skills

> **一句话简介**：Anthropic 官方开源的 **Agent Skills 标准参考库与技能插件集**，正式确立了以 `SKILL.md` 封装可发现、按需加载专业知识与工作流的跨生态开放规范。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/anthropics/skills) |
| **技术栈** | Markdown (`SKILL.md` + YAML Frontmatter) / Python / Shell / Claude Code Plugins |
| **许可证** | Mixed（仓库根目录无单一全局许可；示例技能多为 Apache-2.0，部分特定文档工作流技能含专用条款） |
| **相关关联** | 关联专题: [[Agentic-Awesome-Skills]], [[Gemini-Skills]], [[OpenAI-Plugins]], [[ECC]], [[Andrej-Karpathy-Skills]] |

---

## 🚀 核心特性与亮点

1. **确立 `SKILL.md` 渐进式披露开放标准**：
   - 将领域 SOP、执行脚本与校验规范封装为独立目录中的 `SKILL.md`（YAML 元数据声明触发意图 + 正文存储操作规程 + 可选 `scripts/`、`references/` 附属资产）；
   - 智能体启动时仅注入极精简的技能摘要列表，仅在任务匹配时按需读取完整指令，大幅降低长上下文膨胀与工具干扰。
2. **覆盖文档处理、工程开发与技能元构建**：
   - 包含官方打磨的文档生成/解析（Word/PDF/PPTX/XLSX）、前端设计、MCP 构建指南以及“创建 Skill 的元技能（Skill Creator）”，是所有第三方技能库的设计范本。
3. **跨客户端事实互操作性**：
   - 已成为 Claude Code、Codex CLI、[[Gemini-Skills|Gemini CLI]]、[[Cursor]] 与 [[OpenCode]] 等主流编程终端共同兼容的指令分发格式。
4. **与同类工具对比**：
   - **相比于 [[Agentic-Awesome-Skills]]**：后者是社区聚合 3,823+ 第三方技能的大型注册表并强调 `gh skill install --pin`；`Anthropic-Skills` 体量精干但规范权威度最高，适合用作企业自建内部技能体系的架构样板；
   - **相比于 [[OpenAI-Plugins]]**：`OpenAI-Plugins` 侧重 Codex 生态的双市场插件结构，`Anthropic-Skills` 则是整个 `SKILL.md` 原语标准的源头定义。

---

## 🛠️ 快速上手与配置

```bash
# 在 Claude Code 中添加官方技能插件市场并按需启用
/plugin marketplace add anthropics/skills
/plugin install example-skills@anthropic-agent-skills
```

```markdown
<!-- 标准 SKILL.md 最小结构示例 -->
---
name: my-team-skill
description: 触发条件与适用场景简述（供 Agent 路由检索）
---

# 操作规程与约束
1. 先检查环境前置条件...
2. 执行 `scripts/validate.py` 进行确定性校验...
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：研发团队将零散的 Confluence 规范、发版检查单与代码脚手架沉淀为标准 `SKILL.md` 资产，实现“一次编写、全员 AI 终端复用”。
- **潜在不足 / 局限性**：仓库采用按目录分治的混合授权模式（非全仓统一 MIT/Apache），商用或二次分发其中特定办公文档技能前必须逐一核查子目录中的授权文件。
- **个人评估结论**：**基础必学标杆**。建议作为团队制定内部 AI 技能编写规范、评测技能触发准确率的第一参考文档。
