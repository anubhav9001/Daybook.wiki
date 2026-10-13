# What's New in 0.6.0

> **0.6.1, 0.6.2, 0.6.3, 0.6.4 and 0.6.5 are point releases.** See [0.6.1](#061--gemini-fixes), [0.6.2](#062), [0.6.3](#063), [0.6.4](#064) and [0.6.5](#065) at the end of this page. All 0.6.0 features below still apply.

Daybook 0.6.0 reshapes the inbox around four tabs instead of three, lets you teach it about any sender, prepares cloud replies in the background if you ask it to, and makes every menu work from the keyboard. This page groups the changes by what you'll actually touch.

- [Four-way inbox: a new **Info** tab](#four-way-inbox-a-new-info-tab)
- [**Move to…** per-sender overrides](#move-to-per-sender-overrides)
- [**Your per-sender choices** in Settings](#your-per-sender-choices-in-settings)
- [Smarter replies: meeting notes and background drafts](#smarter-replies-meeting-notes-and-background-drafts)
- [Keyboard-friendly menus and heading navigation](#keyboard-friendly-menus-and-heading-navigation)
- [**Quit Daybook completely** (Ctrl+Q)](#quit-daybook-completely-ctrlq)
- [Default Gemini model updated](#default-gemini-model-updated)
- [Upgrading from 0.5.x](#upgrading-from-05x)
- [0.6.1 — Gemini fixes](#061--gemini-fixes)
- [0.6.2](#062)
- [0.6.3](#063)
- [0.6.4](#064)
- [0.6.5](#065)

---

## Four-way inbox: a new Info tab

Daybook now sorts mail into **four** tabs instead of three:

| Tab | What goes here |
|---|---|
| **Reply** | Personal 1-to-1 mail where a real person is waiting for your answer. |
| **Waiting** | Threads where you sent the last message and nobody has replied yet. |
| **Info** | Transactional notes you want to see but not reply to — receipts, invoices, 2-factor codes, security alerts, subscription changes, shipping notifications. |
| **Other** | Newsletters, marketing, bulk mail, and anything auto-categorised as low-value. |

The split lets **Needs a reply** stay about actual replies. If a bill lands in Reply by mistake, you don't have to delete it — you move it.

Daybook decides where a message goes by combining:

1. **Mail headers** — `List-Unsubscribe`, `List-Id`, `Precedence`. Any of these marks a message as bulk, so it goes to **Info** or **Other** without an AI call.
2. **Sender patterns** — `no-reply@…`, `security@…`, `billing@…`, `accounts@…` and similar automated addresses are classified by rules alone.
3. **Your private AI** — for everything that looks like it could be personal mail, the AI picks `reply`, `info`, or `other`.
4. **Reconciliation** — if the AI's cached verdict says `reply` but the rules strongly say otherwise (bulk headers, no-reply sender, obvious marketing/transactional text), the rule wins. This fixes stale AI verdicts without needing a re-triage.

> Related: [Inbox, Done, and Snooze](Inbox-Done-and-Snooze).

---

## Move to… per-sender overrides

On any message, open **Move to…** to permanently reroute every message from that sender:

- **Needs a reply** — treat as personal mail from now on.
- **Info** — treat as transactional. Won't show up under Needs a reply even if the AI thinks it should.
- **Other mail** — treat as low-value.

The current category is shown as `(current)` and disabled. Your choice applies to the full address of the sender (or to the whole domain if you later remove the local part in Settings).

The **Move to…** button is a proper WAI-ARIA menu:

- Open with Enter, Space, Arrow Down, or Arrow Up.
- Cycle options with Up and Down (skipping the current one).
- Jump to first or last with Home and End.
- Escape closes and returns focus to the trigger.
- Tab exits the menu.

---

## Your per-sender choices in Settings

Open **Settings → Inbox and notifications → Your per-sender choices** to see every sender you've routed with **Move to…**:

- Each row shows the sender, a category dropdown (Reply / Info / Other), and a **Remove** button.
- **Remove** deletes just that override — new mail from that sender then follows the AI's judgement again.
- Changes save with the rest of your preferences.

> Related: [Settings Reference](Settings-Reference).

---

## Smarter replies: meeting notes and background drafts

### Meeting notes feed the reply

When you draft a reply that touches on an upcoming meeting, the AI now sees that meeting's **agenda** (the organiser's description) and its **location** from your calendar. If the thread is about "the review tomorrow", the reply can be grounded in what the invite actually said.

- Works for Google Calendar and Microsoft 365 / Outlook calendars.
- Only sent to the AI when you ask for a reply — not stored, not uploaded otherwise.
- The built-in private AI already keeps everything on your computer; cloud providers only receive it with your per-provider consent.

### Cloud background drafts (opt-in)

If you use a cloud AI provider, Daybook can also prepare replies in the background with it, so the draft is ready the moment you open the message. Because cloud providers charge per token, this is **off by default** and has a daily cap.

- Opt in at **Settings → Inbox and notifications → Also prepare replies in the background with the selected cloud AI provider**.
- Set a daily ceiling at **Cloud background drafts per day** (default 10, maximum 200, set to 0 to pause without turning the setting off).
- Only runs when a cloud provider is active and you have consented to it.
- Runs at most 2 candidates per cycle (vs 3 for the built-in AI) and uses a leaner prompt profile to save tokens on drafts you may never open.
- Stops the moment the daily budget is spent; resumes the next calendar day.

> Related: [Cloud AI Providers](Cloud-AI-Providers), [AI and Privacy](AI-and-Privacy).

---

## Keyboard-friendly menus and heading navigation

Both **Move to…** and **Snooze** now follow the same WAI-ARIA menu pattern, so they work from the keyboard the way a native menu does:

| Key | Action |
|---|---|
| Enter / Space / ArrowDown / ArrowUp (on trigger) | Open the menu; focus the first option. |
| ArrowDown / ArrowUp (inside) | Cycle through options. |
| Home / End | Jump to the first or last option. |
| Escape | Close and return focus to the trigger. |
| Tab | Exit the menu. |

In addition, **each mail card's sender is now a heading** (an `<h3>` under the tab's `<h2>`). Screen-reader users can jump between messages with the heading shortcut (`H` or `3` in NVDA and JAWS, VO+Cmd+H in VoiceOver) instead of tabbing through everything.

The Move to… dropdown also now uses the correct dark-theme tokens — on earlier builds it was rendering as a white panel in dark mode.

> Related: [Keyboard Shortcuts](Keyboard-Shortcuts).

---

## Quit Daybook completely (Ctrl+Q)

Closing the window still leaves Daybook running in the tray so notifications and the morning brief keep working. To exit fully (window **and** tray background process):

- **File → Quit Daybook completely** — the keyboard shortcut is **Ctrl + Q**.
- Or right-click the tray icon → **Quit Daybook completely**.

> Related: [System Tray and Notifications](System-Tray-and-Notifications), [Keyboard Shortcuts](Keyboard-Shortcuts).

---

## Default Gemini model updated

Google has retired a number of older Gemini endpoints. New installs now default to `gemini-3.5-flash-lite`. Existing installs keep whatever model you picked.

If a request starts failing with "model not found", open **Settings → AI provider → Show available models** and choose one your API key can actually use.

> Related: [Cloud AI Providers](Cloud-AI-Providers).

---

## Upgrading from 0.5.x

- Download the Windows installer for the latest version from the [Releases page](https://github.com/anubhav9001/Daybook/releases/latest) and run it. Your accounts, settings, saved replies, Done/Snooze state, and the built-in AI model all carry over.
- The first time you open 0.6.x, the inbox will re-sort as the AI's cached verdicts reconcile against the new rules. Messages Daybook thinks are transactional will move from Reply to Info without any action from you.
- If a specific sender is still in the wrong tab after a refresh, open **Move to…** on one of their messages. The choice persists.
- Older **Ignored senders** entries (from 0.5.x) are migrated to **Your per-sender choices** as **Other mail** on first run.

---

## 0.6.1 — Gemini fixes

A point release on top of 0.6.0 to fix Google Gemini for paid-key users whose requests started failing with a misleading "key not valid" message.

### New-format AI Studio keys accepted

Google has rolled out AI Studio keys that start with `AQ.` (previously keys all started with `AIza`). 0.6.0 only recognised the `AIza` prefix, so a valid new-format key was refused by Daybook's local validator **before any request went out** — users saw "This does not look like a Google AI Studio API key". 0.6.1 accepts both:

- Legacy keys: `AIza…`
- Current keys from <https://aistudio.google.com/apikey>: `AQ.…`
- Vertex AI OAuth tokens (`ya29.…`) are still rejected with their own hint — Vertex is a different endpoint Daybook does not call.

### Truthful Gemini error messages

The 0.6.0 Gemini branch tried to classify failures by scanning the error text for substrings like `403` or `not found`. Google's responses sometimes include help URLs that match those substrings, so the wrong message was shown — most notably, legitimate model-not-found or quota errors came through as "the key is rejected".

0.6.1 switches on the real values:

- The underlying `postJson` helper now attaches the HTTP status and Google's own `error.status` (e.g. `PERMISSION_DENIED`, `UNAUTHENTICATED`, `INVALID_ARGUMENT`, `NOT_FOUND`, `RESOURCE_EXHAUSTED`) to the thrown error.
- The Gemini branch reads those values rather than parsing the message text.
- Every message Daybook shows now also appends **`Google said: …`** with Google's own text, so the real cause is never hidden behind our best guess.

### Default Gemini model corrected

0.6.0 defaulted to `gemini-3.5-flash-lite`, which turned out not to be in Google's current lineup — new installs that didn't pick a specific model got a silent 404 on every call. 0.6.1 defaults to **`gemini-3.1-flash-lite`**, the current Flash-Lite in the Gemini 3 family.

If you already picked a model in Settings → AI provider, nothing changes. To change it, open **Settings → AI provider → Show available models** and pick one your API key can use.

---

## 0.6.2

Minor bug fixes and performance improvements. If you use Google Gemini and had trouble with your key in 0.6.1, this release should fix it.

Install over the top of any 0.6.x. Nothing in your settings changes.

---

## 0.6.3

Minor bug fixes and reliability improvements. Fixes a case where Daybook could appear to not open after an update (a leftover background process could hold the single-instance lock and silently refuse new launches), and continues improvements to Google Gemini key handling from 0.6.1 and 0.6.2.

Install over the top of any 0.6.x. Nothing in your settings changes.

---

## 0.6.4

Fixes Google sign-in refresh for connected Google accounts.

**You may need to reconnect your Google account once.** If an upgraded Daybook reports that your Google sign-in needs to be refreshed, click **Disconnect** on the Google account in the sidebar and then **Connect an account → Google**. This is a one-time step; refreshes will stay working afterwards. Microsoft accounts are not affected.

Behind the scenes: `googleClientSecret` is now optional in the publisher config — Daybook sends it when bundled, falls back to PKCE otherwise. The dialog message for a stale refresh token now names the reconnect step explicitly instead of showing a generic "could not refresh" toast.

Install over the top of any 0.6.x.

---

## 0.6.5

Restores the built-in private AI engine.

0.6.1 to 0.6.4 shipped without the on-device llama.cpp engine by accident — the `vendor/` directory holding the binary was absent from the build host for those point releases, so the installer silently excluded it and anyone selecting **Built-in private AI** in Settings → AI provider saw "This Daybook build does not include the built-in AI engine."

0.6.5 bundles the engine again (installer grows by ~90 MB — the engine binaries). The `dist` script now runs `fetch-llama` automatically before packaging, so this specific regression cannot recur.

If you had already picked **Built-in private AI** in Settings, open **Settings → AI provider** and select it again after upgrading. Suggest reply then runs entirely on this computer.

Install over the top of any 0.6.x.
