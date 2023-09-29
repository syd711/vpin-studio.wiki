The term "table repository" is used here for the location where table backup files are stored.
Table repositories can be found in the tables section on the **Table Repository** tab

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/repositories/overview.png" />

_Table Repository Overview_

The VPin Studio Server has one default repository where table are exported to. It is located under *./resources/archives* in
the installation folder of the VPin Studio Server.
When the repository view is opened, this repository is selected by default:

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/repositories/default-repository.png" width="500"/>

_Repository Selector_

Additional repositores can be added in the preference section, e.g HTTP repositories where backup files can be selected and downloaded.

**Work in progress** => the repositories are still work in progress and subject to change.

## Backup Files

Every table backup file contains the VPX table and additional required or mandatory assets, such as the ROM file, backglass, Pup Pack, music files,
POV files and highscore data.

The Studio supports (via VPBM) the creation of backups and restoring all the following highscore types:
- EM highscore text files
- VPReg.stg highscore entries
- NVRam highscore files

The VPin Studio also stores the highscore history for every exported table which will be restored on table import.

### Manifest Data

For every VPBM backup an additional JSON file is generated which contains the metadata of the backup.
This metadata contains the complete game info (manifest) which will be written to PinUP Popper when the archive is imported.
The repository details view shows the details of the manifest data:

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/repositories/manifest.png" width="600" />

_Archive Manifest Data_

### Details

Additionally, the archive descriptor file contains information about it's own size and which assets have been added to the backup.
This way, the user knows what the file contains before executing the actual import.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/repositories/details.png" width="600" />

_Archive File Details_


## Backup Download

HTTP based repositores support the browsing of backups that can be downloaded from a server (e.g. your NAS) into your 
local repository and also can be directly installed afterwards.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/repositories/download.png" width="600" />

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

The preferences for table repositories can be found under **Table Management -> Repositories**.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/repositories/repositories.png" width="600" />

_Repository Settings_

Note that inside the preferences, the cabinet's local repository cannot be customized. This repository must exist to create and restore backups. 
But the settings allow to create new HTTP repositories which point to a folder on a HTTP server. This folder may be protected with basic HTTP authentication, but this is optional.

To fill the HTTP repository with your backups, you have to upload your backups from your local backup folder to the configured HTTP server:

- Open a tool to upload files to your HTTP server, e.g. **Total Commander** if your server works with FTP.
- Open the folder "resources/archives/backups/Visual Pinball X" of your VPin Studio installation.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/repositories/backup-resources.png" width="400" />

- Select all **.vpinzip** and all **.json** files and the **descriptor.json** for uploading OR use the **Bundle** option from the toolbar.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/repositories/ftp-upload.png" width="600" />

When finished, you can select the HTTP repository view in the VPin Studio's and you will the the tables you have uploaded.
You now can first download and then install every of these tables anytime again.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/repositories/copy-from-repository.png" width="600" />

**IMPORTANT REMARKS**

- The file **descriptor.json** contains the full list of tables to be displayed when the repository view for this folders is read. So if the files of the HTTP folder do not match with this file, adapt the JSON data inside it manually.
- You can only use the downloaded backups for the designated VPin installation. The VPBM archives only work with the configured target key, so you cannot distribute the archives to "random" installations.
