# ES-DE Multi-Splitter

[English](README.md) | [Русский](README.ru.md)

A handy utility to split your [ES-DE (EmulationStation Desktop Edition)](https://es-de.org/) game systems between internal storage and an SD card (or other external drives) on Android devices.

**The app does NOT move your ROM files.** It safely creates and modifies the `custom_systems/es_systems.xml` file. This tells ES-DE to look for specific systems (e.g., PS2, Switch) on your SD card, while keeping the rest of your games on internal storage.

---

## ✨ Features

- 📂 **Built-in Folder Picker:** No need to type long paths manually. A full-screen file browser lets you easily switch between internal storage and SD cards.
- 🔍 **Auto-Scanning:** Automatically finds all your systems across both ROM folders and matches them with the built-in ES-DE config.
- ⚙️ **Per-System Control:** Choose for each system: keep in Primary (internal), move to Alternate (SD), or leave untouched.
- 💾 **Backups & Rollback:** Before every write, the app creates a backup of your `es_systems.xml`. A one-click rollback button is available in the settings.
- 🧹 **Safe Cleanup:** After moving files, you can safely delete the old folder (empty only or full deletion) with a triple-check safety mechanism.
- 🙈 **Hide Empty Systems:** Toggle to hide systems that have `0` ROMs (ignores `systeminfo.txt` and `gamelist.xml`).
- 🌐 **Multilingual:** Full support for English and Russian.

---

## 📱 Requirements

- **Android 10 (API 29)** or newer.
- **ES-DE** must be installed, with games placed in `ROMs/<system_name>/...`.
- **All Files Access** permission (`MANAGE_EXTERNAL_STORAGE`). Required to read SD cards and write the config file.

*Note: The app is not published on Google Play and is distributed as an APK for sideloading. This is because the "All Files Access" permission requires strict justification on the Play Store, which is not suitable for this niche utility.*

---

## 🚀 Installation

1. Download the `ES-DE-Multi-Splitter-vX.Y.Z.apk` from the [Releases](../../releases) page.
2. Open the APK on your phone and tap **Install**.
3. On the first launch, grant **All Files Access**:
   - The app will show a red text "✗ All-files access required".
   - Tap "Open settings" and enable **"Allow management of all files"**.
   - Return to the app.

---

## 📖 How to Use

### Step 1: Set Up Paths
Tap the **⚙ (Settings)** icon in the top right corner. You need to specify three folders:
- **ES-DE folder:** Where ES-DE stores its configs (usually `/storage/emulated/0/ES-DE`).
- **Primary ROMs folder:** Your main game folder on internal storage (usually `/storage/emulated/0/ROMs`).
- **Alternate ROMs folder:** Your game folder on the SD card (usually `/storage/XXXX-XXXX/ROMs`).

Tap **"Save"**. The app will scan both folders and show you a list of found systems.

### Step 2: Move Your Games (Important!)
Before changing paths in the app, **you must manually move your ROM files** using a file manager:
`/storage/emulated/0/ROMs/ps2`  →  `/storage/XXXX-XXXX/ROMs/ps2`
*Make sure all files are successfully copied to the new location.*

### Step 3: Configure Systems
On the main screen, you'll see cards for each system:
- **Currently: Primary / Alternate:** Shows where ES-DE is currently looking for this system.
- **Primary / Alternate / Leave:** Choose where the system should be located.
- **Clean up old folder:** Choose whether to delete the old folder (Don't delete / Empty only / Full).

### Step 4: Apply Changes
Press the **"Apply"** button at the bottom. The app will:
1. Create a backup: `es_systems.xml.bak_YYYY-MM-DD_HH-mm-ss`.
2. Write the new absolute paths into `custom_systems/es_systems.xml`.
3. Validate the newly written file. If an error occurs, it automatically restores the backup.
4. Prompt you to clean up the old folders (if selected).

### Step 5: Restart ES-DE
ES-DE only reads `custom_systems/es_systems.xml` on startup. **Force close and restart ES-DE** for the changes to take effect.

---

## ⚠️ Important Warnings

- **Irreversible Deletion:** The "Full" cleanup option uses `deleteRecursively()`. Files cannot be recovered. The app has three safety checks (the target folder must have files, the count must not be less than the source, and you must type `DELETE`). If you are unsure, use "Empty only".
- **Custom Collections Portability:** If you move a system to the SD card, ES-DE will write absolute paths for this system in your Custom Collections. If you plan to sync `ROMs` across Android and PC, keep everything in one folder.
- **`/sdcard` path:** In the XML, `/sdcard/...` does not work. You must use `/storage/emulated/0/...` or `/storage/XXXX-XXXX/...`. The app handles this automatically.

---

## ☕ Support the Developer

If you find this app useful and want to support its development, you can buy me a coffee!

[![Support me on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/gotsa_official)

---

## License & Credits
This is a closed-source project. All rights reserved.
Built with AndroidX and Material Components for Android.
`es_systems.xml` belongs to the [ES-DE project](https://git.es-de.org/application/es-de-frontend).

Created with ❤️ by Gotsa