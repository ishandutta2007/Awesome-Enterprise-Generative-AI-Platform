<div align="center">

<img src="assets/banner.svg" alt="Awesome Enterprise Generative AI Platform Banner" width="100%" />

# 🚀 Awesome Enterprise Generative AI Platform

**Curated List of Enterprise Generative AI Platforms, LLMOps Stacks, Fine-Tuning Frameworks, High-Throughput Inference Engines, AI Gateways, RAG & Guardrails**

<p>
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/Focus-Enterprise%20GenAI%20%26%20LLMOps-0ea5e9?style=flat-square" alt="Focus: Enterprise GenAI & LLMOps" />
  <img src="https://img.shields.io/badge/Updated-December%202026-10b981?style=flat-square" alt="Updated December 2026" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

</div>

---

## 📖 Overview

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Enterprise Generative AI Platforms**. These end-to-end platforms power the complete enterprise GenAI lifecycle—spanning foundation model pre-training and parameter-efficient fine-tuning (LoRA/QLoRA/DPO/GRPO), dataset curation and synthetic evaluation, high-throughput GPU inference serving, unified AI gateways, permission-aware RAG knowledge pipelines, and automated safety guardrails.

**Open-source emphasis**: This guide features every major active open-source project for self-hosting, high-throughput LLM/VLM serving engines (`vLLM`, `SGLang`, `TensorRT-LLM`, `TGI`, `Ollama`, `llama.cpp`), fine-tuning & alignment frameworks (`Axolotl`, `Unsloth`, `LLaMA-Factory`, `TRL`, `Torchtune`), end-to-end LLMOps & app builders (`Dify`, `MLflow`, `Kubeflow`, `LiteLLM`, `LangChain`), and evaluation/guardrail stacks (`Langfuse`, `Arize Phoenix`, `Promptfoo`, `NeMo Guardrails`, `Argilla`) — ideal for AI/ML platform engineers, research scientists, enterprise architects, and CTOs.

