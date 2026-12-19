---
title: "Printer Queue Stuck on Windows 11: Clear the Jam and Print Again"
description: "Diagnose a stuck print queue on Windows 11, clear jammed jobs without losing the driver, and verify the spooler prints a test page again."
seo_title: "Printer Queue Stuck on Windows 11: Clear Stalled Jobs Safely"
seo_description: "Diagnose a stuck print queue on Windows 11, clear jammed jobs without losing the driver, and verify the spooler prints a test page again."
keywords:
  - "printer queue stuck"
date: "2026-11-14T20:01:34+08:00"
publishDate: "2026-11-14T20:01:34+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Printing"
category_slug: "printing"
---

A **printer queue stuck** on Windows 11 usually means one job is holding the spooler open — a corrupt spool file, a document waiting on a missing paper size, or a port that no longer answers. The queue then blocks every job behind it, and the printer icon keeps showing "1 document in queue" or "Deleting" forever. The fix is to identify which job is blocking, stop the spooler, remove the spool files, and confirm the port still reaches the printer.

## Quick triage: match the symptom to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Job shows "Deleting" and never clears | Corrupt spool file held open by the spooler | Stop `spoolsv`, delete files in `C:\Windows\System32\spool\PRINTERS` |
| Queue is empty but nothing prints | Port points to an old IP or WSD device | Printer properties > Ports tab, compare with the printer's current IP |
| "Printer is offline" with jobs waiting | Wireless link dropped or printer in sleep | Ping the printer IP, check the Wi-Fi status page |
| Jobs print one at a time, then stall | Driver mismatch or bidirectional support conflict | Driver version in Device Manager, disable bidirectional support |
| Error 0x00000709 or "cannot connect" | Default printer mapping broken after an update | Settings > Bluetooth & devices > Printers & scanners, re-set default |

## Confirm the queue is actually the blocker

Before deleting anything, prove the spooler is the problem rather than the printer or the network.

1. Open **Settings > Bluetooth & devices > Printers & scanners**, select the printer, and choose **Open print queue**. Note whether the job status reads "Spooling," "Deleting," or "Error."
2. Open **Services** (`services.msc`), find **Print Spooler**, and check that it is Running. If it is stopped, the queue will not clear until you start it.
3. Send a single one-page test document. If it sits at "Spooling" for more than a minute, the spool file is not being handed to the port.
4. Check the port: right-click the printer > **Printer properties** > **Ports**. A WSD port or a TCP/IP port pointing at an address the printer no longer uses is the most common cause of a queue that never drains.

You can inspect the spool folder and the event log from an elevated PowerShell window:

```powershell
# List jobs currently sitting in the spool folder
Get-ChildItem "C:\Windows\System32\spool\PRINTERS" |
  Select-Object Name, Length, LastWriteTime

# Show recent spooler errors from the event log
Get-WinEvent -LogName "Microsoft-Windows-PrintService/Admin" -MaxEvents 20 |
  Format-Table TimeCreated, Id, LevelDisplayName, Message -AutoSize

# Confirm the printer's port and current IP
Get-Printer | Select-Object Name, PortName, PrinterStatus, DriverName
```

If the spool folder contains `.SPL` and `.SHD` files that never disappear, the spooler is holding them. If the folder is empty but jobs still show in the queue, the queue view is stale and a spooler restart will refresh it.

## Clear the stuck job safely

1. Open **Services** (`services.msc`), right-click **Print Spooler**, and choose **Stop**. If it will not stop, run `net stop spooler` from an elevated Command Prompt.
2. Open `C:\Windows\System32\spool\PRINTERS` and delete the `.SPL` and `.SHD` files. Do not delete the folder itself.
3. Start the spooler again with **Start** in Services or `net start spooler`.
4. Reopen the print queue. It should now be empty.
5. Print a single test page from **Printer properties > Print Test Page**.

If the job returns immediately after the restart, the source document is the problem. Reprint from a different application, or export the document to PDF and print that. A single corrupt document will re-jam the queue every time it is sent.

## Repair the port and driver if the queue re-jams

A queue that clears but stalls again on the next job points to the port or driver, not the spooler.

- **Port mismatch:** In **Printer properties > Ports**, select the TCP/IP port and choose **Configure Port**. Confirm the IP address matches the printer's current address. If the printer gets a new address from DHCP, reserve it on the router or switch the port to a hostname.
- **WSD port problems:** WSD ports are convenient but fragile on wireless networks. If the queue stalls repeatedly, add a Standard TCP/IP port using the printer's IP and point the driver at it.
- **Driver conflict:** In **Device Manager**, expand **Print queues**, right-click the printer, and check the driver version. If two drivers are installed for the same model, remove the older one and reinstall the current package from the manufacturer.
- **Bidirectional support:** In **Printer properties > Ports**, clear **Enable bidirectional support** if the printer's status reporting is unreliable. This stops the spooler from waiting on a status reply that never arrives.

For printers that drop off the network between jobs, the queue is a symptom rather than the cause. The guide on [fixing a printer that goes offline after printing](/guides/windows-wireless-printer-help-printer-goes-offline-after-printing-1794661236-15/) covers the sleep and power-saving settings that trigger it. If the printer is not visible at all, start with [checking the network path](/guides/windows-wireless-printer-help-wireless-printer-not-found-1794661243-17/) before touching the queue.

## Verification pass condition

A repaired queue meets all of these conditions:

- The print queue window is empty after a spooler restart.
- A test page prints within 30 seconds of being sent.
- The job disappears from the queue once it prints, rather than staying at "Deleting."
- The event log shows no new PrintService errors after the test page.

If the test page prints but the original document still stalls, the queue is fixed and the document is the remaining issue.

## Backup and rollback

Before changing ports or drivers, export the printer configuration so you can restore it:

```powershell
# Back up the current printer configuration
$backup = "C:\Temp\printer-backup"
New-Item -ItemType Directory -Path $backup -Force | Out-Null
Get-Printer | Export-Clixml "$backup\printers.xml"
Get-PrinterPort | Export-Clixml "$backup\ports.xml"
```

To roll back, stop the spooler, delete the new port or driver you added, and re-import the saved configuration with `Import-Clixml`. If you changed the port IP, restoring `ports.xml` returns the original address. Keep the backup until a full print cycle succeeds.

If the queue stalls across multiple printers or after a Windows update, the problem is likely at the spooler or driver-store level rather than one device. The [diagnostic kit](/diagnostic-kit/) walks through the deeper checks, and you can [request a consultation](/#consult) if the queue keeps returning after a clean spooler reset.

![Windows printer queue and port settings beside a printed test page](/images/service-detail-960.webp "Windows printer queue and port check")

## FAQ

### Why does my print queue say "Deleting" and never clear?

The spooler is holding a corrupt `.SPL` file open. Stop the Print Spooler service, delete the files in `C:\Windows\System32\spool\PRINTERS`, and start the service again. The job will disappear.

### Can I clear a stuck queue without restarting the spooler?

Sometimes. Cancel the job from the queue window and wait 30 seconds. If it stays at "Deleting," the spooler must be restarted — there is no reliable way to release a locked spool file while the service is running.

### Why does the queue jam again after I clear it?

The port is pointing at an address the printer no longer uses, or the document itself is corrupt. Check the port IP in **Printer properties > Ports** and reprint from a different application to isolate the cause.

### Does clearing the queue delete my printer settings?

No. Deleting spool files removes pending jobs only. The printer, port, and driver configuration stay intact. Exporting the configuration first is still a sensible precaution before changing ports or drivers.
