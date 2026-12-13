The VPin Studio's "System Manager" gives you an overview about the different software components that are usually used on VPin.

## Updates 

The overview page shows a summary of all components and their installed and a available versions.
If the section shows question marks, you installation does not match with the latest artifacts available on Github.

Use the "Refresh Version Information" button to fetch the latest artifacts and check your installation.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/components/overview.png?raw=true" width="800" />

_System Manager Updates Overview_

### Component Tabs

Besides the general overview, dedicated tabs exist for **VPX**, **VPin MAME**, **B2S Server**, **Freezy (DMD)**, **FlexDMD**, **DOFLinx** and **DOF**.
The component tabs share the same functionalities. The most important feature is that the latest
Github artifacts from the component can be compared to your local installation. Additionally, you can simulate or execute updates.

<img src="screenshots/system-manager-updates-tab.png" width="800" />

_Updates Tab_

**It's recommended to simulate updates first! Check if the folders are matching and which files are overwritten.**

**If the installation button is disabled, check the button tooltip. Some updates can only be performend on the cabinet!**

Depending on the component, green system buttons are shown that open tools from these components.
So they are only enabled, when you work on the cabinet, not remote.

### VPX 10.9 Settings and Folders

VPX 10.9 moved a lot of settings into its plugins: PinMAME, ALT Sound, Serum, VNI, PinUP Player and DOF run as plugins
and read their files from the folder of the table first. Only if a folder is set in `VPinballX.ini`, they fall back to
a shared folder. Without such a folder, VPX 10.9 does **not** read the shared `VPinMAME/altsound`, `VPinMAME/altcolor`
or the PinUP Popper `PUPVideos` folders anymore.

The **Visual Pinball** tab shows, for the emulator selected in the emulator box, which settings file VPX reads and
where it looks for each kind of file. The check only reads, it does not change anything.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/components/vpx-settings-check.png?raw=true" width="800" />

_VPX Settings & Folders_

- **Left column, "Settings"**: the `VPinballX.ini` VPX reads, where it comes from and a status (OK, number of warnings or
  "Not created yet"). **Show details** opens the check.
- **Right panel, "Settings & folders"** (switch next to "Log"):
  - **Settings file**: the `VPinballX.ini` with its source (`-Ini` or `-PrefPath` option of the launch line, the AppData
    folder of the VPX version, next to the VPX executable), the launch option as found in the launch script and other
    `VPinballX.ini` files VPX ignores, e.g. the one of VPX 10.8 after an update.
  - **Folders**: for ROMs/NVRAM/cfg, ALT Sound, Serum, VNI/PAL, PUP packs, DOF and the VPX table browser the lookup
    order of VPX, the fallback folder and where it is set. A disabled plugin is shown as "Plugin off".
  - **Tables**: how many tables have their own `pinmame` folder and the tables whose ALT sound, colorization or PUP pack
    VPX will not find, with the list of their names.

