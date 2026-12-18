# Bravo LED Manager v0.9.7

**The right Honeycomb Bravo lights for every aircraft, and a trim wheel that finally feels like a real one.**

![Screenshot](https://github.com/mskilja/BravoLEDManager_Release/blob/main/img/GitHub_preview_1.png)

Bravo LED Manager is a free Windows tool for Microsoft Flight Simulator 2020 / 2024 and the Honeycomb Bravo Throttle Quadrant. It fixes the two things Bravo owners notice first: LEDs that don't match the aircraft, and a trim wheel that is barely usable.

### 🎚 A trim wheel that behaves like a trim wheel
Out of the box, each click of the Bravo's trim wheel moves the trim by one tiny fixed step. Small corrections take far too many turns, and big changes on approach become a workout.

**Trim Adjust** fixes this. It reads the trim wheel directly and responds to how fast you turn it:
- **Turn slowly** to make fine, precise corrections.
- **Spin it** to make large trim changes in a moment, the way you would on a real trim wheel.
- **Speed presets** (2 to 10, fully adjustable) control how strongly each turning speed acts. A live bar shows which preset each click used.
- **Input event mode** moves the trim through the aircraft's own trim control, so the trim wheel in the virtual cockpit turns along with yours (tested on Asobo aircraft).
- Settings can be saved **per aircraft**, so a Cessna and a jet can each have their own feel.

The result is a trim wheel that goes from usable to real.

### 💡 The right lights for every aircraft
The tool reads the aircraft you load through SimConnect and applies the matching LED configuration. The Bravo's autopilot, landing gear and annunciator lights then show what *that* aircraft is actually doing.

Load a Cessna and you get Cessna lights. Switch to the A320neo and you get Airbus lights. You don't have to edit config.json by hand any more.

---

## ✨ Highlights

### Automatic LED switching
- Detects the loaded aircraft and applies the matching config within seconds.
- **Smart matching**, in this order: exact aircraft pairs, then your own "title contains" rules, then the APPLIES TO list in each config, then `Default.json` as a safe fallback.
- **Test resolve** shows why an aircraft title got a particular config.
- **23 ready-made aircraft configs** for the MSFS 2020 default fleet, plus `Default.json`. They cover aircraft from the C152, C172, Icon A5, Pitts, Extra 330, XCub and Savage Cub, through the DA40, Bonanza, TBM 930, Caravan and King Air, up to the Baron/DA62, CJ4, Longitude, 787, 747, A320neo and the H135 / Bell 407.
![Screenshot](https://github.com/mskilja/BravoLEDManager_Release/blob/main/img/Config_Files_Tab.png)

### Two LED modes
- **BravoLED mode:** the tool swaps BravoLED's `config.json` and restarts `BravoLED.exe`.
- **Built-in LED driver:** talks to the Bravo directly over USB HID, so BravoLED.exe is not needed.

### Configurator
- Edit any config visually. Click an LED, build its trigger from a searchable, grouped SimVar list and watch live values with an LED ON/OFF preview.
- Checks every trigger before saving. Every save creates a timestamped backup.
- The LED table in the config header is rebuilt from the triggers, so the description always matches the real setup.
![Screenshot](https://github.com/mskilja/BravoLEDManager_Release/blob/main/img/Configurator_Tab.png)

### Trim Adjust (new)
- Uses the Bravo's trim wheel buttons with your choice of output: **Steps**, **Position**, **Input event** (turns the cockpit trim wheel on Asobo aircraft) or **Axis** (experimental).
- **Speed presets:** from 2 up to 10 named presets give finer trim on slow turns and larger steps when you spin the wheel fast. A live "last click" bar shows which preset was used.
- Optional "average last 2 clicks" smoothing.
- Trim settings can be saved **per aircraft config**. Global settings are the fallback.
- Learn mode for the wheel buttons, an input monitor and an optional click log.
![Screenshot](https://github.com/mskilja/BravoLEDManager_Release/blob/main/img/Trim_Adjust_Tab.png)

### Diagnostics and tools
- **Live variables:** watch grouped SimVars in real time, with filters and a "show changes only" option. It helps you find the right variable for a new aircraft.
![Screenshot](https://github.com/mskilja/BravoLEDManager_Release/blob/main/img/Live_Vars_Tab.png)
- **Rebuild SimVar list from web:** reads the official MSFS 2020 / 2024 SDK pages.
- **Input events window:** lists an aircraft's input events with live values.
- **LED test:** light any LED by hand to check the hardware.
![Screenshot](https://github.com/mskilja/BravoLEDManager_Release/blob/main/img/LED_Test_Tab.png)

### MSFS 2020 and 2024
- Picks the running simulator automatically, or you can choose one.
- Keeps a separate BravoLED folder and auto-start entry for each simulator.

### Headless / tray mode
- Starts together with MSFS through `exe.xml` and runs quietly in the system tray.
- The tray icon shows the state: connected, switching, fallback, error and so on.
- Closes on its own when the simulator closes.

### Look and feel
- **Themes:** System, Light Modern, Dark and Cockpit are built in. The Theme Configurator lets you make your own colours, fonts, tab styles and background images.
- Text size from 100 % to 150 %.

### Safe by design
- Automatic backups of `config.json`, `exe.xml` and every saved config.
- One-click backup and restore of all settings and configs.
- Files are written atomically, and a locked or damaged settings file is never overwritten silently.
- No installer, no admin rights and nothing written to the registry.

---

## 📋 Requirements
- Windows 10 or 11 (64-bit)
- Microsoft Flight Simulator 2020 or 2024 (Steam or Microsoft Store)
- Honeycomb Bravo Throttle Quadrant (an actual device)
- .NET Framework 4.8 (already part of Windows 10/11)
- Microsoft Visual C++ 2015–2022 x64 runtime (normally installed with MSFS)
- Optional: BravoLED in the Community folder (not needed with the built-in LED driver)

## 🚀 Installation
1. Download **`BravoLEDManager-v0.9.7.zip`** from the Assets below.
2. Unzip it to a folder you can write to, such as `Documents\BravoLEDManager`. **Do not use Program Files.**
3. Run `BravoLEDManager.exe`. The simulator, the Community folder and BravoLED are detected automatically.
4. Tick **Auto-switch** and load an aircraft.
5. Optional: on the **Settings** tab, install the MSFS auto-start entry so the tool starts with the simulator in tray mode.

> Windows SmartScreen may warn you because the executable is not code-signed. Choose **More info → Run anyway**.

The User Manual and Quick Start Guide are in the [`docs`](https://github.com/mskilja/BravoLEDManager_Release/tree/main/Documents) folder.

---

## ⚠️ Known limitations
- **MSFS 2024 support is basic.** Detection, the BravoLED folder, auto-start and the SDK SimVar pages work. The shipped configs were made for MSFS 2020 aircraft, so aircraft that exist only in 2024 use `Default.json` until you pair them or create a config for them.
- **L:vars are not supported.** Complex and third-party aircraft that drive their systems with L:vars (local variables) cannot be read through standard SimConnect SimVars, so some of their LEDs may not react.
- **Trim Adjust:** Axis mode is experimental. Input event mode has been tested on Asobo aircraft only.
- Button bindings stay in the MSFS Controls settings. This tool manages LEDs and trim only.

---

## 💬 Feedback
Bug reports, feature ideas and new aircraft configs are welcome in [Issues](https://github.com/mskilja/BravoLEDManager/issues). Please attach the log file from the `Logs` folder when you report a problem.

*Bravo LED Manager is an independent community project. It is not affiliated with Honeycomb Aeronautical or Microsoft.*
