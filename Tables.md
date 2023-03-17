The table management is the heart of the software and contains different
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



## Table Validations

The table validation ensures that all tables are setup properly and that
all highscores can be read. If specific validators do not apply to your VPin,
you can disable them in the preferences. Additionally, you can disable validations
for every table.

[[https://github.com/syd711/vpin-studio/blob/main/documentation/tables/table-validate.png]]

[[https://github.com/syd711/vpin-studio/blob/main/documentation/tables/validation-states.png]]

[[https://github.com/syd711/vpin-studio/blob/main/documentation/tables/validation-error.png]]
_Validation Issue Example_

## Table Script Inspection

## Table Import/Export

[[https://github.com/syd711/vpin-studio/blob/main/documentation/tables/table-export.png]]

## Media View

[[https://github.com/syd711/vpin-studio/blob/main/documentation/tables/media-view.png]]



