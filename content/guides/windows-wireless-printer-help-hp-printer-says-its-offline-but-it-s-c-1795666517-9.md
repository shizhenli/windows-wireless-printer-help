---
title: "HP Printer Offline on Wi-Fi: Fix Windows 11 Status Without Resetting"
description: "Windows 11 marks your HP printer offline even though it's on Wi-Fi. Follow these targeted checks to clear the offline status and restore printing."
seo_title: "HP Printer Offline on Wi-Fi: Fix Windows 11 Status Without Resetting"
seo_description: "Windows 11 marks your HP printer offline even though it's on Wi-Fi. Follow these targeted checks to clear the offline status and restore printing."
keywords:
  - "hp printer says its offline but it's connected to wifi"
date: 2026-12-13T11:15:01+08:00
publishDate: 2026-12-13T11:15:01+08:00
draft: false
categories:
  - "Printing"
category_slug: "printing"
---

Your HP printer is powered on and connected to Wi-Fi, but Windows 11 still shows it as offline in the print queue. This usually means Windows has lost its direct communication path to the printer, not that the printer itself is broken.

![Windows printer queue and port settings beside a printed test page](/images/service-detail-960.webp "Windows printer queue and port check")

## Check the Printer's IP Address and Windows Port

First, confirm the printer's current IP address. On the printer's control panel, print a network configuration page or navigate to the wireless settings to view the IP. Then, on your Windows 11 PC, open Settings > Bluetooth & devices > Printers & scanners, select your HP printer, and click Printer properties. Go to the Ports tab. If the checked port is a WSD port or an old IP address, Windows may be trying to reach the printer at a stale address. Note the current IP from the printer and compare it to the port list. If they differ, create a new Standard TCP/IP port using the correct IP, assign it, and apply. This often resolves the **hp printer says its offline but it's connected to wifi** mismatch without a full reset.

## Restart the Print Spooler

Press Windows + R, type services.msc, and press Enter. Locate Print Spooler, right-click it, and choose Restart. Wait for the service to stop and start again. This clears any stuck jobs that can force the offline status.

## Verification Test

Open Notepad, type a short line, and press Ctrl + P. Select your HP printer and print. If the job completes, the offline status is cleared. If it still shows offline, check the printer's IP again—it may have changed after a router reboot.

## Rollback Note

If the new TCP/IP port does not work, return to Printer properties > Ports and re-check the original port. You can also remove and re-add the printer, but that resets your preferences. For guided diagnosis, [ask for help](/#consult).
