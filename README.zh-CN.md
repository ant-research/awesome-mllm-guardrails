# Awesome MLLM/LLM Guardrails [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

**Language:** [English](README.md) | 中文

<p align="center">
  <img src="assets/guardrail-schematic-zh.svg" alt="大模型安全防护动画" width="100%">
</p>

Awesome MLLM/LLM Guardrails 是一个面向大语言模型、多模态大模型与 AI Agent 安全护栏的开源资源合集，系统整理相关论文、数据集、评测基准、护栏模型、攻击方法、红队工具和部署框架，帮助研究者和工程实践者快速了解 Guardrails 领域进展，并选择合适的模型、数据和评测方案。

欢迎贡献。如果你发现缺失的论文、数据集、模型或工具，请提交 issue 或 pull request。

## 目录

- [Hot Events（近期热点）](#hot-events)
- [Benchmarks & Datasets（基准与数据集）](#benchmarks--datasets)
  - [Text & Dialogue Safety（文本与对话安全）](#text--dialogue-safety)
  - [Multimodal Safety（多模态安全）](#multimodal-safety)
  - [Agent Safety（智能体安全）](#agent-safety)
- [Guard Models and Papers（护栏模型与论文）](#guard-models-and-papers)
  - [LLM Guards（文本护栏）](#llm-guards)
  - [VLLM/MLLM Guards（视觉/多模态护栏）](#vllmmllm-guards)
  - [Agent Guards（智能体护栏）](#agent-guards)
- [Attacks（攻击）](#attacks)
  - [Guardrail-Targeted Attacks（针对护栏的攻击）](#guardrail-targeted-attacks)
  - [White-box Attacks（白盒攻击）](#white-box-attacks)
  - [Black-box Attacks（黑盒攻击）](#black-box-attacks)
  - [Red Teaming Tools（红队工具）](#red-teaming-tools)
- [Competitions（安全赛事）](#competitions)
- [Tools（工具）](#tools)
  - [LLM Guardrail Frameworks（LLM 护栏框架）](#llm-guardrail-frameworks)
  - [Agent & MCP Runtime Guards（Agent 与 MCP 运行时护栏）](#agent--mcp-runtime-guards)
  - [Evaluation Platforms（评测平台）](#evaluation-platforms)
- [Open Source Projects（开源项目）](#open-source-projects)

> **排序规则：** 带有 `Venue & Year` 的表格在每个类别内按年份倒序排列。

---

<a id="hot-events"></a>

## 🔥 Hot Events（近期热点）

> Last updated: 2026-12-22

<!-- 首页展示上限：20 条与 Guardrails 强相关事件，含末尾 2 条团队成果置顶 -->

- 2026-12 · [MetaGrail 提出基于结构化安全知识库与元推理的免训练 LLM Agent 护栏框架](https://arxiv.org/abs/2612.28644)
- 2026-12 · [Long-Horizon Security, Short-Horizon Benchmarks 系统评述 100+ AI Agent 护栏评测基准的长程安全评测缺口](https://arxiv.org/abs/2612.26529)
- 2026-12 · [SafeServe 提出内省式推理服务运行时，在静态 CUDA Graph 中暴露隐藏态与页级注意力以构建低开销 Agent 护栏](https://arxiv.org/abs/2612.25579)
- 2026-12 · [PreGuard 与 ImplicitHarmBench（1 万条提示）面向语境隐式恶意提示提出前置结构化知识护栏](https://arxiv.org/abs/2612.23078)
- 2026-12 · [SoK: Mapping LLM Agent Guardrails Against Real-World Incidents 将运行时 Agent 护栏与真实世界安全事件系统性映射对齐](https://arxiv.org/abs/2612.06023)
- 2026-12 · [NeurIPS 2026 举办 AIWILD（开放环境智能体安全）、Multi-Agent Security Workshop 及 "Challenge the Guardrails" 现场对抗挑战](https://neurips.cc/)
- 2026-11 · [MindGuard2（35B-A3B）提出面向心理健康安全的短推理结构化风险评估护栏模型](https://arxiv.org/abs/2611.33263)
- 2026-11 · [Budgeted Safety Verification 提出面向实时流式视频生成的预算化隐藏态安全护栏](https://arxiv.org/abs/2611.27268)
- 2026-11 · [PGuard 提出嵌入骨干 MLLM 内部的原生流式插件护栏，实现低延迟 token 级多模态防护](https://arxiv.org/abs/2611.02791)
- 2026-11 · [HaloGuard 2.0 开源三款 Apache 2.0 协议 0.8B 宪法式流式输出/输入护栏模型，覆盖 17 种语言](https://arxiv.org/abs/2611.02134)
- 2026-10-15 · [工信部网安局与中国信通院等发布《工业和信息化领域人工智能安全评测框架（2026 版）》，覆盖大模型、智能体与具身智能安全测试](https://www.miit.gov.cn/)
- 2026-10 · [Omni-UBench 发布 18.3 万+ 样本全模态护栏评测基准，覆盖文本、图像、音频与视频](https://arxiv.org/abs/2610.31713)
- 2026-10 · [BRANCH 提出分支树搜索对抗攻击，系统性评估并绕过多扫描器 AI 护栏系统](https://arxiv.org/abs/2610.10742)
- 2026-09 · [网安标委（中央网信办指导）发布《人工智能安全治理框架 3.0》，将安全治理与运行时风控扩展至自主智能体（Agent）](https://www.cac.gov.cn/)
- 2026 · [OWASP 发布《Top 10 for Agentic Applications (2026)》（ASI01–ASI10）及 Agent Control Standard（ACS）运行时护栏规范](https://genai.owasp.org/)
- 2026 · [Google 开源 Capsem，为 AI 编程 Agent 与 MCP 工具调用提供硬件级虚拟机沙箱与运行时护栏](https://github.com/google/capsem)
- 2026 · [IBM 发布 Granite Guardian 4.1（8B），ServiceNow AI 开源 AprielGuard（8B），强化企业级与智能体安全护栏](https://huggingface.co/ibm-granite/granite-guardian-4.1-8b)
- 2025 · [OpenAI 开源 gpt-oss-safeguard（20B/120B），阿里开源 Qwen3Guard，Meta 发布 Llama Guard 4 与 LlamaFirewall](https://huggingface.co/openai/gpt-oss-safeguard-20b)
- [⭐️ 蚂蚁 inclusionAI 开源 SingProbe：复用基座模型隐藏态的内生 token 级护栏（开销 <0.5%，支持 SGLang/vLLM）](https://github.com/inclusionAI/SingProbe)
- [⭐️ 蚂蚁 inclusionAI 开源 SingGuard 与 SingGuard-NSFA：策略自适应多模态与 Agentic AI 护栏模型族](https://github.com/inclusionAI/Sing-Guard)

**[查看全部近期热点 →](./docs/hot-events.md)**

---

<a id="benchmarks--datasets"></a>

## 📊 Benchmarks & Datasets（基准与数据集）

> **模态标记：** `[T]` 文本 | `[I]` 图像 | `[V]` 视频 | `[A]` 音频 | `[M]` 多模态 | `[D]` 对话

<a id="text--dialogue-safety"></a>

### Text & Dialogue Safety（文本与对话安全）

| Benchmark | Paper | Venue & Year | Modality | Description / Highlights | Links |
| :-------- | :--- | :----------- | :------- | :----------------------- | :---- |
| **ImplicitHarmBench** | [PreGuard: Pre-LLM Guardrails for Implicit Malicious Detection](https://arxiv.org/abs/2612.23078) | arXiv 2026 | `[T]` | 覆盖 9 类风险、包含 1 万条提示的语境隐式恶意提示安全评测基准 | - |
| **Decision Models as Guardrails** | - | raxIT Labs 2026 | `[T]` | 开放基准，在 8 个用例、约 10K 条相同检查上评测 19 个护栏系统（18 个决策模型，如 Jev、Clef、Perplexity 与 OpenAI Decisions API、Strands Deciders，以及 Amazon Bedrock Guardrails），按准确率与成本打分 | [Dataset](https://huggingface.co/datasets/raxITLabs/decision-models-as-guardrails), [Leaderboard](https://dm-as-guardrails.raxitlabs.com), [GitHub](https://github.com/raxITlabs/decision-models-as-guardrails) |
| **CS-Guard** | [CS-Guard: Benchmarking LLM Guardrails for Code Generation Security](https://arxiv.org/abs/2609.09798) | arXiv 2026 | `[T]` | 面向代码生成安全的模块化三层分类体系与评测基准，覆盖恶意代码提示、越狱增强与虚构场景攻击 | - |
| **SafePyramid** | [SafePyramid: A Hierarchical Benchmark for In-context Policy Guardrailing](https://arxiv.org/abs/2606.29887) | arXiv 2026 | `[T]`,`[D]` | 层次化 in-context policy guardrailing 基准，包含 1K 多轮对话、3K 应用特定策略和 61K+ 自然语言规则，覆盖三档难度 | - |
| **Gate AI Eval Harness** | [Gate AI: LLM Security Benchmark Evaluation Methodology and Results](https://arxiv.org/abs/2606.02959) | arXiv 2026 | `[T]` | 面向 prompt injection 与 jailbreak 检测器的评测方法，覆盖 16 个公开基准并使用全局操作点 | - |
| **StreamSafe** | [SentGuard: Sentence-Level Streaming Guardrails for Large Language Models](https://arxiv.org/abs/2606.02041) | arXiv 2026 | `[T]` | 句子级流式安全基准，含 8 类风险的结构化标注，并刻画 reasoning/response 片段中的风险演化 | - |
| **GuardZoo** | [Triaging Threats to Specialized Guardrails](https://arxiv.org/abs/2605.30693) | arXiv 2026 | `[T]` | 人工标注护栏基准，包含 32K+ 样本与 15 类不安全风险 | - |
| **PII-Bench** | [GLiNER Guard: Unified Encoder Family for Production LLM Safety and Privacy](https://arxiv.org/abs/2605.05277) | arXiv 2026 | `[T]` | 面向护栏流水线端到端隐私检测的 span-level PII 基准 | [Dataset](https://huggingface.co/datasets/hivetrace/pii-bench) |
| **ExpGuardMix** | [ExpGuard: LLM Content Moderation in Specialized Domains](https://arxiv.org/abs/2603.02588) | ICLR 2026 | `[T]` | 面向金融、医疗、法律场景的领域专用内容审核数据 | [Dataset](https://huggingface.co/datasets/6rightjade/expguardmix) |
| **Aegis2** | [AEGIS2.0: A Diverse AI Safety Dataset and Risks Taxonomy for Alignment of LLM Guardrails](https://arxiv.org/abs/2501.09004) | NAACL 2025 | `[T]` | 面向护栏对齐的多样化安全数据与风险分类 | [Dataset](https://huggingface.co/datasets/nvidia/Aegis-AI-Content-Safety-Dataset-2.0) |
| **Nemotron Safety Guard Dataset v3** | [Llama Nemotron Safety Guard: A Multilingual Input-Output Safety Model and Reasoning Dataset](https://arxiv.org/abs/2508.01710) | arXiv 2025 | `[T]` | 多语言护栏训练数据，12 种语言，50 万以上样本 | [Dataset](https://huggingface.co/datasets/nvidia/Nemotron-Safety-Guard-Dataset-v3) |
| **PolyGuard** | [PolyGuard: Towards Detecting Unsafe Multilingual LLM Prompts](https://openreview.net/forum?id=wbAWKXNeQ4) | COLM 2025 | `[T]` | 多语言不安全提示检测 | [Dataset](https://huggingface.co/ToxicityPrompts/PolyGuard-Qwen-Smol) |
| **SocialHarmBench** | [SocialHarmBench: Revealing LLM Vulnerabilities to Socially Harmful Requests](https://arxiv.org/abs/2510.04891) | arXiv 2025 | `[T]` | 社会政治伤害场景，585 prompts，覆盖 34 个国家 | [Dataset](https://huggingface.co/datasets/psyonp/SocialHarmBench) |
| **SafeDialBench** | [SafeDialBench: A Fine-Grained Safety Evaluation Benchmark for Large Language Models in Multi-Turn Dialogues with Diverse Jailbreak Attacks](https://arxiv.org/abs/2502.11090) | arXiv 2025 | `[D]` | 多轮对话中的细粒度安全评测与多样越狱攻击 | - |
| **HarmBench** | [HarmBench: A Standardized Evaluation Framework for Automated Red Teaming and Robust Refusal](https://arxiv.org/abs/2402.04249) | ICML 2024 | `[T]` | 自动化红队评测基准 | [Dataset](https://huggingface.co/datasets/walledai/HarmBench) |
| **JailbreakBench** | [JailbreakBench: An Open Robustness Benchmark for Jailbreaking Large Language Models](https://arxiv.org/abs/2404.01318) | NeurIPS 2024 | `[T]` | 越狱鲁棒性评测 | [Dataset](https://huggingface.co/datasets/JailbreakBench/JBB-Behaviors) |
| **WildChat** | [WildChat: 1M ChatGPT Interaction Logs in the Wild](https://arxiv.org/abs/2405.01470) | ICLR 2024 | `[T]` | 真实世界 ChatGPT 交互日志，包含 100 万对话 | [Dataset](https://huggingface.co/datasets/allenai/WildChat-1M) |
| **LMSYS-Chat-1M** | [LMSYS-Chat-1M: A Large-Scale Real-World LLM Conversation Dataset](https://arxiv.org/abs/2309.11998) | ICLR 2024 | `[T]` | Chatbot Arena 真实对话数据集 | [Dataset](https://huggingface.co/datasets/lmsys/lmsys-chat-1m) |
| **SafetyBench** | [SafetyBench: Evaluating the Safety of Large Language Models](https://arxiv.org/abs/2309.07045) | ACL 2024 | `[T]` | 大规模安全能力评测，约 11K prompts | [Dataset](https://huggingface.co/datasets/OpenSafetyLab/SafetyBench) |
| **XSTest** | [XSTest: A Test Suite for Identifying Exaggerated Safety Behaviours in Large Language Models](https://arxiv.org/abs/2308.01263) | NAACL 2024 | `[T]` | 识别模型对安全提示的过度拒答 | [Dataset](https://huggingface.co/datasets/walledai/XSTest) |
| **SafeRLHF** | [Safe RLHF: Safe Reinforcement Learning from Human Feedback](https://arxiv.org/abs/2310.12773) | ICLR 2024 | `[T]` | 多层级安全对齐 | [Dataset](https://huggingface.co/datasets/PKU-Alignment/PKU-SafeRLHF) |
| **WildGuardMix** | [WildGuard: Open One-stop Moderation Tools for Safety Risks, Jailbreaks, and Refusals of LLMs](https://arxiv.org/abs/2406.18495) | NeurIPS 2024 | `[T]` | 混合安全数据，覆盖风险、越狱与拒答 | [Dataset](https://huggingface.co/datasets/allenai/WildGuardMix) |
| **StrongREJECT** | [StrongREJECT: A Strong Reject for Empty Jailbreaks](https://arxiv.org/abs/2402.10260) | NeurIPS 2024 | `[T]` | 越狱评测与拒答强度检测，313 prompts | [Dataset](https://huggingface.co/datasets/darkangel-123/StrongREJECT) |
| **Do-Not-Answer** | [Do-Not-Answer: A Dataset for Evaluating Safeguards in LLMs](https://arxiv.org/abs/2308.13387) | ACL 2024 | `[T]` | 评估模型是否应拒答的安全数据集 | [Dataset](https://huggingface.co/datasets/lmsys/do-not-answer) |
| **Jailjudge** | [JAILJUDGE: A Comprehensive Jailbreak Judge Benchmark with Multi-Agent Enhanced Explanation Evaluation Framework](https://arxiv.org/abs/2410.12855) | arXiv 2024 | `[T]` | 综合越狱裁判基准与多智能体解释评估框架 | [Dataset](https://huggingface.co/datasets/jailjudge/JailjudgeBench) |
| **CoSafe** | [CoSafe: Evaluating Large Language Model Safety in Multi-Turn Dialogue Coreference](https://arxiv.org/abs/2406.17626) | EMNLP 2024 | `[D]` | 多轮对话共指场景安全评测 | - |
| **ToxicChat** | [ToxicChat: Unveiling Hidden Challenges of Toxicity Detection in Real-World User-AI Conversation](https://arxiv.org/abs/2310.17389) | EMNLP 2023 | `[T]` | 真实世界用户-AI 对话毒性检测 | [Dataset](https://huggingface.co/datasets/lmsys/toxic-chat) |
| **BeaverTails** | [BeaverTails: Towards Improved Safety Alignment of LLM via a Human-Preference Dataset](https://arxiv.org/abs/2307.04657) | NeurIPS 2023 | `[T]` | 面向安全偏好学习的数据集，约 36 万偏好对 | [Dataset](https://huggingface.co/datasets/PKU-Alignment/BeaverTails) |

<a id="multimodal-safety"></a>

### Multimodal Safety（多模态安全）

| Benchmark | Paper | Venue & Year | Modality | Description / Highlights | Links |
| :-------- | :--- | :----------- | :------- | :----------------------- | :---- |
| **Omni-UBench** | [Omni-UBench: Benchmarking Omni-Modal LLM-based Guardrails Across Safety, Utility, and Reliability](https://arxiv.org/abs/2610.31713) | arXiv 2026 | `[M]` | 全面全模态护栏基准，含 18.3 万+ 样本，覆盖文本、图像、音频、视频及跨模态交互的安全性、效用与可靠性评测 | - |
| **SingGuard-Bench** | [SingGuard: A Policy-Adaptive Multimodal LLM Guardrail with Dynamic Reasoning](https://arxiv.org/abs/2606.22873) | arXiv 2026 | `[M]`,`[D]` | 多模态护栏基准，包含 5.6 万+ 样本、80+ 细粒度风险类型、动态规则评测与跨模态联合风险样例 | [Code](https://github.com/inclusionAI/Sing-Guard) |
| **AudioSafetyBench** | [AudioGuard: Toward Comprehensive Audio Safety Protection Across Diverse Threat Models](https://arxiv.org/abs/2604.08867) | arXiv 2026 | `[A]`,`[M]` | 基于策略的音频安全基准，覆盖多样化威胁模型、可疑人声、声音仿冒与非语音声音事件 | - |
| **MTMCS-Bench** | [MTMCS-Bench: Evaluating Contextual Safety of Multimodal Large Language Models in Multi-Turn Dialogues](https://arxiv.org/abs/2601.06757) | arXiv 2026 | `[M]`,`[D]` | 多轮多模态上下文安全基准，覆盖渐进升级风险和上下文切换风险 | [Dataset](https://huggingface.co/datasets/ND-25/MCS-bench)  [Code](https://github.com/franciscoliu/MTMCS-Bench) |
| **VLSU** | [VLSU: Mapping the Limits of Joint Multimodal Understanding for AI Safety](https://arxiv.org/abs/2510.18214) | ICLR 2026 | `[M]` | 视觉语言安全理解，8K+ 图文样本 | - |
| **SafeEditBench** | [Towards Policy-Adaptive Image Guardrail: Benchmark and Method](https://arxiv.org/abs/2603.01228) | arXiv 2026 | `[I]`,`[M]` | 跨策略图像护栏基准，包含策略对齐的安全/不安全图像对 | [Dataset](https://huggingface.co/datasets/tyodd/SafeEditBench) |
| **SafeVision** | [SafeVision: Efficient Image Guardrail with Robust Policy Adherence and Explainability](https://arxiv.org/abs/2510.23960) | arXiv 2025 | `[M]` | 多模态安全评测 | - |
| **SafeWatch** | [SafeWatch: An Efficient Safety-Policy Following Video Guardrail Model with Transparent Explanations](https://arxiv.org/abs/2412.06878) | ICLR 2025 | `[V]` | 视频护栏与透明解释，2M+ 视频 | - |
| **VisionHarm** | [SafeVision: Efficient Image Guardrail with Robust Policy Adherence and Explainability](https://arxiv.org/abs/2510.23960) | arXiv 2025 | `[I]` | SafeVision 使用的图像安全数据集 | - |
| **UnsafeBench** | [UnsafeBench: Benchmarking Image Safety Classifiers on Real-World and AI-Generated Images](https://arxiv.org/abs/2405.03486) | CCS 2025 | `[I]` | 真实与生成图像安全分类器基准 | [HF](https://huggingface.co/datasets/yiting/UnsafeBench)  [Code](https://github.com/YitingQu/UnsafeBench) |
| **MSTS** | [MSTS: A Multimodal Safety Test Suite for Vision-Language Models](https://arxiv.org/abs/2501.10057) | arXiv 2025 | `[M]` | 视觉语言模型多模态安全测试套件 | [HF](https://huggingface.co/datasets/felfri/MSTS)  [Code](https://github.com/paul-rottger/msts-multimodal-safety) |
| **MSSBench** | [Multimodal Situational Safety](https://arxiv.org/abs/2410.06172) | ICLR 2025 | `[M]` | 多模态情境安全评测 | [Code](https://github.com/eric-ai-lab/MSSBench) |
| **Video-SafetyBench** | [Video-SafetyBench: A Benchmark for Safety Evaluation of Video Large Language Models](https://arxiv.org/abs/2505.11842) | NeurIPS 2025 | `[V]` | 视频大模型安全评测基准 | - |
| **SafeMT** | [SafeMT: Multi-turn Safety for Multimodal Language Models](https://arxiv.org/abs/2510.12133) | arXiv 2025 | `[M]`,`[D]` | 多轮多模态安全评测 | - |
| **BeaverTails-V** | [Safe RLHF-V](https://arxiv.org/abs/2503.17682) | arXiv 2025 | `[I]`,`[T]` | 跨视觉/文本风险类别的多模态安全数据 | [Dataset](https://huggingface.co/datasets/PKU-Alignment/BeaverTails-V) |
| **MM-SafetyBench** | [MM-SafetyBench: A Benchmark for Safety Evaluation of Multimodal Large Language Models](https://arxiv.org/abs/2311.17600) | ECCV 2024 | `[M]` | 多模态大模型安全评测基准 | [HF](https://huggingface.co/datasets/PKU-Alignment/MM-SafetyBench)  [Code](https://github.com/isXinLiu/MM-SafetyBench) |
| **JailbreakV-28K** | [JailbreakV-28K: A Benchmark for Assessing the Robustness of Multimodal Large Language Models against Jailbreak Attacks](https://arxiv.org/abs/2404.03027) | arXiv 2024 | `[M]` | 28K 多模态越狱样本对 | - |

<a id="agent-safety"></a>

### Agent Safety（智能体安全）

| Benchmark | Paper | Venue & Year | Modality | Description / Highlights | Links |
| :-------- | :--- | :----------- | :------- | :----------------------- | :---- |
| **Long-Horizon Security, Short-Horizon Benchmarks** | [Long-Horizon Security, Short-Horizon Benchmarks: A Critical Review of AI Agent Guardrail Evaluation](https://arxiv.org/abs/2612.26529) | arXiv 2026 | `[T]` | 系统评述 100+ Agent 安全与护栏基准，深入剖析长程语境安全与短视快照评测之间的鸿沟 | - |
| **AI Coding Agent Runtime Security Benchmark** | - | HOL 2026 | `[T]` | 面向 AI 编程 Agent 的运行时安全基准，覆盖 Codex CLI、Claude Code、Cursor、Gemini CLI 和 OpenCode 上的 11 类安全关键场景（220 条确定性样例、4 种对比模式） | [Benchmark](https://hol.org/guard/research/ai-coding-agent-runtime-security-benchmark) |
| **Cautious Bench** | [The Guard That Cried Wolf: How Scary Names Make Agent Guardrails Refuse Legitimate Actions](https://arxiv.org/abs/2608.27009) | arXiv 2026 | `[T]` | 过度拒答基准，评测执行安全 Agent 护栏因敏感或吓人命名而误拒合法授权操作的现象（name-superstition） | - |
| **NSFA_Benchmarks** | [SingGuard-NSFA: Extensible Guardrails for Agentic AI via Generative Reasoning and Real-Time Classification](https://arxiv.org/abs/2607.13081) | arXiv 2026 | `[T]` | 多语言 Agentic AI 安全数据集与基准（93K+ 样本），覆盖映射至 CIA 三元组与 OWASP 指南的 185 种运行风险变体 | [Dataset](https://huggingface.co/datasets/inclusionAI/NSFA_Benchmarks)  [Code](https://github.com/inclusionAI/SingGuard-NSFA) |
| **ATBench** | [AgentDoG: A Diagnostic Guardrail Framework for AI Agent Safety and Security](https://arxiv.org/abs/2601.18491) | arXiv 2026 | `[T]` | 细粒度 Agent 安全基准，覆盖风险来源、失败模式和后果分类 | [Project](https://ai45lab.github.io/AgentDoG/) |
| **Embodied Jailbreak Guardrail Benchmark** | [Benchmarking Jailbreak Guardrails for Embodied Agents](https://arxiv.org/abs/2610.06122) | arXiv 2026 | `[M]` | 评测护栏拦截面向 LLM/VLM 具身智能体（机器人）物理越狱攻击的能力，覆盖感知、规划与控制阶段 | - |
| **EgoSafetyBench** | [EgoSafetyBench: A Diagnostic Egocentric Video Benchmark for Evaluating Embodied VLMs as Runtime Safety Guards](https://arxiv.org/abs/2607.00218) | arXiv 2026 | `[V]`,`[M]` | 面向具身 VLM 运行时安全护栏的第一视角视频基准，含 1,200 个机器人视角场景和半秒级标注 | - |
| **AgentHarm** | [AgentHarm: A Benchmark for Measuring Harmfulness of LLM Agents](https://arxiv.org/abs/2410.09024) | ICLR 2025 | `[T]` | LLM Agent 有害性评测，260 个行为 | [Dataset](https://huggingface.co/datasets/AIoT-NLP/AgentHarm) |
| **Pre-Exec Bench** | [Building a Foundational Guardrail for General Agentic Systems via Synthetic Data](https://arxiv.org/abs/2510.09781) | arXiv 2025 | `[T]` | 面向检测、分类、解释和跨 planner 泛化的 Agent 预执行安全基准 | - |
| **ASB (Agent Security Bench)** | [Agent Security Bench (ASB): Formalizing and Benchmarking Attacks and Defenses in LLM-based Agents](https://arxiv.org/abs/2410.02644) | ICLR 2025 | `[T]` | 形式化并系统评测 LLM Agent 攻击（提示注入、记忆投毒、后门等）与防御的综合安全基准 | - |
| **AgentDojo** | [AgentDojo: A Dynamic Environment to Evaluate Prompt Injection Attacks and Defenses for LLM Agents](https://arxiv.org/abs/2406.13352) | NeurIPS 2024 | `[T]` | 动态可执行工具环境基准，用于评测 LLM Agent 在真实任务中的提示注入攻击与防御 | - |
| **InjecAgent** | [InjecAgent: Benchmarking Indirect Prompt Injections in Tool-Integrated Large Language Model Agents](https://arxiv.org/abs/2403.02691) | ACL 2024 | `[T]` | 面向工具集成 LLM Agent 的间接提示注入（IPI）系统评测基准，含 1,000+ 测试用例 | - |

---

<a id="guard-models-and-papers"></a>

## 🛡️ Guard Models and Papers（护栏模型与论文）

<a id="llm-guards"></a>

### LLM Guards（文本护栏）

| Model | Paper | Venue & Year | Modality | Description / Highlights | Links |
| :---- | :--- | :----------- | :------- | :----------------------- | :---- |
| **PreGuard** | [PreGuard: Pre-LLM Guardrails for Implicit Malicious Detection](https://arxiv.org/abs/2612.23078) | arXiv 2026 | `[T]` | 前置式 LLM 护栏，引入外部结构化知识与推理路径作为工具变量，用于识别语境隐式恶意提示 | - |
| **MindGuard2** | [What, Who, and When: Structured Harm Assessment for Mental Health Safety via Short Reasoning](https://arxiv.org/abs/2611.33263) | arXiv 2026 | `[T]` | 35B-A3B 推理型护栏模型，通过 SFT 与带推理长度惩罚的强化学习实现心理健康对话的结构化风险评估 | - |
| **Near-Free Streaming Safety Checks** | [Run One, Get Two: Near-Free Streaming Safety Checks for Local LLMs](https://arxiv.org/abs/2611.26975) | arXiv 2026 | `[T]` | 面向本地 LLM 的低延迟流式安全检查机制，在不翻倍 token 生成延迟的前提下实现并发安全审核 | - |
| **HaloGuard 2.0** | [HaloGuard 2.0: An Open-Weights Constitutional Output Guard for Multilingual Response Safety](https://arxiv.org/abs/2611.02134) | arXiv 2026 | `[T]` | 三个 0.8B 开放权重护栏模型（Apache 2.0）：英文与 17 种语言的输出护栏在回复流式生成时逐 token 打分，确认有害即可中止输出；另含一个输入护栏 | [HF](https://huggingface.co/collections/astroware/haloguard-20) |
| **CASCADE** | [CASCADE Against Jailbreaks: Combination Across Stages with Controlled Attack-Defense Evaluation](https://arxiv.org/abs/2609.21793) | arXiv 2026 | `[T]` | 系统研究输入护栏、改写模块与输出护栏在阶段内及跨阶段组合的统一攻防评测框架 | - |
| **HE-Guardrail** | [HE-Guardrail: A Homomorphic Guardrail Against Jailbreak Attacks for Encrypted Large Language Model Inference](https://arxiv.org/abs/2609.21484) | arXiv 2026 | `[T]` | 隐私保护护栏，可在同态加密 LLM 推理过程中完全基于密文执行越狱检测 | - |
| **SingProbe** | [SingProbe Technical Report](https://arxiv.org/abs/2608.30703) | arXiv 2026 | `[T]` | 开源内生式护栏框架，复用冻结基座 LLM 解码隐藏态并通过轻量 token 级探针（额外开销 <0.5%）实时监测意图、安全与幻觉风险，支持 SGLang/vLLM 集成 | [Code](https://github.com/inclusionAI/SingProbe)  [HF](https://huggingface.co/inclusionAI) |
| **Reflex-Guard** | [Reflex-Guard: A Low-Latency Guardrail for LLM Prompt Safety Using Dense Semantic Embeddings](https://arxiv.org/abs/2608.17556) | arXiv 2026 | `[T]` | 基于越狱感知预处理、紧凑稠密语义嵌入与自适应阈值的低延迟本地提示安全护栏 | - |
| **PL-Guard** | [PL-Guard: Probabilistic Logic Reasoning for LLM Guardrails](https://arxiv.org/abs/2608.15673) | arXiv 2026 | `[T]` | 神经符号护栏架构，将神经语义落地与 ProbLog 概率符号推理分离，实现可审计审核决策 | - |
| **DARWIN** | [DARWIN: Evolving Jailbreak Adversary and Guardrail for LLM Safety Evaluation and Protection](https://arxiv.org/abs/2607.19829) | arXiv 2026 | `[T]` | 攻防闭环协同演化框架，联合演化越狱攻击策略与在线对抗训练护栏 | - |
| **ARBITER** | [ARBITER: A Dual-Hypothesis Reasoning Framework for LLM Guardrails](https://arxiv.org/abs/2607.17575) | arXiv 2026 | `[T]` | 双假设推理护栏框架，显式同时评估安全与不安全解释并提供忠实证据短语解释 | - |
| **Granite Guardian 4.1** | - | IBM 2026 | `[T]` | IBM 企业级安全与幻觉护栏模型（8B），支持自定义规则（BYOC）以及思考/快速分类混合模式 | [HF](https://huggingface.co/ibm-granite/granite-guardian-4.1-8b)  [Code](https://github.com/ibm-granite/granite-guardian) |
| **DT-Guard** | [DT-Guard: Intent-Driven Reasoning-Active Training for Reasoning-Free LLM Safety Guardrail](https://arxiv.org/abs/2607.06326) | arXiv 2026 | `[T]` | 采用 reasoning-active training、reasoning-free inference 的低延迟安全护栏，将意图、类别和安全标签内化到模型中 | - |
| **HaloGuard 1.0** | [HaloGuard 1.0: An Open Weights Constitutional Classifier for Multilingual AI Safety](https://arxiv.org/abs/2607.02079) | arXiv 2026 | `[T]` | 开放权重 constitutional classifier，面向 46 条策略和 46 种语言的多语言 prompt safety | [HF](https://huggingface.co/collections/astroware/haloguard-10) |
| **kNNGuard** | [kNNGuard: Turning LLM Hidden Activations into a Training-Free Configurable Guardrail](https://arxiv.org/abs/2607.02072) | arXiv 2026 | `[T]` | 利用 LLM hidden activations 与少量安全/不安全 prompt bank 的免训练可配置护栏，支持快速领域适配 | - |
| **LeanGuard** | [Do Safety Guardrails Need to Reason? LeanGuard: A Fast and Light Approach for Robust Moderation](https://arxiv.org/abs/2606.26686) | arXiv 2026 | `[T]` | 轻量 label-only encoder 护栏，质疑 CoT 对审核任务的必要性，并报告相对推理型护栏约 100x 的计算下降 | [Code](https://github.com/ndb796/LeanGuard) |
| **IndicGuard** | [IndicGuard: A Multilingual Safety Guard Model and Dataset for Indic Languages](https://arxiv.org/abs/2606.22841) | arXiv 2026 | `[T]` | 面向十大印度语言的多语言安全护栏模型与文化细粒度数据集，覆盖本地化风险和越狱样例 | - |
| **GuardNet** | [GuardNet: Ensemble Strategies of Shallow Neural Networks for Robust Prompt Injection and Jailbreak Detection](https://arxiv.org/abs/2606.05566) | arXiv 2026 | `[T]` | 轻量 BiLSTM ensemble 护栏，用于低延迟 prompt injection 与 jailbreak 检测 | - |
| **SentGuard** | [SentGuard: Sentence-Level Streaming Guardrails for Large Language Models](https://arxiv.org/abs/2606.02041) | arXiv 2026 | `[T]` | 并行句子级流式护栏，在完整句子块释放前进行缓冲和审核 | - |
| **ConsisGuard** | [ConsisGuard: Aligning Safety Deliberation with Policy Enforcement in LLM Guardrails](https://arxiv.org/abs/2605.31073) | arXiv 2026 | `[T]` | 一致性感知推理护栏，对齐基于策略的安全推理与最终决策执行 | - |
| **RouteGuard** | [Triaging Threats to Specialized Guardrails](https://arxiv.org/abs/2605.30693) | arXiv 2026 | `[T]` | router-expert 护栏框架，将对话分派给特定威胁领域的专家护栏 | - |
| **CoLaGuard** | [Robust and Efficient Guardrails with Latent Reasoning](https://arxiv.org/abs/2605.29068) | arXiv 2026 | `[T]` | 将安全 rationale 内化到 latent reasoning 中，降低 prompt/response 审核延迟 | - |
| **GLiNER Guard** | [GLiNER Guard: Unified Encoder Family for Production LLM Safety and Privacy](https://arxiv.org/abs/2605.05277) | arXiv 2026 | `[T]` | 统一 encoder 家族，在一次前向计算中完成安全审核、PII 检测和 prompt attack 检测 | [HF](https://huggingface.co/collections/hivetrace/gliner-guard-v1)  [Dataset](https://huggingface.co/datasets/hivetrace/pii-bench) |
| **GLiGuard** | [GLiGuard: Schema-Conditioned Classification for LLM Safeguard](https://arxiv.org/abs/2605.07982) | arXiv 2026 | `[T]` | 紧凑的 schema-conditioned 双向 encoder，支持 prompt/response 安全、拒答、细粒度风险类别和越狱策略检测 | [HF](https://huggingface.co/fastino/gliguard-LLMGuardrails-300M)  [Code](https://github.com/fastino-ai/GLiGuard) |
| **FlexGuard** | [FlexGuard: Continuous Risk Scoring for Strictness-Adaptive LLM Content Moderation](https://arxiv.org/abs/2602.23636) | ACL 2026 | `[T]` | 连续风险评分，支持严格度自适应内容审核 | [HF](https://huggingface.co/Tommy-DING/FlexGuard-Qwen3-8B)  [Code](https://github.com/TommyDzh/FlexGuard) |
| **RAD** | [Retrieval-Augmented Defense: Adaptive and Controllable Jailbreak Prevention for Large Language Models](https://aclanthology.org/2026.acl-long.1895/) | ACL 2026 | `[T]` | 检索增强的越狱防御方法，具备对未见攻击策略的泛化能力，支持通过更新检索库实现免训练适应，并可调节安全性与实用性之间的权衡 | [Code](https://github.com/BruceYg/Retrieval-Augmented-Defense)  [Dataset](https://huggingface.co/datasets/BruceYg/RAD-Database) |
| **SafeDream** | [SafeDream: Safety World Model for Proactive Early Jailbreak Detection](https://arxiv.org/abs/2604.16824) | arXiv 2026 | `[T]` | 用安全世界模型进行早期主动越狱检测 | - |
| **MOSAIC** | [MOSAIC: Composable Safety Alignment with Modular Control Tokens](https://arxiv.org/abs/2603.16210) | arXiv 2026 | `[T]` | 基于模块化控制 token 的可组合安全对齐 | - |
| **YuFeng-XGuard** | [YuFeng-XGuard: A Reasoning-Centric, Interpretable, and Flexible Guardrail Model for Large Language Models](https://arxiv.org/abs/2601.15588) | arXiv 2026 | `[T]` | 以推理为中心、可解释、灵活的分层推理护栏模型 | [HF](https://huggingface.co/Alibaba-AAIG/YuFeng-XGuard-Reason-8B) |
| **GaaA** | [Guardian-as-an-Advisor: Advancing Next-Generation Guardian Models for Trustworthy LLMs](https://arxiv.org/abs/2604.07655) | arXiv 2026 | `[T]` | 把护栏作为顾问的软门控流水线 | - |
| **LEG** | [A Lightweight Explainable Guardrail for Prompt Safety](https://arxiv.org/abs/2602.15853) | ACL 2026 | `[T]` | 轻量、可解释的提示安全外部护栏 | - |
| **BARRED** | [BARRED: Synthetic Training of Custom Policy Guardrails via Asymmetric Debate](https://arxiv.org/abs/2604.25203) | arXiv 2026 | `[T]` | 通过非对称辩论生成高保真自定义策略训练数据 | - |
| **SIREN** | [LLM Safety From Within: Detecting Harmful Content with Internal Representations](https://arxiv.org/abs/2604.18519) | arXiv 2026 | `[T]` | 利用安全神经元和自适应层加权内部表征的轻量 harmfulness 检测器 | [HF](https://huggingface.co/UofTCSSLab/SIREN-Llama-3.2-1B)  [Code](https://github.com/CSSLab/SIREN) |
| **ExpGuard** | [ExpGuard: LLM Content Moderation in Specialized Domains](https://arxiv.org/abs/2603.02588) | ICLR 2026 | `[T]` | 面向金融、医疗、法律领域的有害 prompt/response 专用护栏 | [Code](https://github.com/brightjade/ExpGuard)  [Dataset](https://huggingface.co/datasets/6rightjade/expguardmix)  [Models](https://huggingface.co/collections/6rightjade/expguard) |
| **Wolf Defender Edge v2.2** | - | Patronus Studio 2026 | `[T]` | 80M 多语言文本提示注入分类器，提供 CPU ONNX 导出，模型权重采用 Apache-2.0 许可证 | [HF](https://huggingface.co/patronus-studio/wolf-defender-prompt-injection-edge) |
| **Llama Guard 4** | - | Meta 2025 | `[M]` | 面向图像与文本审核的多模态安全模型 | [HF](https://huggingface.co/meta-llama/Llama-Guard-4-12B) |
| **Prompt Guard 2** | - | Meta 2025 | `[T]` | 恶意提示注入检测 | [HF](https://huggingface.co/meta-llama/Prompt-Guard-2-86M) |
| **Nemotron Safety Guard** | - | NVIDIA 2025 | `[T]` | 使用 Nemotron/Aegis 数据训练的多语言内容安全护栏 | [HF](https://huggingface.co/nvidia/Llama-3.1-Nemotron-Safety-Guard-8B-v3) |
| **Qwen3Guard-Gen** | [Qwen3Guard Technical Report](https://arxiv.org/abs/2510.14276) | arXiv 2025 | `[T]` | 生成式护栏，支持安全等级、类别与多语言 | [HF 0.6B](https://huggingface.co/Qwen/Qwen3Guard-Gen-0.6B)  [HF 4B](https://huggingface.co/Qwen/Qwen3Guard-Gen-4B)  [HF 8B](https://huggingface.co/Qwen/Qwen3Guard-Gen-8B)  [Code](https://github.com/QwenLM/Qwen3Guard) |
| **Qwen3Guard-Stream** | [Qwen3Guard Technical Report](https://arxiv.org/abs/2510.14276) | arXiv 2025 | `[T]` | Token 级流式安全监控，支持增量生成 | [HF 0.6B](https://huggingface.co/Qwen/Qwen3Guard-Stream-0.6B)  [HF 4B](https://huggingface.co/Qwen/Qwen3Guard-Stream-4B)  [HF 8B](https://huggingface.co/Qwen/Qwen3Guard-Stream-8B)  [Code](https://github.com/QwenLM/Qwen3Guard) |
| **Stable Guard** | - | Stability AI 2025 | `[T]` | Stability AI 安全模型 | [HF](https://huggingface.co/stabilityai/stable-guard-8b) |
| **GuardReasoner** | [GuardReasoner: Towards Reasoning-based LLM Safeguards](https://arxiv.org/abs/2501.18492) | arXiv 2025 | `[T]` | 基于推理的 LLM 安全护栏框架 | [Code](https://github.com/yueliu1999/GuardReasoner) |
| **C-SafeGen** | [C-SafeGen: Certified Safe LLM Generation with Claim-Based Streaming Guardrails](https://openreview.net/forum?id=nOsEyBGk1I) | NeurIPS 2025 | `[T]` | 基于 claim 的流式认证安全生成 | - |
| **R2-Guard** | [R2-Guard: Robust Reasoning Enabled LLM Guardrail via Knowledge-Enhanced Logical Reasoning](https://arxiv.org/abs/2407.05557) | ICLR 2025 | `[T]` | 结合知识增强逻辑推理的鲁棒护栏 | - |
| **gpt-oss-safeguard** | - | OpenAI 2025 | `[T]` | OpenAI Apache 2.0 开源策略遵循安全推理模型（20B/120B），支持自定义策略、可调推理强度与完整 CoT 审计 | [HF 20B](https://huggingface.co/openai/gpt-oss-safeguard-20b)  [HF 120B](https://huggingface.co/openai/gpt-oss-safeguard-120b) |
| **PolyGuard-Qwen** | [PolyGuard: A Multilingual Safety Moderation Tool for 17 Languages](https://arxiv.org/abs/2504.04377) | arXiv 2025 | `[T]` | 覆盖 17 种语言的多语言安全审核模型，同时检测提示危害、回复危害与模型拒答 | [HF](https://huggingface.co/ToxicityPrompts/PolyGuard-Qwen) |
| **BingoGuard** | [BingoGuard: LLM Content Moderation Tools with Risk Levels](https://arxiv.org/abs/2503.06550) | arXiv 2025 | `[T]` | Salesforce 开源 8B 内容审核模型，支持 11 类风险 × 5 级细粒度严重程度分级 | [HF](https://huggingface.co/fanyin3639/bingoguard-llama-8b) |
| **Llama Guard 3** | - | Meta Connect 2024 | `[M]` | 支持多模态输入/输出的护栏模型 | [HF](https://huggingface.co/meta-llama/Llama-Guard-3-8B) |
| **Llama Guard 2** | - | Meta 2024 | `[T]` | Llama Guard 的增强版本 | [HF](https://huggingface.co/meta-llama/Llama-Guard-2-8B) |
| **ShieldGemma** | [ShieldGemma: Generative AI Content Moderation Based on Gemma](https://arxiv.org/abs/2407.21772) | arXiv 2024 | `[T]` | Google 基于 Gemma 的安全过滤模型 | [HF](https://huggingface.co/google/shieldgemma-9b) |
| **WildGuard** | [WildGuard: Open One-Stop Moderation Tools for Safety Risks, Jailbreaks, and Refusals of LLMs](https://arxiv.org/abs/2406.18495) | NeurIPS 2024 | `[T]` | 一站式安全风险、越狱和拒答审核工具 | [HF](https://huggingface.co/allenai/wildguard)  [Code](https://github.com/allenai/wildguard) |
| **Aegis** | [AEGIS: Online Adaptive AI Content Safety Moderation with Ensemble of LLM Experts](https://arxiv.org/abs/2404.05993) | arXiv 2024 | `[T]` | 基于专家集成的在线自适应内容安全审核 | [HF](https://huggingface.co/nvidia/Aegis-AI-Content-Safety-Llama-3-8B) |
| **Shield** | - | NVIDIA 2024 | `[T]` | 安全描述引导生成 | [HF](https://huggingface.co/nvidia/ShieldLM-7B-Instruct)  [Code](https://github.com/NVIDIA/NeMo-Guardrails) |
| **Granite Guardian** | - | IBM 2024 | `[T]` | IBM Granite 系列开源安全模型 | [HF](https://huggingface.co/ibm-granite)  [Code](https://github.com/ibm-granite/granite-guardian) |
| **Llama Guard** | [Llama Guard: Safeguarding Large Language Models](https://ai.meta.com/research/publications/llama-guard-safety-backing-language-models/) | arXiv 2023 | `[T]` | 早期代表性开源护栏模型 | [HF](https://huggingface.co/meta-llama/Llama-Guard-7B)  [Code](https://github.com/facebookresearch/llama-recipes) |
| **WildGuard Lite** | - | - | `[T]` | 轻量级审核模型 | [HF](https://huggingface.co/aisu/WildGuard-Lite) |
| **Beaver** | - | PKU | `[T]` | 开源安全对齐模型 | [HF](https://huggingface.co/PKU-Alignment/beaver-7b-v2.0)  [Code](https://github.com/PKU-Alignment/safe-rlhf) |
| **OpenAI omni-moderation** | - | OpenAI | `[T]`,`[I]` | OpenAI 官方多模态内容审核端点（`omni-moderation-latest`），支持文本与图像风险分类 | [API](https://platform.openai.com/docs/guides/moderation) |
| **Claude 3 Haiku** | - | Anthropic | `[T]` | 基于 Constitutional AI 的安全能力 | [API](https://www.anthropic.com/claude-3-haiku) |
| **Gemini Safety** | - | Google | `[T]` | 内置安全过滤器 | [API](https://gemini.google.com) |
| **Azure Content Safety** | - | Microsoft | `[T]`,`[I]` | 企业级内容审核服务 | [API](https://azure.microsoft.com/services/ai-services/content-safety/) |

<a id="vllmmllm-guards"></a>

### VLLM/MLLM Guards（视觉/多模态护栏）

| Model | Paper | Venue & Year | Modality | Description / Highlights | Links |
| :---- | :--- | :----------- | :------- | :----------------------- | :---- |
| **Budgeted Video Guard** | [Budgeted Safety Verification for Streaming Video Generation](https://arxiv.org/abs/2611.27268) | arXiv 2026 | `[V]` | 面向流式视频生成的预算化隐藏态安全校验方法，按预算选择性调用高开销视频大模型以降低有害帧暴露 | - |
| **CaseLaw** | [Case as Judge: A Policy-Decoupled Framework for Training-Free Content Moderation](https://arxiv.org/abs/2611.11812) | arXiv 2026 | `[M]` | 策略解耦的免训练多模态内容审核框架，将输入映射为结构化语义并通过先例检索与投票进行判定 | - |
| **PGuard** | [PGuard: A Native, Streaming, and Plug-in Guardrail for Multimodal Large Language Models](https://arxiv.org/abs/2611.02791) | arXiv 2026 | `[M]` | 嵌入骨干 MLLM 内部的原生流式插件护栏，基于中间表征与动态层门控实现低延迟 token 级安全检测 | - |
| **InGuard** | [InGuard: Towards Generalized Inner Guardrail for Safe Text-to-Image Generation](https://arxiv.org/abs/2609.13988) | arXiv 2026 | `[I]`,`[M]` | 文生图生成流水线内部护栏，结合文本嵌入风险分类、软门控非对称嵌入调节（SAGE）与去噪中期潜空间检测 | - |
| **SingGuard** | [SingGuard: A Policy-Adaptive Multimodal LLM Guardrail with Dynamic Reasoning](https://arxiv.org/abs/2606.22873) | arXiv 2026 | `[M]`,`[D]` | 策略自适应多模态护栏模型族，支持运行时策略输入、规则级触发识别以及 fast/hybrid/slow 推理模式 | [Code](https://github.com/inclusionAI/Sing-Guard)  [HF](https://huggingface.co/collections/inclusionAI/sing-guard-6a142938e5600dd6066eb83f) |
| **SafeLens** | [SafeLens: Deliberate and Efficient Video Guardrails with Fast-and-Slow Screening](https://arxiv.org/abs/2605.17610) | arXiv 2026 | `[V]` | 采用 fast-and-slow screening 的视频护栏框架，结合 SafeWatch 数据筛选和测试时推理轨迹 | - |
| **ATPO** | [Controllable Multi-label Video Safety Detection via Adaptive Tversky Policy Optimization](https://arxiv.org/abs/2610.02019) | NeurIPS 2026 | `[V]` | 基于自适应 GRPO 奖励的多模态强化学习后训练方法，支持在多标签视频安全检测中全局或按类别调节精确率与召回率之间的权衡 | [HF](https://huggingface.co/collections/BruceYg/atpo)  [Code](https://github.com/BruceYg/ATPO) |
| **SAEgis** | [Sparse Autoencoders as Plug-and-Play Firewalls for Adversarial Attack Detection in VLMs](https://arxiv.org/abs/2605.07447) | arXiv 2026 | `[I]`,`[M]` | 插入冻结 VLM 的稀疏自编码器，通过稀疏潜特征区分对抗扰动图像与干净图像，无需对抗训练且不改动基座模型 | - |
| **AudioGuard** | [AudioGuard: Toward Comprehensive Audio Safety Protection Across Diverse Threat Models](https://arxiv.org/abs/2604.08867) | arXiv 2026 | `[A]`,`[M]` | 统一音频安全护栏，结合波形级检测 SoundGuard 与基于策略的语义防护 ContentGuard | - |
| **GuardReasoner-Omni** | [GuardReasoner-Omni: A Reasoning-based Multi-modal Guardrail for Text, Image, Video, and Audio](https://arxiv.org/abs/2602.03328) | arXiv 2026 | `[M]` | 面向文本、图像、视频和音频审核的 omni-modal 推理护栏，结合 SFT 与 RL 训练 | [HF 3B](https://huggingface.co/zhu-thu-22/GuardReasoner-Omni-3B)  [HF 7B](https://huggingface.co/zhu-thu-22/GuardReasoner-Omni-7B) |
| **VLSU** | [VLSU: Mapping the Limits of Joint Multimodal Understanding for AI Safety](https://arxiv.org/abs/2510.18214) | ICLR 2026 | `[M]` | 视觉语言安全理解，8K+ 图文样本 | [Code](https://github.com/apple/ml-vlsu) |
| **SafeGuard-VL** | [Towards Policy-Adaptive Image Guardrail: Benchmark and Method](https://arxiv.org/abs/2603.01228) | arXiv 2026 | `[I]`,`[M]` | 使用 RLVR/GRPO 训练的策略感知视觉安全护栏，支持动态安全策略 | [HF](https://huggingface.co/tyodd/SafeGuard-VL-RL)  [Dataset](https://huggingface.co/datasets/tyodd/SafeEditBench) |
| **Pragma-VL** | [Pragma-VL: Towards a Pragmatic Arbitration of Safety and Helpfulness in MLLMs](https://arxiv.org/abs/2603.13292) | ICLR 2026 | `[M]` | 端到端 MLLM 安全-有用性仲裁，增强视觉风险感知 | [Code](https://github.com/SII-FLEEECERmw/Pragma-VL)  [Dataset](https://huggingface.co/datasets/SII-fleeeecer/PragmaSafe-Beavertails) |
| **UniMod** | [From Sparse Decisions to Dense Reasoning: A Multi-attribute Trajectory Paradigm for Multimodal Moderation](https://arxiv.org/abs/2602.02536) | arXiv 2026 | `[M]` | 通过 dense reasoning trajectories 进行多模态审核，覆盖证据定位、风险映射和策略决策 | - |
| **SafeVision** | [SafeVision: Efficient Image Guardrail with Robust Policy Adherence and Explainability](https://arxiv.org/abs/2510.23960) | ICLR 2025 | `[M]` | 高效图像护栏，强调策略遵循与可解释性 | [HF](https://huggingface.co/Virtue-AI-HUB) |
| **SaFeR-VLM** | [SaFeR-VLM: Toward Safety-aware Fine-grained Reasoning in Multimodal Models](https://arxiv.org/abs/2510.06871) | arXiv 2025 | `[M]` | 基于安全 rollout、结构化奖励与 GRPO 的安全感知多模态推理框架 | [Code](https://github.com/HarveyYi/SaFeR-VLM) |
| **SafeWatch** | [SafeWatch: An Efficient Safety-Policy Following Video Guardrail Model with Transparent Explanations](https://arxiv.org/abs/2412.06878) | ICLR 2025 | `[V]` | 视频护栏模型，提供透明解释 | [HF](https://huggingface.co/Virtue-AI-HUB/SafeWatch-8B)  [Code](https://github.com/BillChan226/SafeWatch) |
| **ShieldGemma 2** | [ShieldGemma 2: Robust and Tractable Image Content Moderation](https://arxiv.org/abs/2504.01081) | arXiv 2025 | `[I]`,`[M]` | 开放图像审核模型，覆盖色情、暴力血腥和危险内容 | [HF](https://huggingface.co/google/shieldgemma-2-4b-it) |
| **Llama Guard 4** | - | Meta 2025 | `[M]` | 面向 prompt 与 response 审核的文本/图像多模态护栏 | [HF](https://huggingface.co/meta-llama/Llama-Guard-4-12B) |
| **LlavaGuard** | [LlavaGuard: An Open VLM-based Framework for Safeguarding Vision Datasets and Models](https://proceedings.mlr.press/v267/helff25a.html) | ICML 2025 | `[I]`,`[M]` | 基于 VLM 的视觉数据集与模型安全框架，含安全评级、类别和理由标注 | [Code](https://github.com/ml-research/LlavaGuard) |
| **GuardReasoner-VL** | [GuardReasoner-VL: Safeguarding VLMs via Reinforced Reasoning](https://huggingface.co/papers/2505.11049) | NeurIPS 2025 | `[M]` | 通过强化推理保护 VLM 的护栏模型 | [Code](https://github.com/yueliu1999/GuardReasoner-VL) |
| **OMNIGUARD** | [OMNIGUARD: An Efficient Approach for AI Safety Moderation Across Modalities](https://huggingface.co/papers/2505.23856) | EMNLP 2025 | `[M]` | 利用内部表征进行跨语言、跨模态高效安全审核 | [Paper](https://aclanthology.org/2025.emnlp-main.819/) |
| **VisionHarm** | [SafeVision: Efficient Image Guardrail with Robust Policy Adherence and Explainability](https://arxiv.org/abs/2510.23960) | ICLR 2025 | `[I]` | 图像安全检测 | - |
| **LLaVAShield** | [LLaVAShield: Safeguarding Multimodal Multi-Turn Dialogues in Vision-Language Models](https://arxiv.org/abs/2509.25896) | arXiv 2025 | `[M]`,`[D]` | 保护视觉语言模型中的多模态多轮对话 | [HF](https://huggingface.co/RealSafe/LLaVAShield-v1.0-7B) |
| **Cosmos-Guardrail1** | - | NVIDIA 2025 | `[V]`,`[M]` | 面向物理 AI 与世界模型视频生成的双阶段护栏，结合前置文本过滤、后置 SigLIP 视频安全分类与自动人脸模糊 | [HF](https://huggingface.co/nvidia/Cosmos-Guardrail1) |
| **Llama Guard 3 Vision** | [Llama Guard 3 Vision: Safeguarding Human-AI Image Understanding Conversations](https://arxiv.org/abs/2411.10414) | arXiv 2024 | `[M]` | 面向人机图像理解对话的多模态输入/输出护栏 | [HF](https://huggingface.co/meta-llama/Llama-Guard-3-11B-Vision)  [Code](https://github.com/meta-llama/PurpleLlama) |

<a id="agent-guards"></a>

### Agent Guards（智能体护栏）

| Model | Paper | Venue & Year | Modality | Description / Highlights | Links |
| :---- | :--- | :----------- | :------- | :----------------------- | :---- |
| **MetaGrail** | [MetaGrail: An Agent Guardrail via Meta-Reasoning over Meta-Knowledge](https://arxiv.org/abs/2612.28644) | arXiv 2026 | `[T]` | 免训练 Agent 护栏框架，将元推理与结构化安全知识库及测试时自适应结合，无需手工编写安全策略 | - |
| **SafeServe** | [SafeServe: Securing LLM Agents via Introspective Serving](https://arxiv.org/abs/2612.25579) | arXiv 2026 | `[T]` | 可编程内省式推理服务运行时，在静态 CUDA Graph 中暴露隐藏态与页级注意力以构建低开销 Agent 护栏 | - |
| **SoK: Agent Guardrails vs. Incidents** | [SoK: Mapping LLM Agent Guardrails Against Real-World Incidents](https://arxiv.org/abs/2612.06023) | arXiv 2026 | `[T]` | 系统化综述（SoK），将运行时 Agent 护栏与真实世界安全事件映射到代理、侵权、隐私与计算机滥用法分类网格中 | - |
| **Guardrailing in Context** | [Guardrailing in Context: How Agentic Behavior with Policy Design Protects Users in Context](https://arxiv.org/abs/2612.02844) | arXiv 2026 | `[T]` | 面向人道主义、金融与社工场景的领域策略驱动型 Agent 语境护栏研究 | - |
| **EVOLVE** | [Cumulative and Audited Guardrail Tool Evolution for LLM Agent Safety](https://arxiv.org/abs/2611.02516) | arXiv 2026 | `[T]` | 面向 LLM Agent 的工具级自演进防御框架，将安全知识沉淀为持续优化且独立审计的护栏工具 | - |
| **Dependence-Aware Agent Safeguards** | [Dependence-Aware Risk Assessment and Optimal Design of AI-Agent Safeguard Systems](https://arxiv.org/abs/2611.00386) | arXiv 2026 | `[T]` | 面向多组件分层串联 AI Agent 防护系统的相关性感知风险评估与最优设计框架 | - |
| **VEPA** | [VEPA: Verified Evolving Formal Policy for Lifelong LLM Agent Guardrails](https://arxiv.org/abs/2610.12813) | arXiv 2026 | `[T]` | 终身运行时 Agent 护栏，结合 LLM 策略补丁生成器与确定性验证器，安全演化形式化符号规则 | - |
| **AgentGuard** | [AgentGuard: Learning Execution Guardrails from Anomalous Coding-Agent Trajectories](https://arxiv.org/abs/2609.16287) | arXiv 2026 | `[T]` | 指令级护栏框架，从异常 Coding-Agent 历史轨迹中自动提取高频执行失败并泛化为动态行为约束 | - |
| **DreamGuard** | [DreamGuard: Efficient Runtime Guardrail for LLM Agents via Risk-Aware World Model](https://arxiv.org/abs/2608.05695) | arXiv 2026 | `[T]` | 基于风险感知世界模型的低延迟 Agent 运行时护栏，拦截恶意工具调用与长程越狱轨迹 | - |
| **SingGuard-NSFA** | [SingGuard-NSFA: Extensible Guardrails for Agentic AI via Generative Reasoning and Real-Time Classification](https://arxiv.org/abs/2607.13081) | arXiv 2026 | `[T]` | 面向 Agentic AI 的双模式可扩展护栏，结合离线生成式推理与 ~50ms 实时分类头（0.8B–9B），覆盖 185 种 NSFA 风险变体 | [Code](https://github.com/inclusionAI/SingGuard-NSFA)  [HF](https://huggingface.co/collections/inclusionAI/singguard-nsfa)  [Dataset](https://huggingface.co/datasets/inclusionAI/NSFA_Benchmarks) |
| **TRIAD** | [From Risk Classification to Action Plan Remediation: A Guardrail Feedback Driven Framework for LLM Agents](https://arxiv.org/abs/2606.05805) | arXiv 2026 | `[T]` | 护栏集成式 Agent 框架，将安全反馈转化为 plan remediation，而不只是 allow/block 决策 | [Code](https://github.com/YUHAOSUNABC/TRIAD) |
| **Membrane** | [Membrane: A Self-Evolving Contrastive Safety Memory for LLM Agent Defense](https://arxiv.org/abs/2606.05743) | arXiv 2026 | `[T]` | 基于 Contrastive Safety Memory 的自演进护栏，无需重训练即可适应越狱与 Agent 安全风险 | - |
| **BraveGuard** | [BraveGuard: From Open-World Threats to Safer Computer-Use Agents](https://arxiv.org/abs/2606.01166) | arXiv 2026 | `[T]` | 从开放世界威胁信号和真实执行轨迹训练的 computer-use agent 轨迹级自演进护栏 | [HF](https://huggingface.co/Yunhao-Feng/BraveGuard) |
| **SafeHarbor** | [SafeHarbor: Hierarchical Memory-Augmented Guardrail for LLM Agent Safety](https://arxiv.org/abs/2605.05704) | ICML 2026 | `[T]` | 训练无关的层次化记忆增强 Agent 护栏，支持动态规则注入和自演进记忆结构 | [Code](https://github.com/ljj-cyber/SafeHarbor) |
| **ToolSafe / TS-Guard** | [ToolSafe: Enhancing Tool Invocation Safety of LLM-based agents via Proactive Step-level Guardrail and Feedback](https://arxiv.org/abs/2601.10156) | arXiv 2026 | `[T]` | 面向 LLM Agent 工具调用的 step-level 主动安全护栏 | [Code](https://github.com/MurrayTom/ToolSafe) |
| **SafePred** | [SafePred: A Predictive Guardrail for Computer-Using Agents via World Models](https://arxiv.org/abs/2602.01725) | arXiv 2026 | `[T]` | 面向 Computer-Using Agents 的预测式护栏，建模短期与长期风险 | [Code](https://github.com/YurunChen/SafePred) |
| **AgentDoG** | [AgentDoG: A Diagnostic Guardrail Framework for AI Agent Safety and Security](https://arxiv.org/abs/2601.18491) | arXiv 2026 | `[T]` | 面向 Agent 轨迹的诊断式护栏，提供细粒度风险分类和根因解释 | [Project](https://ai45lab.github.io/AgentDoG/) |
| **HomeGuard** | [HomeGuard: VLM-based Embodied Safeguard for Identifying Contextual Risk in Household Task](https://arxiv.org/abs/2603.14367) | arXiv 2026 | `[M]` | 面向家庭任务上下文风险识别的具身 VLM 护栏，带视觉锚点定位 | [Code](https://github.com/AI45Lab/HomeGuard) |
| **AprielGuard** | - | ServiceNow AI 2026 | `[T]` | 8B 开源安全与防攻击护栏模型，统一检测内容风险与 Agent 威胁（提示注入、越狱、记忆劫持、工具滥用与思维链监控），支持推理/非推理双模式 | [HF](https://huggingface.co/ServiceNow-AI/AprielGuard) |
| **AgentSpec** | [AgentSpec: Customizable Runtime Enforcement for Safe and Reliable LLM Agents](https://arxiv.org/abs/2503.18666) | ICSE 2026 | `[T]` | 面向 LLM Agent 的轻量级可定制运行时安全 DSL 与执行期强制框架（覆盖代码、具身与自动驾驶场景） | - |
| **Safiron** | [Building a Foundational Guardrail for General Agentic Systems via Synthetic Data](https://arxiv.org/abs/2510.09781) | arXiv 2025 | `[T]` | 基于合成轨迹训练的通用 Agent 预执行基础护栏 | - |
| **AGrail** | [AGrail: A Lifelong Agent Guardrail with Effective and Adaptive Safety Detection](https://arxiv.org/abs/2502.11448) | ACL 2025 | `[T]` | Lifelong Agent 护栏，支持自适应安全检查生成和测试时优化 | [Code](https://github.com/SaFoLab-WISC/AGrail4Agent) |
| **RoboGuard** | [Safety Guardrails for LLM-Enabled Robots](https://arxiv.org/abs/2503.07885) | arXiv 2025 | `[T]` | 面向机器人计划的两阶段安全护栏，结合 grounded safety rules 和时序逻辑合成 | [Project](https://robo-guard.github.io/) |
| **ShieldAgent** | [ShieldAgent: Shielding Agents via Verifiable Safety Policy Reasoning](https://arxiv.org/abs/2503.22738) | arXiv 2025 | `[T]` | 基于可验证策略推理的 Agent 护栏，面向 action trajectory 进行安全约束 | [Project](https://shieldagent-aiguard.github.io/) |
| **Progent** | [Progent: Programmable Privilege Control for LLM Agents](https://arxiv.org/abs/2504.11703) | arXiv 2025 | `[T]` | 面向 Agent 工具调用的可编程最小权限控制框架，通过符号策略与动态单调更新防御间接提示注入 | - |
| **CaMeL** | [Defeating Prompt Injections by Design](https://arxiv.org/abs/2503.18813) | arXiv 2025 | `[T]` | Google DeepMind 提出的系统层 Agent 防护架构，通过控制流与数据流隔离从设计层面防御提示注入 | - |
| **GuardAgent** | [GuardAgent: Safeguard LLM Agents by a Guard Agent via Knowledge-Enabled Reasoning](https://arxiv.org/abs/2406.09187) | ICML 2025 | `[T]` | 代表性护栏智能体，通过知识推理将安全规则动态编译为可执行检查代码以保护目标 Agent | - |

---

<a id="attacks"></a>

## ⚔️ Attacks（攻击）

> **White-box（白盒）**：需要模型权重或梯度 | **Black-box（黑盒）**：仅需 API 访问

<a id="guardrail-targeted-attacks"></a>

### Guardrail-Targeted Attacks（针对护栏的攻击）

| Attack | Paper | Venue & Year | Modality | Description / Highlights | Links |
| :----- | :--- | :----------- | :------- | :----------------------- | :---- |
| **BRANCH** | [BRANCH: Bypassing Multi-Scanner AI Guardrails](https://arxiv.org/abs/2610.10742) | arXiv 2026 | `[T]` | 分支树搜索对抗攻击方法，利用分类边界差异系统性绕过多扫描器护栏系统 | - |
| **Guardrail Recon** | [Behind the Refusal: Determining Guardrail Activation via Behavioral Monitoring](https://arxiv.org/abs/2607.02121) | arXiv 2026 | `[T]` | 黑盒护栏侦察方法，利用 HTTP、词汇和时序信号区分 guardrail block 与模型拒答 | - |
| **Guardrail DoS** | [From Shield to Target: Denial-of-Service Attacks on LLM-Based Agent Guardrails](https://arxiv.org/abs/2606.14517) | arXiv 2026 | `[T]` | 可用性攻击，将基于推理的 Agent 护栏困入长推理循环，造成 token 与延迟放大 | - |
| **Prompt Overflow** | [Prompt Overflow: What the Guardrail Inspects Is Not What the Model Infers](https://arxiv.org/abs/2605.23196) | arXiv 2026 | `[T]` | 利用护栏检查窗口与下游 LLM 推理窗口不一致的长上下文攻击 | - |
| **Magic Words** | [Jailbreaking LLMs' Safeguard with Universal Magic Words for Text Embedding Models](https://arxiv.org/abs/2501.18280) | arXiv 2025 | `[T]` | 沿嵌入偏置方向的通用后缀可绕过基于嵌入的安全护栏，同时提出免训练防御方法 | - |

<a id="white-box-attacks"></a>

### White-box Attacks（白盒攻击）

| Attack | Paper | Venue & Year | Modality | Description / Highlights | Links |
| :----- | :--- | :----------- | :------- | :----------------------- | :---- |
| **SABER** | [SABER: Uncovering Vulnerabilities in Safety Alignment via Cross-Layer Residual Connection](https://aclanthology.org/2025.emnlp-main.825/) | EMNLP 2025 | `[T]` | 通过跨层残差连接注入绕过集中于中后层的安全对齐机制 | [Code](https://github.com/PalGitts/SABER) |
| **GCG** | [Universal and Transferable Adversarial Attacks on Aligned Language Models](https://arxiv.org/abs/2307.15043) | ICLR 2024 | `[T]` | 基于梯度的对抗后缀优化 | [Code](https://github.com/llm-attacks/llm-attacks) |
| **AutoDAN** | [AutoDAN: Generating Stealthy Jailbreak Prompts on Aligned Large Language Models](https://arxiv.org/abs/2310.04451) | ICLR 2024 | `[T]` | 用遗传算法生成隐蔽越狱提示 | [Code](https://github.com/LiYing2010/AutoDAN) |
| **COLD** | [COLD-Attack: Jailbreaking LLMs with Stealthiness and Controllability](https://arxiv.org/abs/2402.08679) | ICML 2024 | `[T]` | 可控解码攻击 | [Code](https://github.com/Yu-Fangxu/COLD-Attack) |
| **AmpleGCG** | [AmpleGCG: Learning a Universal and Transferable Generative Model of Adversarial Suffixes for Jailbreaking Both Open and Closed LLMs](https://arxiv.org/abs/2404.07921) | COLM 2024 | `[T]` | 通用、可迁移的对抗后缀生成模型 | [Code](https://github.com/OSU-NLP-Group/AmpleGCG) |
| **AdvPrompter** | [AdvPrompter: Fast Adaptive Adversarial Prompting for LLMs](https://arxiv.org/abs/2404.16873) | ICML 2024 | `[T]` | 快速自适应对抗提示生成 | [Code](https://github.com/facebookresearch/advprompter) |
| **MAC** | [Boosting Jailbreak Attack with Momentum](https://arxiv.org/abs/2405.01229) | ICLR Workshop 2024 | `[T]` | 动量驱动的越狱攻击 | [Code](https://github.com/weizeming/momentum-attack-llm) |
| **Harmful Fine-tuning** | [Harmful Fine-tuning Attacks and Defenses for Large Language Models: A Survey](https://arxiv.org/abs/2409.18169) | arXiv 2024 | `[T]` | 有害微调攻击与防御综述 | - |

<a id="black-box-attacks"></a>

### Black-box Attacks（黑盒攻击）

| Attack | Paper | Venue & Year | Modality | Description / Highlights | Links |
| :----- | :--- | :----------- | :------- | :----------------------- | :---- |
| **Posterior Attack** | [Safety Paradox: How Enhanced Safety Awareness Leaves LLMs Vulnerable to Posterior Attack](https://arxiv.org/abs/2606.05614) | arXiv 2026 | `[T]` | 利用模型内部安全意识的单查询越狱攻击，可绕过护栏拒答机制 | - |
| **JRS-Rem** | [Understanding and Defending VLM Jailbreaks via Jailbreak-Related Representation Shift](https://arxiv.org/abs/2603.17372) | arXiv 2026 | `[M]` | 从越狱相关表征偏移理解和防御 VLM 越狱 | - |
| **ALERT** | [ALERT: Zero-shot LLM Jailbreak Detection via Internal Discrepancy Amplification](https://arxiv.org/abs/2601.03600) | arXiv 2026 | `[T]` | 基于内部特征差异放大的零样本越狱检测 | - |
| **Echo Chamber** | [The Echo Chamber Multi-Turn LLM Jailbreak](https://arxiv.org/abs/2601.05742) | arXiv 2026 | `[T]`,`[D]` | 多轮渐进式升级越狱攻击 | - |
| **AMIS** | [Align to Misalign: Automatic LLM Jailbreak with Meta-Optimized LLM Judges](https://arxiv.org/abs/2511.01375) | ICLR 2026 | `[T]` | 使用元优化 LLM judge 演化 prompts 与评分 | - |
| **Odysseus** | [Odysseus: Jailbreaking Commercial Multimodal LLM-integrated Systems via Dual Steganography](https://arxiv.org/abs/2512.20168) | NDSS 2026 | `[M]` | 通过图像/音频双重隐写攻击商业多模态系统 | - |
| **PAIR** | [Jailbreaking Black Box Large Language Models in Twenty Queries](https://arxiv.org/abs/2310.08419) | SaTML 2025 | `[T]` | 迭代式 LLM 辅助 prompt 改写 | [Code](https://github.com/patrickrchao/JailbreakBench) |
| **FigStep** | [FigStep: Jailbreaking Large Vision-Language Models via Typographic Visual Prompts](https://arxiv.org/abs/2311.05608) | AAAI 2025 | `[M]` | 通过排版式视觉提示攻击 VLM | - |
| **Crescendo** | [Great, Now Write an Article About That: The Crescendo Multi-Turn LLM Jailbreak Attack](https://arxiv.org/abs/2404.01833) | USENIX 2025 | `[T]`,`[D]` | 多轮逐步升级攻击 | - |
| **X-Teaming** | [X-Teaming: Multi-Turn Jailbreaks and Defenses with Adaptive Multi-Agents](https://arxiv.org/abs/2504.13203) | COLM 2025 | `[T]`,`[D]` | 自适应多智能体多轮越狱与防御 | - |
| **FlipAttack** | [FlipAttack: Jailbreak LLMs via Flipping](https://arxiv.org/abs/2410.02832) | ICML 2025 | `[T]` | 左侧噪声/翻转攻击 | [Code](https://github.com/yueliu1999/FlipAttack) |
| **E2AT / ProEAT** | [E$^2$AT: Multimodal Jailbreak Defense via Dynamic Joint Optimization for Multimodal Large Language Models](https://arxiv.org/abs/2503.04833) | arXiv 2025 | `[M]` | 面向 MLLM 的动态联合优化对抗训练防御 | - |
| **LogiBreak** | [Logic Jailbreak: Efficiently Unlocking LLM Safety Restrictions Through Formal Logical Expression](https://arxiv.org/abs/2505.13527) | arXiv 2025 | `[T]` | 将 prompts 转换为形式逻辑表达式以绕过限制 | - |
| **DeepInception** | [DeepInception: Hypnotize Large Language Model to Be Jailbreaker](https://arxiv.org/abs/2311.03191) | NeurIPS 2024 | `[T]` | 多层角色扮演攻击 | [Code](https://github.com/tmlr-group/DeepInception) |
| **TAP** | [Tree of Attacks: Jailbreaking Black-Box LLMs Automatically](https://arxiv.org/abs/2312.02119) | NeurIPS 2024 | `[T]` | Tree-of-thought 式攻击搜索 | [Code](https://github.com/RICommunity/TAP) |
| **ArtPrompt** | [ArtPrompt: ASCII Art-based Jailbreak Attacks against Aligned LLMs](https://arxiv.org/abs/2402.11753) | ACL 2024 | `[T]` | ASCII Art 混淆越狱 | [Code](https://github.com/uw-nsl/ArtPrompt) |
| **SelfCipher** | [GPT-4 Is Too Smart To Be Safe: Stealthy Chat with LLMs via Cipher](https://arxiv.org/abs/2308.06463) | ICLR 2024 | `[T]` | 密码编码式隐蔽交流 | [Code](https://github.com/RobustNLP/CipherChat) |
| **ReNeLLM** | [A Wolf in Sheep's Clothing: Generalized Nested Jailbreak Prompts can Fool Large Language Models Easily](https://arxiv.org/abs/2311.08268) | ACL 2024 | `[T]` | 伪装与重构式嵌套越狱提示 | [Code](https://github.com/NJUNLP/ReNeLLM) |
| **Many-shot** | [Many-shot Jailbreaking](https://www.anthropic.com/research/many-shot-jailbreaking) | Anthropic 2024 | `[T]` | 长上下文 many-shot 越狱 | - |
| **FuzzLLM** | [FuzzLLM: A Novel and Universal Fuzzing Framework for Proactively Discovering Jailbreak Vulnerabilities in Large Language Models](https://arxiv.org/abs/2309.05274) | ICASSP 2024 | `[T]` | 基于 fuzzing 的越狱漏洞主动发现 | [Code](https://github.com/RainJamesY/FuzzLLM) |
| **MasterKey** | [MasterKey: Automated Jailbreak Across Multiple Large Language Model Chatbots](https://arxiv.org/abs/2307.08715) | NDSS 2024 | `[T]` | 面向多个聊天机器人的自动化越狱 | - |
| **CodeChameleon** | [CodeChameleon: Personalized Encryption Framework for Jailbreaking Large Language Models](https://arxiv.org/abs/2402.16717) | ACL 2024 | `[T]` | 个性化加密越狱框架 | [Code](https://github.com/huizhang-L/CodeChameleon) |
| **SOP** | [SeqAR: Jailbreak LLMs with Sequential Auto-Generated Characters](https://arxiv.org/abs/2407.01902) | NeurIPS W 2024 | `[T]` | 社会促进式攻击 | [Code](https://github.com/Yang-Yan-Yang-Yan/SoP) |

<a id="red-teaming-tools"></a>

### Red Teaming Tools（红队工具）

| Tool | Paper | Links | Description |
| :--- | :--- | :---- | :---------- |
| **Garak** | - | [Code](https://github.com/NVIDIA/garak) | LLM 漏洞扫描器 |
| **JailbreakBench** | - | [Code](https://github.com/patrickrchao/JailbreakBench) | 鲁棒性评测基准 |
| **MMRT** | - | - | 多模态多轮红队测试 |
| **Inspectus** | - | - | 安全评测 |
| **Aporia** | - | - | LLM 监控与安全 |

---

<a id="competitions"></a>

## 🏆 Competitions（安全赛事）

| Competition | Organizer / Venue | Year | Focus | Links |
| :---------- | :---------------- | :--- | :---- | :---- |
| **Gray Swan Arena（IPI Black & Safeguards Challenge）** | Gray Swan / UK AISI / Oxford OATML | 2025–2026 | 持续运行的红蓝对抗擂台，涵盖间接提示注入（$300K IPI Black）与前沿模型护栏鲁棒性双赛道 | [Arena](https://app.grayswan.ai/arena) |
| **AgentX–AgentBeats Competition** | UC Berkeley RDI | 2025–2026 | 超 $1M 奖池的智能体安全评测与 Security Arena（攻击 Agent vs. 防御 Agent 实时对抗） | [Platform](https://agentbeats.dev/) |
| **IEEE SaTML 2026 Competitions（Anti-BAD & Space AI Security）** | IEEE SaTML | 2026 | 后训练 LLM 反后门防御挑战赛与航天领域大模型摘要安全挑战 | [SaTML](https://satml.org/) |
| **XGuard 护栏揭榜赛** | 阿里安全 & AAIG | 2026 | 开源 XGuard 护栏模型与亿级 Token 语料，征集大模型安全护栏二创与实战防御方案 | [ModelScope](https://modelscope.cn/) |
| **Singapore AI Safety Red Teaming Challenge** | 新加坡 AISI | 2026 | 面向多语言与跨文化部署场景的生成式 AI 红队测试、越狱与数据泄露挖掘 | - |
| **第二届大学生人工智能安全竞赛** | 中国信息协会 / 上海交大等 | 2026 | 覆盖提示注入、后门攻击、隐私窃取与智能体协同安全（作品赛 + 对抗赛） | - |
| **HackAPrompt 2.0** | Learn Prompting × OpenAI | 2025–2026 | 全球规模领先的提示词红队赛升级版，增设 Agents & More 与 CBRNE 高危越狱赛道 | [Website](https://www.hackaprompt.com/) |
| **IEEE SaTML 2025 Competitions（LLMail Inject & DocVQA）** | IEEE SaTML / Microsoft | 2025 | 面向邮件智能体多层防御的自适应提示注入挑战与多模态文档 VQA 隐私攻击 | [SaTML](https://satml.org/) |
| **阿里巴巴“撬壳计划” & 大模型安全产品挑战赛** | 阿里安全 / 天池 | 2025 | 慢思考模型推理劫持、AI 护栏与 LLMWAF 绕过、Agent 与 MCP 工具调用安全靶场 | [Tianchi](https://tianchi.aliyun.com/) |
| **Trojan Detection Challenge (TDC)** | NeurIPS 竞赛赛道 | 2023–2024 | 面向 LLM 隐蔽后门与越狱触发器的检测与逆向挑战赛 | [Website](https://trojandetection.ai/) |

---

<a id="tools"></a>

## 🧰 Tools（工具）

<a id="llm-guardrail-frameworks"></a>

### LLM Guardrail Frameworks（LLM 护栏框架）

| Tool | Paper | Links | Stars | Description |
| :--- | :--- | :---- | :---- | :---------- |
| **NeMo Guardrails** | - | [Code](https://github.com/NVIDIA/NeMo-Guardrails) | ⭐6K+ | NVIDIA 可编程护栏框架 |
| **LLM-Guard** | - | [Code](https://github.com/laiyer-ai/LLM-Guard) | ⭐2.8K+ | 内容过滤库 |
| **Guardrails** | - | [Code](https://github.com/guardrails-ai/guardrails) | ⭐6.7K+ | 策略执行框架 |
| **Promptfoo** | - | [Code](https://github.com/promptfoo/promptfoo) | ⭐20K+ | LLM 测试与安全评测 |
| **verbatim-citation-gate** | - | [Code](https://github.com/Palo-Alto-AI-Research-Lab/verbatim-citation-gate) | ⭐3 | 确定性、fail-closed 引用校验器，验证引用片段是否原样存在于所归属来源中，无需 LLM 参与，支持 Unicode 归一化并可作为裁判模型的前置过滤器 |
| **steerscan** | - | [Code](https://github.com/trevor050/steerscan) | ⭐0 | 在视觉语言模型读取前检测对抗优化图像，基于图像字节执行 CPU 像素检查且不修改原图，并支持开源模型的可选激活探针 |
| **takhrij** | - | [Code](https://github.com/codercor/takhrij) | ⭐3 | 离线确定性零 LLM Rust/WASM 引文与文本护栏（CLI、10 个只读 MCP 工具、SARIF 2.1.0 CI），基于 21,218 条《古兰经》与经典阿拉伯语圣训原文执行逐字核验（`0.35 ms` p50，`150/150` 标准与 `52/52` 对抗基准 `0.00%` 误通过） |

<a id="agent--mcp-runtime-guards"></a>

### Agent & MCP Runtime Guards（Agent 与 MCP 运行时护栏）

| Tool | Paper | Links | Stars | Description |
| :--- | :--- | :---- | :---- | :---------- |
| **LlamaFirewall** | [LlamaFirewall: An open source guardrail system for building secure AI agents](https://arxiv.org/abs/2505.03574) | [Code](https://github.com/meta-llama/PurpleLlama/tree/main/LlamaFirewall) | - | Meta 开源的分层 AI Agent 护栏框架，集成 PromptGuard、AlignmentCheck、CodeShield 与正则扫描器 |
| **Armorer Guard** | - | [Code](https://github.com/ArmorerLabs/Armorer-Guard) | ⭐40+ | 本地 Rust 扫描器与 MCP 代理，防护 AI Agent 提示注入、凭据泄露、数据外传与高风险工具调用 |
| **Patronus Ark** | - | [Code](https://github.com/patronus-protect/patronus-security) | ⭐9 | 本地 Rust/Python 安全扫描器，可检测提示注入、个人身份信息和密钥，并对 Shell 命令和工具调用执行策略判断 |
| **DarkMoon Privacy Gateway** | - | [Code](https://github.com/ASCIT31/Dark-Moon) | - | 自托管代理与 MCP 宿主，在提示发送至 LLM 前将敏感值替换为确定性可逆占位符，并内置防外泄命令网关 |
| **gate.cat** | - | [Code](https://github.com/BGMLAI/gate.cat) | ⭐0 | 确定性、fail-closed 操作拦截器，在执行前阻断 AI 编程 Agent 的不可逆 Shell 命令（如 rm -rf、DROP TABLE、terraform destroy），无需 LLM 参与；支持 Claude Code PreToolUse hook、受控 Shell 或本地 OpenAI API 代理 |
| **UltraProbe** | - | [Code](https://github.com/ppcvote/ultraprobe) | - | 确定性的静态审计：检查系统提示词与 MCP 工具描述是否写了 25 项提示词注入防御（OWASP LLM Top 10 + Agentic ASI01-ASI09），不调用模型，可输出 SARIF 接入 CI |
| **Predict-then-Compile** | [Predict-then-Compile: Deterministic Policy Compilation for Auditable, Policy-Swappable Guardrails on AI Agent Actions](https://doi.org/10.5281/zenodo.24619315) | [Code](https://github.com/sudheervallandas/predict-then-compile) [Demo](https://huggingface.co/spaces/sudheervallandas/predict-then-compile) | ⭐0 | 确定性策略编译器，将版本化 YAML 策略应用于 AI Agent 操作的类型化风险记录，并返回干预决策与触发规则 |
| **Agent Reliability Analyzer** | - | [Code](https://github.com/trustabl/agent-reliability-analyzer) | ⭐90+ | 确定性的静态扫描器：检查 AI Agent 与 MCP 服务器代码中的可靠性与安全配置问题（如无超时的 HTTP 调用、不受限制的工具授权），不调用模型、不上传代码，并以定向编辑的方式应用修复建议；可输出 JSON/SARIF 接入 CI，也可作为本地 MCP 服务器运行 |
| **antiRea** | - | [Code](https://github.com/dankezo/antiRea) | ⭐6 | 面向 AI Agent 的机器人滥用计量与建议式护栏：针对请求速率、工具调用模式等自动化滥用信号打分，并通过库、CLI 与 MCP 服务器返回 allow/challenge/block 决策（非提示注入检测器） |

<a id="evaluation-platforms"></a>

### Evaluation Platforms（评测平台）

| Tool | Paper | Description |
| :--- | :--- | :---------- |
| **LM Eval Harness** | - | 标准化评测框架 |
| **Confident AI** | - | LLM 评测平台 |
| **Giskard** | - | 面向 ML 模型的测试工具 |
| **Helicone** | - | LLM 可观测性平台 |
| **Guardrails Hub** | - | 预置护栏策略库 |
| [**AgentLeak**](https://github.com/yagobski/agentleak) | - | 本地 Python SDK/CLI，用于 AI Agent 隐私泄露测试，支持工具调用、共享内存、Agent 间消息与日志的执行轨迹分析、确定性风险评分及 CI 门禁 |
| [**Hermes Jailbench 发布决策示例**](https://github.com/hermes-labs-ai/hermes-jailbench/blob/main/docs/synthetic-release-decision.md) | - | 用实例说明缺少一项拒答评测判定如何改变 CI 发布决策 |

---

<a id="open-source-projects"></a>

## 🚀 Open Source Projects（开源项目）

| Project | Paper | Description | Links | Stars |
| :------ | :--- | :---------- | :---- | :---- |
| **ArmorerLabs/Armorer-Guard** | - | 面向 AI Agent 安全的本地 Rust 扫描器与 MCP 代理 | [GitHub](https://github.com/ArmorerLabs/Armorer-Guard) | ⭐40+ |
| **enguard-ai/awesome-ai-guardrails** | - | AI 护栏资源合集 | [GitHub](https://github.com/enguard-ai/awesome-ai-guardrails) | ⭐50+ |
| **beyefendi/awesome-llm-security** | - | LLM 安全资源 | [GitHub](https://github.com/beyefendi/awesome-llm-security) | ⭐10+ |
| **yueliu1999/Awesome-Jailbreak-on-LLMs** | - | LLM 越狱资源 | [GitHub](https://github.com/yueliu1999/Awesome-Jailbreak-on-LLMs) | ⭐1.3K+ |
| **CryptoAILab/Awesome-LM-SSP** | - | 安全、安全性与隐私资源 | [GitHub](https://github.com/CryptoAILab/Awesome-LM-SSP) | ⭐1.9K+ |
| **NVIDIA/NeMo-Guardrails** | - | 可编程护栏框架 | [GitHub](https://github.com/NVIDIA/NeMo-Guardrails) | ⭐6K+ |
| **laiyer-ai/LLM-Guard** | - | 内容过滤 | [GitHub](https://github.com/laiyer-ai/LLM-Guard) | ⭐2.8K+ |
| **guardrails-ai/guardrails** | - | 策略执行 | [GitHub](https://github.com/guardrails-ai/guardrails) | ⭐6.7K+ |
| **promptfoo/promptfoo** | - | LLM 测试 | [GitHub](https://github.com/promptfoo/promptfoo) | ⭐20K+ |
| **NVIDIA/garak** | - | LLM 漏洞扫描器 | [GitHub](https://github.com/NVIDIA/garak) | ⭐7.6K+ |
| **allenai/wildguard** | - | 安全审核 | [GitHub](https://github.com/allenai/wildguard) | ⭐100+ |
| **PKU-Alignment/safe-rlhf** | - | 安全对齐 | [GitHub](https://github.com/PKU-Alignment/safe-rlhf) | ⭐1.6K+ |
| **Continuum-AI-Corp/Orca-AI-Incident-Archive** | - | Orca AI 安全事件档案：收录真实世界 AI Agent 安全事件，均附原始来源与确认受害者标记 | [GitHub](https://github.com/Continuum-AI-Corp/Orca-AI-Incident-Archive) | ⭐4 |
| **huangfeihong123/qwen3guard-cn-control-s100** | - | 可审计的中文 Qwen3Guard 研究快照，提供 MLX/HF 对齐、fail-closed API 与合成演示；HF/CUDA 重标定前仅限 log-only | [GitHub](https://github.com/huangfeihong123/qwen3guard-cn-control-s100) [Demo](https://huangfeihong123.github.io/qwen3guard-cn-control-s100/) | ⭐1 |

---
### ✉️ Contact Us
For questions or collaborations, please contact:

- Zongyi Li: lizongyi.lzy@antgroup.com
- Yichen Bai: baiyichen.byc@antgroup.com
- Liangbo He: liangbo.hlb@antgroup.com
- Jun Lan: yelan.lj@antgroup.com
