---
title: "HP Printer Offline on Windows 11? Check the Wi-Fi Connection Before You Reset"
description: "Your HP printer shows offline in Windows 11 even though it's on Wi-Fi. Follow these steps to check the connection and restore printing."
seo_title: "HP Printer Offline on Windows 11? Check the Wi-Fi Connection Before You Reset"
seo_description: "Your HP printer shows offline in Windows 11 even though it's on Wi-Fi. Follow these steps to check the connection and restore printing."
keywords:
  - "hp printer offline but connected to wifi mac"
date: 2026-12-12T11:23:30+08:00
publishDate: 2026-12-12T11:23:30+08:00
draft: false
categories:
  - "Printing"
category_slug: "printing"
---

You're on Windows 11, your HP printer is powered on and connected to Wi-Fi, but the print queue still says offline—and you haven't yet run a controlled diagnosis. Let's fix that specific offline status.

![Windows printer queue and port settings beside a printed test page](/images/service-detail-960.webp "Windows printer queue and port check")

## Check the Printer's Network Status

On the printer's control panel, print a network configuration page. Look for the IP address and connection status. If the IP address starts with 169.254, the printer didn't get a valid address from your router—reconnect it to Wi-Fi. If the IP is valid (e.g., 192.168.x.x), note it; you'll need it next.

## Verify Windows Sees the Same Printer

On your PC, open Settings > Bluetooth & devices > Printers & scanners. Click your HP printer, then Printer properties > Ports. The checked port should match the printer's IP address. If it shows a WSD port or a different IP, that mismatch causes the offline flag. Select the correct TCP/IP port or add one using the IP you noted.

## Clear the Stale Queue

Open the print queue, cancel all pending jobs, and restart the Print Spooler service (services.msc). This clears the offline state without resetting the printer.

## Verification Test

Print a test page from Printer properties. If it prints, the offline status is resolved. If it still shows offline, the port or driver may need a refresh—this is where an **hp printer offline but connected to wifi mac** diagnosis gets tricky, so don't reset the printer yet.

## Rollback Note

If changes don't help, revert the port selection to its original setting and restart the spooler. For guided help, [ask for help](/#consult).
