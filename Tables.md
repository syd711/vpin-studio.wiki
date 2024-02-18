The table overview is the heart of the software and contains different
functionalities and validators that help you to get the best experience out of your VPin.
It's main task is to see, validate and improve the resolved configuration and media assets for every table.

[[https://github.com/syd711/vpin-studio/blob/main/documentation/tables/tables.png]]

_Table Overview_

## Table Scans

Right after the installation of the VPin Studio Service, an initial table scan is triggered.
This table scan has three main task:

- evaluate the ROM name of the table (or "tablename" for older EM tables) out of the VPX file
- scan the current highscore type and value and store it into the database for new highscore comparisons
- determine the default image that should be used for highscore cards and competitions

Once the scan is finished, the overall table status is visalized using a green icon if everything is fine
or a red one if one of the validators ound an issue (see also next section "Table Validation").

[[https://github.com/syd711/vpin-studio/blob/main/documentation/tables/validation-states.png]]

_Overall Table Status Icon_

A table can be rescanned everytime using the "Scan" button from the toolbar.
The action supports multi-selection, so you can re-scan multiple tables at once.

[[https://github.com/syd711/vpin-studio/blob/main/documentation/tables/table-scan.png]]

_Table Scan Button_

## Table Uploads

The Studio supports various uploads types so that you can upload all assets required for a table administrate remote.
The available upload types can be selected from the table's overview toolbar.

[[https://github.com/syd711/vpin-studio/blob/main/documentation/tables/upload-buttons.png]]

The table upload itself comes with a set of options and allows to replace existing tables with a newer one.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/uploads.png" width="500" />

## Table Data Manager

The Table Data Manager is the center where all table meta-data sources are gathered.
I helps you to setup every table correctly so that the highscores can be extracted (if supported).

### Auto-Filled Fields

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/table-manager.png" width="650" />
<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/table-manager2.png" width="650" />


When the auto-fill action of the Table Data Manager is used, the following fields will be filled:

- Game Year
- Author
- Game Version
- Numer of Players
- URL
- IPDB Number
- Game Theme
- Designed By
- Manufacturer
- Game Type
- Notes (both)
- Details

**Additionally those fields over overwritten which are mapped in the "Server Settings" section.**
The "Tags" field is not used. 


## Table Validations

The table validation ensures that all tables are setup properly and gives you hints
what configuration or assets are missing or should be adjusted. 
If specific validators do not apply to your VPin,
you can disable them in the preferences. Additionally, you can disable validations
for every table. The colored icon in front of every table indicates the overall validation state
of the table. If the icon is green, no issue was found. Otherwise check the footer information
and take the required action.

[[https://github.com/syd711/vpin-studio/blob/main/documentation/tables/validation-error.png]]
_Validation Issue Example_

_**Note that the validators are likely to change in the future. Feel free to suggest additional ones here!**_

_Table Validation State_

The validation state can be resetted by pressing the "Validate" button. This will reset
the previously "Dismiss" messages.

[[https://github.com/syd711/vpin-studio/blob/main/documentation/tables/table-validate.png]]


## Table Versions

A VPX table has different sources regarding the version information. The version can be stored 
- in the table information section inside the VPX file itself.
- inside PinUP Popper, using the "Version" field.
- through the linked VP-spreadsheet, which also provides a version field.
- in the filename (e.g. _Cirqus Voltaire (Bally 1997) VPW Mod v1.0.vpx_).

The VPin Studio comes with a version check so that when a table has an update, an update indicator is shown in front of the version:

[[https://github.com/syd711/vpin-studio/blob/main/documentation/tables/version-update-icon.png]]

The check uses the version number of the linked VP-spreadsheet table and compares it with the version number stored in PinUP Popper.
*The version stored in the table information is completely ignored here since most table authors don't curate this field.*
You version number of a VP-spreadsheet table is always part of the displayed name:

[[https://github.com/syd711/vpin-studio/blob/main/documentation/tables/vps-version.png]]

When this version does not match with the version stored in PinUP Popper (editable in the "PinUP Popper Table Settings" section),
the update indicator is shown. You can "fix" the version uploading the matching version, change the VP-spreadsheet entry or by using the "Fix Version" button, which overwrites the PinUP Popper version with the on of the VP-spreadsheed.

[[https://github.com/syd711/vpin-studio/blob/main/documentation/tables/pup-version.png]]







## Table Script Inspection

The table inspection is a small utility to take a look on the table script of every table.
The action triggers the export of the VPX table script into a temporary file and shows it to the user.
This somes in handy if for some reason the ROM name resolving fails and you want to look up the actual name.
Note that this inspection only allows to view the table script and does not modify the table in any way!

## Table Backup

The table overview has a button to backup tables into the tables repository manager.
More about the table import and backup and the table repositories can be found in the [Table Repositories](https://github.com/syd711/vpin-studio/wiki/Table-Repositories) section.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/table-export.png" width="600" />