Contributions welcome! Open a PR to add or update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [🏢 SaaS/Hosted Platforms](#-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚖️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

- **Market Size:** The core Enterprise Generative AI software and platform market is estimated at **$5.2B–$77.5B in 2026** (depending on whether pure-play GenAI platforms or broader enterprise AI suites are counted), while total enterprise generative and agentic AI spending—including cloud infrastructure and compute—spans **$37B–$308B**.
- **Market Structure:** The sector is **vertically polarized**: **highly concentrated** at the infrastructure and foundation-model layer (dominated by hyperscalers and frontier labs like Google Cloud, AWS, Microsoft, OpenAI, and Anthropic), and **highly fragmented** at the application, RAG, orchestration, and vertical-agent layer where thousands of specialized vendors and open-source stacks compete.

---

## 🏢 SaaS/Hosted Platforms

*Sorted by Company Valuation / Market Cap (descending).*

| Platform | Description | Valuation / Revenue | Starting Price | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[Google Cloud Vertex AI](https://google.com)** | Unified enterprise AI platform featuring Model Garden (150+ first-party and open models), supervised tuning, Grounding with enterprise data, Vertex AI Search, and Agent Builder. | **~$2T+ Market Cap** (Alphabet) | Pay-as-you-go per token / node-hour (Gemini APIs start from fractions of a cent per 1M tokens) | **$300 in free credits** for new GCP accounts valid for **90 days** (certain managed GenAI/partner models may be excluded) |
| **[Amazon Bedrock](https://amazon.com)** | Fully managed AWS generative AI platform providing unified API access to top foundation models, custom model fine-tuning, Knowledge Bases for RAG, Bedrock Guardrails, and Agents. | **~$2T+ Market Cap** (Amazon) | Starts at **$0.035–$0.06 per 1M input tokens** (e.g., Amazon Nova Micro/Lite; no upfront fee) | **No permanent Always Free tier** for Bedrock tokens; new AWS accounts receive **$100–$200 in general AWS promotional credits** |
| **[Anthropic Claude for Enterprise](https://anthropic.com)** | Enterprise AI platform renowned for large context windows, deep codebase and document analysis, Artifacts, Model Context Protocol (MCP) connectors, and strict data privacy controls. | **~$1.8T–$2T Market Cap** (~$33B–$35B TTM revenue) | **Team:** $20/user/mo (annual, 2-seat min); **Enterprise:** $20/seat/mo (annual, 20-seat min) + API token usage | **Individual Free tier ($0/mo)** with standard message limits and select models; no free trial for Team/Enterprise |
| **[OpenAI Platform & ChatGPT Enterprise](https://openai.com)** | Enterprise generative AI platform offering SOC 2 Type II compliance, zero data retention, custom fine-tuning, Structured Outputs, Realtime APIs, and enterprise workspace governance. | **~$1.04T–$1.5T Valuation** ($35B–$50B+ ARR) | **ChatGPT Business:** $20–$25/user/mo (2-seat min); **Enterprise:** ~$45–$75/user/mo (custom quote, ~150-seat min) | **No free trial** for Enterprise (custom PoC via sales); **ChatGPT Free** tier available for individuals with message caps |
| **[Databricks Mosaic AI](https://databricks.com)** | End-to-end enterprise GenAI platform unified with Unity Catalog governance for custom foundation model training, fine-tuning, Vector Search, AI Gateway routing, and Mosaic AI Agent Framework. | **~$236B Valuation** ($8B+ revenue run-rate) | Starts at **$0.07 per DBU** (Databricks Unit) + cloud infrastructure costs | **28-day free trial** (up to $400 in trial credits) + permanently free **Community Edition** (limited compute) |
| **[Palantir AIP (Artificial Intelligence Platform)](https://palantir.com)** | Enterprise AI operating system binding commercial and open-weight LLMs directly to organizational Ontologies, live ERP/operational data, and granular role-based security governance. | **Public (NASDAQ: PLTR)** ($7.28B+ TTM revenue) | Custom enterprise contracts (typically **$100,000+ to $1M+ annually** depending on Ontology/compute scale) | **No self-serve free trial**; **1–5 day AIP Bootcamps** available (frequently free/subsidized for qualified enterprise prospects) |
| **[Scale AI (Scale GenAI Platform & Donovan)](https://scale.com)** | Enterprise data-centric AI platform offering RLHF/preference dataset curation, automated model red-teaming/evaluations, and mission-critical enterprise agent deployment. | **$29B Valuation** (~$1B+ annual revenue) | Custom quote-only; enterprise contracts typically start in the **tens of thousands of dollars annually** (metered per task) | **No self-serve free trial**; evaluation requires a custom-scoped PoC or pilot via enterprise sales |
| **[Cohere](https://cohere.com)** | Enterprise-grade generative AI platform delivering VPC-deployable Command models, multilingual Embed models, and Rerank retrieval engines engineered for data privacy and accuracy. | **~$7B–$25B Valuation** ($240M+ ARR) | Starts at **$0.0375 / 1M input tokens** & **$0.15 / 1M output tokens** (Command R7B) | **Free Trial API key** capped at **1,000 API calls/month** and **20 requests/minute** (non-commercial evaluation only) |
| **[Hugging Face Enterprise Hub](https://huggingface.co)** | Collaborative enterprise AI platform offering private model/dataset registries, SSO/RBAC governance, audit logs, ZeroGPU Spaces, and dedicated Inference Endpoints. | **~$4.5B Valuation** (~$150M ARR) | **Pro:** $9/mo; **Team:** $20/user/mo; **Enterprise Hub:** Custom / $500/user/mo | **Permanent Free tier ($0/mo)** with unlimited public repos and best-effort ZeroGPU/Spaces access |
| **[Writer](https://writer.com)** | Full-stack enterprise generative AI platform uniting proprietary Palmyra LLMs, Knowledge Graph RAG, brand/compliance guardrails, and no-code AI Studio applications. | **$1.9B Valuation** (Series C) | **Starter:** $29/user/mo (annual) or $39/user/mo (monthly, up to 5 users); **Enterprise:** Custom annual quote | **14-day free trial** on the Starter plan (no credit card required); no permanent free tier |

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending). Click any Stars_Badge to view its stargazers.*

- **[Ollama (`ollama/ollama`)](https://github.com/ollama/ollama)** [![GitHub_Stars](https://img.shields.io/github/stars/ollama/ollama?style=social&color=white)](https://github.com/ollama/ollama/stargazers)  
  Leading local and self-hosted LLM runtime making it effortless to download, quantize, and serve open-weight models via a clean CLI and OpenAI-compatible REST API.

- **[Dify (`langgenius/dify`)](https://github.com/langgenius/dify)** [![GitHub_Stars](https://img.shields.io/github/stars/langgenius/dify?style=social&color=white)](https://github.com/langgenius/dify/stargazers)  
  Comprehensive open-source GenAI application and agentic workflow platform featuring a visual orchestration studio, RAG knowledge pipelines, model provider management, and LLMOps monitoring.

- **[Open WebUI (`open-webui/open-webui`)](https://github.com/open-webui/open-webui)** [![GitHub_Stars](https://img.shields.io/github/stars/open-webui/open-webui?style=social&color=white)](https://github.com/open-webui/open-webui/stargazers)  
  Feature-rich, self-hosted open-source enterprise AI workspace offering SSO/RBAC governance, multi-model routing, RAG document libraries, MCP tools, and artifact rendering.

- **[LangChain (`langchain-ai/langchain`)](https://github.com/langchain-ai/langchain)** [![GitHub_Stars](https://img.shields.io/github/stars/langchain-ai/langchain?style=social&color=white)](https://github.com/langchain-ai/langchain/stargazers)  
  Widely adopted open-source framework for building context-aware, reasoning, and agentic LLM applications with standardized tool calling, memory, and enterprise integrations.

- **[llama.cpp (`ggml-org/llama.cpp`)](https://github.com/ggml-org/llama.cpp)** [![GitHub_Stars](https://img.shields.io/github/stars/ggml-org/llama.cpp?style=social&color=white)](https://github.com/ggml-org/llama.cpp/stargazers)  
  Ultra-portable C/C++ LLM inference engine enabling high-speed GGUF quantized model execution across CPUs, Apple Silicon, and heterogeneous GPUs with minimal dependencies.

- **[vLLM (`vllm-project/vllm`)](https://github.com/vllm-project/vllm)** [![GitHub_Stars](https://img.shields.io/github/stars/vllm-project/vllm?style=social&color=white)](https://github.com/vllm-project/vllm/stargazers)  
  Flagship high-throughput, memory-efficient open-source LLM and VLM inference serving engine featuring PagedAttention, continuous batching, speculative decoding, and OpenAI-compatible APIs.

- **[Unsloth (`unslothai/unsloth`)](https://github.com/unslothai/unsloth)** [![GitHub_Stars](https://img.shields.io/github/stars/unslothai/unsloth?style=social&color=white)](https://github.com/unslothai/unsloth/stargazers)  
  High-efficiency open-source LLM fine-tuning library featuring hand-written Triton GPU kernels that accelerate LoRA/QLoRA training by 2x while reducing VRAM consumption by up to 70%.

- **[LLaMA-Factory (`hiyouga/LLaMA-Factory`)](https://github.com/hiyouga/LLaMA-Factory)** [![GitHub_Stars](https://img.shields.io/github/stars/hiyouga/LLaMA-Factory?style=social&color=white)](https://github.com/hiyouga/LLaMA-Factory/stargazers)  
  Comprehensive, unified open-source fine-tuning platform with a zero-code WebUI (`LLaMA Board`) supporting LoRA, QLoRA, full-parameter tuning, DPO, PPO, and ORPO across 100+ open-weight LLMs.

- **[Docling (`docling-project/docling`)](https://github.com/docling-project/docling)** [![GitHub_Stars](https://img.shields.io/github/stars/docling-project/docling?style=social&color=white)](https://github.com/docling-project/docling/stargazers)  
  IBM Research open-source AI document parser converting complex PDFs, DOCX, PPTX, tables, and scanned images into clean Markdown/JSON for high-accuracy enterprise RAG pipelines.

- **[LiteLLM (`BerriAI/litellm`)](https://github.com/BerriAI/litellm)** [![GitHub_Stars](https://img.shields.io/github/stars/BerriAI/litellm?style=social&color=white)](https://github.com/BerriAI/litellm/stargazers)  
  Leading open-source AI gateway and proxy server providing a unified OpenAI-compatible API across 100+ cloud and self-hosted LLMs with virtual keys, spend tracking, and fallbacks.

- **[LibreChat (`danny-avila/LibreChat`)](https://github.com/danny-avila/LibreChat)** [![GitHub_Stars](https://img.shields.io/github/stars/danny-avila/LibreChat?style=social&color=white)](https://github.com/danny-avila/LibreChat/stargazers)  
  Customizable open-source enterprise AI chat platform supporting multi-provider endpoints, custom assistants, code interpreter, MCP servers, and OAuth/LDAP authentication.

- **[Ray (`ray-project/ray`)](https://github.com/ray-project/ray)** [![GitHub_Stars](https://img.shields.io/github/stars/ray-project/ray?style=social&color=white)](https://github.com/ray-project/ray/stargazers)  
  Leading open-source distributed compute engine scaling Python and GenAI workloads across multi-node GPU clusters for data curation (`Ray Data`), distributed training (`Ray Train`), and `Ray Serve`.

- **[SGLang (`sgl-project/sglang`)](https://github.com/sgl-project/sglang)** [![GitHub_Stars](https://img.shields.io/github/stars/sgl-project/sglang?style=social&color=white)](https://github.com/sgl-project/sglang/stargazers)  
  Ultra-fast open-source serving framework for LLMs and VLMs featuring RadixAttention for automatic KV-cache prefix reuse, zero-overhead CPU scheduling, and structured JSON decoding.

- **[Langfuse (`langfuse/langfuse`)](https://github.com/langfuse/langfuse)** [![GitHub_Stars](https://img.shields.io/github/stars/langfuse/langfuse?style=social&color=white)](https://github.com/langfuse/langfuse/stargazers)  
  Flagship open-source LLM engineering and observability platform providing nested trace inspection, prompt version control, token/cost analytics, and dataset evaluation pipelines.

- **[Qdrant (`qdrant/qdrant`)](https://github.com/qdrant/qdrant)** [![GitHub_Stars](https://img.shields.io/github/stars/qdrant/qdrant?style=social&color=white)](https://github.com/qdrant/qdrant/stargazers)  
  High-performance open-source Rust vector search engine powering accurate hybrid semantic/lexical enterprise RAG pipelines with rich payload filtering and quantization.

- **[Onyx / Danswer (`onyx-dot-app/onyx`)](https://github.com/onyx-dot-app/onyx)** [![GitHub_Stars](https://img.shields.io/github/stars/onyx-dot-app/onyx?style=social&color=white)](https://github.com/onyx-dot-app/onyx/stargazers)  
  Premier open-source enterprise AI assistant and Glean alternative connecting 40+ workplace tools (Slack, Drive, Confluence, Jira, GitHub) while strictly enforcing document-level RBAC permissions.

- **[MLflow (`mlflow/mlflow`)](https://github.com/mlflow/mlflow)** [![GitHub_Stars](https://img.shields.io/github/stars/mlflow/mlflow?style=social&color=white)](https://github.com/mlflow/mlflow/stargazers)  
  Enterprise-grade open-source MLOps and GenAI lifecycle platform offering experiment tracking, model registry, prompt engineering, LLM evaluation, and standardized serving.

- **[Label Studio (`HumanSignal/label-studio`)](https://github.com/HumanSignal/label-studio)** [![GitHub_Stars](https://img.shields.io/github/stars/HumanSignal/label-studio?style=social&color=white)](https://github.com/HumanSignal/label-studio/stargazers)  
  Versatile open-source data labeling and human-in-the-loop annotation platform for curating multimodal SFT, RLHF preference, and evaluation datasets.

- **[Promptfoo (`promptfoo/promptfoo`)](https://github.com/promptfoo/promptfoo)** [![GitHub_Stars](https://img.shields.io/github/stars/promptfoo/promptfoo?style=social&color=white)](https://github.com/promptfoo/promptfoo/stargazers)  
  Popular open-source CLI and CI/CD evaluation framework for testing prompt regressions, benchmarking models side by side, and running automated red-teaming security scans.

- **[Hugging Face TRL (`huggingface/trl`)](https://github.com/huggingface/trl)** [![GitHub_Stars](https://img.shields.io/github/stars/huggingface/trl?style=social&color=white)](https://github.com/huggingface/trl/stargazers)  
  Industry-standard open-source library for post-training and aligning foundation models using Supervised Fine-Tuning (SFT), Direct Preference Optimization (DPO), GRPO, and PPO.

- **[Kubeflow (`kubeflow/kubeflow`)](https://github.com/kubeflow/kubeflow)** [![GitHub_Stars](https://img.shields.io/github/stars/kubeflow/kubeflow?style=social&color=white)](https://github.com/kubeflow/kubeflow/stargazers)  
  CNCF open-source Cloud-Native AI/ML platform on Kubernetes automating distributed GPU training pipelines, hyperparameter tuning, and notebook workspaces.

- **[TensorRT-LLM (`NVIDIA/TensorRT-LLM`)](https://github.com/NVIDIA/TensorRT-LLM)** [![GitHub_Stars](https://img.shields.io/github/stars/NVIDIA/TensorRT-LLM?style=social&color=white)](https://github.com/NVIDIA/TensorRT-LLM/stargazers)  
  NVIDIA's high-performance open-source inference library compiling LLMs into optimized TensorRT engines with FP8/INT4 quantization and in-flight batching for Hopper/Blackwell GPUs.

- **[Axolotl (`axolotl-ai-cloud/axolotl`)](https://github.com/axolotl-ai-cloud/axolotl)** [![GitHub_Stars](https://img.shields.io/github/stars/axolotl-ai-cloud/axolotl?style=social&color=white)](https://github.com/axolotl-ai-cloud/axolotl/stargazers)  
  Developer-favorite YAML-driven open-source post-training framework streamlining multi-GPU DeepSpeed/FSDP fine-tuning, FlashAttention, packing, and alignment for open-weight models.

- **[Arize Phoenix (`Arize-ai/phoenix`)](https://github.com/Arize-ai/phoenix)** [![GitHub_Stars](https://img.shields.io/github/stars/Arize-ai/phoenix?style=social&color=white)](https://github.com/Arize-ai/phoenix/stargazers)  
  Open-source AI observability and evaluation platform built on OpenTelemetry for debugging RAG retrieval quality, agent tool trajectories, and embedding drift.

- **[Text Generation Inference (`huggingface/text-generation-inference`)](https://github.com/huggingface/text-generation-inference)** [![GitHub_Stars](https://img.shields.io/github/stars/huggingface/text-generation-inference?style=social&color=white)](https://github.com/huggingface/text-generation-inference/stargazers)  
  Hugging Face's production-ready Rust/Python toolkit for deploying and serving high-throughput open-weight LLMs with tensor parallelism and continuous batching.

- **[NVIDIA NeMo Guardrails (`NVIDIA/NeMo-Guardrails`)](https://github.com/NVIDIA/NeMo-Guardrails)** [![GitHub_Stars](https://img.shields.io/github/stars/NVIDIA/NeMo-Guardrails?style=social&color=white)](https://github.com/NVIDIA/NeMo-Guardrails/stargazers)  
  Open-source programmable safety toolkit enabling Colang-based topical, safety, and security guardrails for enterprise LLM applications.

- **[KServe (`kserve/kserve`)](https://github.com/kserve/kserve)** [![GitHub_Stars](https://img.shields.io/github/stars/kserve/kserve?style=social&color=white)](https://github.com/kserve/kserve/stargazers)  
  Cloud-native Kubernetes model inference platform providing serverless autoscaling, canary rollouts, and standardized vLLM/Triton serving runtimes.

- **[Torchtune (`pytorch/torchtune`)](https://github.com/pytorch/torchtune)** [![GitHub_Stars](https://img.shields.io/github/stars/pytorch/torchtune?style=social&color=white)](https://github.com/pytorch/torchtune/stargazers)  
  Official PyTorch-native open-source library for authoring, fine-tuning, quantizing, and evaluating LLMs with clean, modular, memory-efficient recipes.

- **[Argilla (`argilla-io/argilla`)](https://github.com/argilla-io/argilla)** [![GitHub_Stars](https://img.shields.io/github/stars/argilla-io/argilla?style=social&color=white)](https://github.com/argilla-io/argilla/stargazers)  
  Open-source data curation and human-in-the-loop feedback platform (Scale AI alternative) for building high-quality SFT, RLHF preference, and evaluation datasets.

- **[LLM Guard (`protectai/llm-guard`)](https://github.com/protectai/llm-guard)** [![GitHub_Stars](https://img.shields.io/github/stars/protectai/llm-guard?style=social&color=white)](https://github.com/protectai/llm-guard/stargazers)  
  Open-source security toolkit scanning LLM prompts and outputs to prevent prompt injection, jailbreaks, PII leakage, and toxic content.

---

## 🤝 How to Contribute

Contributions are welcome! Please open a Pull Request or Issue to add new enterprise GenAI platforms, update pricing/valuations, or expand open-source tooling. Keep descriptions factual and link to official sites or GitHub repositories.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Enterprise-Generative-AI-Platform&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Enterprise-Generative-AI-Platform&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Enterprise Generative AI Platform**! If you found this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize your own enterprise AI stack
- 📢 **Share** it with your AI/ML engineering team and community
- ☕ **Buy me a coffee / Sponsor** via the [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)

---

## ⚖️ Disclaimer

This repository is an independent, community-curated resource for informational purposes only. Pricing, free tier limits, valuations, and GitHub_Stars_Counts are subject to change; always verify current terms on official vendor websites.

## ⭐ Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Enterprise-Generative-AI-Platform&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Enterprise-Generative-AI-Platform_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Enterprise-Generative-AI-Platform_growth.svg">
  </picture>
</a>
