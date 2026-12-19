[[https://github.com/syd711/vpin-studio/blob/main/vpin-studio-ui/src/main/resources/de/mephisto/vpin/ui/logo-128.png|alt=]]

## What is the VPin Studio?

The VPin Studio is a toolbox for Visual Pinball tables. It provides various features such as:

- table (asset) management
- table archiving
- Discord integration
- highscore card generation
- competitions
- achievements, badges and levels
- media recording
- webhooks and AI assistant (MCP) integration


## Download & Installation

Download the latest installer from the [releases section](https://github.com/syd711/vpin-studio/releases). 

In general, the VPin Studio has a client/server architecture,
supporting the administration of multiple VPins with one VPin Studio client.
That's why every release comes with two different installers:
- **Full Installer**: This installer must always be installed on the actual VPin and contains the server and the client UI.
- **Client Installer**: This installer only contains the UI client which lets you connect from any other Windows PC to your VPin.
- **VPin-Studio-Client-Linux-x64.zip**: This archive contains a VPin Studio client runnable on Linux systems.
- **VPin-Studio-Client-MacOS-arm64.dmg**:  This archive contains a VPin Studio client runnable on MacOS (ARM based) systems.
- **VPin-Studio-Client-MacOS-x64.dmg**:  This archive contains a VPin Studio client runnable on MacOS (Intel) systems.

**The other artifacts are only required for updates.**

## Mac OS Install Instructions

You can find installation instructions for Mac OS here: [Mac OS Install Instructions](https://github.com/syd711/vpin-studio/wiki/MacOS-Install-Instructions)

## Linux Install Instructions (Server)

You can find installation instructions for the server running on Linux here: [Linux Server Install Instructions](https://github.com/syd711/vpin-studio/wiki/Linux-Server-Installation-Instructions)

## Getting Started

New to the VPin Studio? Follow the [Get Started](https://github.com/syd711/vpin-studio/wiki/Get-Started) guide.

Visit the YouTube channel: https://www.youtube.com/@vpin-studio/videos

## Updates

### Automated Updates
The VPin Studio comes with automated updates.
The Studio will indicate that a new update is available by showing a download button on the header toolbar.
The release notes dialog lists the versions with their changes and fixes, including the ones of all versions that are
part of the update, and starts the update with **Update to x.y.z**.

### Manual Updates

**If for some reason the update process failed or the automatic update is broken for the installed version, you can easily update the server or client manually**:

- Terminate the VPin Studio Server. This can easily be done by right-clicking the Windows tray icon of the VPin Studio Server:

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/misc/tray.png?raw=true" width="400" />

_The VPin Studio Server Tray_

- Download the corresponding zip file for the client or server (*VPin-Studio.zip* and *VPin-Studio-Server.zip*) from the [releases](https://github.com/syd711/vpin-studio/releases) page of this repository. **If not mentioned otherwise, it is sufficient to replace the VPin-Studio-Server.exe file, the client can then be updated automatically!**

- Replace the corresponding files in the installation directory of the VPin Studio.
- Restart the server by double-clicking on the **VPin-Studio-Server.exe** file. The server starts windows this way, but this should not bother you. Just minimize it afterwards.
- Start the Studio client, it should connect to the new server instance now.

**If the updater is broken you need to install the fixed version manually, so that (again) for the next version the updater works as expected.**

## Donate 

Creating and maintaining the VPin Studio takes a lot of time and resources. Please consider donating through ko-fi.com to support the development.

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/O4O1XEB5F)

## Discord

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/misc/discord.jpg?raw=true" width="150" />

https://discord.gg/AMPwvAZHvy

You have feedback or want to report a bug? Join the VPin Studio Discord server!

## Bug Tracking 

Please do not hesitate to report bugs of feature requests on Github.
https://github.com/syd711/vpin-studio/issues
You can also get in contact using the Discord server above.

## Features

| Area | Pages |
|---|---|
| Tables | [Table Overview](https://github.com/syd711/vpin-studio/wiki/Table-Overview), [Table Sidebar](https://github.com/syd711/vpin-studio/wiki/Table-Sidebar), [Table Data Manager](https://github.com/syd711/vpin-studio/wiki/Table-Data-Manager), [Table Asset Manager](https://github.com/syd711/vpin-studio/wiki/Table-Asset-Manager), [Table Validations](https://github.com/syd711/vpin-studio/wiki/Table-Validations), [Table Scans](https://github.com/syd711/vpin-studio/wiki/Table-Scans), [Playlists](https://github.com/syd711/vpin-studio/wiki/Playlists), [Table Statistics](https://github.com/syd711/vpin-studio/wiki/Table-Statistics) |
| Backglasses and media | [Backglass Manager](https://github.com/syd711/vpin-studio/wiki/Backglass-Manager), [Media Recorder](https://github.com/syd711/vpin-studio/wiki/Media-Recorder), [Importing Visual Pinball Archives](https://github.com/syd711/vpin-studio/wiki/Importing-Visual-Pinball-Archives) |
| Backups and files | [Table Backups](https://github.com/syd711/vpin-studio/wiki/Table-Backups), [VPXZ Files](https://github.com/syd711/vpin-studio/wiki/VPXZ-Files), [VPX 10.8.1 Migration](https://github.com/syd711/vpin-studio/wiki/VPX-10.8.1-Migration), [Data Export](https://github.com/syd711/vpin-studio/wiki/Data-Export) |
| Highscores and players | [Highscores](https://github.com/syd711/vpin-studio/wiki/Highscores), [Highscore Cards](https://github.com/syd711/vpin-studio/wiki/Highscore-Cards), [Players](https://github.com/syd711/vpin-studio/wiki/Players), [Achievements](https://github.com/syd711/vpin-studio/wiki/Achievements) |
| Competitions | [Competitions](https://github.com/syd711/vpin-studio/wiki/Competitions), [iScored](https://github.com/syd711/vpin-studio/wiki/iScored), [World of Virtual Pinball](https://github.com/syd711/vpin-studio/wiki/WOVP-Integration-%E2%80%90-World-Of-Virtual-Pinball-Challenges), [VPin Mania](https://github.com/syd711/vpin-studio/wiki/Mania) |
| On the cabinet | [Dashboard / Overlay](https://github.com/syd711/vpin-studio/wiki/Dashboard), [Pause Menu](https://github.com/syd711/vpin-studio/wiki/VPin-Studio-Preferences#pause-menu-preferences), [Notifications](https://github.com/syd711/vpin-studio/wiki/VPin-Studio-Preferences#notifications), [VR Support](https://github.com/syd711/vpin-studio/wiki/VR-Support) |
| System | [System Manager](https://github.com/syd711/vpin-studio/wiki/System-Manager), [Connection Manager](https://github.com/syd711/vpin-studio/wiki/Connection-Manager), [Jobs](https://github.com/syd711/vpin-studio/wiki/Jobs), [Preferences](https://github.com/syd711/vpin-studio/wiki/VPin-Studio-Preferences), [Theming](https://github.com/syd711/vpin-studio/wiki/Theming) |
| Integrations | [Discord](https://github.com/syd711/vpin-studio/wiki/Discord-Integration), [Webhooks](https://github.com/syd711/vpin-studio/wiki/Webhooks), [AI Assistants (MCP)](https://github.com/syd711/vpin-studio/wiki/AI-Assistants), [Preference Menu Hooks](https://github.com/syd711/vpin-studio/wiki/Preferences-Hooks) |

## Third Party Integrations

### PinUP Virtual Pinball System

https://www.nailbuster.com/wikipinup/doku.php?id=start

<img src="https://www.nailbuster.com/wikipinup/lib/exe/fetch.php?media=wiki:logo.png" width="64"/> 

### PINemHi and PINemHi Leaderboard

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/pinemhi.png?raw=true" width="64" />

Download: http://www.pinemhi.com/

Documentation: http://www.pinemhi.com/

### iScored

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/misc/iscored.png?raw=true" width="150" />

https://www.iscored.info/


### World of Virtual Pinball (WOVP)

<img src="https://worldofvirtualpinball.com/Apps/WorldOfVp/Content/img/logo.png" />

https://worldofvirtualpinball.com/en


### Virtual Pinball Spreadsheet

<img src="https://virtualpinballspreadsheet.github.io/favicon.png" width="64" />

https://virtual-pinball-spreadsheet.web.app/


### PinVol

http://mjrnet.org/pinscape/PinVol.html

### VPX Tools

https://github.com/francisdb/vpxtool

### DOFLinx

https://github.com/DOFLinx/DOFLinx

### PUP Pack Screen Tweaker

https://github.com/matiou11/PupPackScreenTweaker