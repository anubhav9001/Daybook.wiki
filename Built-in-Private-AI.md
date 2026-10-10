# Built-in Private AI

Daybook ships with the open-source **llama.cpp** engine. The AI runs **only on your computer**, so email context never leaves the PC. No API key, no account, no usage cost.

## Set it up

Two paths:

- Dashboard: choose **Set up private AI**.
- Settings: **Settings → Built-in private AI → Download**.

Daybook will:

1. Suggest a model that fits your computer's memory (Qwen3 4B or Qwen3 8B).
2. Download it once (~2.5–5 GB).
3. Verify its SHA-256 fingerprint.
4. Switch AI analysis to it automatically.

## How Daybook uses it

- **Inbox sorting** — scores new messages for "needs a reply" on this computer. The reason is shown under each message.
- **Reply drafts** — writes editable suggestions.
- **Background preparation** — for the newest messages that need a reply, Daybook pre-generates the suggestion so it opens instantly ("Reply ready").

## Making it fast

- Daybook loads the model when you point at **Suggest reply**, so the first suggestion after launch takes a little longer than later ones.
- Quoted email history is skipped before analysis.
- Choose **Qwen3 4B** (Settings → Built-in private AI) — about **twice as fast** as 8B, at a slight quality cost.
- Set **Processor use** to **Full speed while you work on email**.
- Set **Free memory** to **After 30 minutes** so the model stays warm between replies.
- Choose **Short** reply length to finish sooner.
- A GPU with Vulkan support is used automatically — much faster.

More detail at [Getting the Fastest Replies](Fastest-Replies).

## Memory and processor controls

- **Free memory** — when to unload the model after a suggestion.
- **Processor use** — Balanced / Full speed / Low (lets other apps breathe).

Both live under **Settings → Built-in private AI**.

## Related

- [AI and Privacy](AI-and-Privacy)
- [Cloud AI Providers](Cloud-AI-Providers) — if you prefer a cloud model instead.
