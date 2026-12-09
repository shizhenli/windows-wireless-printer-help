---
title: "HP Printer Says Offline but Is Connected to Wi-Fi: Fix the Windows 11 Offline Status"
description: "Fix the Windows 11 offline status when your HP printer is powered on and connected to Wi-Fi. Follow these targeted checks to restore the expected online state."
seo_title: "HP Printer Offline on Windows 11 Despite Wi-Fi Connection"
seo_description: "Fix the Windows 11 offline status when your HP printer is powered on and connected to Wi-Fi. Follow these targeted checks to restore the expected online state."
keywords:
  - "hp printer says offline but is connected to wifi"
date: 2026-12-09T09:16:07+08:00
publishDate: 2026-12-09T09:16:07+08:00
draft: false
categories:
  - "Printing"
category_slug: "printing"
---

Your HP printer shows as offline in Windows 11 even though it is powered on and connected to Wi-Fi, leaving you stuck at the offline status before any diagnosis. Let's walk through a controlled check to see if Windows is simply holding a stale queue state.

![Windows printer queue and port settings beside a printed test page](/images/service-detail-960.webp "Windows printer queue and port check")

## Check the Queue and Printer Status

Open Settings > Bluetooth & devices > Printers & scanners, select your HP printer, and click Open print queue. If the queue window shows "Offline" but the printer's Wi-Fi light is solid, the issue is likely a stale status flag. Close the queue window completely, then reopen it. If the status changes to "Ready," the queue was stuck; try printing a test page. If it still says offline, proceed.

## Restart the Print Spooler

Press Windows + R, type services.msc, and press Enter. Find Print Spooler, right-click it, and choose Restart. Wait for the service to stop and start again. Reopen the print queue. If the offline label disappears, the spooler had cached the wrong state. If it returns, the driver or port may need attention.

## Verify with a Test Print

After restarting the spooler, print a Windows test page from Printer properties > General > Print Test Page. A successful print confirms the queue is live. If the test page fails and the queue still shows offline, the connection path is not being recognized by Windows even though the printer is on Wi-Fi. This is where a targeted diagnosis of the port or driver is needed; if you want a technician to review the setup, [ask for help](/#consult).

## Rollback Note

If you changed any printer settings during these steps, note them so you can revert. Restarting the spooler is safe, but avoid deleting the printer or reinstalling drivers until the queue state is confirmed. If the **hp printer says offline but is connected to wifi** after these checks, stop and gather the queue status before making further changes.
