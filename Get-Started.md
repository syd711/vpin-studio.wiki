This guide takes you from the download to a clean table overview: install the VPin Studio, find out what the
red icons mean, add missing media and turn off the checks you don't need.

> **The term "frontend" in this guide is used for PinUP Popper, PinballX and PinballY**.

## 1. Install the VPin Studio

The VPin Studio consists of a server, which runs on your cabinet, and a client, which is the user interface.

1. Download the **Full Installer** from the [releases page](https://github.com/syd711/vpin-studio/releases) and run it
   **on your cabinet**. It contains the server and the client.
2. Keep the option to launch the VPin Studio checked on the last page of the installer.

To manage the cabinet from another Windows PC too, run the **Client Installer** there. For other systems, see the
[MacOS](https://github.com/syd711/vpin-studio/wiki/MacOS-Install-Instructions) and
[Linux server](https://github.com/syd711/vpin-studio/wiki/Linux-Server-Installation-Instructions) instructions.

## 2. Install the Service

The server isn't running yet, so the VPin Studio starts with the launcher. Press **Install Service** in the
**This PC** section.

<img src="screenshots/get-started-launcher.png" width="700" />

_VPin Studio Launcher_

Select your **Frontend Type** and check the **Frontend Installation Folder**:

| Frontend Type | Folder to select |
|---|---|
| PinUP Popper (1.5 or higher) | The **PinUPSystem** folder, which contains _PinUpMenu.exe_ |
| PinballX | The folder that contains _PinballX.exe_ |
| PinballY | The folder that contains _PinballY.exe_ |
| Standalone (no frontend) | The folder of your Visual Pinball X installation |

<img src="screenshots/get-started-install-service.png" width="700" />

_Service Installation_

Press **Install Service** to confirm. The server adjusts the game launch and exit scripts of the selected frontend.
Once it is running, all tables are scanned, which can take a while for large collections. The table overview
opens afterwards. From now on, the server starts together with Windows.

On another PC, you don't install the service. Select your cabinet in the **Connections** list and press **Connect**
(see [Connection Manager](https://github.com/syd711/vpin-studio/wiki/Connection-Manager)).

## 3. The Table Overview

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/tables.png?raw=true" width="800" />

_Table Overview_

- The **table list** in the center shows the tables of the selected emulator.
- The **filters** above the list (**All**, **Ready**, **Needs attention**, **Disabled**) show how many tables are in which state.
- The **table details** on the right show the media, backglass, highscores and other files of the selected table.
- The **message** below the list explains what is wrong with the selected table.

All columns and actions are described in [Table Overview](https://github.com/syd711/vpin-studio/wiki/Table-Overview).

### What the Error Indicators Mean

Many red icons after the first scan are normal. They don't mean that a table is broken: a missing wheel image is
reported the same way as a missing ROM.

| Status column | Meaning |
|---|---|
| No icon, or a green check mark | No issues found. The check mark is off by default and can be enabled in the [client settings](#6-change-the-language-and-font-size). |
| Red exclamation mark | The table has at least one issue. |
| Grey icon and grey text | The table is disabled in the frontend. |

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/validation-states.png?raw=true" width="500" />

_Table With an Issue_

Select a table with a red icon to see the issue below the list. Only one issue is shown at a time, so another one may
appear after you have fixed the first.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/validation-error.png?raw=true" width="800" />

_Issue of the Selected Table_

You can either fix the issue or hide it:

- **Dismiss** ignores this issue for the selected table only.
- **Dismiss All …** lets you select several issues of the table to ignore.
- The **gear** button opens the settings of the validators, where you can turn off the check for all tables.

## 4. Configure the Screen Assets

Screen assets are the images, videos and sounds your frontend shows for a table, such as the wheel image or the
playfield video. The **Backglass** asset is also one of them. It is not the _.directb2s_ file that is used while playing.

Select a table and press **Ctrl+I** to open the Asset Manager:

1. Select a screen on the left. Screens that have media are green.
2. Select one of the search results and press **Download**, or use **Upload** to add your own file.
3. Continue with the next screen, or use the arrows at the top to switch to another table.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/asset-manager.png?raw=true" width="800" />

_Asset Manager_

### Find Missing Assets

Press **Ctrl+M** to switch the table overview to the **Asset Manager View**. It shows one column per screen. Click an
icon to edit the media of that screen, and press **Ctrl+M** again to go back.

<img src="screenshots/get-started-asset-view.png" width="800" />

_Asset Manager View_

| Icon | Meaning |
|---|---|
| White | The media exists and has the expected type. |
| Grey | There is no media, but none is required. |
| Red | Required media is missing, has the wrong type, or exists although the screen should be empty. |

What is required depends on the screen validators, which are explained in the next section. See
[Table Asset Manager](https://github.com/syd711/vpin-studio/wiki/Table-Asset-Manager) for more details about the dialog.

## 5. Configure the Validators

Validators are the checks behind the red icons. Adapt them to your cabinet, so that only issues you care about are
reported. Open the preferences with the gear button in the upper right corner and go to **Validators & Tagging**.

### Screen Media Validators

The **Screens** page defines which media every table should have. **Start here**, because this usually removes most of
the red icons. The page is not available for standalone installations.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/screen-preferences.png?raw=true" width="700" />

_Screen Validators_

Uncheck all screens your cabinet doesn't have, e.g. the **Topper**. This also hides the screen in the Asset Manager
View and disables it in the [Media Recorder](https://github.com/syd711/vpin-studio/wiki/Media-Recorder).

For the other screens, select a **Preference** and the **Preferred Media** (audio, image, video, or image or video):

| Preference | An issue is reported if... |
|---|---|
| mandatory | there is no media, or it doesn't have the preferred type. |
| optional | there is media, but it doesn't have the preferred type. |
| empty | there is any media. |

By default, the playfield, backglass, loading and wheel media are mandatory.

### Table Validators

The **Tables** page contains the checks for the table files and their configuration.

<img src="screenshots/get-started-table-validators.png" width="700" />

_Table Validators_

| Section | What is checked |
|---|---|
| Configuration Validators | The VPX file and the ROM exist and are valid, and settings such as the NVOffset are correct. |
| Script Validators | The table script, e.g. if it calls [Controller.stop](https://github.com/syd711/vpin-studio/wiki/Highscores-are-not-written---Controller.stop-Function), which is required to save highscores. |
| MAME Settings Validators | The VPinMAME settings match the installed ALT Sound and ALT Color files. |
| Virtual Pinball Spreadsheet Validators | The table is matched with the Virtual Pinball Spreadsheet (VPS), and the ALT Color, ALT Sound and PUP packs listed there are installed. |
| Additional Media Validators | Files of the installed ALT Sound and PUP packs or the music are missing. |

Keep the file and ROM checks enabled, since these issues can prevent a table from working. If you don't use ALT Color,
ALT Sound or PUP packs, uncheck their Virtual Pinball Spreadsheet checks. The two checks marked as _expensive_ and
**Force Stereo** are disabled by default.

### Validate Again

To bring back dismissed issues, select the tables and press the **Validate** button (check mark) in the toolbar.

See [Table Validations](https://github.com/syd711/vpin-studio/wiki/Table-Validations) for more details.

## 6. Change the Language and Font Size

Open the preferences and go to **VPin Studio -> Client**.

<img src="screenshots/get-started-client-settings.png" width="700" />

_Client Settings_

- **Language**: English, Portuguese, Spanish, German, French or Italian. The client has to be restarted to apply the change.
- **Font Size**: 10 to 18 px, the default is 14 px. You can also change it anywhere with **Ctrl +** and **Ctrl -**, and reset it with
  **Ctrl+0**.

The same page lets you change the theme and select the columns of the table overview.

## Next Steps

- [Create a backup of your tables](https://github.com/syd711/vpin-studio/wiki/Table-Backups)
- [Record missing media](https://github.com/syd711/vpin-studio/wiki/Media-Recorder)
- [Set up highscore cards](https://github.com/syd711/vpin-studio/wiki/Highscore-Cards)
- Something doesn't work? See [Troubleshooting](https://github.com/syd711/vpin-studio/wiki/Troubleshooting) or ask on
  [Discord](https://discord.gg/AMPwvAZHvy).
