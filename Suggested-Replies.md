# Suggested Replies, Tone, and Saved Replies

Daybook can draft a reply for any message. **It never sends mail for you** — the draft always lands in your mail account for review.

## Draft a reply

1. Open a message or point at it in **Needs a reply**.
2. Choose **Suggest reply**. The reply window opens with an editable draft.
3. Adjust the draft directly, or shape it:
   - **Tone** — e.g. Neutral / Warm / Brief / Formal
   - **Length** — Short / Medium / Long
   - **Language** — any language your model supports
4. Choose **Analyze again** to rewrite with the new choices.
5. **Save** to create a draft in your mail account. Review and send from Daybook or your mail client.

## "Reply ready"

Daybook prepares replies in the background for the newest messages that need one, so a draft is often ready the moment you open the message. Messages show **"Reply ready"** when a draft has been prepared.

- With the **built-in private AI**, this is on by default — the model runs on your computer at low priority.
- With a **cloud AI provider** (new in 0.6.0), background prep is **off by default**. Turn it on in **Settings → Inbox and notifications → Also prepare replies in the background with the selected cloud AI provider**. A daily cap (**Cloud background drafts per day**) keeps token use predictable.

Cached drafts are keyed on provider and model, so switching models invalidates them.

## Meeting notes feed the reply

Added in 0.6.0. When the thread you're drafting a reply to touches on an upcoming meeting, the AI sees that meeting's **agenda** (the organiser's description) and its **location** from your calendar. This lets suggestions refer to what the invite actually said. It works for Google Calendar and Microsoft 365 / Outlook calendars, and is only sent to the AI when you ask for a reply.

## Watching it being written

By default the reply appears all at once when it is ready, with a quiet progress bar. To watch it stream as it's written, turn on **Settings → Inbox and notifications → Show the reply while it is being written**. Screen readers are not interrupted by this.

## Saved replies

For text you reuse often (acknowledgements, out-of-office responses, standard answers):

1. **Settings → Saved replies** — add a title and the body.
2. In the reply window, insert a saved reply with one click.

Saved replies are stored on your computer and never sent anywhere.

## What the AI sees

- The conversation you asked about and your recent sent messages for context.
- With the built-in private AI: nothing leaves your computer.
- With a cloud provider: Daybook sends the selected context to that provider only when you ask for a suggestion and have consented to that provider.

See [AI and Privacy](AI-and-Privacy) for the full data flow.
