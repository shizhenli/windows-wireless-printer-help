---
title: "Windows 11 Printer Offline: Check the Queue, Connection, and Port"
description: "Trace a Windows 11 printer offline status through the queue, network path, and WSD port, with safe repair steps, a verification test, and rollback."
seo_title: "Windows 11 Printer Offline: Queue, Connection, and WSD Port Checks"
seo_description: "Trace a Windows 11 printer offline status through the queue, network path, and WSD port, with safe repair steps, a verification test, and rollback."
keywords:
  - "windows 11 printer offline"
date: "2026-11-13"
publishDate: "2026-11-13"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Printing"
category_slug: "printing"
---

A printer showing **windows 11 printer offline** is usually not a hardware failure. In most cases the spooler has marked the queue offline because the port it prints through stopped answering, and the queue state has not been refreshed since. The job is to confirm which of those two things happened before you touch drivers or reset the printer.

## Quick triage: match the signal to the first check

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Status says Offline, jobs sit at "Error - Printing" | Stale queue state after a failed job | Open the queue and clear stuck jobs before anything else |
| Printer is visible on the network but Windows shows Offline | WSD port lost the device endpoint | Compare the port in Printer Properties with the printer's current IP |
| Offline only after the printer sleeps or the PC reboots | Port monitor not re-resolving the device | Check port configuration and the printer's sleep settings |
| Offline on one PC, printing fine from a phone | Local spooler or driver state, not the printer | Restart the Print Spooler service on the affected PC |
| Queue is empty and status is still Offline | Windows is reporting the port, not a job | Test the port with a direct TCP connection |

## Confirm the queue state before changing anything

Open Settings > Bluetooth & devices > Printers & scanners, select the printer, and choose Open print queue. A queue that contains old jobs in an error state will keep the printer flagged offline even when the connection is healthy. Clear those jobs first, then close and reopen the queue to see whether the status changes.

If the queue is empty and the status still reads Offline, the problem is the port, not the spool. That distinction matters because clearing jobs is harmless, while deleting and re-adding a printer discards your port settings and preferences.

You can also read the queue state from a terminal. Open PowerShell as administrator:

```powershell
Get-Printer | Select-Object Name, PortName, PrinterStatus, DriverName
Get-PrintJob -PrinterName "Your Printer Name"
```

`PrinterStatus` returning `Offline` with no jobs listed points at the port. `PrinterStatus` returning `Normal` while the UI shows Offline usually means the window you are looking at is stale; close it and reopen.

## Check the connection and the port

### Verify the printer is actually reachable

Find the printer's current IP address from its control panel or its web page, then test it from the PC:

```powershell
ping 192.168.1.50
Test-NetConnection -ComputerName 192.168.1.50 -Port 9100
```

A failed ping means the printer is on a different network, has changed address, or is asleep in a way that drops its network interface. A successful ping with a failed port 9100 test means the printer is reachable but not accepting raw print data, which is common on models that only expose IPP or WSD.

### Inspect the port Windows is using

In Settings > Bluetooth & devices > Printers & scanners, select the printer, open Printer properties, and go to the Ports tab. Note the checked port and its type:

- **Standard TCP/IP Port** with an IP address: the address must match the printer's current IP. If it does not, the queue will report Offline indefinitely.
- **WSD Port**: these entries look like `WSD-` followed by a long identifier. WSD ports depend on device discovery and are the most common source of a queue that flips offline after sleep or a router restart.
- **USB00x**: a local port. If a WSD or TCP/IP port is checked instead, the queue is pointing at the network while the printer is cabled.

If the checked port is WSD and the printer has a stable IP, switching the queue to a Standard TCP/IP Port is the most reliable repair. If you would rather keep WSD, see the sleep-mode behavior covered in [Brother Printer Goes Offline in Sleep Mode: Fix Windows 11 Offline Status](/guides/windows-wireless-printer-help-brother-printer-goes-offline-in-sleep--1794652459-3/) and [HP Printer Offline but Connected to Wi-Fi: Fix the Windows 11 Offline Status](/guides/windows-wireless-printer-help-hp-printer-offline-but-connected-to-wi-1794652451-2/), which describe the same port re-resolution problem on those models.

