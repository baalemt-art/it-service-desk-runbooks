# IT Service Desk Runbooks

Tier 1 and Tier 2 reference procedures for common support tickets. These are portfolio examples written for general use. Adapt them to the employer's tools, security policies and approved service levels.

## Runbook index

| Runbook | Use it when |
| --- | --- |
| [01. Windows VPN connectivity](runbooks/01-windows-vpn-connectivity.md) | A Windows user can't connect to VPN or can't reach internal resources after connecting |
| [02. Microsoft 365, Outlook, Teams and MFA](runbooks/02-m365-outlook-teams-mfa.md) | A user has trouble signing in, sending or receiving email, or using Teams |
| [03. Printer and peripheral troubleshooting](runbooks/03-printer-and-peripheral-troubleshooting.md) | A printer, dock, monitor, headset or other peripheral isn't working |
| [04. Workstation onboarding checklist](runbooks/04-workstation-onboarding-checklist.md) | A new employee needs an account and a prepared workstation |
| [05. Ticket triage and escalation SLA](runbooks/05-ticket-triage-and-escalation-sla.md) | A ticket needs prioritization, updates, escalation or closure |

## SLA triage workflow

```mermaid
flowchart TD
    A[New ticket] --> B[Verify user identity and record symptoms]
    B --> C{Security concern?}
    C -->|Yes| D[Escalate immediately to security]
    C -->|No| E[Assess impact and urgency]
    E --> F[Set priority and check SLA]
    F --> G[Tier 1 diagnosis and approved fixes]
    G --> H{Resolved?}
    H -->|Yes| I[Confirm with user and document closure]
    H -->|No| J[Escalate to Tier 2 or specialist]
    J --> K[Update user and track SLA]
    K --> I
```

## Example SLA targets

These times are illustrative only. The employer's contract or ticketing policy always takes priority.

| Priority | Example | First response | Resolution target |
| --- | --- | --- | --- |
| P1 Critical | Whole office offline or critical service unavailable | 15 minutes | 4 hours |
| P2 High | Several users affected or one user completely unable to work | 30 minutes | 8 business hours |
| P3 Medium | One user affected with a workaround available | 4 business hours | 2 business days |
| P4 Low | Standard request or minor issue | 1 business day | 5 business days |

## Handling every ticket

1. Verify the requester's identity using the approved process before changing access or resetting credentials.
2. Record the affected user, device, location, start time, error message and business impact.
3. Check for existing incidents or service outages before starting individual troubleshooting.
4. Get the user's consent before starting a remote session. Never ask the user to share a password or MFA code.
5. Change one thing at a time where practical, and record the result.
6. Confirm the fix with the user, document the resolution and link any related knowledge base article.

These procedures can be used with ticketing systems such as ServiceNow, Zendesk, Freshdesk or Zoho Desk.

## Licence

[MIT](LICENSE)
