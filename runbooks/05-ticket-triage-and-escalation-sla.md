# Ticket Triage, Escalation and SLAs

## 1. Log and classify

- Record the requester, contact method, affected service, device, location and description.
- Classify the ticket as an incident (something isn't working as expected) or a service request (a standard request for access, equipment or information).
- Check for duplicate tickets and link related reports to an existing major incident.
- Route suspected security incidents immediately through the security process.

## 2. Set priority

Use impact and urgency together.

| Impact | Meaning |
| --- | --- |
| High | Many users, a whole site or a critical business service |
| Medium | A small team or an important function with limited alternatives |
| Low | One user or a nonessential function |

| Impact | High urgency | Medium urgency | Low urgency |
| --- | --- | --- | --- |
| High | P1 | P2 | P2 |
| Medium | P2 | P3 | P3 |
| Low | P2 | P3 | P4 |

Use the example targets in the [index](../README.md) only when no employer-specific SLA exists.

## 3. Investigate

1. Reproduce or verify the issue with the user.
2. Check known errors, recent changes and knowledge base articles.
3. Apply approved fixes within your permissions.
4. Offer a workaround if it reduces business impact, and record that the underlying issue remains open.

## 4. Escalate

Escalate when the issue is outside your permissions or skills, affects multiple users, involves security, or is approaching an SLA breach.

Include this handover information:

- Ticket number, priority and SLA deadline
- User and device details
- Business impact and number of affected users
- Error messages and start time
- Troubleshooting steps and results
- Relevant logs or screenshots with sensitive data removed
- Current workaround and the next requested action

Tell the user that the ticket has been escalated. Confirm that the receiving team has accepted ownership.

## 5. Track updates

- Update the user at the intervals required by the SLA and whenever there's a meaningful change.
- Raise the priority if impact increases.
- Mark a ticket as waiting for the user only when allowed by policy. Don't assume that this always pauses the SLA.
- Review tickets nearing their response or resolution deadlines before they breach.

## 6. Resolve and close

- Confirm with the user that service is restored, or follow the organization's closure policy if the user doesn't respond.
- Record the cause, resolution and time spent according to local procedures.
- If the same issue has happened before, link the related tickets and suggest a knowledge base article or problem record.

## Ticket note template

```text
Issue:
Impact:
Troubleshooting:
Resolution or escalation:
User confirmation:
Follow-up required:
```

[Back to index](../README.md)
