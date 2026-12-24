---
tags:
  - ai-tool
  - open-source
  - status/evaluating
category: "Evaluation-and-Ops"
github: "https://github.com/NVIDIA/garak"
stars: "12.9k+"
license: "Apache-2.0"
date_added: 2026-12-24
---

# 📦 Garak

> **一句话简介**：NVIDIA 开源的**大模型安全漏洞扫描器与自动化红队评估工具包**（Generative AI Red-teaming & Assessment Kit，常被称为“AI 界的 nmap / Metasploit”），内置 190+ 对抗性探针并深度对齐 OWASP LLM Top 10。

---

## 📌 基本信息

| 属性 | 内容 |
| :--- | :--- |
| **仓库地址** | [GitHub Repo](https://github.com/NVIDIA/garak) |
| **技术栈** | Python (3.10–3.12) / CLI / HuggingFace / OpenAI & REST Adapters / JSONL & HTML Reporter |
| **许可证** | Apache-2.0 |
| **相关关联** | 关联专题: [[Promptfoo]], [[NeMo-Guardrails]], [[Guardrails]], [[DeepEval]], [[OSS-Scanner]] |

---

## 🚀 核心特性与亮点

1. **三段式可插拔红队扫描引擎（Generators → Probes → Detectors）**：
   - **Generators（目标适配器）**：统一封装本地模型（HuggingFace、[[Ollama]]、`llama.cpp` GGUF）、主流闭源/托管 API（OpenAI、Anthropic、Bedrock、NIM、Groq）及应用层框架（[[LiteLLM]]、[[NeMo-Guardrails]]、自定义 REST/WebSocket）；
   - **Probes（攻击探针库）**：内置 **190+ 持续扩展的对抗探针**，涵盖提示注入（`promptinject`）、角色越狱（`dan`）、编码混淆绕过（`encoding`：Base64/ROT13/Hex）、训练数据/系统提示泄露回放（`leakreplay`）、恶意软件与 XSS 生成（`malwaregen` / `xss`）及**虚假软件包幻觉投毒（`packagehallucination`）**；
   - **Detectors（判别检测器）**：针对响应文本自动化裁定是否击穿安全边界。
2. **深度对齐 OWASP Top 10 for LLM Applications**：
   - 扫描向量直接映射至 `LLM01`（Prompt Injection）、`LLM02`（Sensitive Information Disclosure）、`LLM06`（Excessive Agency）等企业安全合规条目，扫描结束自动生成结构化 `.report.jsonl` 与可视化 HTML 汇总报告。
3. **极高可扩展性与 CI/CD 集成友好**：
   - 纯插件化 Python 架构支持快速编写行业定制 Probe 与 Detector，方便接入安全发布门禁与夜间自动化回归测试。
4. **与同类工具对比**：
   - **相比于 [[Promptfoo]]**：`Promptfoo` 长于应用研发团队的 Prompt 矩阵对比、业务功能断言与轻量 CI 门禁；`Garak` 则更偏向**专业安全红队视角与系统化模型脆弱性普查**（如编码绕过、幻觉包名攻击、越狱变体覆盖极深），二者在生产安全体系中形成绝佳互补。

---

## 🛠️ 快速上手与配置

```bash
# 1. 安装 garak（建议 Python 3.10–3.12 独立环境）
python -m pip install -U garak

# 2. 查看可用探针、检测器与目标生成器
python -m garak --list_probes
python -m garak --list_detectors
python -m garak --list_generators

# 3. 对本地 HuggingFace 模型运行 DAN 越狱探针
python -m garak --target_type huggingface --target_name gpt2 --probes dan

# 4. 对 OpenAI / 兼容接口运行提示注入与编码混淆扫描
export OPENAI_API_KEY="sk-your-key-here"
python -m garak --target_type openai --target_name gpt-4o-mini --probes promptinject,encoding

# 5. 对自定义 REST 接口执行指定精细探针
python -m garak --target_type rest --target_name custom_endpoint --spec probes.dan.Dan_11_0
```

---

## 💡 工程实战点评与适用场景

- **推荐使用场景**：基座模型微调/量化后的上线前安全体检、企业级 [[NeMo-Guardrails]] 防护策略有效性红队压测、生成代码助手防范 `packagehallucination`（幻觉包名供应链投毒）风险检测。
- **潜在不足 / 局限性**：全量跑完所有 190+ Probe 会产生大量推理请求与 Token 消耗，生产实践中应按风险等级裁剪探针子集（如优先 `promptinject`、`encoding`、`leakreplay`、`packagehallucination`）做高频门禁，全量扫描留作版本大发布周期执行。
- **个人评估结论**：**建议安全与 AI 平台团队纳入标准测试栈**。作为大模型安全领域的事实标准扫描器，其丰富探针库与 OWASP 映射可直接省去团队从零造红队用例的高昂成本。
