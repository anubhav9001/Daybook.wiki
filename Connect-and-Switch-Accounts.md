# Connect and Switch Accounts

Daybook works with Google (Gmail / Google Calendar) and Microsoft 365 (Outlook / Microsoft Calendar). Connect as many accounts as you need.

## Connect

1. Choose **File → Connect an account** (or the **Connect email** button on the empty state).
2. Pick **Google** or **Microsoft**.
3. Sign in on the provider's own sign-in page. Daybook never sees your password.
4. Review the permissions and accept.

The permissions requested are listed in full at [Permissions](https://anubhav9001.github.io/Daybook/scopes.html). In short: read and write mail, read and write calendar, read contacts (for autocomplete), and basic profile. Nothing broader.

## Switch

Use the **Account selector** above the inbox to filter mail, today's calendar, and the morning brief to one account.

Select **All connected accounts** to see every account together.

## Disconnect

In the sidebar, choose a connected account and select **Disconnect**. Daybook removes the saved tokens from Windows Credential Manager and purges the local cache for that account.

You can also revoke Daybook's access without uninstalling:

- Google: <https://myaccount.google.com/permissions>
- Microsoft: <https://myaccount.microsoft.com> → Privacy → Apps and services

## Troubleshooting

- **Sign-in loops back to the connect page:** another browser window may be stealing focus. Close any other OAuth prompts and try again.
- **"Reconnect this Google account":** disconnect the Google account in the sidebar and connect it again. This was needed once after version 0.5.0 to allow checking invitees' availability.
- **"Calendar not shared with you":** that person's calendar isn't visible to your account, usually because they're outside your organization. Confirm the time with them directly.

See [Troubleshooting](Troubleshooting) for more.
