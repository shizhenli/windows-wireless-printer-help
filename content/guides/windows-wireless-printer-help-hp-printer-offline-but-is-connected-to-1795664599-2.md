---
title: "HP Printer Offline but Connected to Wi-Fi: Clear the Windows 11 Offline Flag"
description: "Windows 11 shows your HP printer offline even though it's on Wi-Fi. Follow these targeted checks to clear the offline flag and restore printing."
seo_title: "HP Printer Offline but Connected to Wi-Fi: Clear the Windows 11 Offline Flag"
seo_description: "Windows 11 shows your HP printer offline even though it's on Wi-Fi. Follow these targeted checks to clear the offline flag and restore printing."
keywords:
  - "hp printer offline but is connected to wifi"
date: 2026-11-29T11:12:38+08:00
publishDate: 2026-11-29T11:12:38+08:00
draft: false
categories:
  - "Printing"
category_slug: "printing"
---

You're on Windows 11, your HP printer is powered on and joined to Wi-Fi, yet the queue still says offline. That mismatch usually means Windows is holding a stale status rather than the printer being unreachable.

## Confirm the printer's actual network state
On the printer panel, print a network configuration page and note the IP address. On your PC, open Settings > Bluetooth & devices > Printers & scanners, select the HP printer, and choose Printer properties > Ports. If the port is a WSD entry, switch it to a Standard TCP/IP port using the IP from the configuration page. If the IP differs from the port's address, the offline flag is expected: Windows is pointing at an old address.

## Clear the stale offline flag
Open Settings > Bluetooth & devices > Printers & scanners > Print queue, then Printer > Use Printer Offline. If it is checked, uncheck it. Next, restart the Print Spooler: press Win+R, type services.msc, find Print Spooler, and choose Restart. This clears the cached state that often causes an **hp printer offline but is connected to wifi** display.

## Verification test
Print a Windows test page from Printer properties > General > Print Test Page. Success means the job leaves the queue and the status changes to Ready. If it stays offline, note the exact error and port type before changing anything else.

## Rollback note
If the TCP/IP port change makes things worse, return to the previous port in Printer properties > Ports and restart the spooler again.

If the status persists after these checks, [ask for help](/#consult) with your port type and printer IP so the diagnosis can continue without guesswork.

![Windows printer queue and port settings beside a printed test page](/images/service-detail-960.webp "Windows printer queue and port check")
