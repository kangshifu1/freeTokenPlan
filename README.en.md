# Free AI Token and Free Tier Catalog

[![GitHub last commit](https://img.shields.io/github/last-commit/kangshifu1/freeTokenPlan)](https://github.com/kangshifu1/freeTokenPlan/commits/main)
[![GitHub repo size](https://img.shields.io/github/repo-size/kangshifu1/freeTokenPlan)](https://github.com/kangshifu1/freeTokenPlan)
[![Language](https://img.shields.io/badge/language-ZH%20%7C%20EN-blue)](./README.md)
[![License](https://img.shields.io/badge/license-MIT-green)](https://opensource.org/licenses/MIT)

[中文](./README.md) | [English](./README.en.md)

This is a public repository for beginners who want a practical index of free AI tokens, free tiers, trial quotas, registration flows, `CC Switch` import-prep templates, and `Computer Use` operator scripts for AI coding tools and compatible gateways.

## What This Repo Includes

- Free-tier catalog: focused on providers useful for `Codex`, `Claude Code`, `CC Switch`, and OpenAI-compatible clients
- Bilingual docs: Chinese and English maintained side by side
- One directory per provider: easier to maintain and share
- `Computer Use` scripts: step-by-step operator flow for sign-up, key creation, and setup
- `CC Switch` templates: normalized provider records for import preparation

## Provider List

| Provider | Free type | Best fit | Registration required | Registration URL |
|---|---|---|---|---|
| [Gemini](providers/gemini/README.en.md) | Long-term model- and mode-dependent Free tier; Gemini 4 is not uniformly free (`Gemini 4 Carbon` / `Gemini 4 Neon` are currently unavailable on the Free tier), so verify the target model and call mode row by row | `CC Switch` / OpenAI-compatible gateway | Yes | [AI Studio](https://aistudio.google.com/) |
| [OpenRouter](providers/openrouter/README.en.md) | `:free` models: `20 RPM`, `50/day` before `$10` credits, `1000/day` after | `Codex` / `CC Switch` | Yes | [OpenRouter Keys](https://openrouter.ai/keys) |
| [Cohere](providers/cohere/README.en.md) | Trial-key monthly call quota; current trial model set includes `Command A+`, `Command A`, `Command A Reasoning`, `Command A Translate`, `Command A Vision`, `Command R7B`, `Command R+`, `Command R`, and `North Mini Code` | Lightweight tests / prompt validation | Yes | [Cohere Dashboard](https://dashboard.cohere.com/api-keys) |
| [Hugging Face](providers/huggingface/README.en.md) | `$0.10/month` Inference Providers credits for free users, subject to change; extra usage requires purchased credits | API checks / demos | Yes | [User Access Tokens](https://huggingface.co/settings/tokens) |
| [Groq](providers/groq/README.en.md) | Free Plan RPM/RPD/TPM/TPD limits by model | Low-latency OpenAI-compatible calls | Yes | [Groq Console](https://console.groq.com/keys) |
| [Mistral](providers/mistral/README.en.md) | Free currently advertises `$10/month` in credits for Vibe / Studio, but Free mode still excludes API access; API keys require billing activation and pay-as-you-go | Model-style testing | Yes | [Mistral Console](https://console.mistral.ai/) |
| [Cerebras](providers/cerebras/README.en.md) | `$5` Free Trial credits after adding a verified payment method, valid for `30` days | High-speed inference trials | Yes | [Cerebras Inference](https://inference.cerebras.ai/) |
| [NVIDIA NIM](providers/nvidia-nim/README.en.md) | Model-page-specific free serverless NIM development endpoints; some older endpoints are now marked `Deprecated` | OpenAI-style prototypes | Yes | [NVIDIA Build](https://build.nvidia.com/) |
| [GitHub Models](providers/github-models/README.en.md) | Retired on `2026-07-30`; playground, catalog, API, and BYOK are no longer available | Historical reference only | N/A | [GitHub Docs](https://docs.github.com/en/github-models) |
| [Vercel AI Gateway](providers/vercel-ai-gateway/README.en.md) | `$5/month` credits for Free Tier eligible models only; per-model rate limits apply, and purchasing credits ends the monthly free credit | Vercel / AI SDK projects | Yes | [Vercel Dashboard](https://vercel.com/dashboard) |
| [Cloudflare Workers AI](providers/cloudflare-workers-ai/README.en.md) | Daily `10,000` Neurons free allocation, model-cost dependent; the pricing page identifies specific paid-only models | Workers / edge demos | Yes | [Cloudflare Dashboard](https://dash.cloudflare.com/) |
| [DashScope / Bailian](providers/dashscope/README.en.md) | New-user realtime inference quota after real-name verification; check region/model rows; stop-after-free-quota is off by default | Mainland China / `Codex` / `Claude Code` | Yes | [DashScope Console](https://dashscope.console.aliyun.com/) |
| [SiliconFlow](providers/siliconflow/README.en.md) | Console/model-square-dependent free models, with `CNY 16` reward noted on the real-name-verified CC Switch signup path | China-region multi-model trials | Yes | [SiliconFlow Console](https://cloud.siliconflow.cn/) |
| [Agnes AI](providers/agnes-ai/README.en.md) | Homepage-promoted free API credits / key / tokens / models | Overseas multi-model API prototypes | Yes | [Agnes AI](https://agnes-ai.com/) |
| [Baidu Qianfan](providers/baidu-qianfan/README.en.md) | New-user model token grants; current page lists multiple models at `1M tokens / 3 months`; new coding-tool purchases now route through `Token Plan personal` | Domestic models / OpenAI-compatible agents / Token Plan tools | Yes | [Qianfan Console](https://console.bce.baidu.com/qianfan/) |
| [iFlytek Astron MaaS](providers/xfyun-maas/README.en.md) | Model square plus `Token Plan` / `Coding Plan` subscription access | Mainland China coding-tool integration | Yes | [Package Subscription](https://maas.xfyun.cn/packageSubscription) |
| [Tencent Hunyuan / TokenHub](providers/tencent-hunyuan/README.en.md) | TokenHub language-model trials provide `1M Tokens / 1 year`; the current visual-model free packages are video generation `50 points / 1 year` and 3D generation `100 points / 1 year`; legacy Hunyuan also has a shared `1M tokens / 1 year` package | Hunyuan text generation / TokenHub models | Yes | [TokenHub](https://console.cloud.tencent.com/tokenhub) |
| [Volcengine Ark](providers/volcengine-ark/README.en.md) | Free inference / campaign quota; Doubao Search / `web_search` regular free bundle and Agent Plan package quota are tracked separately, while `Agent Plan` / `Coding Plan` are separate package routes | Doubao / DeepSeek / tool integration | Yes | [Ark Console](https://console.volcengine.com/ark/) |

## Quick Navigation

- [Chinese Overview](./README.md)
- [English Overview](./README.en.md)
- [Provider Index](#provider-index)
- [Repository Structure](#repository-structure)
- [About the CC Switch Templates](#about-the-cc-switch-templates)
- [Official References](#official-references)

This repository is a public starter guide for beginners who want to try AI tools with free or low-cost quotas and connect them to coding agents such as `Codex`, `Claude Code`, and `CC Switch`.

- Updated: `2026-12-12`
- Audience: beginners, indie builders, AI tool users
- Scope: only official or first-party-documented free tiers, trial quotas, and compatibility notes
- Warning: free-tier policies change often; account dashboards always win over this repo

## Quick Start

If you just want to get started fast, start with:

1. [Google Gemini API](https://ai.google.dev/gemini-api/docs/pricing)
2. [OpenRouter](https://openrouter.ai/docs/quickstart)
3. [NVIDIA NIM](https://build.nvidia.com/)
4. [Cohere](https://docs.cohere.com/docs/rate-limits)
5. [DashScope / Alibaba Cloud Bailian](https://help.aliyun.com/zh/model-studio/model-pricing)

Recommended tool path:

1. Use `CC Switch` to manage providers and models
2. Connect `Codex` through an OpenAI-compatible route
3. Connect `Claude Code` through an Anthropic-compatible gateway or a compatible route
4. If you want one local gateway for multiple providers, free-tier tracking, fallback, and compression, evaluate [OmniRoute](https://github.com/diegosouzapw/OmniRoute)

Gateway recommendation:

- `CC Switch`: best first stop for managing provider/model config and syncing common coding tools.
- `OmniRoute`: local AI gateway / smart router. Its README currently positions it as one endpoint for tools such as `Claude Code`, `Codex`, `Cursor`, and `Cline`, with multi-provider routing, fallback, token compression, and a dashboard. Treat it as a routing layer over upstream providers, not as a standalone free-token provider; real available quota still depends on each upstream provider account and terms.

## Repository Structure

Each provider has its own directory with:

- `README.md`: Chinese summary
- `README.en.md`: English summary
- `computer-use.md`: Chinese operator script
- `computer-use.en.md`: English operator script
- `cc-switch-template.json`: repo-defined import-prep template for `CC Switch`

```text
.
├── README.md
├── README.en.md
├── providers/
│   ├── gemini/
│   ├── openrouter/
│   ├── cohere/
│   ├── huggingface/
│   ├── groq/
│   ├── mistral/
│   ├── cerebras/
│   ├── nvidia-nim/
│   ├── github-models/
│   ├── vercel-ai-gateway/
│   ├── cloudflare-workers-ai/
│   ├── dashscope/
│   ├── siliconflow/
│   ├── agnes-ai/
│   ├── baidu-qianfan/
│   ├── xfyun-maas/
│   ├── tencent-hunyuan/
│   └── volcengine-ark/
└── templates/
```

## Provider Index

- [Gemini](providers/gemini/README.en.md)
- [OpenRouter](providers/openrouter/README.en.md)
- [Cohere](providers/cohere/README.en.md)
- [Hugging Face](providers/huggingface/README.en.md)
- [Groq](providers/groq/README.en.md)
- [Mistral](providers/mistral/README.en.md)
- [Cerebras](providers/cerebras/README.en.md)
- [NVIDIA NIM](providers/nvidia-nim/README.en.md)
- [GitHub Models](providers/github-models/README.en.md)
- [Vercel AI Gateway](providers/vercel-ai-gateway/README.en.md)
- [Cloudflare Workers AI](providers/cloudflare-workers-ai/README.en.md)
- [DashScope / Bailian](providers/dashscope/README.en.md)
- [SiliconFlow](providers/siliconflow/README.en.md)
- [Agnes AI](providers/agnes-ai/README.en.md)
- [Baidu Qianfan](providers/baidu-qianfan/README.en.md)
- [iFlytek Astron MaaS](providers/xfyun-maas/README.en.md)
- [Tencent Hunyuan](providers/tencent-hunyuan/README.en.md)
- [Volcengine Ark](providers/volcengine-ark/README.en.md)

## Current Provider Notes

- Gemini: the Free tier remains model- and mode-dependent. The current pricing page describes limited access to certain models with free input and output tokens; Gemini 4 is not uniformly free and `Gemini 4 Carbon` and `Gemini 4 Neon` are currently unavailable on the Free tier. Verify the target model, context caching, Batch, and grounding rows individually before use. AI Studio creates new keys as `auth keys`; unrestricted `standard keys` are rejected, and dormant unrestricted keys have been blocked since `2026-05-07`. Gemini also has an official OpenAI compatibility endpoint at `https://generativelanguage.googleapis.com/v1beta/openai/`, but it is not a full OpenAI API replacement.
- OpenRouter: free accounts can still create keys without a credit card and use `:free` model variants. The current official limits page lists `20 requests/min`, `50 requests/day` for accounts with less than `$10` purchased credits, and `1000 requests/day` after purchasing at least `$10` credits; the `openrouter/free` router can pick from currently available free models for low-volume experiments.
- Cohere: trial keys remain the correct free testing path, with a documented `1,000 API calls/month` cap and per-endpoint limits such as `20 req/min` for current Chat models, `2,000 inputs/min` for Embed, and `10 req/min` for Rerank. Current model docs now surface `Command A+`, `Command A`, `Command A Reasoning`, `Command A Translate`, `Command A Vision`, `Command R7B`, `Command R+`, `Command R`, and `North Mini Code` as the main current chat/model set for free-trial testing.
- Hugging Face: Inference Providers currently give free users `$0.10` monthly credits, subject to change; extra usage requires purchased credits. Those credits apply to serverless Inference Providers calls routed through Hugging Face and do not apply when using custom third-party provider keys, so this is best treated as a smoke-test or demo route.
- Groq: official docs provide OpenAI-compatible access and publish a Free Plan Limits table by model. Example Free Plan limits include `30 RPM / 14.4K RPD / 15K TPM / 500K TPD` for current `meta-llama/llama-prompt-guard-*` models and `30 RPM / 1K RPD / 8K TPM / 200K TPD` for `openai/gpt-oss-*` and `qwen/qwen3.8-27b`; exact account limits still belong on the console Limits page. Groq retired `groq/compound`, `groq/compound-mini`, and `qwen/qwen3.6-27b` on `2026-09-24`, so they are no longer current free-tier examples.
- Mistral: the current pricing card advertises `$10/month` in credits on Free, but the official usage-and-limits documentation narrows that allowance to trying Vibe and Studio and explicitly says Free mode does not include API access. Creating API keys and calling the API require billing activation and pay-as-you-go, so the advertised monthly credits must not be treated as free API quota. Confirm the workspace's current subscription, billing status, and spending limit in Console before making API calls.
- Cerebras: the docs still show OpenAI SDK / OpenAI-compatible usage, but the current free path is a time- and credit-bounded Free Trial: new accounts receive `$5` after adding a verified payment method, the credits expire after `30` days, and Playground / API access remains inactive if the payment method step is skipped. Free Trial limits currently list `5 RPM` / `30K uncached TPM` / `90K total TPM` / `1M TPH` / `1M TPD` for `gpt-oss-120b` and `qwen-3.8-27b`; token rate limiting uses independent uncached and total token buckets. The public model catalog currently lists only `gpt-oss-120b` and `qwen-3.8-27b` on shared endpoints, and Cerebras does not currently offer a permanently renewing free allowance.
- NVIDIA NIM: NVIDIA Build still exposes free serverless NIM APIs for development and prototyping, with OpenAI-style chat completions at `https://integrate.api.nvidia.com/v1`; free endpoint availability is now model-page-specific, and some older model pages are marked `Deprecated` while Partner Endpoint or self-hosted deployment may remain available. Production capacity, model availability, and limits are account/model-page dependent.
- GitHub Models: GitHub says the service was fully retired on `2026-07-30`. The playground, model catalog, inference API, and BYOK are no longer available, so this repo keeps the directory only as historical reference.
- Vercel AI Gateway: each team account gets `$5/month` in free-tier credits, but only for the Free Tier eligible model subset, not the full catalog, and free requests have lower per-model rate limits. Credits start on the first request; purchasing credits moves the team to the paid tier and ends the monthly free credit. BYOK is available on the paid tier and requires purchased credits with a positive balance, so treat this as a project gateway rather than a generic free provider.
- Cloudflare Workers AI: both Workers Free and Workers Paid include a free daily allocation of `10,000` Neurons, resetting at `00:00 UTC`. On Workers Free, requests fail after the allocation is exhausted; upgrade to Workers Paid to continue calling models. Workers Paid charges `$0.011 per 1,000 Neurons` above the allocation, while prepaid AI Gateway credits are a separate billing path. Cloudflare's pricing page explains that model-specific input/output and related usage convert into Neurons and shows example costs by model, so check the target model before estimating usable volume. The page currently marks `@cf/moonshotai/kimi-k2.6`, `@cf/moonshotai/kimi-k2.7-code`, `@cf/zai-org/glm-5.2`, `@cf/zai-org/glm-5.3`, `@cf/zai-org/glm-5.3-flash`, `@cf/deepseek-ai/deepseek-v4-flash-0731`, `@cf/deepseek-ai/deepseek-v4.1-flash-1017`, `@cf/deepseek-ai/deepseek-v4-pro-0813`, and `@cf/thinkingmachines/inkling-2-small` as unavailable on Workers Free. Re-check the exact target model row because this paid-only list changes independently of the daily allocation.
- DashScope / Bailian: free quota is regional and activity-based. The official new-user free-quota page says first activation automatically issues eligible model quotas, and its main rule currently says China North `2` (Beijing) region models receive free quota while other regions do not; the same FAQ later also mentions Singapore-region model rows, so verify the exact target model row and console quota before relying on it. Real-name verification is required before activation; unverified accounts receive no free quota. The current main validity rule is `90 days`; accounts enabled before `2025-09-08 11:00` may have shorter validity. Dedicated `Token Plan` / `Coding Plan` API keys do not consume this normal new-user free quota, so keep those package routes separate from regular free-quota testing. The stop-after-free-quota control is off by default, so exhaustion automatically switches to paid usage. Enable it before the first call to stop with HTTP `403` / `AllocationQuota.FreeTierOnly` when quota runs out.
- SiliconFlow: the current quickstart points users to the model square for model availability, pricing, and per-user rate limits. The official CC Switch guide now lives under `cn/usercases`, requires real-name verification on that promoted path, and notes a `CNY 16` reward balance after registering through its link and completing verification. The docs also include current Claude Code and CC Switch integration guides.
- Agnes AI: the official homepage now explicitly markets free AI API credits, a free API key, free API tokens, and free API models. That is enough to include it as a tracked provider, but exact quota, model list, and protocol details should still be treated as dashboard- or quickstart-dependent until the developer docs expose a stable public reference.
- Baidu Qianfan: the official new-user free-quota page currently lists multiple models with automatic grants, commonly `1M tokens / 3 months`, including examples from `ERNIE-4.5-Turbo`, `DeepSeek-R1`, `DeepSeek-V3.1`, `Kimi-K2-Instruct`, and `Qwen3` / `Qwen3-Coder` families. Baidu documents an OpenAI-compatible V2 base URL at `https://qianfan.baidubce.com/v2`. For coding-tool subscriptions, Baidu's `2026-07-10` notice says all `Coding Plan` tiers stopped accepting new purchases from `2026-07-13 10:00:00`, while existing valid `Coding Plan` packages can continue until the service period ends and can migrate to `Token Plan`. `Token Plan personal` uses a dedicated API key, OpenAI base URL `https://qianfan.baidubce.com/v2/tokenplan/personal`, and Anthropic base URL `https://qianfan.baidubce.com/anthropic/tokenplan/personal`; treat it separately from normal new-user free quota.
- iFlytek Astron MaaS: the public model square is the discovery entry, but the current coding-tool path is documented through separate `Token Plan` and `Coding Plan` products. Both publish OpenAI- and Anthropic-compatible endpoints, use dedicated plan-specific API keys, and should not be confused with the regular MaaS inference base URL. `Token Plan` now lists refreshed model examples such as `Spark X2` / `Spark-X2-Flash`, `GLM-5.2` / `GLM-5.1` / `GLM-5`, `DeepSeek-V4-Pro`, `DeepSeek-V4-Flash`, `DeepSeek-V3.2`, `Kimi-K2.6`, `Kimi-K2.5`, `MiniMax-M2.5`, `Qwen3.5` / `Qwen3.6`, `Qwen3-Coder-Next-FP8`, and `GLM-4.7-Flash`, with point-based usage and a `0.8` off-peak time coefficient. `Coding Plan` still uses `astron-code-latest` as the official default model identifier, adds a Responses-compatible endpoint, now lists `Spark X2`, `Spark X2 Agent`, `Spark-X2-Flash`, and `Kimi-K2.7-Code` alongside the refreshed model families, marks the first-month plan unavailable for purchase from `2026-04-09 00:00`, supports monthly renewed-version purchases from `2026-04-09` and quarterly renewed-version purchases from `2026-06-15`, and applies a `2026-06-18` off-peak coefficient to request limits. The `2026-07-23` model-deduction table lists `Kimi-K2.7-Code` as `xopkimi27code` with coefficient `5` and `MiniMax-M2.5` as `xminimaxm25`. Treat it as an interactive coding-tool plan, not a backend batch API.
- Tencent Hunyuan / TokenHub: the current billing overview says Hunyuan capabilities are gradually moving to TokenHub, so new model services or expanded capabilities should be checked in TokenHub instead of assuming the legacy Hunyuan console path. The official TokenHub new-user trial page was updated on `2026-07-21` and now lists language models plus visual-model packages for video generation and 3D generation, with the current activity scheduled through `2026-12-31` subject to page notices or platform announcements. Language and multimodal-understanding packages provide `1M Tokens` valid for `1 year`; the current visual-model free packages are video generation `50 points / 1 year` and 3D generation `100 points / 1 year`. First-time legacy Hunyuan activation can still issue a separate one-time shared `1M tokens` package valid for `1 year` across listed Hunyuan text and multimodal models, excluding `Hunyuan-lite`. Treat these as different entry points and validity windows; free packages are consumed before paid packages and postpaid billing, and exhausted or expired packages do not automatically roll into postpaid unless the user enables postpaid.
- Volcengine Ark: free inference quota, safe-experience mode, and campaign credits may be available. Current official docs show Doubao Search / `web_search` in separate places: the model pricing page lists a regular free bundle example with one-time `500` `web_search` calls per account, while the Agent Plan package page can provide package-period search quota. Treat both as search-tool service quota, not generic inference quota. `Agent Plan` / `Coding Plan` are separate package routes, so package quota, supported tools, models, endpoints, and overage behavior should be confirmed on the current plan page and console.

## About the CC Switch Templates

All `cc-switch-template.json` files in this repo are **import-prep templates**, not guaranteed official export/import files from the latest `CC Switch` release.

Use them as:

1. a normalized provider record
2. a handoff file for operators
3. a conversion source for your own automation

Before importing into a live `CC Switch` build, verify field names against your installed version.

## Maintenance Rules

- Always attach an update date
- Prefer official docs and official dashboards
- Mark unstable items as `check-console`
- Do not present guessed token numbers as facts

## Official References

- Gemini API
  - [Pricing](https://ai.google.dev/gemini-api/docs/pricing)
  - [Rate limits](https://ai.google.dev/gemini-api/docs/rate-limits)
  - [API key security](https://ai.google.dev/gemini-api/docs/api-key)
  - [OpenAI compatibility](https://ai.google.dev/gemini-api/docs/openai)
- OpenRouter
  - [Quickstart](https://openrouter.ai/docs/quickstart)
  - [Limits](https://openrouter.ai/docs/api-reference/limits)
- Cohere
  - [Rate limits](https://docs.cohere.com/docs/rate-limits)
- Hugging Face
  - [Pricing and Billing](https://huggingface.co/docs/inference-providers/pricing)
- Groq
  - [Overview](https://console.groq.com/docs/overview)
  - [OpenAI compatibility](https://console.groq.com/docs/openai)
  - [Rate limits](https://console.groq.com/docs/rate-limits)
- Mistral
  - [Pricing](https://mistral.ai/pricing)
  - [Activate Studio and generate an API key](https://docs.mistral.ai/getting-started/quickstarts/studio/activate-and-generate-api-key)
  - [Send your first API request](https://docs.mistral.ai/getting-started/quickstarts/developer/first-api-request)
  - [API keys](https://docs.mistral.ai/admin/identity-access/api-keys)
- Cerebras
  - [Introduction](https://inference-docs.cerebras.ai/introduction)
  - [Account & Billing](https://inference-docs.cerebras.ai/console/account-billing)
  - [Rate Limits](https://inference-docs.cerebras.ai/support/rate-limits)
  - [Models](https://inference-docs.cerebras.ai/models)
- DashScope
  - [Pricing](https://help.aliyun.com/zh/model-studio/model-pricing)
  - [New-user free quota](https://help.aliyun.com/zh/model-studio/new-free-quota)
  - [OpenAI Responses compatibility](https://help.aliyun.com/zh/model-studio/openai-responses-api)
  - [Anthropic compatibility](https://help.aliyun.com/zh/model-studio/anthropic-api)
- SiliconFlow
  - [Docs](https://docs.siliconflow.cn/)
  - [Quickstart](https://docs.siliconflow.cn/cn/userguide/quickstart)
  - [Real-name verification FAQ](https://docs.siliconflow.cn/cn/faqs/authentication)
  - [Use with Claude Code](https://docs.siliconflow.cn/cn/usercases/use-siliconcloud-in-ClaudeCode)
  - [Use with CC Switch](https://docs.siliconflow.cn/cn/usercases/use-siliconcloud-in-ccswitch)
- Agnes AI
  - [Homepage](https://agnes-ai.com/)
  - [Quick start](https://agnes-ai.com/doc/quick-start)
- NVIDIA NIM
  - [NVIDIA Build](https://build.nvidia.com/)
  - [NVIDIA NIM](https://developer.nvidia.com/nim)
- GitHub Models
  - [GitHub Models retired notice](https://docs.github.com/en/github-models)
- Vercel AI Gateway
  - [AI Gateway](https://vercel.com/docs/ai-gateway)
  - [Pricing](https://vercel.com/docs/ai-gateway/pricing)
- Cloudflare Workers AI
  - [Pricing](https://developers.cloudflare.com/workers-ai/platform/pricing/)
  - [OpenAI compatible API endpoints](https://developers.cloudflare.com/workers-ai/configuration/open-ai-compatibility/)
- Baidu Qianfan
  - [New-user free quota](https://cloud.baidu.com/doc/qianfan/s/Imi2rpirg)
  - [OpenAI SDK compatibility](https://cloud.baidu.com/doc/qianfan/s/Hmh4suq26)
  - [Token Plan personal](https://cloud.baidu.com/doc/qianfan/s/Dmrabu8b6)
  - [Token Plan personal quickstart](https://cloud.baidu.com/doc/qianfan/s/kmracfgi2)
  - [Token Plan personal CC-Switch guide](https://cloud.baidu.com/doc/qianfan/s/Tmrad8foj)
  - [Token Plan personal launch and Coding Plan stop-sale notice](https://cloud.baidu.com/doc/qianfan/s/Fmrexuejc)
- iFlytek Astron MaaS
  - [Model square](https://maas.xfyun.cn/modelSquare)
  - [Token Plan](https://www.xfyun.cn/doc/spark/TokenPlan.html)
  - [Coding Plan](https://www.xfyun.cn/doc/spark/CodingPlan.html)
- Tencent Hunyuan
  - [Billing overview](https://cloud.tencent.com/document/product/1729/97731)
  - [TokenHub new-user trial package](https://cloud.tencent.com/document/product/1823/130053)
- Volcengine Ark
  - [Docs](https://www.volcengine.com/docs/82379)
  - [Model pricing](https://www.volcengine.com/docs/82379/1099320)
  - [Agent Plan](https://www.volcengine.com/docs/82379/2374452)
  - [Doubao Search / web_search](https://www.volcengine.com/docs/82379/2309827)
- OmniRoute
  - [GitHub](https://github.com/diegosouzapw/OmniRoute)
