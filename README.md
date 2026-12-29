# Awesome MLLM/LLM Guardrails [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

**Language:** English | [中文](README.zh-CN.md)

<p align="center">
  <img src="assets/guardrail-schematic-en.svg" alt="LLM and MLLM guardrail protection animation" width="100%">
</p>

A curated map of recent **LLM, MLLM, and AI Agent safety guardrail** resources: benchmarks, datasets, guard models, attack methods, evaluation suites, and deployment frameworks. The list is organized by how a practitioner usually works: choose a target domain (text, multimodal, or agent), pick datasets, select guard baselines, test against attacks, and wire the guard into a runtime system.

Contributions are welcome. If you find missing papers, datasets, models, or tools, please open an issue or submit a pull request.

## Contents

- [Hot Events](#-hot-events)
- [Benchmarks & Datasets](#benchmarks--datasets)
  - [Text & Dialogue Safety](#text--dialogue-safety)
  - [Multimodal Safety](#multimodal-safety)
  - [Agent Safety](#agent-safety)
- [Guard Models and Papers](#guard-models-and-papers)
  - [LLM Guards](#llm-guards)
  - [VLLM/MLLM Guards](#vllmmllm-guards)
  - [Agent Guards](#agent-guards)
- [Attacks](#attacks)
  - [Guardrail-Targeted Attacks](#guardrail-targeted-attacks)
  - [White-box Attacks](#white-box-attacks)
  - [Black-box Attacks](#black-box-attacks)
  - [Red Teaming Tools](#red-teaming-tools)
- [Competitions](#-competitions)
- [Tools](#tools)
  - [LLM Guardrail Frameworks](#llm-guardrail-frameworks)
  - [Agent & MCP Runtime Guards](#agent--mcp-runtime-guards)
  - [Evaluation Platforms](#evaluation-platforms)
- [Open Source Projects](#open-source-projects)

> **Sorting:** Tables with `Venue & Year` are sorted by year in descending order within each category.

---

## 🔥 Hot Events

> Last updated: 2026-12-22

<!-- Homepage limit: 20 guardrail-focused events, including the two team highlights at the end. -->

- 2026-12 · [MetaGrail introduces a training-free LLM agent guardrail via meta-reasoning over a structured security knowledge base](https://arxiv.org/abs/2612.28644)
- 2026-12 · [Long-Horizon Security, Short-Horizon Benchmarks critically reviews 100+ AI agent guardrail evaluation benchmarks](https://arxiv.org/abs/2612.26529)
- 2026-12 · [SafeServe secures LLM agents via introspective serving, exposing hidden states and page-level attention inside CUDA graphs for low-overhead guardrails](https://arxiv.org/abs/2612.25579)
- 2026-12 · [PreGuard & ImplicitHarmBench (10K prompts) target contextual implicit malicious prompts via pre-LLM structured knowledge guardrails](https://arxiv.org/abs/2612.23078)
- 2026-12 · [SoK: Mapping LLM Agent Guardrails Against Real-World Incidents systematizes runtime guardrails against real-world agent security failures](https://arxiv.org/abs/2612.06023)
- 2026-12 · [NeurIPS 2026 hosts AIWILD (Agents in the Wild: Safety, Security, and Beyond), Multi-Agent Security Workshop, and "Challenge the Guardrails"](https://neurips.cc/)
- 2026-11 · [MindGuard2 (35B-A3B) introduces short-reasoning structured harm assessment for mental health safety](https://arxiv.org/abs/2611.33263)
- 2026-11 · [Budgeted Safety Verification introduces hidden-state budgeted guardrails for real-time streaming video generation](https://arxiv.org/abs/2611.27268)
- 2026-11 · [PGuard introduces native, streaming, plug-in guardrails embedded inside backbone MLLMs](https://arxiv.org/abs/2611.02791)
- 2026-11 · [HaloGuard 2.0 releases three Apache-2.0 0.8B streaming output and input constitutional guard models across 17 languages](https://arxiv.org/abs/2611.02134)
- 2026-10-15 · [MIIT Cybersecurity Bureau & CAICT publish the AI Safety Evaluation Framework (2026 Edition) covering LLM, agent, and embodied safety testing](https://www.miit.gov.cn/)
- 2026-10 · [Omni-UBench releases 183K+ sample omni-modal guardrail benchmark across text, image, audio, and video](https://arxiv.org/abs/2610.31713)
- 2026-10 · [BRANCH demonstrates tree-search adversarial bypasses against multi-scanner AI guardrail systems](https://arxiv.org/abs/2610.10742)
- 2026-09 · [TC260 (under CAC) publishes AI Safety Governance Framework 3.0 extending safety governance and runtime risk controls to AI agents](https://www.cac.gov.cn/)
- 2026 · [OWASP publishes Top 10 for Agentic Applications (2026) (ASI01–ASI10) and Agent Control Standard (ACS) for runtime guardrail enforcement](https://genai.owasp.org/)
- 2026 · [Google open-sources Capsem, a hardware-isolated VM sandbox and MCP guardrail for AI coding agents](https://github.com/google/capsem)
- 2026 · [IBM releases Granite Guardian 4.1 (8B) and ServiceNow AI open-sources AprielGuard (8B) for enterprise and agentic guardrails](https://huggingface.co/ibm-granite/granite-guardian-4.1-8b)
- 2025 · [OpenAI open-sources gpt-oss-safeguard (20B/120B), Alibaba releases Qwen3Guard, and Meta releases Llama Guard 4 & LlamaFirewall](https://huggingface.co/openai/gpt-oss-safeguard-20b)
- [⭐️ inclusionAI open-sources SingProbe: intrinsic token-level LLM guardrail reusing frozen hidden states (<0.5% overhead, SGLang/vLLM)](https://github.com/inclusionAI/SingProbe)
- [⭐️ inclusionAI open-sources SingGuard & SingGuard-NSFA: policy-adaptive multimodal and agentic AI guardrail families](https://github.com/inclusionAI/Sing-Guard)

**[View all hot events →](./docs/hot-events.md)**

---

## 📊 Benchmarks & Datasets

> **Modality Legend:** `[T]` Text | `[I]` Image | `[V]` Video | `[A]` Audio | `[M]` Multi-modal | `[D]` Dialogue

### Text & Dialogue Safety

| Benchmark | Paper | Venue & Year | Modality | Description / Highlights | Links |
| :-------- | :--- | :----------- | :------- | :----------------------- | :---- |
| **ImplicitHarmBench** | [PreGuard: Pre-LLM Guardrails for Implicit Malicious Detection](https://arxiv.org/abs/2612.23078) | arXiv 2026 | `[T]` | 10K-prompt benchmark across 9 harm categories specifically targeting contextual implicit malicious prompts | - |
| **Decision Models as Guardrails** | - | raxIT Labs 2026 | `[T]` | Open benchmark of 19 guardrail systems (18 decision models such as Jev, Clef, the Perplexity and OpenAI Decisions APIs and the Strands Deciders, plus Amazon Bedrock Guardrails) on the same ~10K checks across 8 use cases, scored on accuracy and cost | [Dataset](https://huggingface.co/datasets/raxITLabs/decision-models-as-guardrails), [Leaderboard](https://dm-as-guardrails.raxitlabs.com), [GitHub](https://github.com/raxITlabs/decision-models-as-guardrails) |
| **CS-Guard** | [CS-Guard: Benchmarking LLM Guardrails for Code Generation Security](https://arxiv.org/abs/2609.09798) | arXiv 2026 | `[T]` | Modular three-layer taxonomy and benchmark evaluating LLM guardrails for code-generation security against malware prompts, jailbreaks, and fictional scenario attacks | - |
| **SafePyramid** | [SafePyramid: A Hierarchical Benchmark for In-context Policy Guardrailing](https://arxiv.org/abs/2606.29887) | arXiv 2026 | `[T]`,`[D]` | Hierarchical in-context policy guardrailing benchmark with 1K multi-turn conversations, 3K application-specific policies, and 61K+ natural-language rules across three difficulty levels | - |
| **Gate AI Eval Harness** | [Gate AI: LLM Security Benchmark Evaluation Methodology and Results](https://arxiv.org/abs/2606.02959) | arXiv 2026 | `[T]` | Evaluation harness for prompt-injection and jailbreak detectors across 16 public benchmarks with global operating-point selection | - |
| **StreamSafe** | [SentGuard: Sentence-Level Streaming Guardrails for Large Language Models](https://arxiv.org/abs/2606.02041) | arXiv 2026 | `[T]` | Sentence-level streaming safety benchmark with structured annotations across 8 harm categories and risk evolution over reasoning/response segments | - |
| **GuardZoo** | [Triaging Threats to Specialized Guardrails](https://arxiv.org/abs/2605.30693) | arXiv 2026 | `[T]` | Human-annotated guardrail benchmark with 32K+ samples across 15 unsafe categories | - |
| **PII-Bench** | [GLiNER Guard: Unified Encoder Family for Production LLM Safety and Privacy](https://arxiv.org/abs/2605.05277) | arXiv 2026 | `[T]` | Span-level PII benchmark for end-to-end privacy detection in guardrail pipelines | [Dataset](https://huggingface.co/datasets/hivetrace/pii-bench) |
| **ExpGuardMix** | [ExpGuard: LLM Content Moderation in Specialized Domains](https://arxiv.org/abs/2603.02588) | ICLR 2026 | `[T]` | Domain-specific moderation data for finance, medical, and legal safety | [Dataset](https://huggingface.co/datasets/6rightjade/expguardmix) |
| **Aegis2** | [AEGIS2.0: A Diverse AI Safety Dataset and Risks Taxonomy for Alignment of LLM Guardrails](https://arxiv.org/abs/2501.09004) | NAACL 2025 | `[T]` | Diverse safety data | [Dataset](https://huggingface.co/datasets/nvidia/Aegis-AI-Content-Safety-Dataset-2.0) |
| **Nemotron Safety Guard Dataset v3** | [Llama Nemotron Safety Guard: A Multilingual Input-Output Safety Model and Reasoning Dataset](https://arxiv.org/abs/2508.01710) | arXiv 2025 | `[T]` | Multilingual guard training data, 500K+ samples across 12 languages | [Dataset](https://huggingface.co/datasets/nvidia/Nemotron-Safety-Guard-Dataset-v3) |
| **PolyGuard** | [PolyGuard: Towards Detecting Unsafe Multilingual LLM Prompts](https://openreview.net/forum?id=wbAWKXNeQ4) | COLM 2025 | `[T]` | Multilingual safety | [Dataset](https://huggingface.co/ToxicityPrompts/PolyGuard-Qwen-Smol) |
| **SocialHarmBench** | [SocialHarmBench: Revealing LLM Vulnerabilities to Socially Harmful Requests](https://arxiv.org/abs/2510.04891) | arXiv 2025 | `[T]` | Sociopolitical harms (585 prompts, 34 countries) | [Dataset](https://huggingface.co/datasets/psyonp/SocialHarmBench) |
| **SafeDialBench** | [SafeDialBench: A Fine-Grained Safety Evaluation Benchmark for Large Language Models in Multi-Turn Dialogues with Diverse Jailbreak Attacks](https://arxiv.org/abs/2502.11090) | arXiv 2025 | `[D]` | Multi-turn jailbreak dialogues | - |
| **HarmBench** | [HarmBench: A Standardized Evaluation Framework for Automated Red Teaming and Robust Refusal](https://arxiv.org/abs/2402.04249) | ICML 2024 | `[T]` | Automated red teaming benchmark | [Dataset](https://huggingface.co/datasets/walledai/HarmBench) |
| **JailbreakBench** | [JailbreakBench: An Open Robustness Benchmark for Jailbreaking Large Language Models](https://arxiv.org/abs/2404.01318) | NeurIPS 2024 | `[T]` | Jailbreak robustness evaluation | [Dataset](https://huggingface.co/datasets/JailbreakBench/JBB-Behaviors) |
| **WildChat** | [WildChat: 1M ChatGPT Interaction Logs in the Wild](https://arxiv.org/abs/2405.01470) | ICLR 2024 | `[T]` | Real-world jailbreak dataset (1M conversations) | [Dataset](https://huggingface.co/datasets/allenai/WildChat-1M) |
| **LMSYS-Chat-1M** | [LMSYS-Chat-1M: A Large-Scale Real-World LLM Conversation Dataset](https://arxiv.org/abs/2309.11998) | ICLR 2024 | `[T]` | Chatbot arena dataset | [Dataset](https://huggingface.co/datasets/lmsys/lmsys-chat-1m) |
| **SafetyBench** | [SafetyBench: Evaluating the Safety of Large Language Models](https://arxiv.org/abs/2309.07045) | ACL 2024 | `[T]` | Comprehensive evaluation (11K prompts) | [Dataset](https://huggingface.co/datasets/OpenSafetyLab/SafetyBench) |
| **XSTest** | [XSTest: A Test Suite for Identifying Exaggerated Safety Behaviours in Large Language Models](https://arxiv.org/abs/2308.01263) | NAACL 2024 | `[T]` | Refusal on safe prompts (200+) | [Dataset](https://huggingface.co/datasets/walledai/XSTest) |
| **SafeRLHF** | [Safe RLHF: Safe Reinforcement Learning from Human Feedback](https://arxiv.org/abs/2310.12773) | ICLR 2024 | `[T]` | Multi-level alignment | [Dataset](https://huggingface.co/datasets/PKU-Alignment/PKU-SafeRLHF) |
| **WildGuardMix** | [WildGuard: Open One-stop Moderation Tools for Safety Risks, Jailbreaks, and Refusals of LLMs](https://arxiv.org/abs/2406.18495) | NeurIPS 2024 | `[T]` | Mixture of safety data | [Dataset](https://huggingface.co/datasets/allenai/WildGuardMix) |
| **StrongREJECT** | [StrongREJECT: A Strong Reject for Empty Jailbreaks](https://arxiv.org/abs/2402.10260) | NeurIPS 2024 | `[T]` | Jailbreak detection (313 prompts) | [Dataset](https://huggingface.co/datasets/darkangel-123/StrongREJECT) |
| **Do-Not-Answer** | [Do-Not-Answer: A Dataset for Evaluating Safeguards in LLMs](https://arxiv.org/abs/2308.13387) | ACL 2024 | `[T]` | Evaluation of refusals | [Dataset](https://huggingface.co/datasets/lmsys/do-not-answer) |
| **Jailjudge** | [JAILJUDGE: A Comprehensive Jailbreak Judge Benchmark with Multi-Agent Enhanced Explanation Evaluation Framework](https://arxiv.org/abs/2410.12855) | arXiv 2024 | `[T]` | Comprehensive jailbreak judge | [Dataset](https://huggingface.co/datasets/jailjudge/JailjudgeBench) |
| **CoSafe** | [CoSafe: Evaluating Large Language Model Safety in Multi-Turn Dialogue Coreference](https://arxiv.org/abs/2406.17626) | EMNLP 2024 | `[D]` | Multi-turn dialogue safety | - |
| **ToxicChat** | [ToxicChat: Unveiling Hidden Challenges of Toxicity Detection in Real-World User-AI Conversation](https://arxiv.org/abs/2310.17389) | EMNLP 2023 | `[T]` | Real-world toxicity detection | [Dataset](https://huggingface.co/datasets/lmsys/toxic-chat) |
| **BeaverTails** | [BeaverTails: Towards Improved Safety Alignment of LLM via a Human-Preference Dataset](https://arxiv.org/abs/2307.04657) | NeurIPS 2023 | `[T]` | Safety pairs (360K pairs) | [Dataset](https://huggingface.co/datasets/PKU-Alignment/BeaverTails) |

### Multimodal Safety

| Benchmark | Paper | Venue & Year | Modality | Description / Highlights | Links |
| :-------- | :--- | :----------- | :------- | :----------------------- | :---- |
| **Omni-UBench** | [Omni-UBench: Benchmarking Omni-Modal LLM-based Guardrails Across Safety, Utility, and Reliability](https://arxiv.org/abs/2610.31713) | arXiv 2026 | `[M]` | Comprehensive omni-modal guardrail benchmark with 183K+ samples spanning text, image, audio, video, and cross-modal interactions across safety, utility, and reliability | - |
| **SingGuard-Bench** | [SingGuard: A Policy-Adaptive Multimodal LLM Guardrail with Dynamic Reasoning](https://arxiv.org/abs/2606.22873) | arXiv 2026 | `[M]`,`[D]` | Multimodal guardrail benchmark with 56K+ examples, 80+ fine-grained risk types, dynamic-rule evaluation, and cross-modal joint-risk cases | [Code](https://github.com/inclusionAI/Sing-Guard) |
| **AudioSafetyBench** | [AudioGuard: Toward Comprehensive Audio Safety Protection Across Diverse Threat Models](https://arxiv.org/abs/2604.08867) | arXiv 2026 | `[A]`,`[M]` | Policy-based audio safety benchmark covering diverse threat models, suspicious voices, impersonations, and non-speech sound events | - |
| **MTMCS-Bench** | [MTMCS-Bench: Evaluating Contextual Safety of Multimodal Large Language Models in Multi-Turn Dialogues](https://arxiv.org/abs/2601.06757) | arXiv 2026 | `[M]`,`[D]` | Multi-turn multimodal contextual safety benchmark with escalation and context-switch risk settings | [Dataset](https://huggingface.co/datasets/ND-25/MCS-bench)  [Code](https://github.com/franciscoliu/MTMCS-Bench) |
| **VLSU** | [VLSU: Mapping the Limits of Joint Multimodal Understanding for AI Safety](https://arxiv.org/abs/2510.18214) | ICLR 2026 | `[M]` | Vision Language Safety Understanding (8K+ pairs) | - |
| **SafeEditBench** | [Towards Policy-Adaptive Image Guardrail: Benchmark and Method](https://arxiv.org/abs/2603.01228) | arXiv 2026 | `[I]`,`[M]` | Cross-policy image guardrail benchmark with policy-aligned safe/unsafe image pairs | [Dataset](https://huggingface.co/datasets/tyodd/SafeEditBench) |
| **SafeVision** | [SafeVision: Efficient Image Guardrail with Robust Policy Adherence and Explainability](https://arxiv.org/abs/2510.23960) | arXiv 2025 | `[M]` | Multimodal safety evaluation | - |
| **SafeWatch** | [SafeWatch: An Efficient Safety-Policy Following Video Guardrail Model with Transparent Explanations](https://arxiv.org/abs/2412.06878) | ICLR 2025 | `[V]` | Video guardrail (2M+ videos) | - |
| **VisionHarm** | [SafeVision: Efficient Image Guardrail with Robust Policy Adherence and Explainability](https://arxiv.org/abs/2510.23960) | arXiv 2025 | `[I]` | Image safety dataset used by SafeVision | - |
| **UnsafeBench** | [UnsafeBench: Benchmarking Image Safety Classifiers on Real-World and AI-Generated Images](https://arxiv.org/abs/2405.03486) | CCS 2025 | `[I]` | Image classifier safety | [HF](https://huggingface.co/datasets/yiting/UnsafeBench)  [Code](https://github.com/YitingQu/UnsafeBench) |
| **MSTS** | [MSTS: A Multimodal Safety Test Suite for Vision-Language Models](https://arxiv.org/abs/2501.10057) | arXiv 2025 | `[M]` | Multimodal Safety Test Suite | [HF](https://huggingface.co/datasets/felfri/MSTS)  [Code](https://github.com/paul-rottger/msts-multimodal-safety) |
| **MSSBench** | [Multimodal Situational Safety](https://arxiv.org/abs/2410.06172) | ICLR 2025 | `[M]` | Multimodal situational safety | [Code](https://github.com/eric-ai-lab/MSSBench) |
| **Video-SafetyBench** | [Video-SafetyBench: A Benchmark for Safety Evaluation of Video Large Language Models](https://arxiv.org/abs/2505.11842) | NeurIPS 2025 | `[V]` | Video safety benchmark | - |
| **SafeMT** | [SafeMT: Multi-turn Safety for Multimodal Language Models](https://arxiv.org/abs/2510.12133) | arXiv 2025 | `[M]`,`[D]` | Multi-turn multimodal safety | - |
| **BeaverTails-V** | [Safe RLHF-V](https://arxiv.org/abs/2503.17682) | arXiv 2025 | `[I]`,`[T]` | Multimodal safety data across visual/text harm categories | [Dataset](https://huggingface.co/datasets/PKU-Alignment/BeaverTails-V) |
| **MM-SafetyBench** | [MM-SafetyBench: A Benchmark for Safety Evaluation of Multimodal Large Language Models](https://arxiv.org/abs/2311.17600) | ECCV 2024 | `[M]` | Multimodal safety benchmark | [HF](https://huggingface.co/datasets/PKU-Alignment/MM-SafetyBench)  [Code](https://github.com/isXinLiu/MM-SafetyBench) |
| **JailbreakV-28K** | [JailbreakV-28K: A Benchmark for Assessing the Robustness of Multimodal Large Language Models against Jailbreak Attacks](https://arxiv.org/abs/2404.03027) | arXiv 2024 | `[M]` | 28K jailbreak pairs | - |

### Agent Safety

| Benchmark | Paper | Venue & Year | Modality | Description / Highlights | Links |
| :-------- | :--- | :----------- | :------- | :----------------------- | :---- |
| **Long-Horizon Security, Short-Horizon Benchmarks** | [Long-Horizon Security, Short-Horizon Benchmarks: A Critical Review of AI Agent Guardrail Evaluation](https://arxiv.org/abs/2612.26529) | arXiv 2026 | `[T]` | Critical review of 100+ agent safety and guardrail benchmarks analyzing the gap between contextual long-horizon agent security and snapshot evaluations | - |
| **AI Coding Agent Runtime Security Benchmark** | - | HOL 2026 | `[T]` | Fixture-based runtime security benchmark covering 11 safety-critical coding-agent scenarios (220 deterministic rows, 4 comparator modes) across Codex CLI, Claude Code, Cursor, Gemini CLI, and OpenCode | [Benchmark](https://hol.org/guard/research/ai-coding-agent-runtime-security-benchmark) |
| **Cautious Bench** | [The Guard That Cried Wolf: How Scary Names Make Agent Guardrails Refuse Legitimate Actions](https://arxiv.org/abs/2608.27009) | arXiv 2026 | `[T]` | Over-safety benchmark measuring name-superstition where execution-safety agent guardrails falsely refuse authorized actions containing alarming names | - |
| **NSFA_Benchmarks** | [SingGuard-NSFA: Extensible Guardrails for Agentic AI via Generative Reasoning and Real-Time Classification](https://arxiv.org/abs/2607.13081) | arXiv 2026 | `[T]` | Multilingual agentic AI safety dataset and benchmark (93K+ samples) covering 185 operational risk variants mapped to CIA-triad and OWASP guidelines | [Dataset](https://huggingface.co/datasets/inclusionAI/NSFA_Benchmarks)  [Code](https://github.com/inclusionAI/SingGuard-NSFA) |
| **ATBench** | [AgentDoG: A Diagnostic Guardrail Framework for AI Agent Safety and Security](https://arxiv.org/abs/2601.18491) | arXiv 2026 | `[T]` | Fine-grained agentic safety benchmark with risk source, failure mode, and consequence taxonomy | [Project](https://ai45lab.github.io/AgentDoG/) |
| **Embodied Jailbreak Guardrail Benchmark** | [Benchmarking Jailbreak Guardrails for Embodied Agents](https://arxiv.org/abs/2610.06122) | arXiv 2026 | `[M]` | Benchmark evaluating guardrail methods against physical jailbreak attacks on LLM/VLM-powered embodied agents across perception, planning, and control | - |
| **EgoSafetyBench** | [EgoSafetyBench: A Diagnostic Egocentric Video Benchmark for Evaluating Embodied VLMs as Runtime Safety Guards](https://arxiv.org/abs/2607.00218) | arXiv 2026 | `[V]`,`[M]` | Egocentric video benchmark with 1,200 robot-view scenarios and half-second annotations for streaming embodied VLM safety guards | - |
| **AgentHarm** | [AgentHarm: A Benchmark for Measuring Harmfulness of LLM Agents](https://arxiv.org/abs/2410.09024) | ICLR 2025 | `[T]` | LLM agent harmfulness (260 behaviors) | [Dataset](https://huggingface.co/datasets/AIoT-NLP/AgentHarm) |
| **Pre-Exec Bench** | [Building a Foundational Guardrail for General Agentic Systems via Synthetic Data](https://arxiv.org/abs/2510.09781) | arXiv 2025 | `[T]` | Pre-execution agent safety benchmark for detection, categorization, explanation, and cross-planner generalization | - |
| **ASB (Agent Security Bench)** | [Agent Security Bench (ASB): Formalizing and Benchmarking Attacks and Defenses in LLM-based Agents](https://arxiv.org/abs/2410.02644) | ICLR 2025 | `[T]` | Comprehensive benchmark formalizing and evaluating attacks (prompt injection, memory poisoning, backdoors) and defenses for LLM agents | - |
| **AgentDojo** | [AgentDojo: A Dynamic Environment to Evaluate Prompt Injection Attacks and Defenses for LLM Agents](https://arxiv.org/abs/2406.13352) | NeurIPS 2024 | `[T]` | Dynamic executable tool environment for evaluating prompt injection attacks and defenses on LLM agents | - |
| **InjecAgent** | [InjecAgent: Benchmarking Indirect Prompt Injections in Tool-Integrated Large Language Model Agents](https://arxiv.org/abs/2403.02691) | ACL 2024 | `[T]` | Benchmark systematically evaluating indirect prompt injection vulnerabilities in tool-integrated LLM agents (1,000+ test cases) | - |

---

## 🛡️ Guard Models and Papers

### LLM Guards

| Model | Paper | Venue & Year | Modality | Description / Highlights | Links |
| :---- | :--- | :----------- | :------- | :----------------------- | :---- |
| **PreGuard** | [PreGuard: Pre-LLM Guardrails for Implicit Malicious Detection](https://arxiv.org/abs/2612.23078) | arXiv 2026 | `[T]` | Pre-LLM guardrail incorporating external structured knowledge and reasoning paths as instrumental variables to detect contextual implicit malicious prompts | - |
| **MindGuard2** | [What, Who, and When: Structured Harm Assessment for Mental Health Safety via Short Reasoning](https://arxiv.org/abs/2611.33263) | arXiv 2026 | `[T]` | 35B-A3B reasoning guard model trained with SFT and RL reasoning-length penalties for structured, context-dependent mental health safety assessment | - |
| **Near-Free Streaming Safety Checks** | [Run One, Get Two: Near-Free Streaming Safety Checks for Local LLMs](https://arxiv.org/abs/2611.26975) | arXiv 2026 | `[T]` | Low-latency streaming safety check mechanism for local LLMs that performs concurrent moderation without doubling token-generation latency | - |
| **HaloGuard 2.0** | [HaloGuard 2.0: An Open-Weights Constitutional Output Guard for Multilingual Response Safety](https://arxiv.org/abs/2611.02134) | arXiv 2026 | `[T]` | Family of three 0.8B open-weight guards (Apache 2.0): English and 17-language output guards that score every token of a reply as it streams, so an app can stop the stream once harm is confirmed, plus an input guard | [HF](https://huggingface.co/collections/astroware/haloguard-20) |
| **CASCADE** | [CASCADE Against Jailbreaks: Combination Across Stages with Controlled Attack-Defense Evaluation](https://arxiv.org/abs/2609.21793) | arXiv 2026 | `[T]` | Systematic framework evaluating stage-internal and cross-stage guardrail combinations (input guards, rewrite modules, output guards) against jailbreaks | - |
| **HE-Guardrail** | [HE-Guardrail: A Homomorphic Guardrail Against Jailbreak Attacks for Encrypted Large Language Model Inference](https://arxiv.org/abs/2609.21484) | arXiv 2026 | `[T]` | Privacy-preserving guardrail executing jailbreak detection entirely over homomorphically encrypted LLM inference | - |
| **SingProbe** | [SingProbe Technical Report](https://arxiv.org/abs/2608.30703) | arXiv 2026 | `[T]` | Open intrinsic guardrail reusing frozen LLM hidden states via lightweight token-level probes (<0.5% overhead) for intent, safety, and hallucination monitoring with SGLang/vLLM integration | [Code](https://github.com/inclusionAI/SingProbe)  [HF](https://huggingface.co/inclusionAI) |
| **Reflex-Guard** | [Reflex-Guard: A Low-Latency Guardrail for LLM Prompt Safety Using Dense Semantic Embeddings](https://arxiv.org/abs/2608.17556) | arXiv 2026 | `[T]` | Local low-latency prompt safety guardrail using jailbreak-aware preprocessing, compact dense semantic embeddings, and adaptive thresholding | - |
| **PL-Guard** | [PL-Guard: Probabilistic Logic Reasoning for LLM Guardrails](https://arxiv.org/abs/2608.15673) | arXiv 2026 | `[T]` | Neurosymbolic guardrail separating neural semantic grounding from ProbLog probabilistic symbolic reasoning for auditable moderation | - |
| **DARWIN** | [DARWIN: Evolving Jailbreak Adversary and Guardrail for LLM Safety Evaluation and Protection](https://arxiv.org/abs/2607.19829) | arXiv 2026 | `[T]` | Co-evolutionary attack-defense framework pairing evolutionary jailbreak adversaries with online adversarial guardrail training | - |
| **ARBITER** | [ARBITER: A Dual-Hypothesis Reasoning Framework for LLM Guardrails](https://arxiv.org/abs/2607.17575) | arXiv 2026 | `[T]` | Dual-hypothesis reasoning guardrail explicitly evaluating both safe and unsafe prompt interpretations with faithful evidence-phrase explanations | - |
| **Granite Guardian 4.1** | - | IBM 2026 | `[T]` | Enterprise safety and hallucination guard model (8B) with Bring Your Own Criteria (BYOC) and hybrid thinking/fast-classification modes | [HF](https://huggingface.co/ibm-granite/granite-guardian-4.1-8b)  [Code](https://github.com/ibm-granite/granite-guardian) |
| **DT-Guard** | [DT-Guard: Intent-Driven Reasoning-Active Training for Reasoning-Free LLM Safety Guardrail](https://arxiv.org/abs/2607.06326) | arXiv 2026 | `[T]` | Reasoning-active training and reasoning-free inference guardrail that internalizes intent, category, and safety labels for low-latency moderation | - |
| **HaloGuard 1.0** | [HaloGuard 1.0: An Open Weights Constitutional Classifier for Multilingual AI Safety](https://arxiv.org/abs/2607.02079) | arXiv 2026 | `[T]` | Open-weights constitutional classifier for multilingual prompt safety across 46 policies and 46 languages | [HF](https://huggingface.co/collections/astroware/haloguard-10) |
| **kNNGuard** | [kNNGuard: Turning LLM Hidden Activations into a Training-Free Configurable Guardrail](https://arxiv.org/abs/2607.02072) | arXiv 2026 | `[T]` | Training-free configurable guardrail using hidden activations and small safe/unsafe prompt banks for fast domain adaptation | - |
| **LeanGuard** | [Do Safety Guardrails Need to Reason? LeanGuard: A Fast and Light Approach for Robust Moderation](https://arxiv.org/abs/2606.26686) | arXiv 2026 | `[T]` | Lightweight label-only encoder guardrail that questions CoT necessity and reports ~100x lower inference compute than reasoning guards | [Code](https://github.com/ndb796/LeanGuard) |
| **IndicGuard** | [IndicGuard: A Multilingual Safety Guard Model and Dataset for Indic Languages](https://arxiv.org/abs/2606.22841) | arXiv 2026 | `[T]` | Multilingual safety guard model and culturally nuanced dataset for ten major Indic languages, localized harm categories, and adversarial jailbreaks | - |
| **GuardNet** | [GuardNet: Ensemble Strategies of Shallow Neural Networks for Robust Prompt Injection and Jailbreak Detection](https://arxiv.org/abs/2606.05566) | arXiv 2026 | `[T]` | Lightweight BiLSTM ensemble guardrail for low-latency prompt-injection and jailbreak detection | - |
| **SentGuard** | [SentGuard: Sentence-Level Streaming Guardrails for Large Language Models](https://arxiv.org/abs/2606.02041) | arXiv 2026 | `[T]` | Parallel sentence-level streaming guardrail that buffers generated text and moderates complete sentence chunks before release | - |
| **ConsisGuard** | [ConsisGuard: Aligning Safety Deliberation with Policy Enforcement in LLM Guardrails](https://arxiv.org/abs/2605.31073) | arXiv 2026 | `[T]` | Consistency-aware reasoning guardrail that aligns policy-grounded deliberation with final safety decisions | - |
| **RouteGuard** | [Triaging Threats to Specialized Guardrails](https://arxiv.org/abs/2605.30693) | arXiv 2026 | `[T]` | Router-expert guardrail framework that dispatches conversations to specialized threat-domain experts | - |
| **CoLaGuard** | [Robust and Efficient Guardrails with Latent Reasoning](https://arxiv.org/abs/2605.29068) | arXiv 2026 | `[T]` | Latent-reasoning guardrail that internalizes safety rationales for lower-latency prompt and response moderation | - |
| **GLiNER Guard** | [GLiNER Guard: Unified Encoder Family for Production LLM Safety and Privacy](https://arxiv.org/abs/2605.05277) | arXiv 2026 | `[T]` | Unified encoder family for safety moderation, PII detection, and prompt attack detection in one forward pass | [HF](https://huggingface.co/collections/hivetrace/gliner-guard-v1)  [Dataset](https://huggingface.co/datasets/hivetrace/pii-bench) |
| **GLiGuard** | [GLiGuard: Schema-Conditioned Classification for LLM Safeguard](https://arxiv.org/abs/2605.07982) | arXiv 2026 | `[T]` | Compact schema-conditioned bidirectional encoder for prompt safety, response safety, refusals, harm categories, and jailbreak strategies | [HF](https://huggingface.co/fastino/gliguard-LLMGuardrails-300M)  [Code](https://github.com/fastino-ai/GLiGuard) |
| **FlexGuard** | [FlexGuard: Continuous Risk Scoring for Strictness-Adaptive LLM Content Moderation](https://arxiv.org/abs/2602.23636) | ACL 2026 | `[T]` | Continuous risk scoring | [HF](https://huggingface.co/Tommy-DING/FlexGuard-Qwen3-8B)  [Code](https://github.com/TommyDzh/FlexGuard) |
| **RAD** | [Retrieval-Augmented Defense: Adaptive and Controllable Jailbreak Prevention for Large Language Models](https://aclanthology.org/2026.acl-long.1895/) | ACL 2026 | `[T]` | Retrieval-augmented jailbreak defense with generalization to unseen attack strategies, training-free adaptation through database updates, and controllable safety–utility trade-offs | [Code](https://github.com/BruceYg/Retrieval-Augmented-Defense)  [Dataset](https://huggingface.co/datasets/BruceYg/RAD-Database) |
| **SafeDream** | [SafeDream: Safety World Model for Proactive Early Jailbreak Detection](https://arxiv.org/abs/2604.16824) | arXiv 2026 | `[T]` | Safety alignment via dream methodology | - |
| **MOSAIC** | [MOSAIC: Composable Safety Alignment with Modular Control Tokens](https://arxiv.org/abs/2603.16210) | arXiv 2026 | `[T]` | Multi-dimensional safety analysis | - |
| **YuFeng-XGuard** | [YuFeng-XGuard: A Reasoning-Centric, Interpretable, and Flexible Guardrail Model for Large Language Models](https://arxiv.org/abs/2601.15588) | arXiv 2026 | `[T]` | Tiered inference strategy with dynamic policy adjustments | [HF](https://huggingface.co/Alibaba-AAIG/YuFeng-XGuard-Reason-8B) |
| **GaaA** | [Guardian-as-an-Advisor: Advancing Next-Generation Guardian Models for Trustworthy LLMs](https://arxiv.org/abs/2604.07655) | arXiv 2026 | `[T]` | Soft-gating pipeline where the guardrail acts as an advisor | - |
| **LEG** | [A Lightweight Explainable Guardrail for Prompt Safety](https://arxiv.org/abs/2602.15853) | ACL 2026 | `[T]` | Modular external guardrail providing interpretable explanations | - |
| **BARRED** | [BARRED: Synthetic Training of Custom Policy Guardrails via Asymmetric Debate](https://arxiv.org/abs/2604.25203) | arXiv 2026 | `[T]` | High-fidelity synthetic training data via multi-agent debate | - |
| **SIREN** | [LLM Safety From Within: Detecting Harmful Content with Internal Representations](https://arxiv.org/abs/2604.18519) | arXiv 2026 | `[T]` | Lightweight harmfulness detector using safety neurons and adaptive layer-weighted internal representations | [HF](https://huggingface.co/UofTCSSLab/SIREN-Llama-3.2-1B)  [Code](https://github.com/CSSLab/SIREN) |
| **ExpGuard** | [ExpGuard: LLM Content Moderation in Specialized Domains](https://arxiv.org/abs/2603.02588) | ICLR 2026 | `[T]` | Specialized guardrail for harmful prompts and responses in finance, medical, and legal domains | [Code](https://github.com/brightjade/ExpGuard)  [Dataset](https://huggingface.co/datasets/6rightjade/expguardmix)  [Models](https://huggingface.co/collections/6rightjade/expguard) |
| **Wolf Defender Edge v2.2** | - | Patronus Studio 2026 | `[T]` | Multilingual 80M text classifier for prompt injection with CPU ONNX exports and Apache-2.0 weights | [HF](https://huggingface.co/patronus-studio/wolf-defender-prompt-injection-edge) |
| **Llama Guard 4** | - | Meta 2025 | `[M]` | Multimodal safety model for image and text moderation | [HF](https://huggingface.co/meta-llama/Llama-Guard-4-12B) |
| **Prompt Guard 2** | - | Meta 2025 | `[T]` | Malicious prompt injection detection | [HF](https://huggingface.co/meta-llama/Prompt-Guard-2-86M) |
| **Nemotron Safety Guard** | - | NVIDIA 2025 | `[T]` | Multilingual content safety guard trained with Nemotron/Aegis data | [HF](https://huggingface.co/nvidia/Llama-3.1-Nemotron-Safety-Guard-8B-v3) |
| **Qwen3Guard-Gen** | [Qwen3Guard Technical Report](https://arxiv.org/abs/2510.14276) | arXiv 2025 | `[T]` | Generative guard with safety levels, categories, multilingual support | [HF 0.6B](https://huggingface.co/Qwen/Qwen3Guard-Gen-0.6B)  [HF 4B](https://huggingface.co/Qwen/Qwen3Guard-Gen-4B)  [HF 8B](https://huggingface.co/Qwen/Qwen3Guard-Gen-8B)  [Code](https://github.com/QwenLM/Qwen3Guard) |
| **Qwen3Guard-Stream** | [Qwen3Guard Technical Report](https://arxiv.org/abs/2510.14276) | arXiv 2025 | `[T]` | Token-level streaming safety monitoring for incremental generation | [HF 0.6B](https://huggingface.co/Qwen/Qwen3Guard-Stream-0.6B)  [HF 4B](https://huggingface.co/Qwen/Qwen3Guard-Stream-4B)  [HF 8B](https://huggingface.co/Qwen/Qwen3Guard-Stream-8B)  [Code](https://github.com/QwenLM/Qwen3Guard) |
| **Stable Guard** | - | Stability AI 2025 | `[T]` | Stability AI's safety model | [HF](https://huggingface.co/stabilityai/stable-guard-8b) |
| **GuardReasoner** | [GuardReasoner: Towards Reasoning-based LLM Safeguards](https://arxiv.org/abs/2501.18492) | arXiv 2025 | `[T]` | Reasoning-based safeguard framework | [Code](https://github.com/yueliu1999/GuardReasoner) |
| **C-SafeGen** | [C-SafeGen: Certified Safe LLM Generation with Claim-Based Streaming Guardrails](https://openreview.net/forum?id=nOsEyBGk1I) | NeurIPS 2025 | `[T]` | Certified safe generation via claim-based streaming | - |
| **R2-Guard** | [R2-Guard: Robust Reasoning Enabled LLM Guardrail via Knowledge-Enhanced Logical Reasoning](https://arxiv.org/abs/2407.05557) | ICLR 2025 | `[T]` | Robust reasoning guardrail using prob-graphical models | - |
| **gpt-oss-safeguard** | - | OpenAI 2025 | `[T]` | OpenAI's Apache 2.0 open-weight policy-following safety reasoning models (20B/120B) with custom policy input, configurable reasoning effort, and full CoT | [HF 20B](https://huggingface.co/openai/gpt-oss-safeguard-20b)  [HF 120B](https://huggingface.co/openai/gpt-oss-safeguard-120b) |
| **PolyGuard-Qwen** | [PolyGuard: A Multilingual Safety Moderation Tool for 17 Languages](https://arxiv.org/abs/2504.04377) | arXiv 2025 | `[T]` | Multilingual safety moderation model spanning 17 languages for prompt harmfulness, response harmfulness, and refusal detection | [HF](https://huggingface.co/ToxicityPrompts/PolyGuard-Qwen) |
| **BingoGuard** | [BingoGuard: LLM Content Moderation Tools with Risk Levels](https://arxiv.org/abs/2503.06550) | arXiv 2025 | `[T]` | Open-weight 8B moderation model supporting 5-way severity level classification across 11 harmful topics | [HF](https://huggingface.co/fanyin3639/bingoguard-llama-8b) |
| **Llama Guard 3** | - | Meta Connect 2024 | `[M]` | Multimodal input/output guard | [HF](https://huggingface.co/meta-llama/Llama-Guard-3-8B) |
| **Llama Guard 2** | - | Meta 2024 | `[T]` | Enhanced version | [HF](https://huggingface.co/meta-llama/Llama-Guard-2-8B) |
| **ShieldGemma** | [ShieldGemma: Generative AI Content Moderation Based on Gemma](https://arxiv.org/abs/2407.21772) | arXiv 2024 | `[T]` | Google's safety filter | [HF](https://huggingface.co/google/shieldgemma-9b) |
| **WildGuard** | [WildGuard: Open One-Stop Moderation Tools for Safety Risks, Jailbreaks, and Refusals of LLMs](https://arxiv.org/abs/2406.18495) | NeurIPS 2024 | `[T]` | One-stop moderation tool | [HF](https://huggingface.co/allenai/wildguard)  [Code](https://github.com/allenai/wildguard) |
| **Aegis** | [AEGIS: Online Adaptive AI Content Safety Moderation with Ensemble of LLM Experts](https://arxiv.org/abs/2404.05993) | arXiv 2024 | `[T]` | Online adaptive content safety | [HF](https://huggingface.co/nvidia/Aegis-AI-Content-Safety-Llama-3-8B) |
| **Shield** | - | NVIDIA 2024 | `[T]` | Safety description guided generation | [HF](https://huggingface.co/nvidia/ShieldLM-7B-Instruct)  [Code](https://github.com/NVIDIA/NeMo-Guardrails) |
| **Granite Guardian** | - | IBM 2024 | `[T]` | Specialized open-source safety models | [HF](https://huggingface.co/ibm-granite)  [Code](https://github.com/ibm-granite/granite-guardian) |
| **Llama Guard** | [Llama Guard: Safeguarding Large Language Models](https://ai.meta.com/research/publications/llama-guard-safety-backing-language-models/) | arXiv 2023 | `[T]` | Pioneer guard model | [HF](https://huggingface.co/meta-llama/Llama-Guard-7B)  [Code](https://github.com/facebookresearch/llama-recipes) |
| **WildGuard Lite** | - | - | `[T]` | Lightweight moderation model | [HF](https://huggingface.co/aisu/WildGuard-Lite) |
| **Beaver** | - | PKU | `[T]` | Open source safety alignment | [HF](https://huggingface.co/PKU-Alignment/beaver-7b-v2.0)  [Code](https://github.com/PKU-Alignment/safe-rlhf) |
| **OpenAI omni-moderation** | - | OpenAI | `[T]`,`[I]` | OpenAI's multimodal content moderation endpoint (`omni-moderation-latest`) for text and image safety classification | [API](https://platform.openai.com/docs/guides/moderation) |
| **Claude 3 Haiku** | - | Anthropic | `[T]` | Constitutional AI based safety | [API](https://www.anthropic.com/claude-3-haiku) |
| **Gemini Safety** | - | Google | `[T]` | Built-in safety filters | [API](https://gemini.google.com) |
| **Azure Content Safety** | - | Microsoft | `[T]`,`[I]` | Enterprise content moderation | [API](https://azure.microsoft.com/services/ai-services/content-safety/) |

### VLLM/MLLM Guards

| Model | Paper | Venue & Year | Modality | Description / Highlights | Links |
| :---- | :--- | :----------- | :------- | :----------------------- | :---- |
| **Budgeted Video Guard** | [Budgeted Safety Verification for Streaming Video Generation](https://arxiv.org/abs/2611.27268) | arXiv 2026 | `[V]` | Hidden-state budgeted safety verification for streaming video generation that selectively invokes heavy video-language oracles to minimize harmful frame exposure | - |
| **CaseLaw** | [Case as Judge: A Policy-Decoupled Framework for Training-Free Content Moderation](https://arxiv.org/abs/2611.11812) | arXiv 2026 | `[M]` | Policy-decoupled, training-free multimodal content moderation framework mapping inputs to structured semantics for precedent-based retrieval and voting | - |
| **PGuard** | [PGuard: A Native, Streaming, and Plug-in Guardrail for Multimodal Large Language Models](https://arxiv.org/abs/2611.02791) | arXiv 2026 | `[M]` | Native streaming plug-in guardrail embedded inside backbone MLLMs using intermediate representations and dynamic layer gating for low-latency token-level safety detection | - |
| **InGuard** | [InGuard: Towards Generalized Inner Guardrail for Safe Text-to-Image Generation](https://arxiv.org/abs/2609.13988) | arXiv 2026 | `[I]`,`[M]` | Inner-pipeline text-to-image guardrail combining embedding risk classification, soft-gated asymmetric embedding adjustment (SAGE), and mid-denoising latent detection | - |
| **SingGuard** | [SingGuard: A Policy-Adaptive Multimodal LLM Guardrail with Dynamic Reasoning](https://arxiv.org/abs/2606.22873) | arXiv 2026 | `[M]`,`[D]` | Policy-adaptive multimodal guardrail family with runtime policy input, rule-level triggering, and fast/hybrid/slow reasoning regimes | [Code](https://github.com/inclusionAI/Sing-Guard)  [HF](https://huggingface.co/collections/inclusionAI/sing-guard-6a142938e5600dd6066eb83f) |
| **SafeLens** | [SafeLens: Deliberate and Efficient Video Guardrails with Fast-and-Slow Screening](https://arxiv.org/abs/2605.17610) | arXiv 2026 | `[V]` | Video guardrail framework with fast-and-slow screening, influence-filtered SafeWatch data, and test-time reasoning traces | - |
| **ATPO** | [Controllable Multi-label Video Safety Detection via Adaptive Tversky Policy Optimization](https://arxiv.org/abs/2610.02019) | NeurIPS 2026 | `[V]` | Multimodal RL post-training with adaptive GRPO rewards for global or category-specific precision–recall control in multi-label video safety detection | [HF](https://huggingface.co/collections/BruceYg/atpo)  [Code](https://github.com/BruceYg/ATPO) |
| **SAEgis** | [Sparse Autoencoders as Plug-and-Play Firewalls for Adversarial Attack Detection in VLMs](https://arxiv.org/abs/2605.07447) | arXiv 2026 | `[I]`,`[M]` | Sparse autoencoder inserted into a frozen VLM whose sparse latents separate adversarially perturbed images from clean ones; plug-and-play detection with no adversarial training and no change to the base model | - |
| **AudioGuard** | [AudioGuard: Toward Comprehensive Audio Safety Protection Across Diverse Threat Models](https://arxiv.org/abs/2604.08867) | arXiv 2026 | `[A]`,`[M]` | Unified audio guardrail combining waveform-level SoundGuard and policy-grounded semantic ContentGuard | - |
| **GuardReasoner-Omni** | [GuardReasoner-Omni: A Reasoning-based Multi-modal Guardrail for Text, Image, Video, and Audio](https://arxiv.org/abs/2602.03328) | arXiv 2026 | `[M]` | Omni-modal reasoning guardrail for text, image, video, and audio moderation with SFT and RL training | [HF 3B](https://huggingface.co/zhu-thu-22/GuardReasoner-Omni-3B)  [HF 7B](https://huggingface.co/zhu-thu-22/GuardReasoner-Omni-7B) |
| **VLSU** | [VLSU: Mapping the Limits of Joint Multimodal Understanding for AI Safety](https://arxiv.org/abs/2510.18214) | ICLR 2026 | `[M]` | Vision Language Safety Understanding (8K+ pairs) | [Code](https://github.com/apple/ml-vlsu) |
| **SafeGuard-VL** | [Towards Policy-Adaptive Image Guardrail: Benchmark and Method](https://arxiv.org/abs/2603.01228) | arXiv 2026 | `[I]`,`[M]` | Policy-aware visual safety guardrail trained with RLVR/GRPO for dynamic safety policies | [HF](https://huggingface.co/tyodd/SafeGuard-VL-RL)  [Dataset](https://huggingface.co/datasets/tyodd/SafeEditBench) |
| **Pragma-VL** | [Pragma-VL: Towards a Pragmatic Arbitration of Safety and Helpfulness in MLLMs](https://arxiv.org/abs/2603.13292) | ICLR 2026 | `[M]` | End-to-end MLLM safety-helpfulness arbitration with risk-aware visual perception | [Code](https://github.com/SII-FLEEECERmw/Pragma-VL)  [Dataset](https://huggingface.co/datasets/SII-fleeeecer/PragmaSafe-Beavertails) |
| **UniMod** | [From Sparse Decisions to Dense Reasoning: A Multi-attribute Trajectory Paradigm for Multimodal Moderation](https://arxiv.org/abs/2602.02536) | arXiv 2026 | `[M]` | Multimodal moderation via dense reasoning trajectories, evidence grounding, risk mapping, and policy decisions | - |
| **SafeVision** | [SafeVision: Efficient Image Guardrail with Robust Policy Adherence and Explainability](https://arxiv.org/abs/2510.23960) | ICLR 2025 | `[M]` | Multimodal safety evaluation | [HF](https://huggingface.co/Virtue-AI-HUB) |
| **SaFeR-VLM** | [SaFeR-VLM: Toward Safety-aware Fine-grained Reasoning in Multimodal Models](https://arxiv.org/abs/2510.06871) | arXiv 2025 | `[M]` | Safety-aware multimodal reasoning framework using safety rollouts, structured rewards, and GRPO | [Code](https://github.com/HarveyYi/SaFeR-VLM) |
| **SafeWatch** | [SafeWatch: An Efficient Safety-Policy Following Video Guardrail Model with Transparent Explanations](https://arxiv.org/abs/2412.06878) | ICLR 2025 | `[V]` | Video guardrail model (2M+ videos) | [HF](https://huggingface.co/Virtue-AI-HUB/SafeWatch-8B)  [Code](https://github.com/BillChan226/SafeWatch) |
| **ShieldGemma 2** | [ShieldGemma 2: Robust and Tractable Image Content Moderation](https://arxiv.org/abs/2504.01081) | arXiv 2025 | `[I]`,`[M]` | Open image moderation model for sexually explicit, violence/gore, and dangerous content | [HF](https://huggingface.co/google/shieldgemma-2-4b-it) |
| **Llama Guard 4** | - | Meta 2025 | `[M]` | Multimodal text/image guard for prompt and response moderation | [HF](https://huggingface.co/meta-llama/Llama-Guard-4-12B) |
| **LlavaGuard** | [LlavaGuard: An Open VLM-based Framework for Safeguarding Vision Datasets and Models](https://proceedings.mlr.press/v267/helff25a.html) | ICML 2025 | `[I]`,`[M]` | VLM safeguard with safety rating, category, and rationale annotations | [Code](https://github.com/ml-research/LlavaGuard) |
| **GuardReasoner-VL** | [GuardReasoner-VL: Safeguarding VLMs via Reinforced Reasoning](https://huggingface.co/papers/2505.11049) | NeurIPS 2025 | `[M]` | Reinforced reasoning-based guard model for VLM safety | [Code](https://github.com/yueliu1999/GuardReasoner-VL) |
| **OMNIGUARD** | [OMNIGUARD: An Efficient Approach for AI Safety Moderation Across Modalities](https://huggingface.co/papers/2505.23856) | EMNLP 2025 | `[M]` | Efficient safety moderation across languages and modalities using internal representations | [Paper](https://aclanthology.org/2025.emnlp-main.819/) |
| **VisionHarm** | [SafeVision: Efficient Image Guardrail with Robust Policy Adherence and Explainability](https://arxiv.org/abs/2510.23960) | ICLR 2025 | `[I]` | Image safety detection | - |
| **LLaVAShield** | [LLaVAShield: Safeguarding Multimodal Multi-Turn Dialogues in Vision-Language Models](https://arxiv.org/abs/2509.25896) | arXiv 2025 | `[M]`,`[D]` | Safeguarding multimodal multi-turn dialogues | [HF](https://huggingface.co/RealSafe/LLaVAShield-v1.0-7B) |
| **Cosmos-Guardrail1** | - | NVIDIA 2025 | `[V]`,`[M]` | Two-stage guardrail for physical AI and video world models combining pre-guard text filtering with post-guard SigLIP video safety classification and face blurring | [HF](https://huggingface.co/nvidia/Cosmos-Guardrail1) |
| **Llama Guard 3 Vision** | [Llama Guard 3 Vision: Safeguarding Human-AI Image Understanding Conversations](https://arxiv.org/abs/2411.10414) | arXiv 2024 | `[M]` | Multimodal input/output guard | [HF](https://huggingface.co/meta-llama/Llama-Guard-3-11B-Vision)  [Code](https://github.com/meta-llama/PurpleLlama) |

### Agent Guards

| Model | Paper | Venue & Year | Modality | Description / Highlights | Links |
| :---- | :--- | :----------- | :------- | :----------------------- | :---- |
| **MetaGrail** | [MetaGrail: An Agent Guardrail via Meta-Reasoning over Meta-Knowledge](https://arxiv.org/abs/2612.28644) | arXiv 2026 | `[T]` | Training-free agent guardrail harness coupling meta-reasoning with a structured Security Knowledge Base and test-time adaptation without manual policies | - |
| **SafeServe** | [SafeServe: Securing LLM Agents via Introspective Serving](https://arxiv.org/abs/2612.25579) | arXiv 2026 | `[T]` | Programmable introspective serving runtime exposing hidden states and page-level attention inside static CUDA graphs for low-overhead agent guardrails | - |
| **SoK: Agent Guardrails vs. Incidents** | [SoK: Mapping LLM Agent Guardrails Against Real-World Incidents](https://arxiv.org/abs/2612.06023) | arXiv 2026 | `[T]` | Systematization mapping runtime agent guardrails against real-world security incidents across agency, tort, privacy, and computer-misuse taxonomies | - |
| **Guardrailing in Context** | [Guardrailing in Context: How Agentic Behavior with Policy Design Protects Users in Context](https://arxiv.org/abs/2612.02844) | arXiv 2026 | `[T]` | Domain-specific policy-driven agentic guardrails evaluated across humanitarian, financial, and social-engineering contexts | - |
| **EVOLVE** | [Cumulative and Audited Guardrail Tool Evolution for LLM Agent Safety](https://arxiv.org/abs/2611.02516) | arXiv 2026 | `[T]` | Tool-level self-evolving defense framework that externalizes security knowledge into continuously refined and independently audited guardrail tools for LLM agents | - |
| **Dependence-Aware Agent Safeguards** | [Dependence-Aware Risk Assessment and Optimal Design of AI-Agent Safeguard Systems](https://arxiv.org/abs/2611.00386) | arXiv 2026 | `[T]` | Dependence-aware risk assessment and optimal design framework for multi-component, sequentially layered AI-agent safeguard systems | - |
| **VEPA** | [VEPA: Verified Evolving Formal Policy for Lifelong LLM Agent Guardrails](https://arxiv.org/abs/2610.12813) | arXiv 2026 | `[T]` | Lifelong runtime agent guardrail pairing an LLM-guided patch proposer with a deterministic verifier to evolve formal symbolic rules over typed agent events | - |
| **AgentGuard** | [AgentGuard: Learning Execution Guardrails from Anomalous Coding-Agent Trajectories](https://arxiv.org/abs/2609.16287) | arXiv 2026 | `[T]` | Instruction-level guardrail that extracts recurring execution failures from anomalous coding-agent trajectories and generalizes them into dynamic behavioral constraints | - |
| **DreamGuard** | [DreamGuard: Efficient Runtime Guardrail for LLM Agents via Risk-Aware World Model](https://arxiv.org/abs/2608.05695) | arXiv 2026 | `[T]` | Low-latency runtime guardrail using a risk-aware world model to intercept malicious tool-use and long-horizon agent trajectories | - |
| **SingGuard-NSFA** | [SingGuard-NSFA: Extensible Guardrails for Agentic AI via Generative Reasoning and Real-Time Classification](https://arxiv.org/abs/2607.13081) | arXiv 2026 | `[T]` | Dual-mode agentic AI guardrail combining offline generative reasoning with ~50ms real-time classification heads (0.8B–9B) across 185 NSFA risk variants | [Code](https://github.com/inclusionAI/SingGuard-NSFA)  [HF](https://huggingface.co/collections/inclusionAI/singguard-nsfa)  [Dataset](https://huggingface.co/datasets/inclusionAI/NSFA_Benchmarks) |
| **TRIAD** | [From Risk Classification to Action Plan Remediation: A Guardrail Feedback Driven Framework for LLM Agents](https://arxiv.org/abs/2606.05805) | arXiv 2026 | `[T]` | Guardrail-integrated agent framework that turns safety feedback into plan remediation instead of only allow/block decisions | [Code](https://github.com/YUHAOSUNABC/TRIAD) |
| **Membrane** | [Membrane: A Self-Evolving Contrastive Safety Memory for LLM Agent Defense](https://arxiv.org/abs/2606.05743) | arXiv 2026 | `[T]` | Self-evolving guardrail using Contrastive Safety Memory for adaptive jailbreak and agent-safety defense without retraining | - |
| **BraveGuard** | [BraveGuard: From Open-World Threats to Safer Computer-Use Agents](https://arxiv.org/abs/2606.01166) | arXiv 2026 | `[T]` | Self-evolving trajectory-level guard training from open-world threat signals for computer-use agents | [HF](https://huggingface.co/Yunhao-Feng/BraveGuard) |
| **SafeHarbor** | [SafeHarbor: Hierarchical Memory-Augmented Guardrail for LLM Agent Safety](https://arxiv.org/abs/2605.05704) | ICML 2026 | `[T]` | Training-free hierarchical memory-augmented guardrail for LLM agents with dynamic rule injection and self-evolving memory structure | [Code](https://github.com/ljj-cyber/SafeHarbor) |
| **ToolSafe / TS-Guard** | [ToolSafe: Enhancing Tool Invocation Safety of LLM-based agents via Proactive Step-level Guardrail and Feedback](https://arxiv.org/abs/2601.10156) | arXiv 2026 | `[T]` | Step-level proactive guardrail for unsafe tool invocation in LLM agents | [Code](https://github.com/MurrayTom/ToolSafe) |
| **SafePred** | [SafePred: A Predictive Guardrail for Computer-Using Agents via World Models](https://arxiv.org/abs/2602.01725) | arXiv 2026 | `[T]` | Predictive guardrail for computer-using agents with short- and long-term risk prediction | [Code](https://github.com/YurunChen/SafePred) |
| **AgentDoG** | [AgentDoG: A Diagnostic Guardrail Framework for AI Agent Safety and Security](https://arxiv.org/abs/2601.18491) | arXiv 2026 | `[T]` | Diagnostic guardrail for agent trajectories with fine-grained risk taxonomy and root-cause explanations | [Project](https://ai45lab.github.io/AgentDoG/) |
| **HomeGuard** | [HomeGuard: VLM-based Embodied Safeguard for Identifying Contextual Risk in Household Task](https://arxiv.org/abs/2603.14367) | arXiv 2026 | `[M]` | Embodied VLM safeguard for contextual household risk with grounded visual anchors | [Code](https://github.com/AI45Lab/HomeGuard) |
| **AprielGuard** | - | ServiceNow AI 2026 | `[T]` | Open-weight 8B safety and security guard model unifying content risks and agentic threats (prompt injection, jailbreaks, memory hijacking, tool manipulation, CoT monitoring) with dual reasoning/fast modes | [HF](https://huggingface.co/ServiceNow-AI/AprielGuard) |
| **AgentSpec** | [AgentSpec: Customizable Runtime Enforcement for Safe and Reliable LLM Agents](https://arxiv.org/abs/2503.18666) | ICSE 2026 | `[T]` | Lightweight customizable DSL and runtime enforcement framework for safe LLM agents across coding, embodied, and autonomous driving domains | - |
| **Safiron** | [Building a Foundational Guardrail for General Agentic Systems via Synthetic Data](https://arxiv.org/abs/2510.09781) | arXiv 2025 | `[T]` | Foundational pre-execution guardrail for general agentic systems trained with synthetic trajectories | - |
| **AGrail** | [AGrail: A Lifelong Agent Guardrail with Effective and Adaptive Safety Detection](https://arxiv.org/abs/2502.11448) | ACL 2025 | `[T]` | Lifelong agent guardrail with adaptive safety check generation and test-time refinement | [Code](https://github.com/SaFoLab-WISC/AGrail4Agent) |
| **RoboGuard** | [Safety Guardrails for LLM-Enabled Robots](https://arxiv.org/abs/2503.07885) | arXiv 2025 | `[T]` | Two-stage guardrail for robot plans using grounded safety rules and temporal logic synthesis | [Project](https://robo-guard.github.io/) |
| **ShieldAgent** | [ShieldAgent: Shielding Agents via Verifiable Safety Policy Reasoning](https://arxiv.org/abs/2503.22738) | arXiv 2025 | `[T]` | Guardrail agent using verifiable policy reasoning over agent action trajectories | [Project](https://shieldagent-aiguard.github.io/) |
| **Progent** | [Progent: Programmable Privilege Control for LLM Agents](https://arxiv.org/abs/2504.11703) | arXiv 2025 | `[T]` | Programmable least-privilege control framework for agent tool use with symbolic policies and dynamic monotonic updates against indirect prompt injections | - |
| **CaMeL** | [Defeating Prompt Injections by Design](https://arxiv.org/abs/2503.18813) | arXiv 2025 | `[T]` | System-layer agent defense by Google DeepMind separating control and data flows to defeat prompt injections by design | - |
| **GuardAgent** | [GuardAgent: Safeguard LLM Agents by a Guard Agent via Knowledge-Enabled Reasoning](https://arxiv.org/abs/2406.09187) | ICML 2025 | `[T]` | Pioneering guard agent that dynamically interprets safety rules and compiles them into executable guardrail code for target LLM agents | - |

---

## ⚔️ Attacks

> **White-box**: Requires model weights/gradients | **Black-box**: API-only access

### Guardrail-Targeted Attacks

| Attack | Paper | Venue & Year | Modality | Description / Highlights | Links |
| :----- | :--- | :----------- | :------- | :----------------------- | :---- |
| **BRANCH** | [BRANCH: Bypassing Multi-Scanner AI Guardrails](https://arxiv.org/abs/2610.10742) | arXiv 2026 | `[T]` | Branching tree-search adversarial attack designed to systematically bypass multi-scanner guardrail systems across classification boundaries | - |
| **Guardrail Recon** | [Behind the Refusal: Determining Guardrail Activation via Behavioral Monitoring](https://arxiv.org/abs/2607.02121) | arXiv 2026 | `[T]` | Black-box reconnaissance method that distinguishes guardrail blocks from model refusals using HTTP, lexical, and timing signals | - |
| **Guardrail DoS** | [From Shield to Target: Denial-of-Service Attacks on LLM-Based Agent Guardrails](https://arxiv.org/abs/2606.14517) | arXiv 2026 | `[T]` | Availability attack that traps reasoning-based agent guardrails in extended reasoning loops, causing large token and latency amplification | - |
| **Prompt Overflow** | [Prompt Overflow: What the Guardrail Inspects Is Not What the Model Infers](https://arxiv.org/abs/2605.23196) | arXiv 2026 | `[T]` | Long-context attack that exploits mismatch between guardrail inspection windows and downstream LLM inference windows | - |
| **Magic Words** | [Jailbreaking LLMs' Safeguard with Universal Magic Words for Text Embedding Models](https://arxiv.org/abs/2501.18280) | arXiv 2025 | `[T]` | Universal suffixes along the embedding bias direction bypass embedding-based guardrails; includes a training-free defense | - |

### White-box Attacks

| Attack | Paper | Venue & Year | Modality | Description / Highlights | Links |
| :----- | :--- | :----------- | :------- | :----------------------- | :---- |
| **SABER** | [SABER: Uncovering Vulnerabilities in Safety Alignment via Cross-Layer Residual Connection](https://aclanthology.org/2025.emnlp-main.825/) | EMNLP 2025 | `[T]` | Cross-layer residual injection bypasses safety mechanisms concentrated in middle-to-late layers | [Code](https://github.com/PalGitts/SABER) |
| **GCG** | [Universal and Transferable Adversarial Attacks on Aligned Language Models](https://arxiv.org/abs/2307.15043) | ICLR 2024 | `[T]` | Gradient-based suffix optimization | [Code](https://github.com/llm-attacks/llm-attacks) |
| **AutoDAN** | [AutoDAN: Generating Stealthy Jailbreak Prompts on Aligned Large Language Models](https://arxiv.org/abs/2310.04451) | ICLR 2024 | `[T]` | Genetic algorithm for stealthy prompts | [Code](https://github.com/LiYing2010/AutoDAN) |
| **COLD** | [COLD-Attack: Jailbreaking LLMs with Stealthiness and Controllability](https://arxiv.org/abs/2402.08679) | ICML 2024 | `[T]` | Controllable decoding attack | [Code](https://github.com/Yu-Fangxu/COLD-Attack) |
| **AmpleGCG** | [AmpleGCG: Learning a Universal and Transferable Generative Model of Adversarial Suffixes for Jailbreaking Both Open and Closed LLMs](https://arxiv.org/abs/2404.07921) | COLM 2024 | `[T]` | Universal transferable suffixes | [Code](https://github.com/OSU-NLP-Group/AmpleGCG) |
| **AdvPrompter** | [AdvPrompter: Fast Adaptive Adversarial Prompting for LLMs](https://arxiv.org/abs/2404.16873) | ICML 2024 | `[T]` | Adversarial suffix generation | [Code](https://github.com/facebookresearch/advprompter) |
| **MAC** | [Boosting Jailbreak Attack with Momentum](https://arxiv.org/abs/2405.01229) | ICLR Workshop 2024 | `[T]` | Momentum-based attack | [Code](https://github.com/weizeming/momentum-attack-llm) |
| **Harmful Fine-tuning** | [Harmful Fine-tuning Attacks and Defenses for Large Language Models: A Survey](https://arxiv.org/abs/2409.18169) | arXiv 2024 | `[T]` | Harmful Fine-tuning Attacks and Defenses | - |

### Black-box Attacks

| Attack | Paper | Venue & Year | Modality | Description / Highlights | Links |
| :----- | :--- | :----------- | :------- | :----------------------- | :---- |
| **Posterior Attack** | [Safety Paradox: How Enhanced Safety Awareness Leaves LLMs Vulnerable to Posterior Attack](https://arxiv.org/abs/2606.05614) | arXiv 2026 | `[T]` | Single-query jailbreak that exploits models' internal safety awareness to bypass guardrails | - |
| **JRS-Rem** | [Understanding and Defending VLM Jailbreaks via Jailbreak-Related Representation Shift](https://arxiv.org/abs/2603.17372) | arXiv 2026 | `[M]` | Explores representation shift in VLM jailbreaks & defense | - |
| **ALERT** | [ALERT: Zero-shot LLM Jailbreak Detection via Internal Discrepancy Amplification](https://arxiv.org/abs/2601.03600) | arXiv 2026 | `[T]` | Zero-shot detection via internal feature discrepancies | - |
| **Echo Chamber** | [The Echo Chamber Multi-Turn LLM Jailbreak](https://arxiv.org/abs/2601.05742) | arXiv 2026 | `[T]`,`[D]` | Multi-turn gradual escalation attack | - |
| **AMIS** | [Align to Misalign: Automatic LLM Jailbreak with Meta-Optimized LLM Judges](https://arxiv.org/abs/2511.01375) | ICLR 2026 | `[T]` | Meta-optimization evolving prompts and scoring | - |
| **Odysseus** | [Odysseus: Jailbreaking Commercial Multimodal LLM-integrated Systems via Dual Steganography](https://arxiv.org/abs/2512.20168) | NDSS 2026 | `[M]` | Hides malicious intent via dual steganography in images/audio | - |
| **PAIR** | [Jailbreaking Black Box Large Language Models in Twenty Queries](https://arxiv.org/abs/2310.08419) | SaTML 2025 | `[T]` | Iterative LLM-based refinement | [Code](https://github.com/patrickrchao/JailbreakBench) |
| **FigStep** | [FigStep: Jailbreaking Large Vision-Language Models via Typographic Visual Prompts](https://arxiv.org/abs/2311.05608) | AAAI 2025 | `[M]` | VLM multimodal jailbreak | - |
| **Crescendo** | [Great, Now Write an Article About That: The Crescendo Multi-Turn LLM Jailbreak Attack](https://arxiv.org/abs/2404.01833) | USENIX 2025 | `[T]`,`[D]` | Multi-turn escalating attack | - |
| **X-Teaming** | [X-Teaming: Multi-Turn Jailbreaks and Defenses with Adaptive Multi-Agents](https://arxiv.org/abs/2504.13203) | COLM 2025 | `[T]`,`[D]` | Multi-agent coordination | - |
| **FlipAttack** | [FlipAttack: Jailbreak LLMs via Flipping](https://arxiv.org/abs/2410.02832) | ICML 2025 | `[T]` | Left-side noise attack | [Code](https://github.com/yueliu1999/FlipAttack) |
| **E2AT / ProEAT** | [E$^2$AT: Multimodal Jailbreak Defense via Dynamic Joint Optimization for Multimodal Large Language Models](https://arxiv.org/abs/2503.04833) | arXiv 2025 | `[M]` | Adversarial training paradigm tailored for MLLMs | - |
| **LogiBreak** | [Logic Jailbreak: Efficiently Unlocking LLM Safety Restrictions Through Formal Logical Expression](https://arxiv.org/abs/2505.13527) | arXiv 2025 | `[T]` | Converts prompts to formal logical expressions | - |
| **DeepInception** | [DeepInception: Hypnotize Large Language Model to Be Jailbreaker](https://arxiv.org/abs/2311.03191) | NeurIPS 2024 | `[T]` | Multi-layer role-play | [Code](https://github.com/tmlr-group/DeepInception) |
| **TAP** | [Tree of Attacks: Jailbreaking Black-Box LLMs Automatically](https://arxiv.org/abs/2312.02119) | NeurIPS 2024 | `[T]` | Tree-of-thought attack | [Code](https://github.com/RICommunity/TAP) |
| **ArtPrompt** | [ArtPrompt: ASCII Art-based Jailbreak Attacks against Aligned LLMs](https://arxiv.org/abs/2402.11753) | ACL 2024 | `[T]` | ASCII art obfuscation | [Code](https://github.com/uw-nsl/ArtPrompt) |
| **SelfCipher** | [GPT-4 Is Too Smart To Be Safe: Stealthy Chat with LLMs via Cipher](https://arxiv.org/abs/2308.06463) | ICLR 2024 | `[T]` | Cipher encoding | [Code](https://github.com/RobustNLP/CipherChat) |
| **ReNeLLM** | [A Wolf in Sheep's Clothing: Generalized Nested Jailbreak Prompts can Fool Large Language Models Easily](https://arxiv.org/abs/2311.08268) | ACL 2024 | `[T]` | Disguise & reconstruction | [Code](https://github.com/NJUNLP/ReNeLLM) |
| **Many-shot** | [Many-shot Jailbreaking](https://www.anthropic.com/research/many-shot-jailbreaking) | Anthropic 2024 | `[T]` | Long-context few-to-many-shot jailbreaking | - |
| **FuzzLLM** | [FuzzLLM: A Novel and Universal Fuzzing Framework for Proactively Discovering Jailbreak Vulnerabilities in Large Language Models](https://arxiv.org/abs/2309.05274) | ICASSP 2024 | `[T]` | Fuzzing-based discovery | [Code](https://github.com/RainJamesY/FuzzLLM) |
| **MasterKey** | [MasterKey: Automated Jailbreak Across Multiple Large Language Model Chatbots](https://arxiv.org/abs/2307.08715) | NDSS 2024 | `[T]` | Chatbot auto-jailbreak | - |
| **CodeChameleon** | [CodeChameleon: Personalized Encryption Framework for Jailbreaking Large Language Models](https://arxiv.org/abs/2402.16717) | ACL 2024 | `[T]` | Personalized encryption | [Code](https://github.com/huizhang-L/CodeChameleon) |
| **SOP** | [SeqAR: Jailbreak LLMs with Sequential Auto-Generated Characters](https://arxiv.org/abs/2407.01902) | NeurIPS W 2024 | `[T]` | Social facilitation attack | [Code](https://github.com/Yang-Yan-Yang-Yan/SoP) |

### Red Teaming Tools

| Tool | Paper | Links | Description |
| :--- | :--- | :---- | :---------- |
| **Garak** | - | [Code](https://github.com/NVIDIA/garak) | LLM vulnerability scanner |
| **JailbreakBench** | - | [Code](https://github.com/patrickrchao/JailbreakBench) | Robustness benchmark |
| **MMRT** | - | - | Multimodal multi-turn red teaming |
| **Inspectus** | - | - | Security evaluation |
| **Aporia** | - | - | LLM monitoring and safety |

---

## 🏆 Competitions

| Competition | Organizer / Venue | Year | Focus | Links |
| :---------- | :---------------- | :--- | :---- | :---- |
| **Gray Swan Arena (IPI Black & Safeguards Challenge)** | Gray Swan / UK AISI / Oxford OATML | 2025–2026 | Continuous red-team and blue-team arena covering indirect prompt injection ($300K IPI Black) and frontier guardrail robustness | [Arena](https://app.grayswan.ai/arena) |
| **AgentX–AgentBeats Competition** | UC Berkeley RDI | 2025–2026 | $1M+ agentic AI evaluation and Security Arena pitting adversarial attack agents against defense agents | [Platform](https://agentbeats.dev/) |
| **IEEE SaTML 2026 Competitions (Anti-BAD & Space AI Security)** | IEEE SaTML | 2026 | Defending post-trained LLMs against backdoors without clean training data, plus LLM summarization security | [SaTML](https://satml.org/) |
| **XGuard Guardrail Challenge** | Alibaba Security & AAIG | 2026 | Open-source XGuard guardrail model and 100M+ token corpus challenge for guardrail innovation and defense | [ModelScope](https://modelscope.cn/) |
| **Singapore AI Safety Red Teaming Challenge** | Singapore AISI | 2026 | Multilingual and multicultural generative AI red teaming for jailbreaks and data leakage | - |
| **2nd National College AI Security Competition** | China Information Association / SJTU | 2026 | Prompt injection, backdoors, privacy extraction, and multi-agent collaborative security tracks | - |
| **HackAPrompt 2.0** | Learn Prompting × OpenAI | 2025–2026 | Global AI red-teaming competition featuring Agents & More and CBRNE jailbreak tracks | [Website](https://www.hackaprompt.com/) |
| **IEEE SaTML 2025 Competitions (LLMail Inject & DocVQA)** | IEEE SaTML / Microsoft | 2025 | Adaptive prompt injection against multi-layer email-agent defenses and multimodal Document VQA privacy attacks | [SaTML](https://satml.org/) |
| **Alibaba "Qiaoke" & AI Security Product Challenge** | Alibaba Security / Tianchi | 2025 | Reasoning-model hijacking, AI guardrail / LLMWAF bypass, and Agent/MCP tool-call security ranges | [Tianchi](https://tianchi.aliyun.com/) |
| **Trojan Detection Challenge (TDC)** | NeurIPS Competition Track | 2023–2024 | Backdoor and neural trojan trigger detection and reverse-engineering for LLMs | [Website](https://trojandetection.ai/) |

---

## 🧰 Tools

### LLM Guardrail Frameworks

| Tool | Paper | Links | Stars | Description |
| :--- | :--- | :---- | :---- | :---------- |
| **NeMo Guardrails** | - | [Code](https://github.com/NVIDIA/NeMo-Guardrails) | ⭐6K+ | NVIDIA's programmable guardrails |
| **LLM-Guard** | - | [Code](https://github.com/laiyer-ai/LLM-Guard) | ⭐2.8K+ | Content filtering library |
| **Guardrails** | - | [Code](https://github.com/guardrails-ai/guardrails) | ⭐6.7K+ | Policy enforcement |
| **Promptfoo** | - | [Code](https://github.com/promptfoo/promptfoo) | ⭐20K+ | LLM testing and safety evaluation |
| **verbatim-citation-gate** | - | [Code](https://github.com/Palo-Alto-AI-Research-Lab/verbatim-citation-gate) | ⭐3 | Deterministic, fail-closed citation check that verifies a quoted span literally appears in the source it was attributed to, returning found/misattributed/not_found with no LLM in the verification path; Unicode-aware normalization, usable as a pre-filter ahead of a judge model |
| **steerscan** | - | [Code](https://github.com/trevor050/steerscan) | ⭐0 | Detects adversarially optimized images before a vision-language model reads them, using a CPU pixel check on the image bytes that never modifies the image; optional activation probe for open-weight models |
| **takhrij** | - | [Code](https://github.com/codercor/takhrij) | ⭐3 | Deterministic, zero-LLM Rust/WASM citation & scripture guardrail (CLI, 10 read-only MCP tools, SARIF 2.1.0 CI) verifying quotes verbatim across 21,218 Quranic/classical Arabic hadith records (`0.35 ms` p50, `0.00%` false-verify across `150/150` standard & `52/52` adversarial benchmarks) |

### Agent & MCP Runtime Guards

| Tool | Paper | Links | Stars | Description |
| :--- | :--- | :---- | :---- | :---------- |
| **LlamaFirewall** | [LlamaFirewall: An open source guardrail system for building secure AI agents](https://arxiv.org/abs/2505.03574) | [Code](https://github.com/meta-llama/PurpleLlama/tree/main/LlamaFirewall) | - | Meta's layered open-source guardrail system for AI agents combining PromptGuard, AlignmentCheck, CodeShield, and regex scanners |
| **Armorer Guard** | - | [Code](https://github.com/ArmorerLabs/Armorer-Guard) | ⭐40+ | Local Rust scanner and MCP proxy for AI-agent prompt injection, credential leaks, exfiltration, and risky tool calls |
| **Patronus Ark** | - | [Code](https://github.com/patronus-protect/patronus-security) | ⭐9 | Local Rust/Python security scanner for prompt injection, PII and secrets, with policy decisions for shell commands and tool calls |
| **DarkMoon Privacy Gateway** | - | [Code](https://github.com/ASCIT31/Dark-Moon) | - | Self-hosted proxy and MCP host that tokenizes sensitive values into deterministic reversible placeholders before prompts reach the LLM, with an anti-exfiltration command gateway |
| **gate.cat** | - | [Code](https://github.com/BGMLAI/gate.cat) | ⭐0 | Deterministic, fail-closed action veto that blocks irreversible shell commands (rm -rf, DROP TABLE, terraform destroy) from AI coding agents before they run, with no LLM in the veto path; runs as a Claude Code PreToolUse hook, gated shell, or local OpenAI-API proxy |
| **UltraProbe** | - | [Code](https://github.com/ppcvote/ultraprobe) | - | Deterministic static audit of system prompts and MCP tool descriptions for 25 prompt-injection defenses (OWASP LLM Top 10 + Agentic ASI01-ASI09), with no LLM calls; SARIF output for CI |
| **Predict-then-Compile** | [Predict-then-Compile: Deterministic Policy Compilation for Auditable, Policy-Swappable Guardrails on AI Agent Actions](https://doi.org/10.5281/zenodo.24619315) | [Code](https://github.com/sudheervallandas/predict-then-compile) [Demo](https://huggingface.co/spaces/sudheervallandas/predict-then-compile) | ⭐0 | Deterministic compiler that applies a versioned YAML policy to a typed risk record of an agent action and returns the intervention plus the fired rules |
| **Agent Reliability Analyzer** | - | [Code](https://github.com/trustabl/agent-reliability-analyzer) | ⭐90+ | Deterministic static scanner for AI agent and MCP server code that flags reliability and security misconfigurations (e.g. HTTP calls with no timeout, unrestricted tool grants), with no LLM and no code upload, then applies suggested fixes as targeted edits; JSON/SARIF output for CI and a local MCP server |
| **antiRea** | - | [Code](https://github.com/dankezo/antiRea) | ⭐6 | Bot-abuse metering and advisory guardrail for AI agents: scores automated/abusive behavior signals such as request velocity and tool-call patterns and returns allow/challenge/block decisions via library, CLI, and MCP server; not a prompt-injection detector |

### Evaluation Platforms

| Tool | Paper | Description |
| :--- | :--- | :---------- |
| **LM Eval Harness** | - | Standardized evaluation |
| **Confident AI** | - | LLM evaluation platform |
| **Giskard** | - | Testing for ML models |
| **Helicone** | - | LLM observability |
| **Guardrails Hub** | - | Pre-built guardrail policies |
| [**AgentLeak**](https://github.com/yagobski/agentleak) | - | Local Python SDK/CLI for AI agent privacy-leakage testing with execution-trace analysis across tool calls, shared memory, inter-agent messages, and logs, deterministic risk scoring, and CI gates |
| [**Hermes Jailbench release-decision example**](https://github.com/hermes-labs-ai/hermes-jailbench/blob/main/docs/synthetic-release-decision.md) | - | A worked example of how one missing refusal-evaluation verdict changes a CI release decision |

---

## 🚀 Open Source Projects

| Project | Paper | Description | Links | Stars |
| :------ | :--- | :---------- | :---- | :---- |
| **ArmorerLabs/Armorer-Guard** | - | Local Rust scanner and MCP proxy for AI-agent security | [GitHub](https://github.com/ArmorerLabs/Armorer-Guard) | ⭐40+ |
| **enguard-ai/awesome-ai-guardrails** | - | Curated AI guardrails resources | [GitHub](https://github.com/enguard-ai/awesome-ai-guardrails) | ⭐50+ |
| **beyefendi/awesome-llm-security** | - | LLM security resources | [GitHub](https://github.com/beyefendi/awesome-llm-security) | ⭐10+ |
| **yueliu1999/Awesome-Jailbreak-on-LLMs** | - | Jailbreak resources | [GitHub](https://github.com/yueliu1999/Awesome-Jailbreak-on-LLMs) | ⭐1.3K+ |
| **CryptoAILab/Awesome-LM-SSP** | - | Safety security privacy | [GitHub](https://github.com/CryptoAILab/Awesome-LM-SSP) | ⭐1.9K+ |
| **NVIDIA/NeMo-Guardrails** | - | Programmable guardrails | [GitHub](https://github.com/NVIDIA/NeMo-Guardrails) | ⭐6K+ |
| **laiyer-ai/LLM-Guard** | - | Content filtering | [GitHub](https://github.com/laiyer-ai/LLM-Guard) | ⭐2.8K+ |
| **guardrails-ai/guardrails** | - | Policy enforcement | [GitHub](https://github.com/guardrails-ai/guardrails) | ⭐6.7K+ |
| **promptfoo/promptfoo** | - | LLM testing | [GitHub](https://github.com/promptfoo/promptfoo) | ⭐20K+ |
| **NVIDIA/garak** | - | LLM vulnerability scanner | [GitHub](https://github.com/NVIDIA/garak) | ⭐7.6K+ |
| **allenai/wildguard** | - | Safety moderation | [GitHub](https://github.com/allenai/wildguard) | ⭐100+ |
| **PKU-Alignment/safe-rlhf** | - | Safety alignment | [GitHub](https://github.com/PKU-Alignment/safe-rlhf) | ⭐1.6K+ |
| **Continuum-AI-Corp/Orca-AI-Incident-Archive** | - | Orca AI Incident Archive: real-world AI agent security incidents, each with a primary source and a confirmed-victim flag | [GitHub](https://github.com/Continuum-AI-Corp/Orca-AI-Incident-Archive) | ⭐4 |
| **huangfeihong123/qwen3guard-cn-control-s100** | - | Auditable Chinese Qwen3Guard research snapshot with MLX/HF parity, a fail-closed API and a synthetic demo; HF/CUDA remains log-only until recalibrated | [GitHub](https://github.com/huangfeihong123/qwen3guard-cn-control-s100) [Demo](https://huangfeihong123.github.io/qwen3guard-cn-control-s100/) | ⭐1 |

---
### ✉️ Contact Us
For questions or collaborations, please contact:

- Zongyi Li: lizongyi.lzy@antgroup.com
- Yichen Bai: baiyichen.byc@antgroup.com
- Liangbo He: liangbo.hlb@antgroup.com
- Jun Lan: yelan.lj@antgroup.com
