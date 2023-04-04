[[https://github.com/syd711/vpin-studio/blob/main/vpin-studio-ui/src/main/resources/de/mephisto/vpin/ui/logo-128.png|alt=]]

## What is the VPin Studio?

The VPin Studio is a toolbox for Visual Pinball tables. It provides various features such as:

- table archiving
- Discord integration
- highscore card generation

The VPin Studio only supports VPX tables and requires PinUP Popper to be installed as front end for your VPin.

## Download & Installation

Download the latest installer from the [releases section](https://github.com/syd711/vpin-studio/releases). 

In general, the VPin Studio has a client/server architecture,
supporting the configuration of multiple VPins with one client.
That's why every release comes with two different installers:
- **Full Installer**: this installer must always be installed on the actual VPin and contains the server and the client UI.
- **Client Installer**: this installer only contains the UI client which let's you connect from any other Windows PC to your VPin.

## Getting Started

#### Installation
[![Installation](https://i.ytimg.com/vi/qszXCkZeufg/hqdefault.jpg?sqp=-oaymwEcCNACELwBSFXyq4qpAw4IARUAAIhCGAFwAcABBg==&rs=AOn4CLB2rzXcWvyigysunjJF7SxE6pfboA)](https://www.youtube.com/watch?v=qszXCkZeufg)

#### Table Management
[![Table Management](https://i9.ytimg.com/vi/A3jd4WZF8Xg/mqdefault.jpg?v=6421c031&sqp=CMS_saEG&rs=AOn4CLBLEAVph0QB-E-_ZPymky9CvsIZqA)](https://www.youtube.com/watch?v=qszXCkZeufg)

#### Highscore Card Editing
[![Table Management](https://i9.ytimg.com/vi/j71DUuDmrzs/mqdefault.jpg?v=64231573&sqp=CMS_saEG&rs=AOn4CLAh6o7RPRALkd_YiXkiycKkMvwicA)](https://www.youtube.com/watch?v=j71DUuDmrzs)

#### Player Management
[![Player Management](
![image](https://i9.ytimg.com/vi/S6diRB7rqjU/mqdefault.jpg?v=64232fa3&sqp=CKTSsaEG&rs=AOn4CLBCDq1J0lSXbB7gW5uIZFYak-R01Q)
)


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


## Discord

You have feedback or want to report a bug? Join the VPin Studio Discord server:
https://discord.com/invite/69YqHYd3wD

## Bug Tracking 

Please do not hesitate to report bugs of feature requests on Github.
https://github.com/syd711/vpin-studio/issues

Alternatively, you can also contact me via the [Discord](https://discord.com/invite/69YqHYd3wD).

## Features

The given overview shows the key features and roadmap of the VPin Studio


#### Highscores
  - extraction and versioning of different highscores
  - highscore card generator (including style editing)
  - highscore backup, reset and restore

#### Table Management
  - table validators (PinUP Popper media validation, general config validation, ...)
  - POV export & editing
  - table script preview
  - table volume control
  - table upload
  - rom upload
  - directb2s upload
  - directb2s metadata extraction
  - table backup and restore (including highscores)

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

#### Miscellaneous
- Automatic shutdown support for VPins
- PinUP Popper reset support
