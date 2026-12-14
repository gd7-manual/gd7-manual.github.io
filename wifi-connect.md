---
title: Wi-Fi Connect
nav_order: 5
---

# Wi-Fi Connect: updates and backups
{: .no_toc }

The dash can host its own Wi-Fi network and web page. From your phone or laptop browser you can update the firmware, download a backup of your settings, and restore one. No app or internet connection is needed.

1. TOC
{:toc}

---
![Wifi Connect Page](/assets/images/menu_wifi.png)


## Connecting

1. On the dash, open *System → Wifi Connect*.
2. The page shows the network name and the web address.
   - **1 Join Wi-Fi**: scan the QR code to connect. Alternatively, connect to "DASH-CONNECT".
   - **2 Open page**: scan to open the dash's web page, or navigate to 192.168.4.1
3. The web page has two tabs: **Firmware** and **Config**.

Leaving the Wifi Connect page turns Wi-Fi off again.

{: .note }
Your phone may warn that the network has no internet. Stay connected anyway.


## Firmware update

1. Download the new firmware `.bin` file to your phone or laptop.
2. Connect as above and open the **Firmware** tab.
3. Choose the file and press **Upload**. The dash's *Firmware* row shows progress.
4. When the upload finishes, select **Apply Update** on the dash. The dash restarts on the new firmware and shows a confirmation banner.

Settings are kept across updates.

## Backing up settings

On the **Config** tab, press **Download dash_backup.bin**. The file holds the whole setup: pages, parameters, warnings, LEDs, CAN and I/O settings.

Keep a copy, especially before a firmware update or *Reset to Defaults*.

## Restoring settings

1. On the **Config** tab, choose a `dash_backup.bin` file under **Restore** and press **Upload**.
2. On the dash, **Restore Config** becomes available. Select it and confirm.
3. The dash loads the backup and restarts.

Restoring replaces **every** setting on the dash. To switch between a few page setups without a phone, use [Presets](presets.html).
