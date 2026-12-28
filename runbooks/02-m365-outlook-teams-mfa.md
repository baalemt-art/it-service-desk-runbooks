# Microsoft 365, Outlook, Teams and MFA

## Before starting

Verify the user's identity through the approved process. Check Microsoft 365 service health for an incident affecting Exchange Online, Teams or Entra ID. Ask whether the issue affects web access, desktop apps, mobile apps or all of them.

If the user reports unexpected MFA prompts, suspicious forwarding rules or possible account compromise, stop routine troubleshooting and escalate to security immediately.

## Sign-in and MFA

1. Confirm the user is signing in with the correct work account.
2. Check that the account is enabled and has the required licence.
3. Review recent sign-in events in Entra ID if you have permission. Record the error code and correlation ID if available.
4. Check the device's internet connection and time settings.
5. Try a private browser window to distinguish a browser session problem from an account problem.
6. If the user has a new or lost phone, follow the approved MFA reset process. Require identity verification and the appropriate approval.
7. Have the user register their authentication method again and test sign-in.

Never request a password, approve an MFA prompt for a user, or disable MFA as a workaround.

## Outlook and Exchange Online

1. Sign in to Outlook on the web with the user present. If webmail also fails, check the account, licence, mailbox and service health.
2. Check whether classic Outlook is offline or disconnected.
3. Check mailbox storage and quota.
4. For missing messages, check Junk Email, quarantine, inbox rules and forwarding settings.
5. For sending failures, record the non-delivery report and check recipient addresses and attachment size.
6. Restart Outlook and install approved updates.
7. For classic Outlook, test Safe Mode with `outlook.exe /safe` to check for add-in problems. New Outlook doesn't use the same Safe Mode process.
8. If only the local profile is affected, create a new Outlook profile after confirming that mailbox data is stored on the server and preserving any local-only data.

## Teams

1. Test Teams on the web to see whether the problem is limited to the desktop app.
2. Confirm the user is in the correct account and organization.
3. For audio or video issues, select the correct microphone, speaker and camera in Teams settings.
4. Check Windows or macOS privacy permissions for microphone and camera.
5. Fully quit and reopen Teams, then install updates.
6. If the desktop app still fails, follow Microsoft's current cache reset instructions for the installed Teams version. Get approval before clearing app data because the user may need to sign in again.

## Escalation

Escalate if multiple users are affected, the mailbox or licence needs administrator changes beyond your permissions, or the issue persists after local troubleshooting. Include timestamps, error codes, affected platforms and the tests already completed.

## Closure

Have the user repeat the original task, such as sending and receiving a test email or joining a test call. Document the resolution without recording credentials or private message content.

[Back to index](../README.md)
