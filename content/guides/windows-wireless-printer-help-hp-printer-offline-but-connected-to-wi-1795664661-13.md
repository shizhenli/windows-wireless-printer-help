---
title: "HP Printer Offline but Connected to Wi-Fi: Clear the Offline Flag on Windows 11"
description: "Fix an HP printer that shows offline in Windows 11 despite being powered on and connected to Wi-Fi. Step-by-step checks for the offline flag, queue state, and driver status."
seo_title: "HP Printer Offline but Connected to Wi-Fi: Windows 11 Fix"
seo_description: "Fix an HP printer that shows offline in Windows 11 despite being powered on and connected to Wi-Fi. Step-by-step checks for the offline flag, queue state, and driver status."
keywords:
  - "hp printer offline but connected to wifi"
date: 2026-12-04T11:15:26+08:00
publishDate: 2026-12-04T11:15:26+08:00
draft: false
categories:
  - "Printing"
category_slug: "printing"
---

You are on Windows 11, your HP printer is powered on and linked to Wi-Fi, yet the print queue still shows it as offline. This is the **hp printer offline but connected to wifi** flag that Windows sets when it cannot confirm the printer's readiness, even though the network link looks fine.

## Check the printer's actual network state

On the printer's control panel, open the wireless or network settings and print the network configuration page. Confirm the status says Connected and note the IP address. If the IP is blank or the status is Disconnected, the printer has dropped off Wi-Fi and Windows is correctly reporting it offline. Reconnect the printer to the same network as the PC before continuing.

## Confirm Windows sees the same device

On the PC, open Settings > Bluetooth & devices > Printers & scanners, select your HP printer, and open Printer properties > Ports. The checked port should match the printer's current IP address. If the port points to an old address or a WSD entry, Windows is talking to a stale endpoint and will keep the offline flag. Note the original port selection before changing anything so you can revert it.

## Clear the offline flag

Open the print queue, click Printer, and uncheck Use Printer Offline if it is ticked. Then restart the Print Spooler service: press Windows+R, type services.msc, find Print Spooler, and choose Restart. This forces Windows to re-evaluate the printer's state.

## Verification test

Print a Windows test page from Printer properties > General. If it prints and the queue status changes to Ready, the flag is cleared. If it still shows offline, the port or driver binding is wrong and needs a controlled diagnosis rather than repeated resets.

![Windows printer queue and port settings beside a printed test page](/images/service-detail-960.webp "Windows printer queue and port check")

[Ask for help](/#consult) before removing the device.

## Rollback note

If a port change makes things worse, return to the original port selection noted earlier and restart the spooler again.
