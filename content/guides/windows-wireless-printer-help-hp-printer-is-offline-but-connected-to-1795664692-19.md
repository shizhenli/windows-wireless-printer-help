---
title: "HP Printer Offline on Windows 11: Clear the Offline Flag When Wi-Fi Is Connected"
description: "Your HP printer shows offline in Windows 11 even though it's on Wi-Fi. Follow these targeted checks to clear the offline flag and print again."
seo_title: "HP Printer Offline on Windows 11: Clear the Offline Flag When Wi-Fi Is Connected"
seo_description: "Your HP printer shows offline in Windows 11 even though it's on Wi-Fi. Follow these targeted checks to clear the offline flag and print again."
keywords:
  - "hp printer is offline but connected to wifi"
date: 2026-12-07T11:15:00+08:00
publishDate: 2026-12-07T11:15:00+08:00
draft: false
categories:
  - "Printing"
category_slug: "printing"
---

You see the printer queue say offline while the printer is powered on and connected to Wi-Fi. This is a common Windows 11 status issue, not necessarily a printer failure. The goal is to make Windows mark the printer online again.

![Windows printer queue and port settings beside a printed test page](/images/service-detail-960.webp "Windows printer queue and port check")

## Check the Printer's Actual Network State
On the printer control panel, print a network configuration page. Look for the IP address and connection status. If the IP is valid and status is Connected, the printer is on the network. If the IP is 0.0.0.0 or status is Disconnected, fix Wi-Fi first—this guide assumes a valid connection.

## Verify Windows Sees the Same Printer
On your PC, open Settings > Bluetooth & devices > Printers & scanners. Select your HP printer and open Print queue. In the queue window, click Printer > Use Printer Offline to toggle it off if checked. Then click Printer > Set as Default Printer. Close the queue.

## Restart the Print Spooler
Press Windows + R, type services.msc, and press Enter. Find Print Spooler, right-click, and choose Restart. If it is stopped, choose Start. This clears stale queue states that keep the offline flag.

## Confirm the Port Matches the Printer IP
In Printers & scanners, open your printer's properties, go to the Ports tab, and check the selected port. If it is a WSD port, switch to a Standard TCP/IP port using the printer's current IP. Apply and close.

## Verification Test
Print a Windows test page from Printer properties > General > Print Test Page. If it prints, the offline flag is cleared. If it still shows offline, restart the printer and PC once, then repeat the spooler restart.

## Rollback Note
If switching ports causes new errors, return to the previous port selection and restart the spooler again. For persistent cases where the **hp printer is offline but connected to wifi**, [ask for help](/#consult) before changing more settings.
