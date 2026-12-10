---
title: "My HP Printer Is Connected to Wi-Fi but Says Offline on Windows 11: Fix the Stale Offline Flag"
description: "Your HP printer shows offline on Windows 11 even though it's on Wi-Fi. Follow these steps to clear the stale offline flag and restore printing."
seo_title: "HP Printer Connected to Wi-Fi but Offline on Windows 11? Fix It"
seo_description: "Your HP printer shows offline on Windows 11 even though it's on Wi-Fi. Follow these steps to clear the stale offline flag and restore printing."
keywords:
  - "my hp printer is connected to wifi but says offline"
date: 2026-12-10T11:09:05+08:00
publishDate: 2026-12-10T11:09:05+08:00
draft: false
categories:
  - "Printing"
category_slug: "printing"
---

You're on Windows 11, your HP printer is powered on and connected to Wi-Fi, yet the queue says it's offline—and you're stuck before running a proper diagnosis.

## Check the Printer's Actual Network Status

On the printer's control panel, print a network configuration page. Look for the IP address and connection status. If the IP address is blank or shows 0.0.0.0, the printer isn't truly on Wi-Fi—reconnect it using the Wireless Setup Wizard. If it shows a valid IP (e.g., 192.168.1.50), note it; you'll need it shortly.

## Confirm Windows Sees the Same Printer

On your PC, open Settings > Bluetooth & devices > Printers & scanners. Select your HP printer and click Open print queue. In the queue window, click Printer > Properties > Ports. Check which port is selected. If it's a WSD port or a stale TCP/IP port with a different IP, that mismatch causes the offline flag. Add a new Standard TCP/IP port using the printer's current IP, then assign it to the printer.

## Clear the Offline Flag

In the print queue, click Printer and uncheck Use Printer Offline if it's checked. Then restart the Print Spooler service: press Win+R, type services.msc, find Print Spooler, and click Restart. This forces Windows to re-detect the printer's state.

## Verification Test

Print a Windows test page from Printer > Properties > Print Test Page. If it prints, the offline status is resolved. If it still shows offline, the port or driver is still mismatched.

## Rollback Note

If the new TCP/IP port doesn't work, return to Ports and reselect the original port, then restart the spooler again. This restores your previous configuration before trying a driver reinstall.

If **my hp printer is connected to wifi but says offline** persists after these checks, the driver may be binding to an old device instance.

![Windows printer queue and port settings beside a printed test page](/images/service-detail-960.webp "Windows printer queue and port check")

[Ask for help](/#consult) to diagnose the port and driver binding safely.
