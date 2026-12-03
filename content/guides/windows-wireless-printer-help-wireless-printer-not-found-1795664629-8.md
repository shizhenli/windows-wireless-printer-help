---
title: "Wireless Printer Not Found on Windows 11: Confirm the Network Path First"
description: "Windows 11 cannot discover your wireless printer on the same network? Follow these checks to confirm the network path and restore discovery."
seo_title: "Wireless Printer Not Found on Windows 11: Confirm the Network Path First"
seo_description: "Windows 11 cannot discover your wireless printer on the same network? Follow these checks to confirm the network path and restore discovery."
keywords:
  - "wireless printer not found"
date: 2026-12-02T11:14:38+08:00
publishDate: 2026-12-02T11:14:38+08:00
draft: false
categories:
  - "Printing"
category_slug: "printing"
---

## Troubleshooting

Your Windows 11 PC and wireless printer are on the same network, but Windows cannot discover the printer during setup.  
Start by confirming both devices are on the same subnet. On the PC, open Command Prompt and run `ipconfig`; note the IPv4 address and subnet mask. Print the printer's network configuration page from its control panel and compare the IP address. If the first three octets differ (for example, 192.168.1.x versus 192.168.2.x), the devices are on separate networks. Reconnect the printer to the correct Wi-Fi network and retry discovery.  
Next, test basic reachability. Run `ping <printer-IP>` from the PC. A reply confirms the network path; a timeout means the printer is unreachable. In that case, check the printer's Wi-Fi signal strength and move it closer to the router if needed. Also verify the printer is not connected to a guest network that isolates clients.  
Then confirm discovery services. In Windows, go to Settings > Bluetooth & devices > Printers & scanners and select Add device. If the printer still does not appear, open Services (services.msc) and ensure Function Discovery Provider Host and Function Discovery Resource Publication are running and set to Automatic. Restart both services, then retry.  
If the printer remains missing, this is a classic **wireless printer not found** situation that often clears after a controlled reset. Turn off the printer, wait 30 seconds, and turn it back on. Restart the PC and repeat the Add device step.  
Verification test: after these steps, return to Add device and confirm the printer appears by name. If it does, complete the setup and print a test page.  
Rollback note: if you changed any service startup type, record the original setting before editing so you can restore it if printing behavior changes. For guided diagnosis, [ask for help](/#consult).

![Windows printer queue and port settings beside a printed test page](/images/service-detail-960.webp "Windows printer queue and port check")
