# Free Model API Options
 
| # | Provider | Model | RPM | RPD | Context | Notes | Viable for MDDOAI? | Link |
|---|---|---|---|---|---|---|---|---|
| 1 | **kiro-gateway** | Claude Sonnet 4.6 / Haiku 4.5 | Unlisted | ~8–50 requests | 200K tokens | 50 credits/month. Self-hosted proxy. ToS violation risk. | No, Too low | [github.com/jwadow/kiro-gateway](https://github.com/jwadow/kiro-gateway) |
| 2 | **Mistral** | mistral-small-2506, codestral-2508, devstral-2512, mistral-large-2512 | 60 RPM global | 1,000,000,000 tokens/month | 128K tokens |  | Yes, Dev/testing | [console.mistral.ai](https://console.mistral.ai) |
| 3 | **Google AI Studio** | Gemini 3 Flash / 2.5 Flash-Lite | 10–15 | 1,500 | 1,000,000 tokens | Free prompts used for training. | Yes, Dev/testing | [aistudio.google.com](https://aistudio.google.com) |
| 4 | **OpenRouter** | DeepSeek R1, Llama 3.3 70B, Qwen3 | 20 | 50 | 32K–128K tokens | Append `:free` to model ID or account gets charged. | No, Too low | [openrouter.ai](https://openrouter.ai) |
| 5 | **Cerebras** | gpt-oss-120b, zai-glm-4.7 | 5 | 1,000,000 tokens/day | 131K tokens | 30,000 TPM. Ultra-fast inference (WSE-3). | Partially, 5 RPM bottleneck | [cloud.cerebras.ai](https://cloud.cerebras.ai) |
| 6 | **Groq** | Llama 3.3 70B, Llama 4 Scout | 30 | 1,000 | 32K–131K tokens | Open-source models only. Org-level limits. | Partially, Too low | [console.groq.com](https://console.groq.com) |
| 7 | **Cloudflare Workers AI** | Llama 3.3 70B, Qwen3 30B MoE, DeepSeek R1 distill 32B, Mistral 7B, GPT-OSS 120B | Unlisted | 10,000 neurons/day | Model-dependent | Neurons = GPU compute. ~400 req/day on small/MoE models, ~64 req/day on 70B, ~32 req/day on DeepSeek R1 32B. Resets 00:00 UTC. | Partially, Small models only | [developers.cloudflare.com/workers-ai](https://developers.cloudflare.com/workers-ai) |
| 8 | **Hugging Face** | 100K+ models via Inference Providers (routes to Cerebras, Groq, Together, Fireworks, SambaNova and others) | Unlisted | Unlisted | Model-dependent | Free users get $0.10 included inference credits. Rate limits not published, vary by model and load. | No, $0.10 credits burns in minutes | [huggingface.co/inference-providers](https://huggingface.co/docs/inference-providers/index) |
 
---
 
**Recommended router priority:** Google AI Studio → Mistral → Cerebras → OpenRouter (DeepSeek R1) → Groq 
 
kiro-gateway (Claude Quality)  Only when other AIs are struggling (for example 3+ agentic retries)