# Throne & Liberty DPS Meter by Caty

**[Download the full Windows meter (TL-Meter-Friends-v1.0.18.zip)](https://github.com/catcaty101/tnl-dps-meter-by-caty/releases/download/v1.0.18/TL-Meter-Friends-v1.0.18.zip)**

For your first install, download the **Friends ZIP** above. `meter-update.zip` updates an existing installation. The GitHub source archives do not contain the ready-to-run meter.

## What's new in v1.0.18

- The meter checks the Throne Logs skill catalog daily to fill in missing names and keeps the last good copy for offline use.
- Solo Fight History saves detected target and dungeon names. A late target switch keeps the saved encounter name.
- The Boss Header Top skills panel has theme-colored bars and clearer damage columns. Capture warnings use a separate badge.

[Read the v1.0.18 release notes](https://github.com/catcaty101/tnl-dps-meter-by-caty/releases/tag/v1.0.18) · [Find the latest release](https://github.com/catcaty101/tnl-dps-meter-by-caty/releases/latest)

## Overlay screenshots

Sample fight in v1.0.1.

**Solo** shows your damage and DPS.

![Solo overlay showing 6.10M personal damage and 55.4K DPS](solo.png)

**Party** shows combined DPS at the top and damage and DPS for each member below. The **YOU** badge marks your row.

![Party overlay showing 153.5K combined DPS and six ranked members](party.png)


## First-time setup

1. On **Windows 10 or 11 (64-bit)**, install [Npcap from its official site](https://npcap.com/#download). It provides the capture driver. You do not need a separate Python or Wireshark installation.
2. Download the Friends ZIP, right-click it in File Explorer, and select **Extract All**. Choose a permanent, writable folder such as `Documents\TL DPS Meter`.
3. Open the extracted **Meter** folder and double-click **TL DPS Realtime.exe**. Approve the Windows administrator prompt if it appears. Keep the executable with its included folders.
4. Start the meter **before entering your character** in Throne & Liberty. Confirm your exact in-game character name if prompted. For the first run, leave **Settings → Other settings → Game network adapter** on **Automatic**.
5. To test, click the **▶ Start** icon on the overlay and attack a training dummy for a few seconds. Click the **red stop square** if the meter is still recording, then the **Details** chart icon to see your damage and skills. For automatic recording, right-click the meter icon in the Windows system tray and enable **Auto-start** and **Auto-stop**.

If the status stays on **Identifying character**, change maps or re-enter your character with the meter running. If you hide the overlay, right-click the tray icon and choose **Show meter**.

## Getting updates

The meter checks GitHub on startup. To check manually, right-click the tray icon and click **Updates**. When it says **ready - installs on exit**, choose **Exit** from the tray. Wait for `Meter\.meter-update\status.txt` to show **Installed** before reopening the same executable. The **×** on the overlay only hides it.
