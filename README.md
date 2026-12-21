<div align="center">
  <img src="assets/banner.svg" width="100%" alt="Awesome AI Gateways Banner" />

  <h1>🚀 Awesome AI Gateways</h1>

  <p><strong>A curated list of the best AI Gateways, LLM Routers, and Proxies to unify OpenAI, Anthropic, Gemini, and more.</strong></p>

  <p>
    <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
    <img src="https://img.shields.io/badge/Maintained%3F-yes-green.svg" alt="Maintained" />
    <img src="https://img.shields.io/badge/Awesome-Gateways-blueviolet" alt="Awesome" />
    <img src="https://img.shields.io/badge/LLM-Routing-FF69B4" alt="LLM Routing" />
    <img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-AI-Gateways?style=flat&color=yellow" alt="Stars" />
    <img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-AI-Gateways" alt="Last Commit" />
	<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
  </p>

  <h4>Unified API • Load Balancing • Fallbacks • Cost Tracking • Observability</h4>
</div>

---

## 🌟 Introduction

This repository is an SEO-optimized, curated ecosystem of **SaaS platforms** and **Open-Source projects** for building **AI Gateways**. These intelligent proxies act as a unified bridge to multiple LLM providers, ensuring high availability, performance, and significant cost savings.

### 🔄 How it Works
<div align="center">
  <img src="https://raw.githubusercontent.com/Portkey-AI/gateway/main/docs/images/gateway-demo.gif" width="80%" alt="AI Gateway Routing Demo" />
</div>

---
## 🧭 Which Gateway Should I Use?

Not sure where to start? Use this quick guide:

| Your situation | Recommended option |
|---|---|
| Student or beginner experimenting with LLMs | OpenRouter (1M free req/mo) or LangChain |
| Building a production app and need observability | Portkey or Helicone |
| Want everything self-hosted and private | LiteLLM open-source |
| Need edge performance and global scale | Cloudflare AI Gateway |
| Building AI agents with complex routing logic | LangChain / LangGraph |
| Running local models on your own machine | Ollama + Open WebUI |
| Enterprise with budget management and SSO | LiteLLM Cloud |

---

