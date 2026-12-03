---
title: "Printer Goes Offline After Printing? Fix Windows 11 Offline Status"
description: "Your wireless printer goes offline after printing on Windows 11. Follow these steps to diagnose the queue state and restore the online status."
seo_title: "Printer Goes Offline After Printing? Fix Windows 11 Offline Status"
seo_description: "Your wireless printer goes offline after printing on Windows 11. Follow these steps to diagnose the queue state and restore the online status."
keywords:
  - "printer goes offline after printing"
date: 2026-12-01T11:15:02+08:00
publishDate: 2026-12-01T11:15:02+08:00
draft: false
categories:
  - "Printing"
category_slug: "printing"
---

Your Windows 11 PC shows the wireless printer as offline in the queue even though the printer is powered on and was just printing.

## Check the queue state first
Open Settings > Bluetooth & devices > Printers & scanners, select your printer, and click Open print queue. If the status says Offline, look at the document list: a stuck job from the last print often holds the queue in an offline state. Cancel all documents and wait ten seconds. If the status changes to Ready, the queue was the cause. If it stays Offline, continue below.

## Verify the printer's network connection
On the printer's control panel, print a network configuration page and confirm the IP address matches what Windows shows under Printer properties > Ports. A mismatch means Windows is sending jobs to an old address. Add a new Standard TCP/IP port using the current IP, then set it as the default. This is the most common reason a **printer goes offline after printing** on a wireless network.

## Restart the print spooler
Press Windows + R, type services.msc, and press Enter. Right-click Print Spooler and choose Restart. Reopen the queue and check the status. If it returns to Ready, print a one-page test document.

## Verification test
Print the Windows test page from Printer properties > General. Watch the queue: it should show Printing, then disappear. If the printer stays online for two consecutive jobs, the fix held.

## Rollback note
If the new TCP/IP port causes errors, return to Printer properties > Ports, select the previous port, and click Apply. This restores the earlier configuration without removing the printer.

If the offline status returns after each print, the driver or router may need review.

![Windows printer queue and port settings beside a printed test page](/images/service-detail-960.webp "Windows printer queue and port check")

[Ask for help](/#consult) before making further changes.
