# Version History

Full release notes live on the [Releases page](https://github.com/anubhav9001/Daybook/releases). This is a short summary.

## 0.6.6 (current)
- Graceful recovery for Windows credential-store issues (one dialog instead of cryptic toasts).
- Finds up to 100 recent messages per account instead of 20.
- Mailing-list mail from human senders now goes to the AI for content-based classification.
- Content reflows at 400% zoom and narrow widths (WCAG 1.4.10).
- Larger baseline text everywhere (WCAG 1.4.4).
- See [0.6.6](Whats-New-in-0.6.0#066) for the detail.

## 0.6.5
- Restores the built-in private AI engine that was accidentally missing from 0.6.1 to 0.6.4.
- See [0.6.5](Whats-New-in-0.6.0#065) for the detail.

## 0.6.4
- Fixes Google sign-in refresh for connected Google accounts. If you had a Google account connected in an older version, you may need to Disconnect and Reconnect that account once after upgrading — the app will tell you if so.
- See [0.6.4](Whats-New-in-0.6.0#064) for the detail.

## 0.6.3
- Minor bug fixes and reliability improvements. Fixes a case where Daybook could appear to not open after an update, and continues improvements to Google Gemini key handling from 0.6.1 and 0.6.2.

## 0.6.2
- Minor bug fixes and performance improvements. If you use Google Gemini and had trouble with your key in 0.6.1, this release should fix it.

## 0.6.1
- **Google Gemini: new-format keys accepted.** AI Studio keys that start with `AQ.` now work alongside the legacy `AIza` keys. 0.6.0 rejected the new format before even calling Google.
- **Truthful Gemini error messages.** Switches on the real HTTP status and Google's own status code; every message now quotes what Google actually said.
- **Default Gemini model corrected to `gemini-3.1-flash-lite`.** The 0.6.0 default (`gemini-3.5-flash-lite`) is not on Google's current lineup.
- See [0.6.1 — Gemini fixes](Whats-New-in-0.6.0#061--gemini-fixes) on the 0.6.0 page for the detail.

## 0.6.0
- **Four-way inbox** — a new **Info** tab for receipts, bills, 2-factor codes, and security alerts; Needs a reply now stays about replies.
- **Move to…** per-sender override on any message, with review in **Settings → Your per-sender choices**.
- **Cloud background drafts (opt-in)** with a daily token cap.
- **Meeting notes feed the reply** — the AI can refer to an upcoming meeting's agenda and location.
- **Keyboard-friendly Move to… and Snooze menus** (Enter / Arrow / Home / End / Escape); each sender card is a heading for screen-reader jump navigation.
- **File → Quit Daybook completely** (Ctrl + Q) exits the system-tray background process too.
- **Default Gemini model** is now `gemini-3.5-flash-lite`; older endpoints have been retired by Google.
- See [What's New in 0.6.0](Whats-New-in-0.6.0) for the detailed, feature-grouped notes.

## 0.5.2
- **Choose any cloud AI model.** In **Settings → AI provider**, choose **Show available models** to see every model your API key can use (Gemini, OpenAI, Anthropic, Groq, OpenRouter, Cerebras, SambaNova, Mistral, Hugging Face). Pick a lighter model to use fewer tokens and get faster replies, or type any model name.

## 0.5.1
- **Replies ready sooner.** The built-in private AI prepares replies in the background for the newest messages that need one. Messages show "Reply ready" when a draft is prepared.
- **Calmer reply window.** The reply appears all at once with a quiet progress bar. Screen readers are no longer interrupted mid-write. Opt in to streaming via **Settings → Inbox and notifications → Show the reply while it is being written**.
- **Choose the calendar clearly** when planning meetings.

## 0.5.0
- **Inbox sorted by your private AI**, on this computer, with the reason shown under each message.
- **Waiting on others** — sent mail nobody has answered, with one-click follow-up drafts.
- **Done and Snooze** — change Daybook's view without touching your mailbox.
- **Search** across all connected accounts.
- **Tone, length, language, saved replies** for every draft.
- **Invitee availability** when planning meetings (requires Google reconnection once).
- **System tray** and **priority-sender notifications**.
- Clearer dark theme; Outlook meeting times in your correct time zone.

## 0.4.1
- Built-in AI runs at lower priority with Settings for when it frees memory and processor use.
- Adds Cerebras, SambaNova Cloud, Mistral, and Hugging Face.

## 0.4.0
- Built-in private AI: open-source engine bundled with Daybook, one-click download of a verified Qwen3 model, automatic setup.

## 0.3.6 – 0.3.9
- Light, Dark, and System themes.
- Dialog keyboard and scrolling fixes.
- Google sign-in fix.
- More reliable Groq analysis.

## 0.3.0
- GitHub Releases installer.
- Automatic update checks.
- Streamlined navigation.
- Keyboard-accessible help topics.
- Publisher-configured sign-in.

## 0.2.9
- Google and Microsoft mail/calendar connections.
- Morning brief.
- Reply suggestions.
- Meeting planning.
- Local and cloud AI choices.
- Accessibility improvements.

## Updating

Daybook checks GitHub Releases for updates at startup and from **Help → Check for updates**. Downloaded updates ask before installation.
