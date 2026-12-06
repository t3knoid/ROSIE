# Free LLM APIs

ROSIE can send chat to any OpenAI-compatible API in place of the local llama.cpp server (see [Hosted Chat Model](configuration.md#hosted-chat-model-cloudflare-workers-ai)). This page compares the free tiers of six hosted providers. The figures were checked on 5 December 2026. Limits change often and without notice, so check each provider's console before relying on them.

## Summary

Cloudflare Workers AI and Groq have the best free tiers for ROSIE: no card, a daily allowance that renews, and no training on your data. Mistral gives the most volume but trains on requests unless you opt out. OpenRouter has the largest free models but allows only 50 requests a day until you buy $10 of credits. Gemini's free tier uses your data for training and human review, and Cerebras no longer has a free tier that renews.

Ratings are out of 5 and judge only the free offering: the daily allowance, whether a card is needed, model quality, and what happens to your data.

## Comparison

| Provider | Rating | Best asset | Free allowance | Card needed | Trains on your data | Free models |
| --- | --- | --- | --- | --- | --- | --- |
| [Cloudflare Workers AI](https://developers.cloudflare.com/workers-ai/platform/pricing/) | 4 | Privacy: zero data retention and no training | 10,000 Neurons/day, reset 00:00 UTC (roughly 50–100 RAG questions on Llama 70B/8B) | No | No | Llama 3.3 70B, Llama 3.1 8B and others |
| [Groq](https://console.groq.com/docs/rate-limits) | 4 | Speed: very fast responses on large open models | About 30 req/min, 1,000 req/day, 8K tokens/min, 200K tokens/day per model | No | No; zero retention available | gpt-oss 120B and 20B, Qwen 3.8 27B |
| [Mistral](https://help.mistral.ai/en/articles/450104-how-can-i-try-the-api-for-free-with-the-experiment-plan) | 3.5 | Volume: 1B tokens a month per model | 1 req/sec, 500K tokens/min, 1B tokens/month per model | No | Yes, unless you opt out | Mistral models, including embeddings |
| [OpenRouter](https://openrouter.ai/docs/limits) | 3 | Choice: many free models, up to 550B, under one key | 20 req/min, 50 req/day; 1,000/day after a one-time $10 credit purchase | No | Varies by upstream provider | Nemotron 3 Ultra 550B and other `:free` models |
| [Google Gemini API](https://ai.google.dev/gemini-api/terms) | 2 | Quality: Google's own Gemini models | Per-model limits shown in AI Studio, not in the docs | Not stated | Yes, plus human review | Gemini models |
| [Cerebras](https://inference-docs.cerebras.ai/support/rate-limits) | 1 | Trial: $5 to test very fast inference | No renewing free tier; $5 trial credit for 30 days | Yes, for the trial | Not stated | gpt-oss 120B, Qwen 3.8 27B (trial only) |

## Provider Notes

### Cloudflare Workers AI (4/5)

Every account gets 10,000 Neurons a day. On the Workers Free plan, requests past that fail until the reset, and ROSIE returns 503; on Workers Paid, extra use costs $0.011 per 1,000 Neurons. Cloudflare commits to zero data retention and no training on Workers AI content.

Catches: models top out around Llama 70B, responses default to 256 tokens unless `max_tokens` is set, and JSON mode works on only some models.

### Groq (4/5)

No card is needed, and hitting a limit returns a 429 error, not a bill. The docs list about 1,000 requests and 200K tokens a day per model, though they don't clearly say whether those are free or Developer-plan limits. Groq doesn't keep inference data by default, and zero retention can be switched on under Data Controls.

Catch: 8K tokens a minute fits only two or three RAG questions a minute.

### Mistral, Experiment plan (3.5/5)

The most volume: 1 billion tokens a month per model. Requests on this plan may be used to train Mistral's models; opt out under **Privacy** in the Admin Console.

Catches: 1 request a second, and the opt-out is easy to forget.

### OpenRouter (3/5)

One key gives access to many free models, including very large ones such as Nemotron 3 Ultra 550B. The limit covers the whole account, not each model: 50 requests a day, or 1,000 once you've bought $10 of credits. The higher limit stays after the credits are spent. OpenRouter doesn't store prompts by default, but each upstream provider has its own data policy.

Catches: free models come and go, and popular ones are rate limited at busy times.

### Google Gemini API (2/5)

Capable Gemini models through an OpenAI-compatible endpoint. On the free tier, Google uses prompts and responses to improve its products, and human reviewers may read them; Google advises against sending sensitive or confidential information. Per-model free limits appear only in AI Studio.

### Cerebras (1/5)

Cerebras ended its open free tier in July 2026. New accounts get a $5 trial credit that needs a verified payment method, expires after 30 days, and is limited to 5 requests a minute. When the trial ends, API access stops until you buy credits.

## Using One with ROSIE

Cloudflare Workers AI is the first choice, with Groq and OpenRouter as backups. ROSIE sends retrieved runbooks and documentation as context, so providers that don't train on that content come first. Embeddings stay local, so switching chat providers needs no re-index.

Each provider is a three-line `.env` change:

| Provider | `LLAMA_CHAT_BASE_URL` | Example `LLAMA_CHAT_MODEL` |
| --- | --- | --- |
| Cloudflare | `https://api.cloudflare.com/client/v4/accounts/<account-id>/ai/v1` | `@cf/meta/llama-3.3-70b-instruct-fp8-fast` |
| Groq | `https://api.groq.com/openai/v1` | `openai/gpt-oss-120b` |
| OpenRouter | `https://openrouter.ai/api/v1` | any model ID ending in `:free` |
| Mistral | `https://api.mistral.ai/v1` | a current Mistral model ID |

Set `LLAMA_CHAT_API_KEY` to that provider's key and run `sudo docker compose up -d app`. Runbook drafts need JSON schema output, so generate a test draft after any switch.

## Sources

- Cloudflare: [Workers AI pricing](https://developers.cloudflare.com/workers-ai/platform/pricing/), [data usage](https://developers.cloudflare.com/workers-ai/privacy/), [JSON mode](https://developers.cloudflare.com/workers-ai/features/json-mode/)
- Groq: [rate limits](https://console.groq.com/docs/rate-limits), [free tier FAQ](https://community.groq.com/t/is-there-a-free-tier-and-what-are-its-limits/790), [data handling](https://console.groq.com/docs/your-data)
- Mistral: [Experiment plan](https://help.mistral.ai/en/articles/450104-how-can-i-try-the-api-for-free-with-the-experiment-plan), [training opt-out](https://help.mistral.ai/en/articles/455207-can-i-opt-out-of-my-input-or-output-data-being-used-for-training), [free-tier limits (third-party summary)](https://mintlify.com/cheahjs/free-llm-api-resources/providers/free/mistral-plateforme)
- OpenRouter: [rate limits FAQ](https://openrouter.zendesk.com/hc/en-us/articles/39501163636379), [free variants](https://www.openrouter.ai/docs/guides/routing/model-variants/free), [data collection](https://openrouter.ai/docs/guides/privacy/data-collection), [models](https://openrouter.ai/models)
- Google: [Gemini API terms](https://ai.google.dev/gemini-api/terms), [rate limits](https://aistudio.google.com/docs/rate-limits)
- Cerebras: [rate limits](https://inference-docs.cerebras.ai/support/rate-limits), [free trial (third-party)](https://benchlm.ai/free-tier/cerebras), [free-tier history (third-party)](https://claudelog.com/faqs/is-cerebras-free/)
