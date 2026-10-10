# Troubleshooting

Common issues and fixes. If none of these help, [open an issue](https://github.com/anubhav9001/Daybook/issues/new/choose).

## Accounts

### Invitees show "Reconnect this Google account"
Disconnect the Google account in the sidebar and connect it again. This refreshes the OAuth scopes needed to check invitees' availability (needed once after version 0.5.0).

### "Calendar not shared with you"
That person's calendar is not visible to your account, usually because they are outside your organization. Confirm the time with them directly, or send a tentative invite and let them respond.

### Sign-in opens a browser but nothing happens
Close any other browser tabs showing OAuth consent screens, make sure your default browser is set in Windows, then try again from **File → Connect an account**.

## Notifications

### No notifications
1. Keep Daybook running in the system tray (**Settings → Your day**).
2. **Windows Settings → System → Notifications** — allow notifications for **Daybook**.
3. Check that your [Priority Senders](Priority-Senders) list is populated.

## Inbox

### A message is in the wrong tab
Choose **Done** or **Snooze**, or open it from **Other mail** and choose **Suggest reply** to pull it into **Needs a reply**.

### Waiting on others looks incomplete
- It covers the **last 30 days** only.
- For **Outlook**, it counts replies that arrive in your **Inbox** only. Replies filed elsewhere are not detected.

## AI

### First reply suggestion is slow
Expected — the model loads on first use. Later suggestions are much faster. Keep the model warm by setting **Settings → Built-in private AI → Free memory → After 30 minutes**. See [Getting the Fastest Replies](Fastest-Replies).

### Cloud AI returns an error
- Check your API key is still valid at the provider's dashboard.
- Check you haven't hit the free-tier limit (varies by provider).
- Switch to a lighter model via **Show available models**.

## App

### Daybook will not close
Right-click the tray icon and choose **Quit Daybook**. The window close button only hides the window by default.

### Where are the logs?
**Help → About → Open error log**. Logs contain no email addresses, no passwords, and no message bodies — they are safe to attach to a bug report.

## Reporting a bug

Open an issue using the [bug report template](https://github.com/anubhav9001/Daybook/issues/new?template=bug_report.yml). Include:

- Daybook version (shown in **Help → About**)
- Windows version
- Steps to reproduce
- The relevant portion of the error log
