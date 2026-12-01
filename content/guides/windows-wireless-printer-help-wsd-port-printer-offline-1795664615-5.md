---
title: "WSD Port Printer Offline: Diagnose the Port Before You Reset"
description: "Fix a WSD port printer that shows offline in Windows 11 even though it is powered on. Diagnose the port, restart the WSD service, and verify the connection."
seo_title: "WSD Port Printer Offline on Windows 11: Fix the Offline Status"
seo_description: "Fix a WSD port printer that shows offline in Windows 11 even though it is powered on. Diagnose the port, restart the WSD service, and verify the connection."
keywords:
  - "wsd port printer offline"
date: 2026-12-01T09:15:19+08:00
publishDate: 2026-12-01T09:15:19+08:00
draft: false
categories:
  - "Printing"
category_slug: "printing"
---

Your Windows 11 PC shows the wireless printer as offline even though it is powered on, and you want to fix the **wsd port printer offline** status without resetting everything.

## Check the Port and Queue State

Open Settings > Bluetooth & devices > Printers & scanners, select your printer, and click Print queue. In the queue window, click Printer > Properties > Ports. Confirm the checked port is a WSD port (it usually starts with WSD- followed by a number or hostname). If a different port is checked, note it but do not change it yet. Next, in the queue window, click Printer and check if Use Printer Offline is ticked. If it is, untick it and see if the status changes. If the status stays offline, the WSD port itself is likely stale.

## Restart the WSD Service

Press Windows + R, type services.msc, and press Enter. Find Function Discovery Provider Host and Function Discovery Resource Publication. For each, right-click, choose Restart, and set Startup type to Automatic if it is not already. Then return to the printer queue and click Printer > Use Printer Online if available. Wait 30 seconds and check the status again.

## Verification Test

Print a one-page test document from Notepad. If it prints, open the queue and confirm the status reads Ready. If it still shows offline, open Command Prompt as administrator and run `wsdprint -l` to list WSD devices; if your printer is missing, the port needs to be recreated. Before recreating, note the current port name so you can roll back. Remove the printer, then add it again via Add device using its IP address, and select the new WSD port. If the problem returns after a reboot, stop resetting and

![Windows printer queue and port settings beside a printed test page](/images/service-detail-960.webp "Windows printer queue and port check")

[Ask for help](/#consult) so the port and network discovery settings can be reviewed together.
