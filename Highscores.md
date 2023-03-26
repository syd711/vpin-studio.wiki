Dealing with highscores is one of the core features of the VPin Studio.
This section describes when and how new highscores are detected and processed.
Let's start with with an overview what highscore types are available for VPin tables:

## Highscore Types

The VPin Studio supports three different highscore types:

#### EM Highscores

The scores for EM tables are stored in plain text files that are located in the **VisualPinball\User** folder.
The name of the actual text file is defined in the VPX script of the table.
The VPin Studio does detect this name during the (initial) table scan, so it knows which file to parse
when looking for a highscore update.

The name of the EM highscore file is editable in the tables metadata section.
Please correct it manually if the name isn't resolved properly.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/highscores/em-name.png" width="600" />

_EM Highscore Filename_


#### NVRam Highscores

nvram files are stored in the folder **VisualPinball\VPinMAME\nvram\** and their filename always match with the ROM name
a table is using.

The VPin Studio utilizes [PINemHi](http://www.pinemhi.com/) to extract the highscores from these files.


#### VPReg.stg Highscores

The **VPReg.stg** file is located in the **VisualPinball\User** folder. The file is Windows storage file which
can be understood as a filesystem within a file. This encapsulated file system stores miscellaneous metadata of VPX tables, including
highscores or number of plays.

## Highscore Resolving



## Highscore Versioning

## Highscore Reset

See also: [Highscore Details](https://github.com/syd711/vpin-studio/wiki/Tables#highscore-details)