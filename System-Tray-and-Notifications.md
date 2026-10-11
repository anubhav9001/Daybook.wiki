# System Tray and Notifications

Daybook keeps running in the Windows **system tray** after you close the window, so it can refresh and notify you.

## What happens when you close the window

- The window hides.
- Daybook stays in the tray and refreshes **every five minutes**.
- To stop the tray behaviour, turn it off in **Settings → Your day**.

## Quit Daybook completely

To exit fully — window **and** tray background process — use any of:

- **File → Quit Daybook completely**
- Keyboard shortcut **Ctrl + Q** (new in 0.6.0)
- Right-click the tray icon → **Quit Daybook completely**

## Notifications

Daybook sends Windows notifications for:

- **Meeting responses** on meetings Daybook created.
- **Snoozed emails** that come back.
- **New email from priority senders** (see [Priority Senders](Priority-Senders)).

## What notifications say

Notifications **never show message content**. They tell you only:

- How many priority emails arrived (not from whom, not the subject).
- That a meeting response came in (not the content).

Nothing private shows on a locked screen.

## Enable Windows notifications

If notifications don't appear:

1. Keep Daybook running in the system tray (**Settings → Your day**).
2. Open **Windows Settings → System → Notifications**.
3. Confirm **Daybook** is allowed to send notifications.
