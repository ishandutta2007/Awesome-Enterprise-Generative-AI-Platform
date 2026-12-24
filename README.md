# Awesome-Enterprise-Generative-AI-Platform

## Top Enterprise Generative AI Platform Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on End-to-End GenAI & LLMOps Platforms, Foundation Model Fine-Tuning & Alignment (LoRA/RLHF/DPO), High-Throughput Inference Serving, AI Gateways, Enterprise RAG & Evaluation Suites*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Enterprise Generative AI Platforms**. These end-to-end platforms power the complete enterprise GenAI lifecycle—spanning foundation model pre-training and parameter-efficient fine-tuning (LoRA/QLoRA/DPO), dataset curation and synthetic evaluation, high-throughput GPU inference serving, unified AI gateways, permission-aware RAG knowledge pipelines, and automated safety guardrails.



**Examples** include Databricks Mosaic AI, OpenAI Platform & ChatGPT Enterprise, Anthropic Claude for Enterprise, Google Cloud Vertex AI, Amazon Bedrock, Cohere, Scale AI (GenAI Platform), Writer, Hugging Face Enterprise Hub, and Palantir AIP (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, high-throughput LLM/VLM serving engines (vLLM, SGLang, TensorRT-LLM, TGI), fine-tuning & alignment frameworks (Axolotl, Unsloth, LLaMA-Factory, TRL, Torchtune), end-to-end LLMOps & app builders (Dify, MLflow, Kubeflow, LiteLLM), and evaluation/guardrail stacks (Langfuse, Arize Phoenix, Promptfoo, NeMo Guardrails, Argilla) — ideal for AI/ML platform engineers, research scientists, enterprise architects, and CTOs.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Starting Price | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- |
| **[Databricks Mosaic AI](https://databricks.com)** | End-to-end enterprise GenAI platform unified with Unity Catalog governance for custom foundation model training, fine-tuning, Vector Search, AI Gateway routing, and Mosaic AI Agent Framework. | Starts at **$0.07 per DBU** (Databricks Unit) + cloud infrastructure costs | **28-day free trial** (up to $400 in trial credits) + permanently free **Community Edition** (limited compute, no cloud integration) |
| **[OpenAI Platform & ChatGPT Enterprise](https://openai.com)** | Enterprise generative AI platform offering SOC 2 Type II compliance, zero data retention, custom fine-tuning, Structured Outputs, Realtime APIs, and enterprise workspace governance. | **ChatGPT Business:** $20–$25/user/month (2-seat min); **Enterprise:** ~$45–$75/user/month (custom quote, ~150-seat min) | **No free trial** for Enterprise (custom PoC via sales); **ChatGPT Free** tier available for individuals with message caps |
| **[Anthropic Claude for Enterprise](https://anthropic.com)** | Enterprise AI platform renowned for large context windows, deep codebase and document analysis, Artifacts, Model Context Protocol (MCP) connectors, and strict data privacy controls. | **Team:** $20/user/month (annual, 2-seat min); **Enterprise:** $20/seat/month (annual, 20-seat min) + API token usage | **Individual Free tier** ($0/month) with standard message limits and select models; no free trial for Team/Enterprise |
| **[Google Cloud Vertex AI](https://google.com)** | Unified enterprise AI platform featuring Model Garden (150+ first-party and open models), supervised tuning, Grounding with enterprise data, Vertex AI Search, and Agent Builder. | Pay-as-you-go per token / node-hour (no flat subscription fee; Gemini APIs start from fractions of a cent per 1M tokens) | **$300 in free credits** for new GCP accounts valid for **90 days** (note: certain managed GenAI/partner models may be excluded) |
| **[Amazon Bedrock](https://amazon.com)** | Fully managed AWS generative AI platform providing unified API access to top foundation models, custom model fine-tuning, Knowledge Bases for RAG, Bedrock Guardrails, and Agents. | Starts at **$0.035–$0.06 per 1M input tokens** (e.g., Amazon Nova Micro/Lite; no upfront fee) | **No permanent Always Free tier** for Bedrock tokens; new AWS accounts receive **$100–$200 in general AWS promotional credits** applicable to Bedrock |
| **[Cohere](https://cohere.com)** | Enterprise-grade generative AI platform delivering VPC-deployable Command models, multilingual Embed models, and Rerank retrieval engines engineered for data privacy and accuracy. | Starts at **$0.0375 / 1M input tokens** & **$0.15 / 1M output tokens** (Command R7B) | **Free Trial API key** capped at **1,000 API calls/month** and **20 requests/minute** (non-commercial evaluation only) |
| **[Scale AI (Scale GenAI Platform & Donovan)](https://scale.com)** | Enterprise data-centric AI platform offering RLHF/preference dataset curation, automated model red-teaming/evaluations, and mission-critical enterprise agent deployment. | Custom quote-only; enterprise contracts typically start in the **tens of thousands of dollars annually** (metered per task) | **No self-serve free trial**; evaluation requires a custom-scoped PoC or pilot via enterprise sales |
| **[Writer](https://writer.com)** | Full-stack enterprise generative AI platform uniting proprietary Palmyra LLMs, Knowledge Graph RAG, brand/compliance guardrails, and no-code AI Studio applications. | **Starter:** $29/user/month (annual) or $39/user/month (monthly, up to 5 users); **Enterprise:** Custom annual quote | **14-day free trial** on the Starter plan (no credit card required); no permanent free tier |
| **[Hugging Face Enterprise Hub](https://huggingface.co)** | Collaborative enterprise AI platform offering private model/dataset registries, SSO/RBAC governance, audit logs, ZeroGPU Spaces, and dedicated Inference Endpoints. | **Pro:** $9/month; **Team:** $20/user/month; **Enterprise Hub:** Custom / $500/user/month | **Permanent Free tier ($0/month)** with unlimited public repos and best-effort ZeroGPU/Spaces access |
| **[Palantir AIP (Artificial Intelligence Platform)](https://palantir.com)** | Enterprise AI operating system binding commercial and open-weight LLMs directly to organizational Ontologies, live ERP/operational data, and granular role-based security governance. | Custom enterprise contracts (typically **$100,000+ to $1M+ annually** depending on Ontology/compute scale) | **No self-serve free trial**; **1–5 day AIP Bootcamps** available (frequently free/subsidized for qualified enterprise prospects) |



## Open-Source GitHub Projects



- **[vLLM (`vllm-project/vllm`)](https://github.com)**  

  Flagship high-throughput, memory-efficient open-source LLM and VLM inference serving engine featuring PagedAttention, continuous batching, speculative decoding, and OpenAI-compatible APIs.



- **[SGLang (`sgl-project/sglang`)](https://github.com)**  

  Ultra-fast open-source serving framework for LLMs and VLMs featuring RadixAttention for automatic KV-cache prefix reuse, zero-overhead CPU scheduling, and structured JSON decoding.



- **[LLaMA-Factory (`hiyouga/LLaMA-Factory`)](https://github.com)**  

  Comprehensive, unified open-source fine-tuning platform with a zero-code WebUI (`LLaMA Board`) supporting LoRA, QLoRA, full-parameter tuning, DPO, PPO, and ORPO across 100+ open-weight LLMs.



- **[Axolotl (`axolotl-ai-cloud/axolotl`)](https://github.com)**  

  Developer-favorite YAML-driven open-source post-training framework streamlining multi-GPU DeepSpeed/FSDP fine-tuning, FlashAttention, packing, and alignment for open-weight models.



- **[Unsloth (`unslothai/unsloth`)](https://github.com)**  

  High-efficiency open-source LLM fine-tuning library featuring hand-written Triton GPU kernels that accelerate LoRA/QLoRA training by 2x while reducing VRAM consumption by up to 70%.



- **[Hugging Face TRL (`huggingface/trl` - Transformer Reinforcement Learning)](https://github.com)**  

  Industry-standard open-source library for post-training and aligning foundation models using Supervised Fine-Tuning (SFT), Direct Preference Optimization (DPO), GRPO, and PPO.



- **[Torchtune (`pytorch/torchtune`)](https://github.com)**  

  Official PyTorch-native open-source library for authoring, fine-tuning, quantizing, and evaluating LLMs with clean, modular, memory-efficient recipes.



- **[Dify (`langgenius/dify`)](https://github.com)**  

  Comprehensive open-source GenAI application and agentic workflow platform featuring a visual orchestration studio, RAG knowledge pipelines, model provider management, and LLMOps monitoring.



- **[LiteLLM (`BerriAI/litellm`)](https://github.com)**  

  Leading open-source AI gateway and proxy server providing a unified OpenAI-compatible API across 100+ cloud and self-hosted LLMs with virtual keys, spend tracking, and fallbacks.



- **[MLflow (`mlflow/mlflow`)](https://github.com)**  

  Enterprise-grade open-source MLOps and GenAI lifecycle platform offering experiment tracking, model registry, prompt engineering, LLM evaluation, and standardized serving.



- **[Kubeflow (`kubeflow/kubeflow`) & KServe (`kserve/kserve`)](https://github.com)**  

  CNCF open-source Cloud-Native AI/ML platforms on Kubernetes automating distributed GPU training pipelines, hyperparameter tuning, and serverless scale-to-zero model inference.



- **[Ray (`ray-project/ray`)](https://github.com)**  

  Leading open-source distributed compute engine scaling Python and GenAI workloads across multi-node GPU clusters for data curation (`Ray Data`), distributed training (`Ray Train`), and `Ray Serve`.



- **[Onyx / Danswer (`onyx-dot-app/onyx`)](https://github.com)**  

  Premier open-source enterprise AI assistant and Glean alternative connecting 40+ workplace tools (Slack, Drive, Confluence, Jira, GitHub) while strictly enforcing document-level RBAC permissions.



- **[Open WebUI (`open-webui/open-webui`) & LibreChat (`danny-avila/LibreChat`)](https://github.com)**  

  Feature-rich, self-hosted open-source enterprise AI workspaces offering SSO/RBAC governance, multi-model routing, RAG document libraries, MCP tools, and artifact rendering.



- **[Langfuse (`langfuse/langfuse`)](https://github.com)**  

  Flagship open-source LLM engineering and observability platform providing nested trace inspection, prompt version control, token/cost analytics, and dataset evaluation pipelines.



- **[Arize Phoenix (`Arize-ai/phoenix`)](https://github.com)**  

  Open-source AI observability and evaluation platform built on OpenTelemetry for debugging RAG retrieval quality, agent tool trajectories, and embedding drift.



- **[Promptfoo (`promptfoo/promptfoo`)](https://github.com)**  

  Popular open-source CLI and CI/CD evaluation framework for testing prompt regressions, benchmarking models side by side, and running automated red-teaming security scans.



- **[NVIDIA NeMo Guardrails (`NVIDIA/NeMo-Guardrails`) & LLM Guard (`protectai/llm-guard`)](https://github.com)**  

  Open-source programmable safety and security toolkits protecting enterprise GenAI apps against prompt injection, jailbreaks, PII leakage, and off-topic hallucinations.



- **[Argilla (`argilla-io/argilla`) & Label Studio (`HumanSignal/label-studio`)](https://github.com)**  

  Leading open-source data curation and human-in-the-loop annotation platforms (Scale AI alternatives) for building high-quality SFT, RLHF preference, and evaluation datasets.



- **[Qdrant (`qdrant/qdrant`) & Docling (`docling-project/docling`)](https://github.com)**  

  High-performance open-source Rust vector search engine and IBM Research AI document parser powering accurate hybrid semantic/lexical enterprise RAG pipelines.



### Additional Strong Open-Source Options
