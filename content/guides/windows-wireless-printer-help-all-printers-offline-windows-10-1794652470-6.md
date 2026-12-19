---
title: "All Printers Offline in Windows 10: Diagnose the Queue State First"
description: "Diagnose why every printer shows offline in Windows 10 by checking the spooler, queue status, and ports, then repair safely and verify with a test page."
seo_title: "All Printers Offline Windows 10: Fix the Queue Status"
seo_description: "Diagnose why every printer shows offline in Windows 10 by checking the spooler, queue status, and ports, then repair safely and verify with a test page."
keywords:
  - "all printers offline windows 10"
date: "2026-11-15T19:20:55+08:00"
publishDate: "2026-11-15T19:20:55+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Printing"
category_slug: "printing"
---

When **all printers offline windows 10** appears at once, the problem is rarely the printers themselves. A single printer going offline usually points to that device or its connection; every printer going offline at the same time points to something shared, and the most common root cause is the Print Spooler service stopping or the queue status being forced offline by a stale port or a pending job. Diagnose the shared layer first, before touching drivers or resetting hardware.

## Quick triage: match the signal to the layer

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Every printer shows Offline, including USB and network queues | Print Spooler service stopped or crashed | `Get-Service Spooler` in an elevated PowerShell window |
| Printers show Offline but jobs sit in the queue | Stuck job holding the queue in an error state | Open the queue and look for a job in Error or Deleting state |
| Only network printers are offline; USB printer works | WSD or TCP/IP port resolution failure | Port settings in Printer Properties > Ports |
| Offline status returns after each reboot | Spooler recovery settings or a failing print driver | Event Viewer > Applications and Services Logs > Microsoft > Windows > PrintService |
| Printers show Offline and the network icon is missing | Network profile or DNS resolution on the PC | `ipconfig /all` and `ping` the printer hostname |

## Confirm the shared layer before changing anything

Open an elevated PowerShell window (Start, type PowerShell, right-click, Run as administrator) and check the spooler and queue state. This is read-only and safe to run on a production machine.

```powershell
Get-Service Spooler | Select-Object Name, Status, StartType
Get-Printer | Select-Object Name, PrinterStatus, PortName, DriverName
Get-PrintJob -PrinterName "*" | Select-Object PrinterName, ID, JobStatus, DocumentName
```

If `Status` is `Stopped`, that alone explains every offline label. If the service is running but `PrinterStatus` reads `Offline` for all entries, the queue state is being set by the port or by a pending job. If `Get-PrintJob` returns jobs stuck in `Error` or `Deleting`, clear them before anything else.

For a deeper look, open Event Viewer and navigate to Applications and Services Logs > Microsoft > Windows > PrintService > Operational. Filter for the last 24 hours and look for Event ID 372 (spooler terminated unexpectedly) or port-related warnings. A repeating 372 means the spooler is crashing, not merely stopping, and a driver is usually responsible.

You can also confirm the port layer from the command line:

```powershell
Get-PrinterPort | Select-Object Name, Description, PrinterHostAddress, PortNumber
Test-NetConnection -ComputerName 192.168.1.50 -Port 9100
```

Replace the address with your printer's actual IP. A failed TCP test on port 9100 (or 515 for LPR) means the PC cannot reach the device, and the offline label is accurate rather than cosmetic.

## Reproduce the fault deliberately

Before repairing, reproduce the symptom so you can verify the fix later. Note the exact time, then:

1. Open Settings > Devices > Printers & scanners and confirm every queue reads Offline.
2. Send a one-page test print from Notepad to one queue.
3. Watch whether the job appears in the queue and stalls, or never appears at all.
4. Check Event Viewer at the timestamp you noted.

A job that never appears suggests the spooler is not accepting work. A job that appears and stalls suggests a port or device reachability problem. This distinction determines which repair path you take.

## Safe repair sequence

Work through these in order and stop when printing resumes. Each step is reversible.

**1. Restart the Print Spooler.** In Services (services.msc), right-click Print Spooler and choose Restart. If it will not start, check the Dependencies tab and confirm RPC and HTTP are running.

