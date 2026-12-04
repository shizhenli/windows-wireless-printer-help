---
title: "Printer Queue Stuck on Windows 11: Clear Pending Jobs and Restore Printing"
description: "Stuck print jobs blocking later documents? Follow these steps to clear a stuck queue on Windows 11 and verify wireless printing works again."
seo_title: "Printer Queue Stuck? Fix Pending Jobs on Windows 11"
seo_description: "Stuck print jobs blocking later documents? Follow these steps to clear a stuck queue on Windows 11 and verify wireless printing works again."
keywords:
  - "printer queue stuck"
date: 2026-12-04T09:15:35+08:00
publishDate: 2026-12-04T09:15:35+08:00
draft: false
categories:
  - "Printing"
category_slug: "printing"
---

**printer queue stuck**. You sent a document to your wireless printer, but it never printed, and now every later job sits behind it with the queue showing no progress. Here is how to diagnose and clear that specific jam in the pipeline.

## Check the queue state first

Open Settings > Bluetooth & devices > Printers & scanners, select your printer, and choose Open print queue. If you see one or more jobs with a status like Error, Paused, or Printing but no page emerges, the spooler is holding the line. Note whether the queue shows a single stuck job or several; multiple jobs usually mean the first one is blocking the rest.

## Restart the print spooler service

Press Windows + R, type services.msc, and press Enter. Find Print Spooler, right-click it, and choose Restart. If it is not running, choose Start. This clears the in-memory queue without deleting files on disk. Return to the print queue and check whether the jobs disappear or resume.

## Clear the spool folder if jobs persist

If the queue still shows the same jobs, stop the Print Spooler service again. Open File Explorer and navigate to C:\Windows\System32\spool\PRINTERS. Delete the files inside this folder. Do not delete the folder itself. Start the Print Spooler service afterward. This removes the stuck spool files that the service was unable to release.

## Verification test

Print a one-page test document from Notepad. Watch the queue: the job should appear briefly and then vanish as the page prints. If the queue empties and paper comes out, the fix worked. If the job remains, note the exact status shown and whether the printer responds to a panel test print.

If the queue remains stuck after these steps, you may need a deeper diagnosis of the driver or port.

![Windows printer queue and port settings beside a printed test page](/images/service-detail-960.webp "Windows printer queue and port check")

[Ask for help](/#consult) before changing more settings. As a recovery note, if clearing the spool folder causes a job to vanish unexpectedly, reprint it from the original application; no system files are affected by that deletion.
