# Printer and Peripheral Troubleshooting

## Printers

### Initial checks

1. Ask which printer is affected, whether other users can print and what error appears on the printer or computer.
2. Check power, paper, toner, display messages and paper jams. Follow the manufacturer's instructions before opening the device.
3. Confirm the user selected the correct printer and that the queue isn't paused or offline.
4. Print a test page from the printer itself to separate a hardware problem from a computer or network problem.

### Network and Windows checks

```powershell
Get-Printer
Get-PrintJob -PrinterName 'Example Printer'
Test-NetConnection printer.example.test -Port 9100
Get-Service -Name Spooler
```

Port 9100 is common for network printing, but some printers use IPP on 631 or a print server. Use the port configured for that printer.

1. If the printer doesn't respond, check its network cable or Wi-Fi connection and compare its IP address with the configured print port.
2. Cancel only the affected user's stuck jobs, unless other users have agreed or the queue is being cleared during approved maintenance.
3. With appropriate permission, restart the Print Spooler. Restarting it on a shared print server affects other users.
4. Remove and re-add the printer using the approved driver or deployment method if the queue remains broken.
5. On macOS, check System Settings, then Printers & Scanners, and re-add the printer if necessary.

Restarting the local Print Spooler requires an elevated PowerShell session:

```powershell
Restart-Service -Name Spooler
```

## Docks, monitors and USB devices

1. Check power adapters and reseat cables at both ends.
2. Confirm the monitor is on the correct input.
3. Connect the peripheral directly to the computer to determine whether the dock is involved.
4. Try a known-good cable or port.
5. In Windows, use Display settings or `Windows + P` to detect and arrange displays. On macOS, check Displays settings.
6. Check Device Manager on Windows or System Information on macOS for device errors.
7. Install approved driver or firmware updates only when appropriate and authorized.

## Headsets, keyboards, mice and mobile devices

- Check batteries, wireless pairing and physical mute switches.
- Select the correct audio input and output device.
- Test with another device if one is available.
- For mobile devices, confirm the user is connected to the approved network and that the device is enrolled and compliant if the organization uses Intune.

## Escalation

Escalate hardware faults, repeated print server failures or issues affecting several users. Include the device asset tag, model, connection type, error messages and tests performed. Don't replace equipment or discard a device without updating the inventory record.

## Closure

Print a test page or have the user test the peripheral. Record the result and any replacement equipment.

[Back to index](../README.md)
