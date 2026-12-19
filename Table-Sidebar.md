> **The term "frontend" in this section is used for PinUP Popper, PinballX and PinballY**. Some of the sections mentioned here may not be visible due to your frontend selection.

The table overviews left sidebar sums up the different aspects of the selected table.
It helps you gain more insights into the tables configuration and tweak it.

### Table Media

The media view shows the summary of your table media configuration of the selected table.
In combination with the table validators, it quickly reveals if you missed to configure for some tables.
**Note that the simultaniously playback of different video is quite CPU consuming.** If you are experiencing
performance issues here, disable the preview for a smoother navigation.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/media-view.png?raw=true" width="600"/>

_Table Media_

### Asset Manager

The **Table Media** section not only allows to preview the assets that are configured for a table, but also to manage them.
Hover on the various screen or the select the table overview "Table Manager" button to add and remove assets for all frontend screens.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/asset-manager.png?raw=true" width="800"/>

_Table Asset Manager_

If you don't use some screens or audio sections from the frontend, you can ignore the validation of those
in the preferences. Open the settings and go to section _**Validators -> Screen Validators**_ and disable the 
section that should be ignored.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/screen-preferences.png?raw=true" width="600"/>

_Screen Validator Preferences_


### Script Details

The script details section shows several information about the VPX file and the included meta-data.
You can also remote(!) edit the vpx table script, by clicking the "Edit Script" button. 
Make sure that you have associated the file ending **.vbs** with the editor of your choice.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/metadata-view.png?raw=true" width="600"/>

### DirectB2S

The section gives a preview for the available directb2s file and the metadata that is stored in the file.
Additionally, you can upload a new one or replace the existing one using the upload dialog.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/directb2s-view.png?raw=true" width="600"/>


### PUP Pack

The PUP Pack section shows the metadata about the PUP pup if available for the selected table.
Beside the upload option, the VPin Studio tries to resolve PUP pack options automatically. These are a available 
for a lot of PUP packs, so it makes the configuration easier.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/pup-pack-view.png?raw=true" width="600"/>

### ALT Sound

The ALT sound section shows metadata information about the installed ALT sound package, if available.
The ALT sound can be enabled/disabled there, so you don't have to start VPX to change the flag for MAME for this.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/alt-sound-view.png?raw=true" width="600"/>

Additionally, the VPin Studio comes with a ALT sound CSV editor. You mainly can adjust the "duck" and "gain" values there 
to adjust the volume of the table's sound effects.

<img src="screenshots/alt-sound-editor.png" width="800"/>

#### AltSound2 Editor

Newer ALT sound packages use the **g-sound** format instead of the classic CSV format, and open in a different,
more structured editor. Instead of a flat spreadsheet, entries are shown in a table with inline audio preview
playback, and can be organized using two concepts:

- **Sample Types** - every sound belongs to one of five channels: **music**, **callout**, **sfx**, **solo** or
  **overlay**. Each channel has its own volume and can be configured to duck, pause or stop other channels while it
  plays (e.g. a callout ducking the music).
- **Ducking Profiles** - named, reusable volume-reduction presets that can be assigned to individual sounds, so you
  don't have to configure ducking amounts sound-by-sound.

You can filter and multi-select entries to bulk-edit their sample type, ducking profile or gain. If the table hasn't
been played yet, you'll be asked to play it once first so the necessary configuration files can be generated.

### ALT Color

The ALT Color section shows if the table has a colored DMD and if the files and the DMD extension is configured
correctly. The upload option the supports all availabe formats and allows to upload the raw files or zip archives.
The files are automatically extracted and renamed to the correct folder.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/alt-color-view.png?raw=true" width="600"/>

### DMD 

A lot of modern tables are shipped with their own DMDs. This section is used to upload corresponding archives
and shows some metadata about the files.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/dmd-view.png?raw=true" width="600"/>

### Table INI File

VPX stores table settings into a .ini file, matching the name of the .vpx filename.
The VPin Studio supports editing these files for existing values.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/ini-view.png?raw=true" width="600"/>


### Point Of View (POV)

"Point Of View" (POV) files allow you to configure view and physics specific parameters for a table outside the VPX editor.
The VPin Studio supports the automatic generation/extraction of these files via VPX and supports the configuration
for some of the settings that are supported by POV files.

If no POV file is found for a table, the VPin Studio offers a button to extract the POV file:

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/pov-view-1.png?raw=true" width="600"/>

_POV File Extraction Button_

Once the extraction has been finished, multiple editors are shown to configure POV settings.
The details of these fields are not part of this wiki. Please consult the usual forums for questions
regarding POV.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/pov-view-2.png?raw=true" width="600"/>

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

More information of how to backup and restore tables can be found in the section [Table Backups](https://github.com/syd711/vpin-studio/wiki/Table-Backups).

More information about highscores can be found in the section [Highscores](https://github.com/syd711/vpin-studio/wiki/Highscores).

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/highscores-view.png?raw=true" width="600"/>

_Table Highscore Details_

### VPin Mame

The VPin Mame section allows to change Mame specific configurtation flags for every game.
The attributes are matching with the one when you press F1 during the gameplay in VPX.
Here, you can enable ROM coloring and sound with the necessity of starting each table.

You should also take a look on the 3rd party preferences section in the preferences which contains a VPin MAME section.
The preferences page there allows you to define the global defaults for the MAME settings of all tables.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/vpin-mame-view.png?raw=true" width="600"/>

### Virtual Pinball Spreadsheet

The Virtual Pinball Spreadsheet section shows the available resources for the selected table based on the database of 
https://virtual-pinball-spreadsheet.web.app/.
The matching database entry is resolved automatically, but you may have to adjust or search for the correct table and table version yourself.
Besides the file name and the table information, the auto-match uses hints of the table script (ROM, VR room, physics,
credited authors and version) to choose between tables with the same name and between the versions of a table, so
it also works for file names without a version. An explicit version in the file name or the table information still wins.
Already imported tables don't have to be scanned again, their script is read with the next auto-match.
You can also filter the resources that are already available for the selected table.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/vps-view.png?raw=true" width="600"/>

