# Inbox, Done, and Snooze

Daybook sorts your inbox into **four tabs** so you can tell at a glance what is yours to answer, what you are waiting on, what is for your information, and what is low-value noise. The four-tab layout arrived in [0.6.0](Whats-New-in-0.6.0).

## Needs a reply

Personal 1-to-1 mail where a real person is waiting for your answer.

- With the **built-in private AI** set up (see [Built-in Private AI](Built-in-Private-AI)), Daybook reads the sender, subject, and preview of new messages on this computer and sorts them here. Each message shows **"Private AI"** with the reason it was flagged.
- Without the AI, Daybook falls back to quick rules.
- Mail with bulk headers (`List-Unsubscribe`, `List-Id`, `Precedence`) or a `no-reply` / `security@` / `billing@` sender is **never** placed here — it goes to **Info** or **Other** by rule, without an AI call.

## Waiting on others

Conversations where you sent the last message and nobody has replied after the number of days chosen in Settings. See [Waiting on Others](Waiting-on-Others).

## Info

Transactional notes you want to see but not reply to: receipts, invoices, 2-factor codes, security alerts, subscription changes, shipping notifications, order confirmations.

- Added in 0.6.0 so **Needs a reply** can stay about actual replies.
- Daybook recognises these by mail headers, sender patterns, and the AI's judgement.

## Other mail

Newsletters, marketing, bulk mail, and anything auto-categorised as low-value.

- Also where you go to **undo a Done or Snooze** you no longer want.

## Move to… — teach Daybook about a sender

If a message is in the wrong tab, choose **Move to…** on it:

- **Needs a reply** — treat as personal from now on.
- **Info** — treat as transactional. Won't show up under Needs a reply even if the AI thinks it should.
- **Other mail** — treat as low-value.

The choice is **per sender**, applies to every message from that sender from now on, and persists across restarts. Review and change your choices in **Settings → Your per-sender choices**.

The menu works from the keyboard: Enter / Space / ArrowDown / ArrowUp to open, Up and Down to cycle, Home and End to jump to ends, Escape to close.

## Done

Choose **Done** when you have handled a message. It leaves the **Needs a reply** list immediately.

- **Done only changes Daybook's view.** Nothing in your mail account is changed, archived, or deleted.
- Undo from **Other mail**.

## Snooze

Choose **Snooze** to hide a message until later:

- **Later today**
- **Tomorrow morning**
- **Next week**

When the time comes, Daybook brings the message back into **Needs a reply** and notifies you (if notifications are enabled). Undo from **Other mail**.

Like **Done**, **Snooze** only changes Daybook's view.
