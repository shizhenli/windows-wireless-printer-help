---
title: "HP Printer Shows Offline on Windows 10 Wi-Fi: Clear the Stale Status"
description: "Your HP printer is on Wi-Fi but Windows 10 marks it offline. Follow these steps to clear the stale status and print again."
seo_title: "HP Printer Connected to Wi-Fi but Offline on Windows 10: Fix It"
seo_description: "Your HP printer is on Wi-Fi but Windows 10 marks it offline. Follow these steps to clear the stale status and print again."
keywords:
  - "hp printer connected to wifi but offline windows 10"
date: 2026-12-11T11:14:08+08:00
publishDate: 2026-12-11T11:14:08+08:00
draft: false
categories:
  - "Printing"
category_slug: "printing"
---

You see your HP printer powered on and connected to Wi-Fi, yet Windows 10 marks it offline in the queue.

## Check the Printer's Actual Network State

On the printer's control panel, print a network configuration report. Look for the IP address and connection status. If the IP is 0.0.0.0 or the status says disconnected, the printer dropped off Wi-Fi. Reconnect it to the 2.4 GHz band if your router splits bands. If the IP is valid, note it and move on.

## Verify Windows Is Using the Right Port

Open Settings > Devices > Printers & scanners. Select your HP printer, then Manage > Printer properties > Ports. The checked port should be a Standard TCP/IP port matching the printer's IP. If it points to a WSD port or an old IP, create a new TCP/IP port with the current address, apply it, and clear the queue. This is the most common cause of an **hp printer connected to wifi but offline windows 10** status.

## Clear the Stale Offline Flag

In the same Printer properties window, open the Advanced tab. Uncheck "Use printer offline" if it is checked. Then open the print queue, cancel any stuck jobs, and restart the Print Spooler service from Services.msc. Wait ten seconds, start it again, and reopen the queue.

## Verification Test

Print a Windows test page from Printer properties > General > Print Test Page. If it prints, the status should change to Ready. If the queue still says offline, restart both the printer and the PC once, then retry.

## Rollback Note

If the new TCP/IP port does not work, switch the port back to the previous selection and note the error. That tells you whether the issue is the port or the printer's network stack.

![Windows printer queue and port settings beside a printed test page](/images/service-detail-960.webp "Windows printer queue and port check")

If the status persists, [ask for help](/#consult) with your port details and network report.
