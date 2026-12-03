---
title: "HP Printer Says Offline but Connected to Wi-Fi: Diagnose the Windows 11 Status"
description: "Fix the Windows 11 offline status for an HP printer that is powered on and connected to Wi-Fi. Diagnose the queue state and restore printing."
seo_title: "HP Printer Says Offline but Connected to Wi-Fi: Diagnose the Windows 11 Status"
seo_description: "Fix the Windows 11 offline status for an HP printer that is powered on and connected to Wi-Fi. Diagnose the queue state and restore printing."
keywords:
  - "hp printer says its offline but it's connected to wifi"
date: 2026-11-30T09:14:41+08:00
publishDate: 2026-11-30T09:14:41+08:00
draft: false
categories:
  - "Printing"
category_slug: "printing"
---

You see the printer marked offline in Windows 11 even though it is powered on and connected to Wi-Fi, and you are stuck at the offline step before a controlled diagnosis is completed.

## Check the queue and port

Open Settings > Bluetooth & devices > Printers & scanners, select your HP printer, and choose Open print queue. If the queue shows the printer offline, click Printer in the menu bar and make sure Use Printer Offline is unchecked. Next, go to Printer > Properties > Ports. The checked port should be a Standard TCP/IP port with your printer's current IP address, not a WSD port. If the IP is wrong, add a new Standard TCP/IP port with the correct address and select it. This is the most common reason an **hp printer says its offline but it's connected to wifi**.

## Restart the print spooler

Press Windows + R, type services.msc, and press Enter. Find Print Spooler, right-click it, and choose Restart. Then return to the queue and try printing a test page. If the status changes to Ready, the queue was stale.

## Verification test

Print a Windows test page from Printer > Properties > Print Test Page. If it prints, open a document and print it to confirm the queue is healthy. If the status still shows offline, note the exact port name and any error code before changing more settings.

## Rollback note

If you added a new port, you can revert by selecting the original port in the Ports tab. If you restarted the spooler, no rollback is needed. For persistent offline status after these checks, [ask for help](/#consult) before resetting the printer.

![Windows printer queue and port settings beside a printed test page](/images/service-detail-960.webp "Windows printer queue and port check")
