The term "table repository" is used here for the location VPA files (Visual Pinball Archives) can be stored.
Table repositories can be found in the tables section on the **Table Repository** tab

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/repositories/overview.png" />

_Table Repository Overview_

The VPin Studio Server has one default repository where table are exported to. It is located under *./resources/vpa* in
the installation folder of the VPin Studio Server.
When the repository view is opened, this repository is selected by default:

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/repositories/default-repository.png" width="500"/>

_Repository Selector_

Additional repositores can be added in the preference section, e.g HTTP repositories where VPA files can be selected and downloaded.

**Work in progress** => the repositories are still work in progress and subject to change.

## VPA Files

The files stored in the repository/repositories are so called VPA files. VPA is the abbrevation for "Visual Pinball Archive".
Every VPA file contains the VPX table and additional required or mandatory assets, such as the ROM file, backglass, Pup Pack, music files,
POV files and highscore data.

The VPA Studio supports also creation of backups and restoring all the following highscore types:
- EM highscore text files
- VPReg.stg highscore entries
- NVRam highscore files

The VPin Studio also stores the highscore history for every exported table which will be restored on table import.

**Note that intention of the file format is solely for easily creating backups and restore tables of your VPin!!!**

### Manifest Data

Every VPA file contains an additional JSON file which contains the metadata of the archive.
This metadata contains the complete game info (manifest) which will be written to PinUP Popper when the VPA file is imported.
The repository details view shows the details of the manifest data:

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/repositories/manifest.png" width="600" />

_VPA Manifest Data_

### Details

Additionally, the VPA file contains information about it's own size and which assets have been added to the archive.
This way, the user knows what the file contains before executing the actual import.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/repositories/details.png" width="600" />

_VPA Details_


## Repository Settings

The preferences of the VPin Studio supports the configuration of additional table repositories.
These preferences can be found under **Table Management -> Repositories**.

**Work in progress -> the repository management is still under construction**

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/repositories/repositories.png" width="600" />

_Repository Settings_

## VPA Download

**Work in progress -> no documentation or tooling for HTTP based repositories available yet**

HTTP based repositores support the browsing of VPA archives that can be downloaded from a server (e.g. your NAS) into your 
local repository and also can be directly installed afterwards.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/repositories/vpa-download.png" width="600" />

_VPA Download_


## VPA Upload

If you want to transfer VPA files from one PC/VPin to another (e.g. prepage a table on your PC and transfer it to your VPin),
you can use the upload function to upload VPA files into the default repository. You can install the table afterwards
or use the [Table Manager](https://github.com/syd711/vpin-studio/wiki/Table-Manager) to install them out of PinUP Popper.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/repositories/vpa-upload.png" width="600" />

_VPA Upload_

## VPA Install

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/repositories/install.png" width="600" />

_VPA Install_
