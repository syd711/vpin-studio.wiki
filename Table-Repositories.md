The term "table repository" is used here for the location where table archive files are stored.
Table repositories can be found in the tables section on the **Table Repository** tab

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/repositories/overview.png" />

_Table Repository Overview_

The VPin Studio Server has one default repository where table are exported to. It is located under *./resources/archives* in
the installation folder of the VPin Studio Server.
When the repository view is opened, this repository is selected by default:

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/repositories/default-repository.png" width="500"/>

_Repository Selector_

Additional repositores can be added in the preference section, e.g HTTP repositories where VPA files can be selected and downloaded.

**Work in progress** => the repositories are still work in progress and subject to change.

## Archive Files

Every table archive file contains the VPX table and additional required or mandatory assets, such as the ROM file, backglass, Pup Pack, music files,
POV files and highscore data.

The Studio supports (via VPBM) the creation of backups and restoring all the following highscore types:
- EM highscore text files
- VPReg.stg highscore entries
- NVRam highscore files

The VPin Studio also stores the highscore history for every exported table which will be restored on table import.

### Manifest Data

For every VPBM archive an additional JSON file is generated which contains the metadata of the archive.
This metadata contains the complete game info (manifest) which will be written to PinUP Popper when the archive is imported.
The repository details view shows the details of the manifest data:

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/repositories/manifest.png" width="600" />

_Archive Manifest Data_

### Details

Additionally, the archive descriptor file contains information about it's own size and which assets have been added to the archive.
This way, the user knows what the file contains before executing the actual import.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/repositories/details.png" width="600" />

_Archive File Details_


## Repository Settings

The preferences of the VPin Studio supports the configuration of additional table repositories.
These preferences can be found under **Table Management -> Repositories**.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/repositories/repositories.png" width="600" />

_Repository Settings_

## Archive Download

HTTP based repositores support the browsing of archives that can be downloaded from a server (e.g. your NAS) into your 
local repository and also can be directly installed afterwards.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/repositories/vpa-download.png" width="600" />

_Archive HTTP Download_


## Archive Upload

If you want to transfer archive files from one PC/VPin to another (e.g. prepage a table on your PC and transfer it to your VPin),
you can use the upload function to upload archive files into the default repository. You can install the table afterwards
or use the [Table Manager](https://github.com/syd711/vpin-studio/wiki/Table-Manager) to install them out of PinUP Popper.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/repositories/vpa-upload.png" width="600" />

_Archive Upload_

## Archive Install

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/repositories/install.png" width="600" />

_Archive Installation_
