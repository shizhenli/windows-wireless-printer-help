---
title: "HP Printer Connected to Wi-Fi but Says Offline: Diagnose the Windows 11 Queue State"
description: "Fix an HP wireless printer that shows offline in Windows 11 even though it's powered on and connected to Wi-Fi. Diagnose the queue state before resetting anything."
seo_title: "HP Printer Connected to Wi-Fi but Says Offline: Fix Windows 11 Queue State"
seo_description: "Fix an HP wireless printer that shows offline in Windows 11 even though it's powered on and connected to Wi-Fi. Diagnose the queue state before resetting anything."
keywords:
  - "hp printer connected to wifi but says offline"
date: 2026-12-12T09:23:48+08:00
publishDate: 2026-12-12T09:23:48+08:00
draft: false
categories:
  - "Printing"
category_slug: "printing"
---

You're on Windows 11, your HP printer is powered on and joined to Wi-Fi, yet the print queue displays it as offline. This guide isolates that exact queue-state failure before you reset the printer.

## Check the queue state first

Open Settings > Bluetooth & devices > Printers & scanners, select your HP printer, then choose Open print queue. If the queue window shows "Use Printer Offline" with a checkmark, click it once to clear the checkmark. That single toggle often restores the expected outcome: Windows marks the printer offline only when this flag is set, so clearing it should return the printer to Ready.

## Verify the port and spooler

In the queue window, open Printer > Properties > Ports. Confirm the checked port matches your HP printer's current connection, typically a WSD or TCP/IP entry. A stale port keeps the offline flag alive even when Wi-Fi is fine. Next, open Services (services.msc), find Print Spooler, and restart it. If the queue still shows offline, remove the printer and re-add it via Add device using its current Wi-Fi address.

## Verification test

Print a one-page test document. If it prints, the queue state is healthy. If the queue still reads offline, note the exact port name and any error code shown; that detail tells support where the break is.

## Rollback note

If clearing the offline checkmark or changing the port makes things worse, reopen the queue and re-check "Use Printer Offline," then restart the spooler to return to your starting state. This keeps your original configuration recoverable.

![Windows printer queue and port settings beside a printed test page](/images/service-detail-960.webp "Windows printer queue and port check")

If the queue still reports offline after these checks, [ask for help](/#consult) with your port name and queue screenshot. For the broader symptom, see our note on an **hp printer connected to wifi but says offline**.
