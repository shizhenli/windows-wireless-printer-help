---
title: "Windows Marks the Printer Offline: Fix the Status Before You Reset"
description: "Your HP printer shows offline in Windows 11 even though it's on Wi-Fi. Follow these steps to diagnose the queue state and restore the online status."
seo_title: "My HP Printer Is Offline but Connected to WiFi: Windows 11 Fix"
seo_description: "Your HP printer shows offline in Windows 11 even though it's on Wi-Fi. Follow these steps to diagnose the queue state and restore the online status."
keywords:
  - "my hp printer is offline but connected to wifi"
date: 2026-12-09T11:15:03+08:00
publishDate: 2026-12-09T11:15:03+08:00
draft: false
categories:
  - "Printing"
category_slug: "printing"
---

You're on Windows 11, your HP printer is powered on and connected to Wi-Fi, but the queue still shows it as offline. Before you reset anything, let's confirm what Windows actually sees.

## Check the Printer's Real Connection

Open Settings > Bluetooth & devices > Printers & scanners, select your HP printer, and click Open print queue. In the queue window, look at the status line. If it says "Offline," click Printer in the menu bar and see whether "Use Printer Offline" is checked. If it is, uncheck it. That single toggle often explains why **my hp printer is offline but connected to wifi** despite the printer being powered on.

## Verify the Port and IP

In the same queue, click Printer > Properties > Ports. Note which port is checked. If it's a WSD port, Windows may have lost the device's address. Switch to a Standard TCP/IP port that matches the printer's current IP (print a network config page from the printer's control panel to confirm it). Apply the change and close the queue.

## Restart the Print Spooler

Press Windows + R, type services.msc, and find Print Spooler. Right-click and restart it. This clears a stuck queue state without deleting your pending jobs.

## Verification Test

Print a Windows test page from Printer > Properties > Print Test Page. If it prints, the offline status is cleared. If it still shows offline, note the exact error and port name before changing anything else.

## Rollback Note

If switching ports doesn't help, return to the original port setting and restart the spooler again. That restores your previous configuration so you can try a different fix safely.

![Windows printer queue and port settings beside a printed test page](/images/service-detail-960.webp "Windows printer queue and port check")

If the status persists after these checks, [ask for help](/#consult) with your port name and queue status ready.
