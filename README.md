# Galaxy-tab-a7-buids-rom-
This ROM is sourced from chrmhoffmann and various other ROM developers. Sincere thanks to them.
how to install
# Installation Guide: LineageOS 20.0 (Android 13) for Samsung Galaxy Tab A7 LTE (`gta4l` / `SM-T505`)

This repository compiles the installation files and step-by-step instructions to upgrade the **Samsung Galaxy Tab A7 10.4 (2020) LTE variant (`gta4l` / `SM-T505`)** to **LineageOS 20.0 (Android 13)** paired with the ultra-lightweight **NikGApps Core** package, optimizing multitasking and gaming performance on the **Snapdragon 662 / 3GB RAM** hardware.

> **Important Note:** This guide applies strictly to the **Galaxy Tab A7 LTE variant (`gta4l` / `SM-T505` / `SM-T505N`)**. Do **NOT** use these files on the Wi-Fi variant (`gta4lwifi` / `SM-T500`) or the Chinese variant (`gta4lc` / `SM-T507`) to avoid cellular signal loss or hard-bricking your device.

---

## 1. Required Files

Download all required files from the **[Releases](../../releases)** section of this repository (or from the original developer sources):

1. **LineageOS 20.0 ROM (Vanilla – Android 13):**
   - `lineage-20.0-20230420-UNOFFICIAL-gta4l.zip` *(or a newer build for `gta4l`)*
2. **Lightweight Google Apps (GApps) for 3GB RAM devices:**
   - `NikGApps-core-arm64-13-20260204-signed.zip` (~110.9 MB)
3. **Custom Recovery (if TWRP is not already installed):**
   - TWRP `.tar` package for `gta4l`, `vbmeta disabled_R.tar`, **Odin** (Windows) or **Heimdall** (Linux/macOS), and **Samsung USB Drivers**.
4. **Optional Root (if needed):**
   - `Magisk v30.7` (or the latest stable release).

---

## 2. Prerequisites

- **Back up all important data:** This installation requires **Format Data**, which completely erases all photos, files, and apps stored on internal storage.
- **Battery level above 60%** to prevent unexpected shutdowns during flashing.
- **Unlocked Bootloader:**
  - Go to *Settings → About tablet → Software information* and tap **Build number** 7 times to enable *Developer options*.
  - Enable **OEM unlocking** and **USB debugging**.
  - Power off the tablet, hold **Volume Up + Volume Down** simultaneously, and connect the USB cable to your PC to enter **Download Mode**. Then press and hold **Volume Up** for about 6–7 seconds, and press Volume Up once more to confirm bootloader unlocking on screen.
  - Once the bootloader is unlocked, the device will automatically reboot and reset to the initial out-of-the-box setup screen.
- **MicroSD Card (Recommended):** Copy the ROM `.zip`, NikGApps Core `.zip` (and `Magisk` `.zip` if used) onto an external microSD card so they are not wiped when formatting internal storage.

---

## 3. Installing TWRP Recovery (Skip if TWRP is already installed)

1. Download the TWRP `.tar` package for `gta4l` along with `vbmeta disabled_R.tar`.
2. Boot the Galaxy Tab A7 into **Download Mode** (Power off → hold **Volume Up + Volume Down** → plug in the USB cable to PC → press **Volume Up** to confirm).
3. Open **Odin** on your PC:
   - Go to the **Options** tab and uncheck **Auto Reboot** (crucial so the system does not reboot and overwrite TWRP with stock recovery).
   - Click **AP** and select the TWRP `.tar` file.
   - Click **USERDATA** and select `vbmeta disabled_R.tar`.
   - Click **Start** and wait until the status box displays a green **`PASS!`**.
4. Unplug the USB cable, press and hold **Power + Volume Down** for about 7 seconds until the screen turns completely black, then immediately plug the USB cable back in and switch to holding **Power + Volume Up** until the **TWRP** logo appears.

---

## 4. Flashing LineageOS 20.0 & NikGApps Core via TWRP

Follow these steps in exact order to avoid bootloops or Google Play Services errors:

### Step 1: Wipe Old System Partitions
1. On the TWRP home screen, tap **Wipe** → **Advanced Wipe**.
2. Check the following 4 partitions:
   - `Dalvik / ART Cache`
   - `Cache`
   - `System`
   - `Data`
   *(Note: Do **NOT** select `Micro SDCard` if your ROM files are stored there).*
3. Swipe **Swipe to Wipe** to the right and wait for completion.

### Step 2: Format Data
1. Return to the **Wipe** menu and tap **Format Data** in the bottom-right corner.
2. Type **`yes`** and press Enter/Checkmark to confirm removing internal storage encryption.
3. Return to the TWRP home screen → tap **Reboot** → select **Recovery** to reboot back into TWRP with clean partitions.

### Step 3: Flash ROM and GApps
1. On the TWRP home screen, tap **Install**.
2. Tap **Select Storage** → choose **Micro SDCard** (or the location of your installation files).
3. Select **`lineage-20.0-20230420-UNOFFICIAL-gta4l.zip`**.
4. Check the first and second options on screen as prompted, then swipe the slider at the bottom to flash.
5. Once finished, select **`NikGApps-core-arm64-13-20260204-signed.zip`**, check **only the second option**, and swipe to flash.
   *(Advanced tip: If you want root access, flash `Magisk v30.7` afterwards).*

### Step 4: Boot into the New OS
1. Once flashing is complete, tap **Reboot System**.
2. The first boot will take approximately **2 to 5 minutes** while the system optimizes apps. Wait for the Android 13 welcome screen and complete the initial setup.

---

## 5. Performance Tips for 3GB RAM

- **Keep the system lightweight:** `NikGApps-core` installs only the Google Play Store and core Google Play Services, freeing up significantly more RAM compared to Stock One UI. Avoid installing heavy background apps unless necessary.

---

## 6. Credits & Acknowledgments

- **Lead Developer:** [**chrmhoffmann**](https://github.com/chrmhoffmann) — Sincere thanks for the author's dedicated work maintaining custom ROMs and recoveries for `gta4l` as well as many other Android devices.
- **Google Apps Package:** The **NikGApps** development team.
- **Operating System:** The **LineageOS Team**.
