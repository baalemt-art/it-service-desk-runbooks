# Workstation Onboarding Checklist

Use this checklist for a new or returning employee. Record completion in the onboarding ticket. Don't record passwords in the ticket.

## Before the start date

- [ ] Confirm the approved request, start date, manager, role and work location.
- [ ] Confirm which applications, shared folders, printers and groups are required.
- [ ] Create the user in Active Directory or Entra ID, following the organization's identity process.
- [ ] Assign only the access approved for the role.
- [ ] Assign the required Microsoft 365 licence.
- [ ] Allocate a laptop or desktop and record its asset tag and serial number.
- [ ] Prepare the device using the approved image or Intune enrollment process.

## Workstation setup

- [ ] Install the current approved Windows or macOS updates.
- [ ] Name the device according to the organization's naming standard.
- [ ] Join the device to the domain or Entra ID as required.
- [ ] Confirm device encryption is enabled and the recovery key is escrowed according to policy.
- [ ] Confirm Microsoft Defender or the organization's approved endpoint protection is active.
- [ ] Install approved applications, including Microsoft 365 apps and the VPN client.
- [ ] Apply Group Policy or device management policies and check for errors.
- [ ] Give the employee a standard user account unless administrator access is separately approved.
- [ ] Test wired or Wi-Fi connectivity, DNS and printing.
- [ ] Test the dock, monitor, keyboard, mouse and headset if supplied.

## Handover

- [ ] Verify the employee's identity.
- [ ] Deliver the temporary password through an approved secure channel.
- [ ] Have the employee change the password and register MFA themselves.
- [ ] Test sign-in, Outlook, Teams, OneDrive or SharePoint access, VPN and required shared folders.
- [ ] Show the employee how to contact the service desk.
- [ ] Update the asset inventory with the assigned user and equipment.
- [ ] Record user confirmation and close the ticket.

## Useful Windows commands

```powershell
hostname
whoami
gpupdate /force
gpresult /r
dsregcmd /status
Get-ComputerInfo | Select-Object CsName, WindowsProductName, WindowsVersion, OsBuildNumber
```

## If something is missing

Keep the ticket open or create a linked request for the missing item. Tell the employee and their manager what is outstanding and who owns the next step.

[Back to index](../README.md)
