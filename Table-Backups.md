The Studio comes with it's own backup manager for VPX files. The backup manager works independently from the frontend
and can be used by PinUP Popper and PinballX/Y users.

> Note that the backups are only allowed for private backups. DO NOT SHARE OR PUBLISH THESE ARCHIVES.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/backups/overview.png" />

_Backups Overview_


## Authentication Providers

Before backups can be used, you have to configure an authentication provider which can be VPU or VPF.
The authentication against one of these portals ensures that you backups have a unique signature.
This should ensure that backups are not shared to the public.
Once one of the providers is configured, all backup options are available.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/backups/authentication-provider.png" width="600" />

_Authentication Provider Selection_

## Backup Folders

The VPin Studio Server has one default backup folder where tables are exported to. It is located under *./resources/vpa* in
the installation folder of the VPin Studio Server.
When the repository view is opened, this repository is selected by default:

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/backups/default-repository.png" width="500"/>

_Default Backup Folder_

Additional backup folders can be configured in the preferences. The default folder is also listed there, but is not configurable.
But if you plan to copy you backups to an USB stick, you can add the device data there and the Studio will detect the new backup location
on reload in the backup manager.


<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/backups/backup-folders.png" width="600"/>

_Backup Folder Management_


## Backup Tables

Every table backup file contains the VPX table and additional required or mandatory assets, such as the ROM file, backglass, Pup Pack, music files,
POV files and highscore data.

### Highscores

The Studio supports the creation of backups and restoring all the following highscore types:
- EM highscore text files
- VPReg.stg highscore entries
- NVRam highscore files

### Manifest Data

For backup contains an additional JSON file contains the metadata of the table.
This metadata contains the complete game info (manifest) which will be written to PinUP Popper when the archive is imported.
The backup details view shows the details of the manifest data:

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/repositories/manifest.png" width="600" />

_Backup Manifest Data_

### Details

Additionally, the archive descriptor file contains information about it's own size and which assets have been added to the backup.
This way, the user knows what the file contains before executing the actual import.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/repositories/details.png" width="600" />

_Archive File Details_


## Bundle Download

HTTP based repositores support the browsing of backups that can be downloaded from a server (e.g. your NAS) into your 
local repository and also can be directly installed afterwards.

You can selected multiple table archives and "bundle" them into one archive. 
You can upload this bundle to your webserver later on.

**Note that throught the _Export Host Id_ the table archives are bound to a table.**

You can not distribute tables to other people this way!

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/repositories/download.png" width="800" />

_Backup HTTP Download_


## Backup Upload

If you want to transfer backup files from one PC/VPin to another (e.g. prepage a table on your PC and transfer it to your VPin),
you can use the upload function to upload backup files into the default repository. You can install the table afterwards
or use the [Table Manager](https://github.com/syd711/vpin-studio/wiki/Table-Manager) to install them out of PinUP Popper.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/repositories/upload.png" width="600" />

_Backup Upload_

## Backup Restore

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/repositories/install.png" width="600" />

_Backup Restore_


## HTTP Repositories (Experimental)

The preferences of the VPin Studio supports the configuration of additional table repositories.
The idea of these repositories are, to provide backup locations for your tables on other servers or to prepare new table installations on another PCs to install these on your cabinet later on.

The preferences for table repositories can be found in the preferences section: 
[Table Repository Settings](https://github.com/syd711/vpin-studio/wiki/VPin-Studio-Preferences#repositories)

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/repositories/repositories.png" width="600" />

