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

[[https://github.com/syd711/vpin-studio/blob/main/documentation/tables/validation-states.png]]

_Table Validation State_

The validation state can be resetted by pressing the "Validate" button. This will reset
the previously "Dismiss" messages.

[[https://github.com/syd711/vpin-studio/blob/main/documentation/tables/table-validate.png]]



## Table Script Inspection

The table inspection is a small utility to take a look on the table script of every table.
The action triggers the export of the VPX table script into a temporary file and shows it to the user.
This somes in handy if for some reason the ROM name resolving fails and you want to look up the actual name.
Note that this inspection only allows to view the table script and does not modify the table in any way!

## Table Backup

The table overview has a button to backup tables into the tables repository manager.
More about the table import and backup and the table repositories can be found in the [Table Repositories](https://github.com/syd711/vpin-studio/wiki/Table-Repositories) section.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/table-export.png" width="600" />

## Table Sidebar

The table overviews left sidebar sums up the different aspects of the selected table.
It helps you gain more more insights into the tables configuration and tweak it.

### PinUP Popper Media

The media view shows the summary of your PinUP Popper media configuration of the selected table.
In combination with the table validators, it quickly reveals if you missed to configure for some tables.
Note that the simultaniously playback of different video is quite CPU consuming. If you are experiencing
performance issues here, disable the preview for a smoother navigation.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/media-view.png" width="600"/>

_PinUP Popper Media_

If you don't use some screens or audio sections from Popper, you can ignore the validation of those
in the preferences. Open the settings and go to section _**PinUP Popper Settings -> Screens**_ and disable the 
section that should be ignored.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/screen-preferences.png" width="600"/>

_PinUP Popper Screen Preferences_

If the screens are disabled, the corresponding media validators in the validator preferences section
are disabled automatically.

### Script Details

The script details section shows several information extracted from the VPX table script.
The important information to take from here is the name of the ROM. If the (correct) ROM name couldn't be extracted
from the script by the VPin Studio Server, it has to be corrected here. Otherwise the highscore extraction
and other features won't work.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/metadata-view.png" width="600"/>

### DirectB2S

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/directb2s-view.png" width="600"/>


### PUP Pack

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/pup-pack-view.png" width="600"/>

### ALT Sound

The ALT sound section shows metadata information about the installed ALT sound package, if available.
The ALT sound can be enabled/disabled there, so you don't have to start VPX to change the flag for MAME for this.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/alt-sound-view.png" width="600"/>

Additionally, the VPin Studio comes with a ALT sound CSV editor. You mainly can adjust the "duck" and "gain" values there 
to adjust the volume of the table's sound effects.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/alt-sound-editor.png" width="800"/>

### ALT Color

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/alt-color-view.png" width="600"/>


### Point Of View (POV)

"Point Of View" (POV) files allow you to configure view and physics specific parameters for a table outside the VPX editor.
The VPin Studio supports the automatic generation/extraction of these files via VPX and supports the configuration
for some of the settings that are supported by POV files.

If no POV file is found for a table, the VPin Studio offers a button to extract the POV file:

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/pov-view-1.png" width="600"/>

_POV File Extraction Button_

Once the extraction has been finished, multiple editors are shown to configure POV settings.
The details of these fields are not part of this wiki. Please consult the usual forums for questions
regarding POV.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/pov-view-2.png" width="600"/>

_POV Settings Editor_

### Highscores

The highscore section gives a complete summary about the tables highscore, including the highscore history that is generated
by the VPin Studio Server. Read more about highscores in section [Highscores](https://github.com/syd711/vpin-studio/wiki/Highscores).

The section has the additional actions:
* Scan: re-scans the highscore of the selected table
* Card: shows the current highscore card for the selected table. The card is re-generated for every call of this action.
* Reset: resets the highscore.

**ATTENTION!!!**

**Once the highscore has been deleted, it can only be restored if you have backed up your table! The VPin Studio supports the backup of tables, including their highscore. So you might want to create one before deleting your scores.**

More information of how to backup and restore tables can be found in the section [Table Repositories](https://github.com/syd711/vpin-studio/wiki/Table-Repositories).

More information about highscores can be found in the section [Highscores](https://github.com/syd711/vpin-studio/wiki/Highscores).

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/highscores-view.png" width="600"/>

_Table Highscore Details_



### Script Details

The section allows to adjust volumes via the PinUP Popper table volume control and miscellaneous other stuff.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/pinup-popper-view.png" width="600"/>


### VPin Mame

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/vpin-mame-view.png" width="600"/>

### Virtual Pinball Spreadsheet

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/vps-view.png" width="600"/>

### Default Background

The "Default Background" section shows the background image that is used when a highscore card
is generated for the table or when a competition image is generated.
The default image is resolved in this order:

* Check if the table is using a _directb2s_ file. If the file is available, extract the background image from it.
* If not _directb2s_ file is found, the video or image of Popper's media configuration is taken from screen "Backglass". The VPin Studio Server extracts an image from the video if one is available there.
* If none of the previous media is found, the PUP pack of the table (if available) is analyzed. If a default video for the backglass can be determined, an image is extracted from this video. (Because this can result in rather unexpected results, this is the last option).

Alternatively, the upload action can be used to set a default image manually.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/default-background-view.png" width="600"/>


