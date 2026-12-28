# Windows VPN Connectivity

## Symptoms

The user can't connect to the VPN, the VPN disconnects repeatedly, or the VPN connects but internal sites, shared drives or applications don't work.

## Initial questions

- When did the problem start, and what exact error appears?
- Is the user on home Wi-Fi, a mobile hotspot or another network?
- Does the internet work without the VPN?
- Are other users affected?
- Did the user recently change their password, install updates or replace their device?

## Tier 1 checks

1. Verify the user's identity. Check the account for lockout, expiry or disabled status in Active Directory or Entra ID.
2. Check monitoring and existing tickets for a VPN gateway, firewall or internet outage.
3. Ask the user to disconnect the VPN and confirm that normal internet access works. If it doesn't, troubleshoot the local connection first.
4. Confirm the date, time and time zone are correct.
5. Restart the approved VPN client. If needed, restart Windows after the user saves their work.
6. Check that the VPN profile points to the approved gateway and that the user has completed MFA.

## Diagnostic commands

Run these in Command Prompt or PowerShell. Replace example names with the organization's actual values.

```text
ipconfig /all
ping <local-default-gateway>
nslookup internal.example.test
Test-NetConnection vpn.example.test -Port 443
tracert internal.example.test
route print
```

- An address starting with 169.254 usually means the computer didn't receive a DHCP lease.
- Some networks block ping, so a failed ping alone doesn't prove an outage.
- Test only the VPN port documented for that service. Not every VPN uses TCP 443.
- If an internal resource works by IP address but not by name, investigate DNS.
- A home network using the same subnet as the office can cause routing conflicts.

## Common fixes

| Finding | Action |
| --- | --- |
| Stale DNS cache | Run `ipconfig /flushdns` and retry |
| Expired password or locked account | Follow the approved account recovery process |
| VPN connects but internal DNS fails | Compare DNS servers and routes with a working device |
| Outdated VPN client | Update through the approved software deployment process |
| Damaged VPN profile | Recreate the profile using approved configuration instructions |

Avoid resetting the entire Windows network stack as a first step. It can remove settings and requires a restart.

## Escalation

Escalate to Tier 2 or the network team if several users are affected, the gateway is unreachable, certificates fail, or approved fixes don't resolve the issue. Include the error message, timestamps, VPN client version, network type and diagnostic results. Remove sensitive information from screenshots.

## Closure

Ask the user to connect to the VPN and open the resource they originally couldn't access. Record the cause and resolution in the ticket.

[Back to index](../README.md)
