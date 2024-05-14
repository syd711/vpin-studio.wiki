[[https://github.com/syd711/vpin-studio/blob/main/vpin-studio-ui/src/main/resources/de/mephisto/vpin/ui/logo-128.png|alt=]]

## What is the VPin Studio?

The VPin Studio is a toolbox for Visual Pinball tables. It provides various features such as:

- table (asset) management
- table archiving
- Discord integration
- highscore card generation

**The VPin Studio only supports VPX tables and requires PinUP Popper to be installed as front end for your VPin.**

## Download & Installation

Download the latest installer from the [releases section](https://github.com/syd711/vpin-studio/releases). 

In general, the VPin Studio has a client/server architecture,
supporting the configuration of multiple VPins with one client.
That's why every release comes with two different installers:
- **Full Installer**: This installer must always be installed on the actual VPin and contains the server and the client UI.
- **Client Installer**: This installer only contains the UI client which let's you connect from any other Windows PC to your VPin.
- **VPin-Studio-Client-Linux-x64.zip**: This archive contains a VPin Studio client runnable on Linux systems.
- **VPin-Studio-Client-OSX-arm-x64.zip**:  This archive contains a VPin Studio client runnable on OSX (ARM based) systems.

**The other artifacts are only required for updates.**

## Getting Started

Visit the YouTube channel: https://www.youtube.com/@vpin-studio/videos

## Updates

### Automated Updates
The VPin Studio comes with an automated updates.
The Studio will indicate that a new update is available by showing a green download button on the header toolbar:

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/misc/update-btn.png?raw=true" width="400" />

_Update Button_

### Manual Updates

If you cabinet is not connected to the internet and you only want to use the offline features, you can simply perform
the update manually:

- Terminate the VPin Studio Server. This can easily done by right-clicking the Windows tray icon of the VPin Studio Server:

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/misc/tray.png" width="400" />

_The VPin Studio Server Tray_

- Download all zip files (*VPin-Studio.zip* and *VPin-Studio-Server.zip*) from the [releases](https://github.com/syd711/vpin-studio/releases) page of this repository.

- Unzip the two zip files and restart the server.

## Donate 

Creating and maintaing the VPin Studio takes a lot of time and resources. Please consider donating funds through ko-fi.com to support the development.

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/O4O1XEB5F)

## Discord

You have feedback or want to report a bug? Join the VPin Studio Discord server:
https://discord.gg/AMPwvAZHvy

## Bug Tracking 

Please do not hesitate to report bugs of feature requests on Github.
https://github.com/syd711/vpin-studio/issues

## Features

The given overview shows the key features and roadmap of the VPin Studio


#### Highscores
  - extraction and versioning of different highscores
  - highscore card generator (including style editing)
  - highscore backup, reset and restore

#### Table Management
  - PinUP Popper table asset management
  - table validators (PinUP Popper media validation, general config validation, ...)
  - POV export & editing
  - table script preview
  - table volume control
  - table upload
  - rom upload
  - directb2s upload
  - directb2s metadata extraction
  - directb2s preview
  - PUP pack upload and error analysis
  - PinUP Popper table metadata editor
  - table backup and restore (including highscores)
  - ALT sound upload, analysis and alt sound (2) editor
  - ALT color upload
  - basic playlist management
  - Virtual Pinball Spreadsheet integration (https://virtual-pinball-spreadsheet.web.app/)
  - Virtual Pinball Backup Manager (VPBM) integration
  - PinVol support
  - Pinemhi support

#### User Management
  - build in user management
  - Discord user management

#### Discord Integration
  - Discord channel to VPin mapping (1:1 connection) (when a group of people using 1x VPin for "offline" competitions)
  - Discord channel to VPin**s** mapping (1:n connection) (when different VPin owners want to compete against each other on one Discord server)
  - Discord user name to highscore mapping
  - BOT support:
    - request table highscore
    - request player archievements
    - request player rankings
    - request active competition
    
#### Competition Management
 - Offline Competitions (these are used for when multiple people using one VPin)
 - Online Competitions (see Discord integration)
 - Table Subscription (see Discord integration)

#### Dashboard Support
 - VPin dashboard support for UHD, WQHD and HD resolutions
 - "Recent Scores Widget": shows the latest _n_ highscores that have been created with player name info
 - "Active Online Competition Widget": shows the status of the active online competition 
 - "Active Offline Competition Widget": shows the status of the active offline competition 
 - "Player Ranking Widget": shows a leader board of all players

#### Highscore Card Generation
  - updates highscore cards on table-exit with the latest highscore
  - editor support for styling highscore cards
  - directb2s background image support


### System Manager
  - Overview about all required software components and their versions.
  - Update check and installer for all components.

### Analytics Dashboard
  - See which tables have been played how long and how often.

#### Miscellaneous
  - Automatic shutdown support for VPins
  - PinUP Popper reset support
  - Integrated dashboard overlay to show your recent scores


## Third Party Integrations

### PinUP Virtual Pinball System

https://www.nailbuster.com/wikipinup/doku.php?id=start

<img src="https://www.nailbuster.com/wikipinup/lib/exe/fetch.php?media=wiki:logo.png" width="64"/> 

### Visual Pinball Backup Manager

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/vpbm-128.png?raw=true" width="64"/> 


Download: https://github.com/mmattner/vPinBackupManagerApp/releases

Documentation: https://github.com/mmattner/vPinBackupManagerApp/wiki 


### PINemHi and PINemHi Leaderboard

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/pinemhi.png?raw=true" width="64" />

Download: http://www.pinemhi.com/

Documentation: http://www.pinemhi.com/


### Virtual Pinball Spreadsheet

<img src="https://virtual-pinball-spreadsheet.web.app/assets/vps%20logo.a05dfbbc.png" width="64" />

https://virtual-pinball-spreadsheet.web.app/


### PinVol

http://mjrnet.org/pinscape/PinVol.html

## VPX Tools

https://github.com/francisdb/vpxtool
