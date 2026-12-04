# Sheet Cutting Machine – Android app (YSRJ TRADERS, Tadipatri)

One app with 3 tabs:
- **Machine** – power switch, red emergency stop (siren), decoiler ON/OFF, feed timer (10 ft = 3 s, 20 ft = 6 s),
  sheet counter, automatic cycle (feed, count, cut down, cut up, repeat), animated hydraulic blade, female voice,
  sounds, COMPLETED alert, machine Wi-Fi link.
- **Billing** – sheets, length, price per foot or per sheet, GST, total.
- **Bill** – YSRJ TRADERS bill with customer name, PAID seal, Tadipatri; Share bill (WhatsApp etc.).

It works fully offline. The app opens in **Demo mode** (screen simulation only). To control the real
machine, join the machine's Wi-Fi, open Machine tab, scroll down and turn **Live control** ON.

## Get the APK (pick one)

### A. Free cloud build with GitHub (no software to install)
1. Create a free account at github.com and a new empty repository.
2. Upload ALL files of this folder to it (including the hidden `.github` folder), then commit.
3. Open the **Actions** tab -> **Build APK** -> wait about 5 minutes for the green tick.
4. Open that run, download **SheetCuttingMachine-apk** at the bottom, unzip it: `app-debug.apk`.

### B. Android Studio (on a PC)
1. Install Android Studio, choose **Open** and select this folder, wait for Gradle sync.
2. Menu **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
3. Click **locate** when it finishes: `app/build/outputs/apk/debug/app-debug.apk`.

## Install on the phone
Send `app-debug.apk` to the phone, open it, allow "Install unknown apps" for that app when asked, then Install.

## ESP32 (machine side)
Folder `esp32/`: open `sheet_cutting_esp32.ino` in Arduino IDE, change the Wi-Fi password, upload.
Wiring and safety notes are in `esp32/WIRING_NOTES.md`. Phone joins Wi-Fi **SheetCutter**, IP **192.168.4.1**.

## Notes
- Voice: the app uses the phone's text-to-speech (offline Indian English if installed). To change the
  voice: phone Settings > Text-to-speech output.
- In Live mode the screen animation is a simulation of the expected motion; the ESP32 does the real timing.
- This is a debug APK for your own phones. A Play Store release would need a signed release build.
