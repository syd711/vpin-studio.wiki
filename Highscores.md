Dealing with highscores is one of the core features of the VPin Studio.
If you want to learn more about Visual Pinball Tables and highscores take a look on this video: https://www.youtube.com/watch?v=Nv5CwiXmnEQ&t=9s&ab_channel=VPinStudio

This section describes when and how new highscores are detected and processed.
Let's start with an overview what highscore types are available for VPin tables:

## Highscore Types

The VPin Studio supports three different highscore types:

### EM Highscores

The scores for EM tables are stored in plain text files that are located in the **VisualPinball\User** folder.
The name of the actual text file is defined in the VPX script of the table.
The VPin Studio does detect this name during the (initial) table scan, so it knows which file to parse
when looking for a highscore update.

The name of the EM highscore file is editable in the tables metadata section.
Please correct it manually if the name isn't resolved properly.

**For PinUP Popper >=1.5 users: You can save the name of the text file in the PinUP Popper table field "Alt. ROM Name".
This way the name keeps being persisted, even if the table is scanned again, since this is the fallback used when the text file is looked up.**

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/highscores/em-name.png?raw=true" width="600" />

_EM Highscore Filename_


### NVRam Highscores

nvram files are stored in the folder **VisualPinball\VPinMAME\nvram** and their filename always match with the ROM name
a table is using.

The VPin Studio utilizes [PINemHi](http://www.pinemhi.com/) to extract the highscores from these files.


### VPReg.stg Highscores

The **VPReg.stg** file is located in the **VisualPinball\User** folder. The file is Windows storage file which
can be understood as a filesystem within a file. This encapsulated file system stores miscellaneous metadata of VPX tables, including
highscores or number of plays.

## Highscore Resolving

The actual highscore resolving takes place when a Game is exited from PinUP Popper.
The VPin Studio uses Poppers "Table Exit" script to invoke a REST call to the VPin Studio Server.
The call includes the name of the table that has been exited and triggers the highscore extraction
with a delay of a few seconds (to avoid concurrent write access to highscore files).
After the highscore has been extracted, the current score is stored into the database.
If the player has created a new highscore, the current score is compared with the one in the database
and corresponding change events ([Discord Notifications](https://github.com/syd711/vpin-studio/wiki/Discord-Integration#notifications)) are "fired".
Additionally, the "old" highscore is versioned.

## Highscore Versioning

Everytime a new highscore has been created, a new highscore version entry is recorded in the database.
This highscore history is used to create highscore graphs to see the progress of highscores and competitions.

## Highscore Filtering

Usually only a few people or maybe only you are playing on your cabinet. If you don't want to see any highscores from the existing ROM default highscores, create a local player in the player section and make sure that the highscore filtering is enabled in the settings.
This way, you only see your the scores of your users on Discord notifications and the dashboard.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/highscores/highscore-filter.png?raw=true" width="600" />

## Highscore Reset and Backup

The VPin Studio allows to reset highscores and even requires it for [online competitions on Discord](https://github.com/syd711/vpin-studio/wiki/Discord-Integration#multiplayer-competitions).
Of course, no one wants to loose their highscores, that's why the VPin Studio supports a full backup of tables,
including highscores and their assets, such as Popper media files, PUP packs, audio files and B2S files.

More information about backups and table repositories can be found in section [Table Repositories](https://github.com/syd711/vpin-studio/wiki/Table-Repositories).

See also: [Highscore Details](https://github.com/syd711/vpin-studio/wiki/Tables#highscore-details)

