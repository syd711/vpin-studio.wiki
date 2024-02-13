The table overviews left sidebar sums up the different aspects of the selected table.
It helps you gain more more insights into the tables configuration and tweak it.

### PinUP Popper Media

The media view shows the summary of your PinUP Popper media configuration of the selected table.
In combination with the table validators, it quickly reveals if you missed to configure for some tables.
Note that the simultaniously playback of different video is quite CPU consuming. If you are experiencing
performance issues here, disable the preview for a smoother navigation.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/media-view.png" width="800"/>

_PinUP Popper Media_

### Asset Manager

The Popper media section not only allows to preview the assets that are configured for a table, but also to manage them.
Hover on the various screen or the select the table overview "Table Manager" button to add and remove assets for all PinUP Popper screens.
The asset manager is based on the PinUP Popper media assets thanks to the developer of PinUP Popper "nailbuster" (https://www.nailbuster.com)

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/asset-manager.png?raw=true" width="600"/>

_Table Asset Manager_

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

The section gives a preview for the available directb2s file and the metadata that is stored in the file.
Additionally, you can upload a new one or replace the existing one using the upload dialog.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/directb2s-view.png" width="600"/>


### PUP Pack

The PUP Pack section shows the metadata about the PUP pup if available for the selected table.
Beside the upload option, the VPin Studio tries to resolve PUP pack options automatically. These are a available 
for a lot of PUP packs, so it makes the configuration easier.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/pup-pack-view.png" width="600"/>

### ALT Sound

The ALT sound section shows metadata information about the installed ALT sound package, if available.
The ALT sound can be enabled/disabled there, so you don't have to start VPX to change the flag for MAME for this.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/alt-sound-view.png" width="600"/>

Additionally, the VPin Studio comes with a ALT sound CSV editor. You mainly can adjust the "duck" and "gain" values there 
to adjust the volume of the table's sound effects.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/alt-sound-editor.png" width="800"/>

### ALT Color

The ALT Color section shows if the table has a colored DMD and if the files and the DMD extension is configured
correctly. The upload option the supports all availabe formats and allows to upload the raw files or zip archives.
The files are automatically extracted and renamed to the correct folder.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/alt-color-view.png" width="600"/>

### DMD 

A lot of modern tables are shipped with their own DMDs. This section is used to upload corresponding archives
and shows some metadata about the files.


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

The VPin Mame section allows to change Mame specific configurtation flags for every game.
The attributes are matching with the one when you press F1 during the gameplay in VPX.
Here, you can enable ROM coloring and sound with the necessity of starting each table.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/vpin-mame-view.png" width="600"/>

### Virtual Pinball Spreadsheet

The Virtual Pinball Spreadsheet section shows the available resources for the selected table based on the database of 
https://virtual-pinball-spreadsheet.web.app/.
The matching database entry is resolved automatically, but you may have to adjust or search for the correct table and table version yourself.
You can also filter the resources that are already available for the selected table.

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


