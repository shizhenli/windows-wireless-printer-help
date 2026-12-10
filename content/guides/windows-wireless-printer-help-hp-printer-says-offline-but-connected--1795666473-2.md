---
title: "HP Printer Says Offline on Windows 11 Even Though Wi-Fi Is Connected"
description: "HP printer says offline but connected to wifi on Windows 11? Walk through a controlled check of the queue, port, and spooler to restore the correct status."
seo_title: "HP Printer Says Offline but Connected to Wi-Fi: Windows 11 Fix"
seo_description: "HP printer says offline but connected to wifi on Windows 11? Walk through a controlled check of the queue, port, and spooler to restore the correct status."
keywords:
  - "hp printer says offline but connected to wifi"
date: 2026-12-10T09:11:40+08:00
publishDate: 2026-12-10T09:11:40+08:00
draft: false
categories:
  - "Printing"
category_slug: "printing"
---

You are on a Windows 11 PC, the printer is powered on and joined to Wi-Fi, yet the queue still shows it as offline.

## Confirm the queue state before touching anything

Open Settings > Bluetooth & devices > Printers & scanners, select your HP printer, and choose Open print queue. If the status line reads Offline, note whether any jobs are pending. A queue holding a stuck job will keep the offline flag even when the device is reachable, so cancel all pending jobs first and recheck the status line. If it flips to Ready, the queue was the cause; if it stays Offline, continue below.

## Check the port and the spooler

In Printers & scanners, open Printer properties > Ports. The checked port should be a Standard TCP/IP port pointing at the printer's current IP address, not a WSD entry. Compare that address with the printer's own network configuration page. If they differ, the PC is talking to an address the printer no longer holds. Next, open Services (services.msc), find Print Spooler, and restart it. This clears a stalled spooler that keeps reporting the old state.

## Verification test

Print a one-page test from Notepad. Watch the queue window: the job should move from spooling to printing and disappear. If the status returns to Ready and the page prints, the fix held. If the queue still shows offline with no jobs, the remaining suspect is the port address or the printer's sleep behavior.

## Rollback note

If you changed the port address, record the original value first so you can restore it. Restarting the spooler is safe and reversible; no driver reinstall is needed at this stage.

If the status still will not clear after these checks, this is the point to stop guessing about the **hp printer says offline but connected to wifi** condition and get a second look.

![Windows printer queue and port settings beside a printed test page](/images/service-detail-960.webp "Windows printer queue and port check")

[Ask for help](/#consult).
