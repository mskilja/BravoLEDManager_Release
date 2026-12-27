# Bravo LED Manager
 
**[⬇ Download the latest version](https://github.com/mskilja/BravoLEDManager_Release/releases/latest)**
 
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
The tool reads the aircraft you load through SimConnect and applies the matching LED configuration. The Bravo's autopilot, landing gear, and annunciator lights then show what *that* aircraft is actually doing.
 
Load a Cessna, and you get Cessna lights. Switch to the A320neo, and you get Airbus lights. You don't have to edit config.json by hand any more.
 
## 🆕 New in 0.9.9.5
- Suppressed the warning window when using 2020 DLLs instead of 2024.

### Added in 0.9.9.2 - 0.9.9.4
- **Clearer SimConnect errors:** when the tool cannot connect to MSFS because SimConnect could not be loaded, the status bar, the log and **Diagnostics** now show the reason, instead of only "SimConnect not available".
- **Built-in help:** press **F1** for help on the control that has the focus, or **Shift+F1** for the control under the mouse pointer. The **Help (F1)** button in the status bar opens the page of the current tab. The help opens in its own window, works offline and has a search box.
- **Automatic update check:** the tool checks for a new version every 14 days. You can change the interval or turn the check off on the **Settings** tab.
- **Renaming a label** in the Configurator's "SimVars of this config" grid now also renames it in the LED triggers and blinking rules.

### Added in 0.9.9.0
- **Blinking LEDs:** let an LED blink, with different speeds for different conditions.
- **Test on Bravo:** see an LED or its blinking on your device straight from the Configurator, without starting MSFS.
- **Event monitor:** use a switch in the cockpit and see which event or variable reacts.
- **`K:` events for LEDs:** light an LED when the simulator reports an event, for example `K:BRAKES`.
- **More powerful triggers:** `AND`, `OR`, `NOT`, `IF ... THEN ... ELSE` and simple maths.
- **Faster response:** the built-in LED driver checks the aircraft more often. The timing can be changed in `settings.json`.
- **Easier to read tables:** columns adjust to their content on the Blinking, Live variables and Theme Configurator tables.
- **New config** for the Cessna on skis and floats.

### Added in 0.9.8
- **Flap detents:** use a Bravo lever as a flap handle with detents. Made for the Honeycomb Flap Kit.
- **L:vars:** watch the local variables of add-on aircraft and use them for the LEDs.
- **Update from inside the tool:** Settings → **Check for updates**.
- **Live variables:** add, rename and delete labels, and build an LED trigger straight from a live value.
- **MSFS 2024:** the tool now uses the simulator's own SimConnect version. MSFS 2020 keeps its own.
 
---
 
## ✨ Highlights
 
### Automatic LED switching
- Detects the loaded aircraft and applies the matching config within seconds.
- **Smart matching**, in this order: exact aircraft pairs, then your own "title contains" rules, then the APPLIES TO list in each config, then `Default.json` as a safe fallback.
- **Test resolve** shows why an aircraft title got a particular config.
- **24 ready-made aircraft configs** for the MSFS 2020 default fleet, plus `Default.json`. They cover aircraft from the C152, C172 (also on skis and floats), Icon A5, Pitts, Extra 330, XCub and Savage Cub, through the DA40, Bonanza, TBM 930, Caravan and King Air, up to the Baron/DA62, CJ4, Longitude, 787, 747, A320neo and the H135 / Bell 407.
![Screenshot](https://github.com/mskilja/BravoLEDManager_Release/blob/main/img/Config_Files_Tab.png)
 
### Two LED modes
- **BravoLED mode:** the tool swaps BravoLED's `config.json` and restarts `BravoLED.exe`.
- **Built-in LED driver:** talks to the Bravo directly over USB HID, so BravoLED.exe is not needed. Blinking, `K:` events and the extended triggers work only in this mode.
 
### Configurator
- Edit any config visually. Click an LED, build its trigger from a searchable, grouped SimVar list and watch live values with an LED ON/OFF preview.
- **Blinking tab:** set the on and off time of an LED, and add rules such as "blink fast when the oil pressure is very low". The first matching rule wins.
- **Test on Bravo:** shows the selected LED, or all LEDs, on the device with their blink times. MSFS is not needed and nothing is saved.
- **Triggers** can use `AND`, `OR`, `NOT`, `IF ... THEN ... ELSE`, `+ - * /`, `MIN`, `MAX` and `ABS`, as well as the classic signs.
- Checks every trigger before saving. Every save creates a timestamped backup.
- The LED table in the config header is rebuilt from the triggers, so the description always matches the real setup.
![Screenshot](https://github.com/mskilja/BravoLEDManager_Release/blob/main/img/Configurator_Tab.png)
 
### Trim Adjust
- Uses the Bravo's trim wheel buttons with your choice of output: **Steps**, **Position**, **Input event** (turns the cockpit trim wheel on Asobo aircraft) or **Axis** (experimental).
- **Speed presets:** from 2 up to 10 named presets give finer trim on slow turns and larger steps when you spin the wheel fast. A live "last click" bar shows which preset was used.
- Optional "average last 2 clicks" smoothing.
- Trim settings can be saved **per aircraft config**. Global settings are the fallback.
- Learn mode for the wheel buttons, an input monitor and an optional click log.
![Screenshot](https://github.com/mskilja/BravoLEDManager_Release/blob/main/img/Trim_Adjust_Tab.png)
 
### Flap detents - *If you have hardware detents*
- Turns a Bravo lever (normally lever 6) into a flap handle: each detent sets one flap position of the aircraft.
- Plates with **5, 7 or 9 detents**, a custom number of detents, or no plate (smooth axis).
- **Learn all** guides you through the detents one by one.
- Reads the aircraft's number of flap positions, and tells you when the plate has fewer detents than the aircraft needs.
- The mapping and the variables can be saved **per aircraft config**.
- Remove the lever's flap binding in the MSFS Controls first, so that two controls don't move the flaps. The tab reminds you.
![Screenshot](https://github.com/mskilja/BravoLEDManager_Release/blob/main/img/Flap_Detents_Tab.png)
 
### L:vars
- Built-in list of L:vars for popular aircraft, including the FlyByWire A32NX, Fenix A320, PMDG 737 and Aerosoft CRJ.
- **Get L:vars from aircraft** lists the L:vars of the loaded aircraft. It needs the small L:var bridge, which you install into the Community folder with one click on the Settings tab. Restart MSFS afterwards.
 
### Diagnostics and tools
- **Live variables:** watch grouped SimVars in real time, with filters and a "show changes only" option. It helps you find the right variable for a new aircraft. Right-click a variable to give it a label or to use it in an LED trigger.
![Screenshot](https://github.com/mskilja/BravoLEDManager_Release/blob/main/img/Live_Vars_Tab.png)
- **Event monitor:** press **Start**, use a switch in the cockpit, and its event appears at the top of the list. It shows `K:` events, the aircraft's own cockpit controls (`B:`) and, if you turn them on, `L:` variables. **Ignore noise** hides everything that changes by itself. Right-click a `K:` event to use it for an LED.
- **Rebuild SimVar list from web:** reads the official MSFS 2020 / 2024 SDK pages.
- **Help:** F1 / Shift+F1 help for every tab, window and control, with a search box. The help is in the `Help` folder next to the program, so no internet connection is needed.
- **Input events window:** lists an aircraft's input events with live values.
- **LED test:** light any LED by hand to check the hardware.
![Screenshot](https://github.com/mskilja/BravoLEDManager_Release/blob/main/img/LED_Test_Tab.png)
 
### MSFS 2020 and 2024
- Picks the running simulator automatically, or you can choose one.
- Uses the SimConnect version that belongs to each simulator (2020 or 2024).
- Keeps a separate BravoLED folder and auto-start entry for each simulator.
 
### Headless / tray mode
- Starts together with MSFS through `exe.xml` and runs quietly in the system tray.
- The tray icon shows the state: connected, switching, fallback, error and so on.
- Closes on its own when the simulator closes.
 
### Look and feel
- **Themes:** System, Light Modern, Dark and Cockpit are built in. The Theme Configurator lets you make your own colours, fonts, tab styles and background images.
- Text size from 100 % to 150 %.
 
### Performance settings
The defaults suit most computers, so you normally don't need to change anything. To fine-tune the tool, close it and edit the `Performance` section in `Settings\settings.json`. The default values are listed above the section, and values outside the allowed range are corrected at the next start.
 
| Setting | Default | What it does |
|---|---|---|
| `LedFrameSkip` | 1 | Simulator frames skipped between two LED checks (0 = every frame, fastest) |
| `InputPollMs` | 15 | How often the trim wheel and the flap lever are processed (ms) |
| `LiveRefreshMs` | 250 | How often the Live variables table is redrawn (ms) |
 
### Safe by design
- Automatic backups of `config.json`, `exe.xml` and every saved config.
- One-click backup and restore of all settings and configs.
- **Check for updates** never overwrites your settings or your config files.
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
1. Open the [latest release](https://github.com/mskilja/BravoLEDManager_Release/releases/latest) and download the **`BravoLEDManager-v….zip`** file under **Assets**.
2. Unzip it to a folder you can write to, such as `Documents\BravoLEDManager`. **Do not use Program Files.**
3. Run `BravoLEDManager.exe`. The simulator, the Community folder and BravoLED are detected automatically.
4. Tick **Auto-switch** and load an aircraft.
5. Optional: on the **Settings** tab, install the MSFS auto-start entry so the tool starts with the simulator in tray mode.
 
> Windows SmartScreen may warn you because the executable is not code-signed. Choose **More info → Run anyway**.
 
Press **F1** in the tool for help on any control. The Quick Start Guide, the User Manual and an MSFS variables reference are in the [`Documents`](https://github.com/mskilja/BravoLEDManager_Release/tree/main/Documents) folder.
 
## 🔄 Updating
**From version 0.9.8 on:**
1. Close MSFS.
2. On the **Settings** tab, click **Check for updates**.
3. Confirm. The tool downloads the new version, installs it and restarts.
 
From version 0.9.9.2 on, the tool also checks by itself every 14 days when it starts. If a new version is available, it asks you first. In tray mode it only shows a notification (when tray notifications are on) and never downloads. Change the interval or turn the check off under **Settings → Program update**. Your settings are kept. New config files are added; if a config you already have differs from the new version, yours stays in place and the new one is saved to `Configs\_new`, so you can compare them.
 
**From 0.9.7 or older:** close the tool, then unzip the new version over the old folder. **Make a copy of your `Configs` folder first**, because unzipping replaces config files with the same name. Your `settings.json`, aircraft pairs and rules are not in the zip and stay as they are.
 
---
 
## ⚠️ Known limitations
- **Aircraft that exist only in MSFS 2024** have no ready-made config yet. The shipped configs were made for the MSFS 2020 aircraft, so these use `Default.json` until you pair them with a config or create one. You can also add the aircraft's name to the **APPLIES TO** list at the top of a suitable config file. Separate names with commas. The tool then chooses that config automatically the next time you load the aircraft.
Example:
  ```
  APPLIES TO
    Cessna 172 Skis, C172SP G1000 Passengers Floats, Your New Aircraft Name or Series
  ```
- **L:vars are new.** The shipped configs use standard SimVars, so for complex add-on aircraft you may have to add the right L:vars to a config yourself. An L:var that the aircraft does not have reads 0. The built-in LED driver is recommended for configs with L:vars.
- **Blinking LEDs, `K:` events and extended triggers** need the built-in LED driver. They do not work with BravoLED.exe.
- **`H:` events** cannot be shown in the Event monitor, because MSFS does not report them to other programs.
- **Flap detents are new** and have not been tested with the Honeycomb Flap Kit itself yet. Some add-on aircraft may need a different output variable, which you can set on the tab.
- **Trim Adjust:** Axis mode is experimental. Input event mode has been tested on Asobo aircraft only.
- Button bindings stay in the MSFS Controls settings. This tool manages the LEDs, the trim wheel and, if you turn it on, one flap lever.
 
---
 
## 💬 Feedback
Bug reports, feature ideas and new aircraft configs are welcome in [Issues](https://github.com/mskilja/BravoLEDManager_Release/issues). Please attach the log file from the `Logs` folder when you report a problem.
 
*Bravo LED Manager is an independent community project. It is not affiliated with Honeycomb Aeronautical or Microsoft.*
 
