The navigation of the preferences on the left groups the pages into sections; use **Find a setting…** at the top to
jump to a page by name.

| Section | Pages |
|---|---|
| VPin Studio | Cabinet, Client, Server, Backups ([Table Backups](https://github.com/syd711/vpin-studio/wiki/Table-Backups#backup-folders)), Integrations ([Webhooks](https://github.com/syd711/vpin-studio/wiki/Webhooks)), [VR](https://github.com/syd711/vpin-studio/wiki/VR-Support), [Achievements](https://github.com/syd711/vpin-studio/wiki/Achievements), [AI assistants (MCP)](https://github.com/syd711/vpin-studio/wiki/AI-Assistants), [VPX Mobile](https://github.com/syd711/vpin-studio/wiki/VPXZ-Files) |
| In-game | Controller setup, Overlay, Pause menu, Notifications |
| Frontend | Popper / PinballX / PinballY settings, Media sources |
| Validators & tagging | Screens, Tables, Backglasses ([Table Validations](https://github.com/syd711/vpin-studio/wiki/Table-Validations)) |
| Highscores & players | [Highscore cards](https://github.com/syd711/vpin-studio/wiki/Highscore-Cards), Highscores, Player ranking |
| Discord | [Bot settings, Bot FAQ, Discord client](https://github.com/syd711/vpin-studio/wiki/Discord-Integration) |
| Tools | [Backglass server, DOF, DOFLinx, DMD device, VPin MAME, PINemHi, PinVol & volume](https://github.com/syd711/vpin-studio/wiki/3rd-Party-Preferences) |
| Online services | [iScored](https://github.com/syd711/vpin-studio/wiki/iScored), [Virtual Pinball Spreadsheet](https://github.com/syd711/vpin-studio/wiki/3rd-Party-Preferences#virtual-pinball-spreadsheet), [World of Virtual Pinball](https://github.com/syd711/vpin-studio/wiki/WOVP-Integration-%E2%80%90-World-Of-Virtual-Pinball-Challenges) |
| Help & support | Shortcuts, Report a bug |

Pages of features that are not available for your setup (e.g. Windows-only tools on a Linux server, or the
notifications in standalone mode) are hidden. The [VPin Mania](https://github.com/syd711/vpin-studio/wiki/Mania)
settings have their own preferences window.

## Cabinet Settings

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/preferences/name-and-avatar.png?raw=true" width="600" />


## Client Settings

The client settings page offers different options to adapt the appearance of the VPin Studio client, such as enabling/disabling
the available emulators:

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/preferences/emulators.png?raw=true" width="500" />

_Emulator Settings_

Additionally, the available **Table Overview** columns and sections can be toggled on/off:

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/preferences/ui-options.png?raw=true" width="700" />

_Table Overview Settings_

<img src="screenshots/preferences-table-overview-columns.png" width="700" />

_Visible Table Columns & Sidebar Sections_


The **Network Share**

You can configure the system folder buttons (yellow icons) so that these are available on remote clients too.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/preferences/network-share.png?raw=true" width="700" />

## Media Sources

Media Sources configure additional locations the VPin Studio searches when auto-filling or looking up table assets.
Besides the built-in sources (PinUP Popper's own media, PinballX, tutorial videos, the SuperHac ROM repository and,
if [VPin Mania](https://github.com/syd711/vpin-studio/wiki/Mania) is enabled, its logo repository - all listed as
"Provided" and always available), you can **Add** your own local folder as a source:

- **Name** - a display name for the source.
- **Folder** - the folder location on your cabinet.
- **Enabled** - whether the source is currently active.
- **Search Strategy** - either **Auto-Detect** (the asset type is guessed from the file's name and path; files that
  can't be matched are excluded) or **Selected Screens** (the source is only used for the frontend screens/asset
  types you explicitly check - if none are checked, it's used for all of them).

Built-in web sources can be enabled/disabled and scoped to specific screens the same way, but their location isn't
editable since it's provided by the VPin Studio itself. Disabled sources are not offered in the
[Table Asset Manager](https://github.com/syd711/vpin-studio/wiki/Table-Asset-Manager).

<img src="screenshots/preferences-media-sources.png" width="700" />

_Media Sources_

<img src="screenshots/preferences-media-sources-add-dialog.png" width="700" />

_Adding a Media Source_

### VPinPlay Media

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/preferences/vpinplay.png?raw=true" width="600" />

_VPinPlay Media Source_

The media library of [media.vpinplay.com](https://media.vpinplay.com) can be searched in the Table Asset Manager for
wheels, logos, info, help, audio, topper and loading media. The source is disabled until you enter your personal
**API key**: edit the **VPinPlay Media** entry of the media sources and enter the key, which you get on the website
after logging in. The key is checked when it is saved; if it is rejected, check the key and the internet connection of
the VPin Studio server.

## Server Settings

### Automatic Shutdown

The automatic shutdown option is a useful tool when you want to make sure that your VPin isn't turned on and idle for too long.
If the VPin does not register a key input for _n_ minutes, it will shutdown automatically.
Note that this shutdown countdown is resetted for every HTTP request that is done by the VPin Studio.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/preferences/auto-shutdown.png?raw=true" width="600" />

### Server Options

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/preferences/server-options.png?raw=true" width="600" />

<img src="screenshots/preferences-full-screen.png" width="600" />

_Server Options_

### Drop-In Folder

A watched folder for quick table/asset installs - drop a file into it and, once it's finished downloading/copying,
it shows up in the Drop-In Assets menu in the header toolbar ready to install. Enable it, pick the folder to watch,
and choose what should happen to a file once it has been installed: do nothing, move it to a folder (optionally into
a per-table subfolder), ask for a folder every time, or delete it (optionally to the recycle bin).

<img src="screenshots/preferences-drop-in-folder.png" width="700" />

_Drop-In Folder Settings_

### Studio Backup & Restore

This backs up your VPin Studio **configuration**, not your tables - for table backups see
[Table Backups](https://github.com/syd711/vpin-studio/wiki/Table-Backups). Use **Create Backup** to write a single
JSON file (`VPin-Studio-Backup[date-time].json`) containing your preferences, players, VPS comments and per-table
notes/mappings. The server also creates one of these automatically whenever a minor version upgrade is detected.

<img src="screenshots/preferences-studio-backup.png" width="500" />

_Backup Actions_

**Restore Backup** lets you select a backup file and choose exactly what to restore - Preferences (note: this
includes sensitive data like your Discord bot token), Players, Virtual Pinball Spreadsheet Comments, Table Data
(optionally narrowed further to Notes, VPS Mappings, Highscore Card Settings and Table Version), PinVol.ini Files and
your pinemhi.ini file. Restoring is selective - only the sections you check are applied, and table data is matched
back onto tables by filename. **No media (images, videos, screenshots) is included in this backup.**

<img src="screenshots/preferences-backup-restore.png" width="500" />

_Restore Backup Dialog_

## Popper Settings

This page lets you tweak PinUP Popper behavior that normally has to be set through its own "Custom Options" script
box. All changes are written there for you and applied on next launch. A few of the more commonly needed ones:

| Setting | Effect |
|---|---|
| Autostart PinUP Menu with VPin Studio Server | Starts Popper with the server, so you no longer need Popper's own autostart. |
| Return To Next | Advances to the next game when you return to the game selection screen. |
| No System Favourites / No System Playlists | Hides the built-in auto-generated Favourites/most-played playlists. |
| 'Play Only' Mode | Enables a child-lock style restricted mode once Popper is running. |
| Pause Displays On Load / Pause Playfield On Load | Pauses displays (or just the playfield) while a table loads, for speed - disable the playfield one if your loading videos should play seamlessly. |
| Attract Mode On Start | Popper starts on a random/attract-mode game instead of the last-used one. |
| Mute Launch Audio | Mutes table audio during the launch sequence. |
| Watchdog | *Experimental.* Monitors the playfield media player on 24/7 cabinets and restarts Popper if it crashes. |
| Emulator Exit Count | Number of exit-key presses required to close the emulator (1-3). |
| Return Delay | Delay in ms before the menu reappears after a game closes, to let DMD/DOF devices re-initialize. |
| Rapid Fire Count | Suppresses accidental repeated next/previous key presses beyond this count. |
| Auto Exit Emulator | Automatically returns to Popper after N seconds without any input inside the emulator. |
| Intro Skip | Automatically stops the intro video after N seconds. |
| Launch Timeout | How long Popper waits before hiding itself after launching a table - increase this for slow-loading tables (e.g. Future Pinball). |
| Loading Fade Out Mode | Normal, fade out video and audio, or keep playing the loading video until it ends or a key is pressed. |

Other available toggles include Show Info In Game, Pop Up Hide On Any Key, Joystick Axis Move, Volume Change, Use Alt
Wheels, Default Media Directory, Wheel Animation Time and Wheel Update Speed.

<img src="screenshots/preferences-popper-settings.png" width="700" />

_Popper Settings_

## Controller Setup

The controller setup must be started on the cabinet itself. It configures the keys for the pause menu and overlay.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/preferences/controller-setup.png?raw=true" width="600" />

You can also bind a **reset key** which will kill all emulators and restart the frontend, and a **Switch Player** key
which selects the next [active player](https://github.com/syd711/vpin-studio/wiki/Players#active-player).

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/preferences/controller-bindings.png?raw=true" width="600" />

### Press Twice

Every action key (reset, overlay, screenshot, pause, recording, VR toggle and switch player) has a **Press Twice**
option. A key with this option only reacts when it is pressed twice in a row, e.g. to avoid an accidental reset when the
key is also used for something else.

- **Double press interval**: The maximum time in milliseconds between the two presses (default: 250 ms). Keep it larger
  than the input debounce time of the [Pause Menu Preferences](#pause-menu-preferences).
- An open pause menu is always closed with a single press of the pause key.


## Pause Menu Preferences

The pause menu is a custom menu that is used to pause VPX and show additional information about the table that is currently played.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/pause-menu/menu1.png?raw=true" width="400" />

The menu item are created using the existing assets from the "help", "other2" and "info" folders of PinUP Popper.
Note that **all** assets from these folders are loaded and provided as individual menu items in the menu.
These assets can be images or videos. The menu will show or play them once the menu is selected.

Additionally, the Virtual-Pinball-Spreadsheet is used to look up available tutorials for the table and provide tutorial menu entries for them.

<img src="https://raw.githubusercontent.com/syd711/vpin-studio/main/documentation/preferences/pause-menu.png?raw=true" width="700" />

#### Pause Menu & Tutorial Videos

Tutorial videos are streamed and played natively inside the pause menu itself - there is no
dependency on Chrome or any other browser being installed on the VPin, and no separate browser
process is launched for them.
In order for these videos to appear in the pause menu navigation, you have to make sure, that the VPS mapping table is set.
You can do that inside the **Table Data Manager** or in the VPS sidebar section, because these tutorial videos are mapped
in the Virtual Pinball Spreadsheet.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/vps/vps-mapping.png?raw=true" width="600" />

## Overlay Preferences

The overlay is a full-screen dashboard (latest highscores, player ranking, competitions or an external web page) on the
screen selected on this page. It can be shown when the frontend starts (**Show Overlay on Startup**) and with the
overlay button, which must be mapped in the **Controller setup** preferences.

- The overlay is hidden when a table is launched or the frontend exits. The overlay button still opens it during a game.
- With **Show pause menu instead of overlay** (pause menu preferences), the pause button shows the overlay while no
  table is running.
- **Test Overlay** shows the overlay with the current settings for 10 seconds. Changes, including the screen, are used
  the next time the overlay is shown; no restart is needed.

### Overlay Designs

You can choose from different designs for your overlay. The designs differ in the widgets that are displayed.
Additionally, you can choose a design with an embedded external URL. This can be used e.g. to embed a iscored.info dashboard.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/preferences/overlay-designs.png?raw=true" width="700" />


## Notifications

The VPin Studio can show small on-screen notifications for a number of events, independent of the Discord
notifications described in [Discord Notifications](https://github.com/syd711/vpin-studio/wiki/Discord-Integration#discord-notifications).
Each event type has its own toggle, so you can enable only the ones that are useful for your setup:

- New highscore created
- Highscore checked (table exited, no new highscore found)
- Studio/server startup
- iScored score submission
- Discord activity
- Competition start / end
- Generic desktop notifications
- Recording start / recording end (see [Media Recorder](https://github.com/syd711/vpin-studio/wiki/Media-Recorder#in-game-recorder))

For the notification popup itself you can configure the display duration, the screen offset and the target screen
it should appear on. Use **Test Notification** to preview a notification with the current settings. If the
notification could not be shown right away, a hint tells you why (queued behind other notifications, notifications
disabled, not supported on this system, or failed).

Notifications for highscores are only shown for real play: highscores found when a table is launched, by the initial
scan or by replayed events don't create notifications. Achievement notifications of several tracked players are combined.

<img src="screenshots/preferences-notifications.png" width="700" />

_Notification Settings_

## Score Format

These options are on the **Highscores** page.

**Filter Highscores** restricts which highscores are processed for events and the dashboard to only those whose
initials match one of your configured [players](https://github.com/syd711/vpin-studio/wiki/Players) - handy if
strangers' initials from ROM default highscores keep showing up. See [Highscore Filtering](https://github.com/syd711/vpin-studio/wiki/Highscores#highscore-filtering)
for more detail.

This page also has a **Download NVRams** button. "Resetted" nvram files (which lower the score threshold needed to
register as a new highscore) are normally downloaded automatically on server startup - use this button to force a
re-download on demand.

## Shortcuts

A read-only reference of every keyboard shortcut available in the table overview and elsewhere in the Studio client
(nothing on this page is rebindable). The most useful ones:

| Shortcut | Action |
|---|---|
| F2 – F8 | Open Tables / Backglasses / VPS Tables / Statistics / Backups / VPX Mobile / Media Recorder |
| Ctrl+O | Open the table details dialog |
| Ctrl+I | Open the table assets dialog |
| Ctrl+M | Toggle between the asset and the table management view |
| Ctrl+D | Open the table's Virtual Pinball Spreadsheet entry |
| Ctrl+W | Reset the VPS update indicator |
| Ctrl+U | Upload and import a table |
| Ctrl+R | Force-reload the selected table(s) |
| Ctrl+J | Scan the selected table(s) |
| Ctrl+L | Launch the selected table |
| Ctrl+B | Backup the selected table(s) |
| Ctrl+T | Tag the selected table(s) |
| Ctrl+E | Open the event log of the table |
| Alt+E | Enable/disable the table |
| Ctrl+F | Focus the search field |
| Ctrl+K | Kill all frontend and VPX processes |
| Ctrl+Shift+A / Ctrl+Shift+D | Activate / deactivate the selected tables |
| Delete | Delete the selected table(s) |

There are also three window-resize shortcuts (Ctrl+Alt+H/W/S for FullHD/WQHD/HD ready) and Ctrl+Alt+U to reopen the
latest release notes.

<img src="screenshots/preferences-shortcuts.png" width="700" />

_Shortcuts Reference_