### Check the spooler and its logs

A stalled spooler will hold a queue offline regardless of the port. Restart it from an elevated PowerShell prompt:

```powershell
Restart-Service -Name Spooler -Force
Get-Service -Name Spooler
```

The service should report `Running`. If it stops again within a minute, a corrupt job or a failing print processor is the likely cause. Check Event Viewer under Applications and Services Logs > Microsoft > Windows > PrintService > Operational for the failing job ID and the port name recorded with it.

Spool files live in `C:\Windows\System32\spool\PRINTERS`. Files left there after a crash can block new jobs; stop the spooler, move the contents to a backup folder, and start the spooler again.

## Safe repair sequence

Work through these in order and stop as soon as printing works. Each step is reversible.

1. **Clear the queue.** Cancel all jobs, then restart the Print Spooler service.
2. **Correct the port address.** In Printer properties > Ports > Configure Port, update the IP if the printer has moved. If the port is WSD, add a Standard TCP/IP Port using the printer's current IP and select it.
3. **Re-select the port.** Untick the old port, tick the corrected one, and apply. Do not delete the printer at this stage.
4. **Print a test page** from Printer properties > General. This bypasses the application and tests the port directly.
5. **Only if steps 1-4 fail**, remove the printer and add it again, choosing the TCP/IP port you created rather than the discovered WSD entry.

### Verification pass condition

Print a test page and confirm three things: the job leaves the queue within a few seconds, the page comes out of the printer, and the status in Settings reads Ready rather than Offline. Then print one document from a real application. If the test page succeeds but the application job fails, the port is fine and the problem is the driver or the application's print settings.

### Backup and rollback

Before editing ports, record the existing configuration so you can restore it:

```powershell
Get-Printer -Name "Your Printer Name" | Export-Clixml C:\temp\printer-backup.xml
Get-PrinterPort | Export-Clixml C:\temp\ports-backup.xml
```

To roll back, delete any port you added, re-tick the original port in Printer properties > Ports, and restart the spooler. If you removed and re-added the printer, the exported XML records the original port name and driver so you can rebuild the queue with the same settings. Keep the backup until you have printed successfully from at least two applications.

## When the queue clears but the printer stays offline

If jobs clear, the port answers, and the status still reads Offline, the remaining causes are driver-level. A driver that was installed for a different model, or a queue created by a vendor utility that overrides the port, will report offline while the network path is healthy. Check the driver name in `Get-Printer` against the model on the printer's label. If they differ, see [Wireless Printer Not Found on Windows 11: Check Driver Availability First](/guides/windows-wireless-printer-help-printer-driver-unavailable-windows-1794661247-18/) for the driver replacement sequence.

For environments with multiple printers, shared queues, or a print server, the variables multiply quickly. The [diagnostic kit](/diagnostic-kit/) covers port and spooler collection across several machines, and you can [request help with a specific setup](/#consult) if the checks above do not isolate the fault.

![Windows printer queue and port settings beside a printed test page](/images/service-detail-960.webp "Windows printer queue and port check")

## FAQ

### Why does my printer show offline when it is connected to Wi-Fi?

Because Windows reports the state of the port, not the state of the printer. A WSD port can lose its device endpoint after the printer sleeps or the router reassigns addresses, and the queue keeps the offline flag until the port is refreshed or replaced. Confirm with a ping, then switch the queue to a Standard TCP/IP Port using the printer's current IP.

### Should I delete the printer and add it again first?

No. Deleting the queue discards the port configuration and preferences, and Windows will often rediscover the printer through the same WSD path that failed. Clear the queue, restart the spooler, and correct the port first. Re-adding is the last step, not the first.

### How do I know whether the problem is the queue or the port?

Run `Get-Printer` and `Get-PrintJob` in PowerShell. If jobs are listed in an error state, the queue is the problem. If the queue is empty and `PrinterStatus` reads Offline, the port is the problem. A test page printed from Printer properties confirms which fix worked.

### Does restarting the Print Spooler fix an offline printer permanently?

It fixes the current session. If the printer goes offline again after sleep or a reboot, the underlying cause is the port type or the printer's power settings, and the spooler restart will only mask it until the next sleep cycle. Address the port configuration to stop the recurrence.