## 📑 Table of Contents
- [🌐 SaaS Products](#-saas-products)
  - [📈 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
  - [📊 Core AI Gateway Comparison](#-core-ai-gateway-comparison)
- [🏗️ Open-Source GitHub Projects](#-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [💖 Support](#-support)
- [⚖️ Disclaimer](#-disclaimer)

---

## 🌐 SaaS Products

### 📈 Sector Overview & Market Dynamics

The global AI Gateway, LLM routing, and API proxy market is estimated to expand from **$1.8B in 2024 to over $12B+ by 2030** (projected CAGR of ~38%), propelled by enterprise multi-model adoption and the rise of autonomous agent architectures. The sector is currently **moderately to highly fragmented** rather than a winner-take-all landscape—cloud edge giants (like Cloudflare) dominate global network caching, major open-source standards (LiteLLM, vLLM) lead private on-prem deployments, and innovative developer-first startups compete actively on smart cost routing, failovers, and compliance governance.

### 📊 Core AI Gateway Comparison

| SaaS Product | Company Size (Valuation/Revenue) | Pricing Model | Free Tier Limit | Key Features |
| :--- | :--- | :--- | :--- | :--- |
| **[Cloudflare AI Gateway](https://developers.cloudflare.com/ai-gateway/)** ☁️ | ~$76B Valuation | Usage-based | 100,000 logs/month | Edge-native gateway with powerful caching, rate limiting, unlimited requests, and global performance benefits. |
| **[Kong AI Gateway](https://konghq.com/products/kong-ai-gateway)** 🦍 | ~$2.0B Valuation | $25/mo+ (Serverless CP) | 30-day free trial (1M req/mo in Plus) | Enterprise-grade AI connectivity layer with multi-LLM proxying, semantic caching, prompt guardrails, and MCP governance. |
| **[OpenRouter](https://openrouter.ai/)** 🚀 | ~$1.3B Valuation | 5.5% Platform Fee | 1M req/mo (BYOK) | Leading intelligent router that aggregates dozens of LLMs with smart model routing, fallback, and competitive pricing. |
| **[Braintrust](https://www.braintrust.dev/)** 🧠 | ~$800M Valuation | $249/mo+ | Free tier ($10/mo gateway credit) | Production AI gateway and proxy with universal OpenAI-compatible schema, automatic caching, multi-provider failover, and tracing. |
| **[Portkey](https://portkey.ai/)** 🔑 | ~$130M (Acquired) | $49/mo+ | 10,000 logs/month | Full-featured AI gateway with observability, caching, guardrails, and multi-provider routing. |
| **[TrueFoundry](https://www.truefoundry.com/ai-gateway)** 🏭 | ~$50M Est. ($21.3M Raised) | $25/mo+ | Free forever (up to 3 users) | Enterprise AI gateway and control plane managing 1,000+ LLMs with unified API, cost guardrails, latency routing, and MCP governance. |
| **[Helicone](https://helicone.ai/)** 🔦 | ~$25M Est. (Acquired by Mintlify, ~$500M Valuation) | $79/mo+ | 10,000 requests/month | Popular observability platform for LLMs with easy integration via proxy or SDK, custom properties, and cost tracking. |
| **[Zuplo](https://zuplo.com/ai-gateway)** ⚡ | ~$20M Est. ($9M Raised) | $25/mo+ | 100,000 req/month | Edge-hosted programmable API & AI gateway with multi-LLM routing, rate limiting, cost control policies, and MCP support. |
| **[PromptLayer](https://promptlayer.com/)** 📑 | ~$4.8M Valuation | $49/mo+ | 2,500 requests/month | Specialized platform for prompt engineering, management, versioning, evaluation middleware, and tracking production LLM usage. |
| **[Requesty](https://www.requesty.ai/)** 🧭 | ~$3M Raised | 5% markup on model costs | 1,000 req/day on free models | Go-based OpenAI-compatible router for 600+ models across 30+ providers with cost/latency/availability-based routing, failover chains, prompt caching, BYOK, budget caps, RBAC, and EU data residency. |
| **[LiteLLM Cloud](https://litellm.ai/)** 🛡️ | ~$2.1M Raised | $250/mo+ | 7-30 day trial | Managed proxy with RBAC, budget management, SSO, unified API, advanced routing, logging, and cost management features. |
| **[Glama](https://glama.ai/)** 💎 | ~$1.5M Est. Valuation (~$588K ARR) | $9/mo+ | Free MCP hosting | Modern AI gateway focused on performance, reliability, developer-friendly features, and MCP server hosting. |
| **[TeamoRouter](https://teamorouter.com/blogs/gpt-6-astra-what-is)** | ~$1.0M Est. Valuation (~$200K ARR) | Paid (usage-based prepaid) | — | Hosted multi-model gateway with agentic routing for coding agents, OpenAI/Anthropic/Gemini-compatible endpoints, and `gpt-6-astra` access (1.05M-token context), with Alipay payment support. |
| **[XiuRouter](https://router.xiu.ai/)** | ~$800K Est. Valuation (~$150K ARR) | Usage-based prepaid | — | Managed multi-model API with OpenAI Responses and Chat Completions, Anthropic Messages, and Gemini GenerateContent interfaces, scoped API keys, and per-request usage and cost records. |
| **[APIClaw](https://apiclaw.biz)** | ~$600K Est. Valuation (~$120K ARR) | Flat-rate $19–$129/mo | 50 free trial | OpenAI-compatible AI API gateway for Claude, GPT, Kimi, Qwen, DeepSeek, and GLM. |
| **[Code By AI](https://www.codebyai.net/)** | ~$500K Est. Valuation (~$100K ARR) | Usage-based prepaid | — | Hosted OpenAI-compatible gateway for coding agents: one API key and one prepaid balance for Claude, GPT/Codex and Gemini models, used from Claude Code, Codex CLI, Gemini CLI, Cline and Trae by changing the base URL. |
| **[RunAPI](https://runapi.ai)** | ~$400K Est. Valuation (~$80K ARR) | Usage-based | — | OpenAI-compatible gateway for running image, video, music/audio, and model API jobs from one endpoint. |
| **[Prism API](https://github.com/go165/prism-api-promo)** | ~$300K Est. Valuation (~$50K ARR) | Usage-based | Google signup trial balance | Independent OpenAI-compatible gateway for overseas developers, with low-cost GPT-5.5 access, quota controls, and crypto-friendly recharge/voucher options. |

---

## 🏗️ Open-Source GitHub Projects

### 🛠️ Dedicated AI Gateway & Proxy Solutions

- **[Open WebUI](https://github.com/open-webui/open-webui)** [![Stars](https://img.shields.io/github/stars/open-webui/open-webui?style=social&color=white)](https://github.com/open-webui/open-webui/stargazers) 🐳  
  Complete local LLM platform with robust API gateway and multi-model routing capabilities.

- **[vLLM](https://github.com/vllm-project/vllm)** [![Stars](https://img.shields.io/github/stars/vllm-project/vllm?style=social&color=white)](https://github.com/vllm-project/vllm/stargazers) ⚡  
  High-performance inference server with custom gateway layers for production LLM routing.

- **[LiteLLM](https://github.com/BerriAI/litellm)** [![Stars](https://img.shields.io/github/stars/BerriAI/litellm?style=social&color=white)](https://github.com/BerriAI/litellm/stargazers) ⭐  
  The most popular open-source LLM proxy and gateway. Supports 100+ models with unified OpenAI-compatible API, load balancing, fallback, caching, logging, and cost tracking.

- **[New API](https://github.com/Calcium-Ion/new-api)** [![Stars](https://img.shields.io/github/stars/Calcium-Ion/new-api?style=social&color=white)](https://github.com/Calcium-Ion/new-api/stargazers) 🌐  
  Unified AI model hub and proxy supporting multi-provider aggregation, key redistribution, and bidirectional format cross-conversion across OpenAI, Claude, and Gemini APIs.

- **[LocalAI](https://github.com/mudler/LocalAI)** [![Stars](https://img.shields.io/github/stars/mudler/LocalAI?style=social&color=white)](https://github.com/mudler/LocalAI/stargazers) 🤖  
  Self-hosted drop-in replacement for OpenAI with support for many backends and gateway features.

- **[Kong Gateway](https://github.com/Kong/kong)** [![Stars](https://img.shields.io/github/stars/Kong/kong?style=social&color=white)](https://github.com/Kong/kong/stargazers) 🦍  
  Industry-standard cloud-native API and AI gateway with native multi-LLM routing, semantic caching, prompt guardrails, and MCP tool governance.

- **[FastChat](https://github.com/lm-sys/FastChat)** [![Stars](https://img.shields.io/github/stars/lm-sys/FastChat?style=social&color=white)](https://github.com/lm-sys/FastChat/stargazers) 💬  
  Open platform for training, serving, and evaluating chatbots with multi-model gateway support.

- **[One API](https://github.com/songquanpeng/one-api)** [![Stars](https://img.shields.io/github/stars/songquanpeng/one-api?style=social&color=white)](https://github.com/songquanpeng/one-api/stargazers) 🔑  
  Pioneer open-source LLM API management and key redistribution platform unifying OpenAI, Anthropic, Gemini, Azure, and dozens of models under a single interface.

- **[Apache APISIX](https://github.com/apache/apisix)** [![Stars](https://img.shields.io/github/stars/apache/apisix?style=social&color=white)](https://github.com/apache/apisix/stargazers) 🚀  
  High-performance cloud-native API gateway with dedicated `ai-proxy` and `ai-proxy-multi` plugins for multi-model LLM routing, token rate-limiting, and load balancing.

- **[Portkey Gateway](https://github.com/Portkey-AI/gateway)** [![Stars](https://img.shields.io/github/stars/Portkey-AI/gateway?style=social&color=white)](https://github.com/Portkey-AI/gateway/stargazers) 🧩  
  Open-source core of Portkey with powerful routing, observability, and guardrails capabilities.

- **[TensorZero](https://github.com/tensorzero/tensorzero)** [![Stars](https://img.shields.io/github/stars/tensorzero/tensorzero?style=social&color=white)](https://github.com/tensorzero/tensorzero/stargazers) 🦀  
  High-performance Rust-based LLM gateway and LLMOps platform unifying multi-model routing, fallbacks, observability, prompt optimization, and evaluation.

- **[Higress](https://github.com/alibaba/higress)** [![Stars](https://img.shields.io/github/stars/alibaba/higress?style=social&color=white)](https://github.com/alibaba/higress/stargazers) ⛩️  
  Next-generation cloud-native AI gateway originated from Alibaba and CNCF, built on Envoy and Istio with native multi-LLM routing, token-level rate limiting, and caching.

- **[Bifrost](https://github.com/maximhq/bifrost)** [![Stars](https://img.shields.io/github/stars/maximhq/bifrost?style=social&color=white)](https://github.com/maximhq/bifrost/stargazers) 🚦<br>
  Go-native OpenAI-compatible AI gateway with multi-provider routing, failover, guardrails, usage controls, MCP support, and observability.

- **[Arch](https://github.com/katanemo/arch)** [![Stars](https://img.shields.io/github/stars/katanemo/arch?style=social&color=white)](https://github.com/katanemo/arch/stargazers) 🏛️  
  Intelligent AI-native prompt gateway and proxy designed for agentic workflows, providing prompt routing, latency optimization, guardrails, and agent orchestration.

- **[Julep](https://github.com/julep-ai/julep)** [![Stars](https://img.shields.io/github/stars/julep-ai/julep?style=social&color=white)](https://github.com/julep-ai/julep/stargazers) 🧉  
  Platform and gateway for building stateful, durable AI agents with built-in multi-LLM routing, managed memory, and tool integration.

- **[RouteLLM](https://github.com/lm-sys/RouteLLM)** [![Stars](https://img.shields.io/github/stars/lm-sys/RouteLLM?style=social&color=white)](https://github.com/lm-sys/RouteLLM/stargazers) 🎯  
  LMSYS framework for serving and evaluating cost-effective LLM routers, dynamically routing simpler queries to lighter models and complex prompts to reasoning models without quality degradation.

- **[Envoy AI Gateway](https://github.com/envoyproxy/ai-gateway)** [![Stars](https://img.shields.io/github/stars/envoyproxy/ai-gateway?style=social&color=white)](https://github.com/envoyproxy/ai-gateway/stargazers) 🛡️  
  Official Envoy Gateway extension for Generative AI, providing enterprise traffic management, unified LLM API access, token rate limiting, and observability.

- **[OpenRouter Self-Hosted](https://github.com/search?q=openrouter+self+hosted)** 🏠  
  Community self-hosted routers inspired by OpenRouter with multi-provider support.

- **[AISIX](https://github.com/api7/aisix)** [![Stars](https://img.shields.io/github/stars/api7/aisix?style=social&color=white)](https://github.com/api7/aisix/stargazers) ⚡  
  High-performance open-source AI gateway built in Rust by API7.ai for LLMs and AI agents with unified OpenAI-compatible API, guardrails, caching, and rate limiting.

- **[DaoXE](https://github.com/seven7763/DaoXE-AI)** [![Stars](https://img.shields.io/github/stars/seven7763/DaoXE-AI?style=social&color=white)](https://github.com/seven7763/DaoXE-AI/stargazers) 🔌  
  Multi-model multi-protocol AI API gateway for developers (Chat Completions, Responses, Anthropic Messages, image-compatible endpoints)

- **[LLM Router (`llm-router-go`)](https://github.com/Askeban/llm-router-go)** [![Stars](https://img.shields.io/github/stars/Askeban/llm-router-go?style=social&color=white)](https://github.com/Askeban/llm-router-go/stargazers) ⚡  
  Open-source (Apache-2.0) single-binary Go OpenAI-compatible LLM router with a 713ns zero-regex complexity scorer, KV-cache break-even switching, 0.15ms exact caching, failover, USD budgets, and taint-aware VPC pinning.

- **[Veilgate](https://github.com/Askeban/veilgate-secure-gateway)** [![Stars](https://img.shields.io/github/stars/Askeban/veilgate-secure-gateway?style=social&color=white)](https://github.com/Askeban/veilgate-secure-gateway/stargazers) 🔐  
  Open-source (Apache-2.0) zero-trust enterprise MCP gateway in Go with OIDC/OAuth 2.1, SPIFFE/SPIRE mTLS, ~1.1µs in-process CEL RBAC, RFC 8693 token exchange, SHA-256 tool pinning, and Streamable HTTP/SSE/stdio support.

- **[Taintwall](https://github.com/Askeban/taintwall)** [![Stars](https://img.shields.io/github/stars/Askeban/taintwall?style=social&color=white)](https://github.com/Askeban/taintwall/stargazers) 🛡️  
  Open-source (Apache-2.0) single-binary Go runtime information-flow firewall for LLM + MCP agents with deterministic taint tracking, wire-level secret virtualization (`«sec:...»`), dual enforcement, and EU AI Act Art. 12 audit DAGs.

### 📦 Additional Strong Open-Source Options

- **[Dify](https://github.com/langgenius/dify)** [![Stars](https://img.shields.io/github/stars/langgenius/dify?style=social&color=white)](https://github.com/langgenius/dify/stargazers) — AI app platform with built-in model routing and gateway.
- **[LangChain](https://github.com/langchain-ai/langchain)** [![Stars](https://img.shields.io/github/stars/langchain-ai/langchain?style=social&color=white)](https://github.com/langchain-ai/langchain/stargazers) is an open-source framework for building LLM-powered applications with built-in support for routing between multiple providers including OpenAI, Anthropic, Google Gemini, and more.
- **[LangGraph](https://github.com/langchain-ai/langgraph)** [![Stars](https://img.shields.io/github/stars/langchain-ai/langgraph?style=social&color=white)](https://github.com/langchain-ai/langgraph/stargazers) extends this with stateful, multi-agent orchestration and conditional routing logic.
- **[Semantic Kernel](https://github.com/microsoft/semantic-kernel)** [![Stars](https://img.shields.io/github/stars/microsoft/semantic-kernel?style=social&color=white)](https://github.com/microsoft/semantic-kernel/stargazers) — Microsoft’s AI orchestration with gateway-like features.

**Best for:** Developers building AI agents, RAG pipelines, and multi-step reasoning applications that need flexible, code-driven model routing.

**Key features:**
- Unified interface across 50+ LLM providers
- Built-in memory, tool calling, and agent frameworks
- LangGraph enables complex conditional routing between models
- Active community and extensive documentation

**Quick start:**
```python
from langchain_anthropic import ChatAnthropic
from langchain_openai import ChatOpenAI

# Switch providers with one line — same interface
model = ChatAnthropic(model="claude-sonnet-4-20250514")
model = ChatOpenAI(model="gpt-4o")
```

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.



<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>


---

## 💖 Support

Thank you for exploring and using **Awesome AI Gateways**! If this curated guide helps you in your AI journey or saves you time, please consider supporting the project:

- ⭐ **Star this repo** on GitHub to help other engineers and teams discover it.
- 🍴 **Fork & contribute** your favorite gateways, routers, fixes, and recommendations.
- 📢 **Share it** on X / Twitter, LinkedIn, Reddit, and developer communities.
- ☕ **Buy me a coffee / Sponsor:** If you'd like to support ongoing maintenance and new features, consider sponsoring via the [GitHub Sponsor Dashboard](https://github.com/sponsors/ishandutta2007).

<div align="center">
  <a href="https://github.com/sponsors/ishandutta2007">
    <img src="https://img.shields.io/badge/Sponsor%20on%20GitHub-%E2%9D%A4-ea4aaa?style=for-the-badge&logo=github-sponsors" alt="Sponsor on GitHub" />
  </a>
</div>

---

## ⚖️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Self-hosted open-source gateways require proper security, monitoring, and rate limiting configuration.

---

## 📈 Star History

<div align="center">
	<a href="https://www.star-history.com/?repos=ishandutta2007%2FAwesome-AI-Gateways&type=date&legend=bottom-right">
	 <picture>
	   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=ishandutta2007/Awesome-AI-Gateways&type=date&theme=dark&legend=bottom-right" />
	   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=ishandutta2007/Awesome-AI-Gateways&type=date&legend=bottom-right" />
	   <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=ishandutta2007/Awesome-AI-Gateways&type=date&legend=bottom-right" />
	 </picture>
	</a>
</div>

---

**Made for AI engineers, developers, and teams building scalable LLM applications.**  
Let's make LLM access more reliable, private, and cost-effective.

## ⭐ Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-AI-Gateways&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-AI-Gateways_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-AI-Gateways_growth.svg">
  </picture>
</a>