**2. Clear stuck jobs.** Stop the spooler, delete the contents of `C:\Windows\System32\spool\PRINTERS`, then start the spooler. Do not delete the folder itself. This is the standard fix for a queue held in an error state, and it is covered in more depth in [Printer Queue Stuck on Windows 11: Clear It and Get Printing Again](/guides/windows-wireless-printer-help-printer-queue-stuck-1794646021-1/).

**3. Reset the offline flag.** In Settings > Devices > Printers & scanners, select each queue, open it, and click Open print queue. If the menu offers Use Printer Offline, toggle it off. In older Control Panel views, right-click the printer and clear Use Printer Offline.

**4. Check the port.** In Printer Properties > Ports, confirm the queue points to the correct TCP/IP port or WSD port. If the printer's IP changed, update the port address rather than recreating the queue.

**5. Reinstall the driver only if the spooler keeps crashing.** Remove the queue, then re-add it. Keep the old driver package available so you can roll back.

If the offline status returns after printing, the sequence in [Printer Goes Offline After Printing: Fix Windows 11 Offline Status](/guides/windows-wireless-printer-help-printer-goes-offline-after-printing-1794661236-15/) covers the post-job behavior specifically.

## Verification pass condition

The repair is complete only when all of the following are true:

- `Get-Service Spooler` reports `Running` with `StartType` set to `Automatic`.
- `Get-Printer` shows no queue with `PrinterStatus` of `Offline`.
- A test page prints from at least one network queue and one USB queue, if both exist.
- No new Event ID 372 entries appear in the PrintService log after the test print.
- The offline label does not return after a reboot.

If any condition fails, return to the triage table rather than repeating the same repair.

## Backup and rollback

Before changing ports or drivers, export the current configuration:

```powershell
$backup = "C:\PrintBackup"
New-Item -ItemType Directory -Path $backup -Force | Out-Null
Get-Printer | Export-Clixml "$backup\printers.xml"
Get-PrinterPort | Export-Clixml "$backup\ports.xml"
Get-PrinterDriver | Export-Clixml "$backup\drivers.xml"
```

To roll back, remove the changed queue and re-add it using the exported port and driver names. If a driver update caused the spooler crash, use Device Manager to roll back the driver, or reinstall the previous package from the manufacturer's download page. Keep the `C:\PrintBackup` folder until the machine has printed reliably for a full working day.

## When the shared layer is healthy but printers stay offline

If the spooler runs, the ports resolve, and the queues still read Offline, the problem is likely outside the print stack: a network profile set to Public, a firewall rule blocking WSD discovery, or a router isolating wireless clients. Confirm the PC and printer are on the same subnet and that client isolation is off. For environments with multiple subnets, print servers, or managed policies, the checks in the [diagnostic kit](/diagnostic-kit/) cover the wider path. If you have already worked through this guide and the status persists, you can [request a consultation](/#consult) with the details from your Event Viewer log.

![Windows printer queue and port settings beside a printed test page](/images/service-detail-960.webp "Windows printer queue and port check")

## FAQ

### Why do all printers show offline at once in Windows 10?

Because the offline label is applied by the shared print stack, not by each device. A stopped Print Spooler, a stuck job, or a failed port resolution marks every queue offline simultaneously. Check the spooler service first.

### Does clearing the spool folder delete my printers?

No. Deleting the contents of `C:\Windows\System32\spool\PRINTERS` removes pending jobs only. Printer queues, ports, and drivers remain registered and reappear when the spooler restarts.

### Why does the offline status come back after a reboot?

A recurring offline status after reboot usually means the spooler is crashing on startup, often due to a faulty driver, or that the spooler's recovery settings are not set to restart automatically. Check Event ID 372 in the PrintService log.

### Can a network change make every printer offline?

Yes. If the PC moves to a different subnet, switches to a Public network profile, or loses DNS resolution for printer hostnames, network queues will show offline even though the spooler is healthy. Verify with `Test-NetConnection` before changing print settings.
