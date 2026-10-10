# Cloud AI Providers

Prefer a hosted model to the built-in private AI? Daybook integrates with several providers. Each requires its own API key and explicit consent — nothing is sent to a cloud provider without you asking.

## Setup

1. **Settings → AI provider** — pick a provider.
2. Paste its API key.
3. Choose **Show available models** — Daybook asks the provider which models your key can use and lists them with how much text each accepts.
4. Pick a model. Lighter models (with "Flash-Lite", "mini", "small", or small sizes like `8B` in the name) use fewer tokens, cost less or stay inside free limits longer, and reply faster. Larger models write better replies.
5. **Save AI preferences**.

Choose **Other model** to type any name yourself. **Microsoft Foundry** uses your deployment name — type the deployment name there.

## Providers Daybook supports

| Provider | Free tier available | Notes |
|---|---|---|
| **Cerebras** | Yes (free trial) | Open models (e.g. gpt-oss-120b) on very fast hardware; ~5 req/min and 1 M tokens/day on free. Cerebras states it does not retain inference inputs/outputs. |
| **SambaNova Cloud** | Yes (20 req/day on free) | Open models — gpt-oss-120b, Llama 3.3 70B, DeepSeek-V3.1. |
| **Groq** | Yes (free developer tier) | Model-specific usage limits. |
| **Mistral** | Yes (free Experiment plan) | Mistral Small (Apache 2.0 open weights). **Note:** on the free Experiment plan Mistral states requests may be used to train its models — use a paid plan for private email. |
| **OpenRouter** | Yes (`openrouter/free` router, 50 req/day) | Routes to an available free model. Availability and provider data policies vary. |
| **Hugging Face** | Pay-as-you-go; PRO plans include monthly credits | One token for many open models. Create a fine-grained token with "Make calls to Inference Providers". |
| **Google Gemini** | Free tier available | Free-tier content may be used to improve Google's products. Create a key at aistudio.google.com. |
| **OpenAI** | No free tier | Standard API billing. |
| **Anthropic Claude** | No free tier | API billing is separate from Claude.ai subscriptions. |
| **Microsoft Foundry** | Pay-as-you-go | Requires a deployed model in Microsoft Foundry. A Microsoft 365 Copilot subscription alone does not provide this API endpoint. |
| **Ollama** (advanced) | — | Runs a local Ollama server; Daybook calls it over HTTP on your machine. |

## What leaves your computer

Only when you ask for a suggestion, and only to the provider you have consented to in Settings:

- The conversation you selected
- Your recent sent messages for context
- Calendar context when planning a meeting

Daybook does **not** send:

- Your API key anywhere other than the provider
- Your full inbox
- Anything in the background

**Inbox sorting always uses the built-in private AI.** Cloud providers are never used for sorting.

Full data flow: [AI and Privacy](AI-and-Privacy).

## Keys

- Keys are stored on your computer in the OS secure store.
- Keys are personal — do not embed them in a distributed build of Daybook.
- Remove or rotate a key at the provider's own dashboard at any time.
