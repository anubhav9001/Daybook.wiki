# Settings Reference

Open **Settings** from the File menu or with `Ctrl` + `,`. Settings are grouped into sections.

## Accessibility

- Theme — **Light**, **Dark**, **System**, or **High contrast**.
- Interface scale and font size.
- Reduce motion.

## Your day

- **System tray** — keep Daybook running after you close the window.
- Morning brief time.
- Working hours (used by meeting suggestions).

## Inbox and notifications

- **Priority senders** — one per line; full address or `@domain`.
- **Ignored senders** — mail from these addresses or domains never appears in Needs a reply. For mailing lists, use their Unsubscribe link instead.
- **Waiting on others** — days before a sent-and-unanswered thread is listed.
- **Sort my inbox with the built-in private AI** — turn the on-device triage on or off.
- **Prepare replies in the background with the built-in private AI** — so suggestions are ready when you open a message. On by default.
- **Also prepare replies in the background with the selected cloud AI provider** — new in 0.6.0, **off by default**. Only runs when a cloud provider is active and you have consented to it.
- **Cloud background drafts per day** — new in 0.6.0. Daily ceiling on how many messages Daybook may draft in the background with the cloud provider (default 10, maximum 200; set to 0 to pause without turning the setting off).
- **Show the reply while it is being written** — stream the AI output into the reply window instead of showing it only when ready.
- Windows notification preferences.

## Your per-sender choices

Added in 0.6.0. Lists every sender you have routed with **Move to…** on a message.

- Each row shows the sender, a category dropdown (**Needs a reply / Info / Other mail**), and a **Remove** button.
- Change the category to re-route all future mail from that sender.
- **Remove** deletes the override; new mail from that sender then follows the AI's judgement again.
- Older **Ignored senders** entries from 0.5.x are migrated into this list as **Other mail** on first run.

## Saved replies

- Add, edit, and remove reusable snippets for the reply window.
- Each saved reply has a title and body.
- Stored on your computer only.

## AI provider

- Choose **Built-in private AI**, a **cloud provider**, or **Ollama**.
- For cloud providers: paste the API key, **Show available models** to list what your key allows, pick a model, **Save AI preferences**.
- Toggle per-provider consent before sending any request.

## Built-in private AI

- **Download** or re-download the model.
- Pick **Qwen3 4B** (fast) or **Qwen3 8B** (higher quality).
- **Free memory** — when the model unloads after a suggestion.
- **Processor use** — Balanced / Full speed / Low.

## Related

- [Cloud AI Providers](Cloud-AI-Providers)
- [Built-in Private AI](Built-in-Private-AI)
- [Priority Senders](Priority-Senders)
