---
title: "HP Printer Offline but Connected to Wi-Fi on Mac: Fix the Windows 11 Offline Status"
description: "Fix the HP printer offline but connected to Wi-Fi Mac issue on Windows 11. Diagnose the queue state and restore printing without resetting your network."
seo_title: "HP Printer Offline but Connected to Wi-Fi Mac: Windows 11 Fix"
seo_description: "Fix the HP printer offline but connected to Wi-Fi Mac issue on Windows 11. Diagnose the queue state and restore printing without resetting your network."
keywords:
  - "hp printer offline but connected to wifi mac"
date: 2026-11-29T09:12:32+08:00
publishDate: 2026-11-29T09:12:32+08:00
draft: false
categories:
  - "Printing"
category_slug: "printing"
---

Your Windows 11 PC shows the HP printer as offline even though it's powered on and connected to Wi-Fi, and you're stuck at the Windows marks the printer offline step before a controlled diagnosis is completed.

## Check the Printer's Actual Network Status

On the printer's control panel, print a network configuration report. Look for the IP address and status. If it shows "Connected" with a valid IP, the printer is on the network. If the IP is 0.0.0.0 or blank, the printer lost its connection—reconnect it to Wi-Fi first. This is common with the **hp printer offline but connected to wifi mac** scenario, where the Mac sees it but Windows doesn't.

## Verify the Windows Queue and Port

On your Windows 11 PC, open Settings > Bluetooth & devices > Printers & scanners. Select your HP printer and click Open print queue. If the queue shows "Offline," click Printer > Use Printer Offline to toggle it off. Then check the port: right-click the printer > Printer properties > Ports. Ensure the checked port matches the printer's IP address (Standard TCP/IP Port). If it points to a WSD port, switch to the TCP/IP port. This forces Windows to communicate directly.

## Verification Test

Print a test page from the queue (Printer > Print Test Page). If it prints, the offline status is cleared. If it still shows offline, restart the Print Spooler service: open Services, find Print Spooler, right-click and restart. Then retry the test page.

## Rollback Note

If switching ports or restarting the spooler causes new errors, revert to the previous port selection and restart your PC. For persistent issues,

![Windows printer queue and port settings beside a printed test page](/images/service-detail-960.webp "Windows printer queue and port check")

[Ask for help](/#consult) before making further changes.