Every warning names the `VPinballX.ini` key or launch option to change. The keys (see
[vpinball#4661](https://github.com/vpinball/vpinball/issues/4661)):

| Key | Content |
|---|---|
| `[Plugin.PinMAME] PinMAMEPath` | Folder with `roms`, `nvram`, `cfg`, … for the tables without `pinmame/roms` next to them |
| `[Plugin.AltSound] Folder` | The `altsound` folder with one subfolder per ROM, e.g. `C:\vPinball\VPinMAME\altsound` |
| `[Plugin.Serum] SerumPath`, `[Plugin.VNI] VniPath` | The colorization folder with one subfolder per ROM, e.g. `C:\vPinball\VPinMAME\altcolor` |
| `[Plugin.PUP] PUPFolder` | The folder that contains `pupvideos`, e.g. `C:\vPinball\PinUPSystem` |
| `[Plugin.DOF] DOFPath` | The folder that contains `directoutputconfig` (the DOF plugin is off unless `Enable = 1`) |
| `[Frontend] TableFolders` | The table folders of the VPX table browser, `;` separated |

With `-PrefPath <folder>` in the launch line, VPX keeps `VPinballX.ini` in that folder instead of AppData; `-Ini <file>`
names the file itself. The Studio reads both from the launch script (PinUP Popper) or the emulator parameters
(PinballX). The most important warnings (unresolved launch option, invalid PinMAME folder, PUP folder) are also shown
in the **Emulators** tab.


## Emulators

The Emulators tab lists every configured game emulator (VPX, Future Pinball, Pinball FX/FX3/M, Zaccaria and others) with its
enabled state, games folder and file extension.

<img src="screenshots/system-manager-emulators-tab.png" width="800" />

_Emulators_

### Adding an Emulator

Use the **Create** button to add a new emulator. Pick the **Emulator Type** from the dropdown - the dialog validates the type
immediately and shows either a **Validation Successful** message or an **Emulator Validation Failed** error. Give the emulator
a folder-safe **Name** and confirm with **Create Emulator**.

For PinUP Popper, the dropdown also offers **Visual Pinball X 10.9**: a VPX emulator preset for a VPX 10.9 installation
next to the existing one (`VisualPinball109` folder, `VPinballX_BGFX64.exe -play`, shared media folder, no Keep Displays,
no ROM folder). See [Creating a VPX 10.9 Emulator](https://github.com/syd711/vpin-studio/wiki/VPX-10.8.1-Migration#creating-a-vpx-109-emulator).

### Editing an Emulator

Select an emulator from the table to edit its details in the right-hand panel:

- **Emulator is active** - enables or disables the emulator entirely
- **Name (folder safe)**, **Display Name**, **Description**
- **Launch Folder** and **Games Folder**, both with a folder picker and an "open folder" shortcut
- **File Extension** (PinUP Popper) or **Executable** (PinballX)
- **Media Folder** (Popper) or **Parameters** (PinballX)
- **ROMs Folder** (Popper only)

Use **Duplicate** to clone an emulator configuration under a new name, or **Delete** to remove it (with a confirmation prompt).
Changes are only applied once you press **Save**.

<img src="screenshots/system-manager-emulator-edit-dialog.png" width="800" />

_Editing an Emulator_

A validation banner appears at the bottom of the screen if the emulator is misconfigured - for example an invalid launch,
games, media or ROMs folder, a missing file extension, or no games found for the current folder/extension combination.

### Launch & Exit Scripts

Every emulator has a dedicated script panel, which differs by frontend:

- **PinUP Popper**: three raw script editors - **Launch Script**, **VR Launch Script** and **Exit Script**. Placeholders like
  `[DIREMU]`, `[DIRGAME]`, `[GAMENAME]`, `[STARTDIR]`, `[ALTEXE]` or `[MEDIADIR]` can be inserted directly into the script text
  via the **Insert** button. Note that for VPX emulators these scripts are generated automatically on server startup - to
  customize them you have to edit the corresponding `emulator-*.bat` file in the `resources` folder of the VPin Studio Server
  directly.
- **PinballX**: discrete fields instead of raw scripts - **Script Execution Enabled**, **Wait For Exit** and **Hide Window**
  checkboxes, plus **Working Directory**, **Executable** and **Parameters** text fields.

## Screens

The Screens tab draws a canvas of your cabinet's display configuration, so you can visually compare what Windows reports,
what the frontend expects, and what VPX/PinMAME actually use - and spot misconfigurations before they cause a black screen
in-game.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/components/screens-manager.png?raw=true" width="800" />

_Screens View_

The canvas overlays four sources, each drawn in its own color:

- **Monitor** (gray) - the physical monitors reported by Windows.
- **Frontend Displays** (blue) - the displays configured in your frontend (PinUP Popper, PinballX or PinballY).
- **ScreenRes.txt Displays** (green) - the display regions defined in `screenres.txt`.
- **VPX Display** (brown) - the playfield display as VPX itself reports it. This is only shown if a VPX display is detected.

<img src="screenshots/system-manager-screens-tab-canvas-with-legend.png" width="800" />

_Screens Canvas with Source Legend_

Each source has a "Show All" checkbox plus one checkbox per individual display, so you can isolate a single source or display
to compare it against the others. These checkboxes only control what's drawn on the canvas - toggling them does not change
any actual configuration. Use the magnifier buttons in the toolbar to zoom the canvas in or out.

If a mismatch is detected, a validation banner below the canvas explains exactly what doesn't line up - for example a monitor
that isn't vertically aligned with the primary one, a monitor positioned to the left of the primary (unsupported in Popper),
or a screen's position/size in `VPinballX.ini` or `screenres.txt` not matching what the frontend has configured.

<img src="screenshots/system-manager-screens-tab-validation-errors.png" width="800" />

_Screens Validation Errors_

## DOF Tester

The DOF Tester fires the toys of your cabinet (flashers, contactors, LEDs, shaker, etc.) without starting a table.
Use it to check your wiring and to see which of your tables are part of your DOF configuration.
You find it in the **System** section of the navigation.

**This feature is experimental.** Toys may be missing or react differently than during a game.

### Requirements

The DOF Tester uses your existing DOF installation, which must already be set up for your output controllers.
The VPin Studio Server must run on Windows.

1. Open the preferences and select **Tools → DOF**.
2. Select the folder of your **DOF installation**. This is the folder that contains the `Config` folder.
   Both the ZIP and the MSI version of DOF are supported.
3. Make sure that the `Config` folder contains your DOF configuration (`directoutputconfig*.ini`). If it is missing, enter
   your **API Key** from the [DOF Config Tool](http://configtool.vpuniverse.com) and press **Synchronize**.
   You find the key there under "My Account".

The API key is only required for the synchronization. You can also copy the configuration files into the folder yourself.

### Testing Toys

1. Select a table. The **DOF Mapped** column shows which tables have a DOF configuration.
2. Set the **Test Duration** (10 to 2000 ms, the default is 200 ms).
3. Press **Test** next to a toy.

DOF can only fire table events, not single toys. Other toys that use the same event may react too, they are listed under **Also triggers**.

For tables without a DOF configuration, only the events found in the table script are shown. They can not be tested.

The DOF Tester does not change your DOF configuration. Use the DOF Config Tool to edit it.

### Custom Events

The **Custom Events** tab fires a DOF trigger when something happens in VPin Studio, e.g. the knocker for a new
highscore or a flasher sequence when an achievement is unlocked. Each custom event has:

| Field | Description |
|---|---|
| Name | Your name for the event. |
| Server Event | What fires the event: server started, frontend launched, table exited, new highscore, new #1 highscore, highscore posted to Discord or iScored, competition started or finished, achievement unlocked, badge earned, level up or active player switched. |
| Table | Events that belong to a table can be limited to one VPX table. |
| DOF Config (ROM) | The table config of your DOF configuration whose trigger is fired. Leave it empty to use the ROM of the table of the event. Events without a table need a ROM. |
| DOF Trigger | The table elements to set, e.g. `E900`, `S24` or `W5 + L88=128`. The **Toys** button offers the triggers of the toys of the selected DOF config. |
| Duration | How long the trigger stays on (10–2000 ms). |

Use **Test** to fire the trigger right away. You can set up your own triggers with a custom table config in the DOF
Config Tool, e.g. `E900` to `E999`, and use its ROM name here.

DOF can only be used by one application at a time. Events that occur while a table is played are fired after the
table has been exited. A server event fires a custom event at most once every 5 seconds.

### Troubleshooting

| Problem | Solution |
|---|---|
| The DOF installation folder is not set | Select the folder in the DOF preferences. |
| `DirectOutputComObject.dll` was not found | The selected folder is not a valid DOF installation. The file must be in the folder itself or in its `x64` or `x86` subfolder. |
| No DOF configuration files were found | Synchronize your DOF configuration in the DOF preferences. |
| Toys can not be tested while a table is running | Exit the table first. |
| A custom event is not fired | Check that it is active, that the ROM is part of your DOF configuration and the server log for errors. |
| The test reports no error, but nothing happens | Check the output controller setup of DOF and the wiring of the toy. |
| The DOF Tester is missing in the navigation | The VPin Studio Server does not run on Windows. |
