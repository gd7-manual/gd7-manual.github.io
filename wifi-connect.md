---
title: Wi-Fi Connect
#nav_order: 5
---

# Wi-Fi Connect: updates and backups
{: .no_toc }

The dash can host its own Wi-Fi network and web page. From your phone or laptop browser you can update the firmware, download a backup of your settings, and restore one. No app or internet connection is needed.

1. TOC
{:toc}

---

## Connecting

1. On the dash, open *System → Wifi Connect*. The dash starts its Wi-Fi network straight away.
2. The page shows the **Network** name (`DASH-CONNECT`) and **Address** (`192.168.4.1`), and two QR codes:
   - **1 Join Wi-Fi**: scan with your phone camera to join the network. It's open, with no password.
   - **2 Open page**: scan to open the dash's web page.
3. The web page has two tabs: **Firmware** and **Config**.

Leaving the Wifi Connect page turns Wi-Fi off again.

{: .note }
Your phone may warn that the network has no internet. Stay connected anyway.

{: .warning }
**Android + Chrome:** if the page won't load (`ERR_TOO_MANY_RETRIES`), Chrome's *Nearby devices* permission is off. Turn it on in Android's app settings for Chrome, or use a different browser such as Samsung Internet.

## Updating the firmware

1. Download the new firmware `.bin` file to your phone or laptop.
2. Connect as above and open the **Firmware** tab.
3. Choose the file and press **Upload**. The dash's *Firmware* row shows progress.
4. When the upload finishes, select **Apply Update** on the dash. The dash restarts on the new firmware and shows a confirmation banner.

Your settings are kept across updates.

{: .tip }
**It's safe if something goes wrong.** The update is written alongside the running firmware, and nothing changes until you press Apply Update. If the new firmware fails to start, the dash goes back to the previous version on the next restart.

If you leave the page before applying, the upload is discarded. The dash asks you to confirm first. An upload that stalls for about 10 seconds is abandoned and shows *Update failed*. Just try again.

{: .todo }
Where to download release files.

## Backing up your settings

On the **Config** tab, press **Download dash_backup.bin**. The file holds your whole setup: pages, parameters, warnings, LEDs, CAN and I/O settings.

Keep a copy somewhere safe, especially before a firmware update or *Reset to Defaults*.

## Restoring settings

1. On the **Config** tab, choose a `dash_backup.bin` file under **Restore** and press **Upload**.
2. On the dash, **Restore Config** becomes available. Select it and confirm.
3. The dash loads the backup and restarts.

{: .note }
Restoring replaces every setting on the dash. To switch between a few setups without a phone, use [Presets](presets.html).
