The table overview is the heart of the software and contains different
functionalities and validators that help you to get the best experience out of your VPin.
It's main task is to see, validate and improve the resolved configuration and media assets for every table.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/tables.png?raw=true" width="800" />

_Table Overview_

## Table Scans

Right after the installation of the VPin Studio Service, an initial table scan is triggered for every table,
resolving its ROM name, highscore type and default background image and detecting any configuration issues.

See [Table Scans](https://github.com/syd711/vpin-studio/wiki/Table-Scans) for the full details on what a scan does and how to trigger one manually.

## Table Uploads

The Studio supports various uploads types so that you can upload all assets required for a table administrate remote.
The available upload types can be selected from the table's overview toolbar.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/upload-buttons.png?raw=true" width="400" />

The table upload itself comes with a set of options and allows to replace existing tables with a newer one.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/uploads.png?raw=true" width="800" />

## Table Data Manager

The Table Data Manager is the center where all table meta-data sources are gathered.
It helps you to configure every table correctly so that the highscores can be extracted (if supported).

See [Table Data Manager](https://github.com/syd711/vpin-studio/wiki/Table-Data-Manager) for the auto-fill fields and the manager's sub-tabs.

## Table Validations

The table validation ensures that all tables are configured properly and gives you hints
what configuration or assets are missing or should be adjusted.

See [Table Validations](https://github.com/syd711/vpin-studio/wiki/Table-Validations) for how validation states are shown and reset.

## Table Versions

A VPX table has different sources regarding the version information. The version can be stored 
- in the table information section inside the VPX file itself.
- inside the frontend (PinballX, PinUP Popper), using the "Version" field.
- through the linked VP-spreadsheet, which also provides a version field.
- in the filename (e.g. _Cirqus Voltaire (Bally 1997) VPW Mod v1.0.vpx_).

The VPin Studio comes with a version check so that when a table has an update, an update indicator is shown in front of the version:

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/version-update-icon.png?raw=true" width="600" />

The check uses the version number of the linked VP-spreadsheet table and compares it with the version number stored in the frontend database.
*The version stored in the table information is completely ignored here since most table authors don't curate this field.*
You version number of a VP-spreadsheet table is always part of the displayed name:

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/vps-version.png?raw=true" width="600" />

When this version does not match with the version stored in the frontend database (editable in the "Table Data Manager" section),
the update indicator is shown. You can "fix" the version uploading the matching version, change the VP-spreadsheet entry or by using the "Fix Version" button, which overwrites the version of the frontend database with the on of the VP-spreadsheed.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/pup-version.png?raw=true" width="600" />


## Table Script Editor

The table script editor allows you to customize the VB script of a VPX table from remote.
This somes in handy if for some reason the ROM name resolving fails and you want to look up the actual name.
You can either use the internal editor to edit the script or use the system default.
**Note that by default, Windows will simply try to execute .vbs files, so you have to manually set the default application that should be used by Window to open .vbs files!**.
Personally, I prefer **Visual Studio** for VBS file editing, but you can simply choose Notepad++ or any other editor of your choice and operating system.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/script-editor.png?raw=true" width="800" />
