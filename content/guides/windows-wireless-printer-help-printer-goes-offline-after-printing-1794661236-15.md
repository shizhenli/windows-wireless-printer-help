---
title: "Printer Goes Offline After Printing: Fix Windows 11 Offline Status"
description: "Diagnose why Windows 11 marks your printer offline right after a job finishes, then repair the port, spooler, and power settings with a rollback plan."
seo_title: "Printer Goes Offline After Printing? Windows 11 Status Fix"
seo_description: "Diagnose why Windows 11 marks your printer offline right after a job finishes, then repair the port, spooler, and power settings with a rollback plan."
keywords:
  - "printer goes offline after printing"
date: "2026-11-18T10:45:07+08:00"
publishDate: "2026-11-18T10:45:07+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Printing"
category_slug: "printing"
---

A printer that prints fine and then flips to Offline within seconds is usually not broken. The most common cause is the Windows print spooler losing its connection to the port after the job completes, often because the printer dropped into sleep, the WSD or TCP/IP port timed out, or the spooler was set to clear finished jobs and never re-polled the device. When the **printer goes offline after printing**, the queue and the port state are where you should look first, not the printer's ink or paper.

## Quick triage: match the signal to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Prints one page, then shows Offline within 10–60 seconds | Printer sleep mode or port timeout after job completion | Printer sleep timer and port configuration in Print Management |
| Offline only after the PC wakes from sleep or hibernate | USB selective suspend or Wi-Fi adapter power saving | Device Manager power settings for the printer and network adapter |
| Offline status clears by itself after a minute or two | Spooler re-polling delay on a WSD port | Port monitor type and printer status polling interval |
| Queue shows the job as "Printed" but the printer stays Offline | Stale job in the spool folder blocking the next poll | `C:\Windows\System32\spool\PRINTERS` contents |
| Offline after printing from one app only | App-level driver or rendering path, not the port | Print a test page from Settings to compare |
| Offline on every device on the network | Printer's own network stack or DHCP lease change | Printer's IP address and the router's client list |

## Reproduce the fault before changing anything

You need a repeatable trigger. Print a single-page test document, then watch the printer's status in Settings > Bluetooth & devices > Printers & scanners for two minutes. Note the exact moment it changes to Offline and whether the printer's own display or status light also changes. If the printer panel still says Ready while Windows says Offline, the fault is on the Windows side.

Collect the port and spooler state while the fault is visible. Open an elevated Command Prompt or PowerShell and run:

```powershell
# Port and driver details for every installed printer
Get-Printer | Select-Object Name, PortName, DriverName, PrinterStatus | Format-Table -AutoSize

# Full configuration for one printer, including port and sharing
Get-Printer -Name "Your Printer Name" | Format-List *

# Recent spooler and port errors from the last 24 hours
Get-WinEvent -FilterHashtable @{LogName='System'; StartTime=(Get-Date).AddHours(-24)} |
  Where-Object { $_.ProviderName -match 'Print|Spooler|WSD' } |
  Select-Object TimeCreated, ProviderName, Id, Message | Format-List
```

Also check the spool folder for leftover jobs:

```cmd
dir /a "C:\Windows\System32\spool\PRINTERS"
```

If files remain there after the job reports complete, the spooler is not clearing them, and the next status poll can fail. Compare the port type from `Get-Printer` against what the printer actually uses. A WSD port (`WSD-` prefix) behaves differently from a standard TCP/IP port (`IP_` prefix) and from a USB port (`USB001`). WSD ports are the usual suspect when the status flips offline right after a job, because the port monitor relies on a discovery handshake that many printers stop answering once they enter a low-power state.

## Repair steps in order of risk

Work through these one at a time and re-test after each. Do not apply several changes at once, or you will not know which one fixed it.

1. **Extend or disable printer sleep.** On the printer's own control panel, set the sleep or auto-off timer to the longest value available, or disable it. This alone resolves many post-print offline states on inkjet and laser models that power down their network interface aggressively.
2. **Switch the port from WSD to a standard TCP/IP port.** In Print Management (`printmanagement.msc`) or Printer Properties > Ports, note the printer's current IP address, then add a Standard TCP/IP Port pointing to that address. Assign it to the printer and clear the "SNMP Status Enabled" checkbox if the printer does not answer SNMP queries reliably. A fixed IP port polls the device directly instead of waiting on discovery.
3. **Reserve the printer's IP address.** In your router's DHCP settings, bind the printer's MAC address to its current IP. If the lease changes, every port configuration pointing at the old address will fail, and the printer will appear offline after the next job.
4. **Stop the spooler from clearing jobs prematurely.** In Printer Properties > Advanced, leave "Keep printed documents" unchecked, but confirm that "Print directly to the printer" is off unless you have a specific reason. Then restart the spooler:

```cmd
net stop spooler
net start spooler
```

5. **Disable USB selective suspend** if the printer is connected by cable. In Device Manager, expand Universal Serial Bus controllers, open each USB Root Hub, and clear "Allow the computer to turn off this device to save power" on the Power Management tab. Do the same for the printer entry under Print queues.
6. **Turn off Wi-Fi adapter power saving** for wireless printers. In Device Manager under Network adapters, open the wireless adapter's Power Management tab and clear the same checkbox.

If the printer is an HP model and the offline state appears only after the first job, the HP Smart and driver stack often needs the port and status polling settings checked together; see [HP Printer Offline but Connected to Wi-Fi: Fix the Windows 11 Offline Status](/guides/windows-wireless-printer-help-hp-printer-offline-but-connected-to-wi-1794652451-2/) for the HP-specific sequence. For Brother models that drop off after idling, the sleep-mode behavior is documented in [Brother Printer Goes Offline in Sleep Mode: Fix Windows 11 Offline Status](/guides/windows-wireless-printer-help-brother-printer-goes-offline-in-sleep--1794652459-3/).

## Verification pass condition

After each repair, run this check and treat it as the pass condition: print a single-page test document, then leave the printer idle for five minutes and print a second page without touching the printer. The fix is confirmed only if both jobs complete, the status in Settings stays Ready or Idle throughout, and `Get-Printer` reports `PrinterStatus` as `Normal` after the second job. If the status flips to Offline again, revert the last change and move to the next step.

## Backup and rollback

Before editing ports or drivers, export the current configuration so you can restore it:

```powershell
# Save printer configuration and port list
Get-Printer | Export-Clixml -Path "$env:USERPROFILE\Desktop\printers-backup.xml"
Get-PrinterPort | Export-Clixml -Path "$env:USERPROFILE\Desktop\printer-ports-backup.xml"
```

To roll back, remove any port you added in Print Management, reassign the original port to the printer, and restart the spooler with `net stop spooler` followed by `net start spooler`. If you changed driver settings, use Device Manager > Print queues > your printer > Properties > Driver > Update Driver > Browse to roll back to the previous driver. Keep the exported XML files until you have printed successfully for a full day.

![Windows printer queue and port settings beside a printed test page](/images/service-detail-960.webp "Windows printer queue and port check")

## When the fault is broader than one printer

If every printer on the machine goes offline after printing, or the queue state is inconsistent across devices, the problem is likely the spooler service, a group policy, or a corrupted port monitor rather than the printer. Start with [Windows Marks the Printer Offline: Diagnose the Queue State First](/guides/windows-wireless-printer-help-all-printers-offline-windows-10-1794652470-6/) and confirm the queue is not stuck before touching ports. For environments with multiple subnets, print servers, or managed devices, the [diagnostic kit](/diagnostic-kit/) collects the port, spooler, and event log data in one pass. If you have already worked through the steps above and the printer still drops offline after each job, you can [request a consultation](/#consult) with the collected logs.

## FAQ

### Why does my printer go offline right after a job finishes?

The spooler finishes the job and then polls the printer for status. If the printer has entered sleep mode or stopped answering the port monitor, that poll fails and Windows marks it Offline. Extending the printer's sleep timer and switching from a WSD port to a fixed TCP/IP port addresses most cases.

### Does clearing the print queue fix the offline status permanently?

No. Clearing the queue removes the immediate symptom, but if leftover files in `C:\Windows\System32\spool\PRINTERS` keep reappearing, the underlying port or spooler problem remains. Clear the queue, then fix the port configuration so the next job does not recreate the same state.

### Should I reset the printer to factory defaults?

Only after you have ruled out the Windows side. A factory reset wipes the printer's network settings and any static IP you configured, which can make the offline state worse. Check the port type, IP reservation, and sleep settings first.

### Why does the printer stay online on my phone but go offline on Windows 11?

Phones typically print through a cloud or direct connection that does not depend on the Windows port monitor. Windows relies on the spooler's status poll, so a printer that answers cloud requests but not SNMP or WSD discovery will look offline only on the PC. A standard TCP/IP port with SNMP status disabled usually resolves the difference.
