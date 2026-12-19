The Table Overview is the primary screen of Vpin Studio and allows users to see at a glance many of the details related to their collection of virtual pinball tables.  It's main task is to see, validate and improve the resolved configuration and media assets for every table. The data is populated by a Table Scan.

<img width="810" alt="Table Overview" src="screenshots/table-overview/table-overview.png" /><BR />
_Table Overview Screen_

### Columns

<u>**Status**</u><Br>The status column shows if one of the enabled validators found an issue.
A red icon marks tables with issues. Tables without issues have no icon by default, but a green check mark can be enabled in the [client settings](https://github.com/syd711/vpin-studio/wiki/VPin-Studio-Preferences#client-settings). See [Table Validations](https://github.com/syd711/vpin-studio/wiki/Table-Validations) for more info. A 
<img width="26" alt="Screenshot 2025-05-27 at 8 15 37 AM" src="screenshots/table-overview/comment-icon.png" /> indicates there is a comment for this table. 


<u>**Display Name**</u><Br>Displays the Screen Name field from the [Table Data Manager](https://github.com/syd711/vpin-studio/wiki/Table-Data-Manager).

<u>**Version**</u><Br>Displays the version number from the [Table Data Manager](https://github.com/syd711/vpin-studio/wiki/Table-Data-Manager) and will have a green arrow if there is a differing version on the [Virtual Pinball Spreadsheet](https://virtualpinballspreadsheet.github.io).

<u>**Last Update**</u><Br>Displays the date the last update was applied to this table in the database. If a change is made in the [Table Data Manager](https://github.com/syd711/vpin-studio/wiki/Table-Data-Manager) this date will update. 


<u>**VPS Status**</u><Br>
The first section will display a <img width="18" alt="Screenshot 2025-05-26 at 7 20 32 PM" src="screenshots/table-overview/check-icon.png" /> if there is a match to a [Virtual Pinball Spreadsheet](https://virtualpinballspreadsheet.github.io) table selected in the [Table Data Manager](https://github.com/syd711/vpin-studio/wiki/Table-Data-Manager). The tooltip will show the matched table name.<BR> <BR> 
The second section will display a <img width="18" alt="Screenshot 2025-05-26 at 7 20 32 PM" src="screenshots/table-overview/check-icon.png" /> if there is a match to a specific version of a table on [Virtual Pinball Spreadsheet](https://virtualpinballspreadsheet.github.io) selected in the [Table Data Manager](https://github.com/syd711/vpin-studio/wiki/Table-Data-Manager). The tooltip will show the matched VPS Table Version.<BR> <BR>
The third section indicates if the table or assets have updates available on [Virtual Pinball Spreadsheet](https://virtualpinballspreadsheet.github.io). <BR> 
Viewing the tooltip will display additional information. <BR>
<img width="50%" alt="VPS Status Updates Tooltip" src="screenshots/table-overview/vps-status-updates-tooltip.png" />

This indicator can be reset from the context (right-click) menu by selecting "Reset VPS Updates".

<u>**Patch Version**</u><Br>
Displays the patch version number from the [Table Data Manager](https://github.com/syd711/vpin-studio/wiki/Table-Data-Manager). 

<u>**Rating**</u><Br> 
This can be used to pretend you are [John Green](https://www.wnycstudios.org/podcasts/anthropocene-reviewed) and give a rating to the table on a 5-star scale.  

<u>**Playlists**</u><Br> 
Displays the icons for the [playlists](https://github.com/syd711/vpin-studio/wiki/Playlists) this table is currently associated with. 

<u>**Backglass**</u><Br> 
Will display a <img width="18" alt="Screenshot 2025-05-26 at 7 20 32 PM" src="screenshots/table-overview/check-icon.png" /> if there is a backglass file present. The tooltip will give the file name and location on the cabinet. 

<u>**PUP Pack**</u><Br> 
Will display a <img width="18" alt="Screenshot 2025-05-26 at 7 20 32 PM" src="screenshots/table-overview/check-icon.png" /> if there is a PUP Pack folder present. The tooltip will give the PUP Pack folder location on the cabinet. 

<u>**INI*</u><Br> 
Will display a <img width="18" alt="Screenshot 2025-05-26 at 7 20 32 PM" src="screenshots/table-overview/check-icon.png" /> if there is an INI file present. The tooltip will give the file name and location on the cabinet. 

<u>**RES*</u><Br> 
Will display a <img width="18" alt="Screenshot 2025-05-26 at 7 20 32 PM" src="screenshots/table-overview/check-icon.png" /> if there is an RES file present. The tooltip will give the file name and location on the cabinet. 

<u>**POV*</u><Br> 
Will display a <img width="18" alt="Screenshot 2025-05-26 at 7 20 32 PM" src="screenshots/table-overview/check-icon.png" /> if there is an POV file present. The tooltip will give the file name and location on the cabinet. 

<u>**ALT Sound**</u><Br> 
Will display a <img width="18" alt="Screenshot 2025-05-26 at 7 20 32 PM" src="screenshots/table-overview/check-icon.png" /> if there is an ALT Sound present. 

<u>**ALT Color**</u><Br> 
Displays the type of ALT Color file if there is one present. Possible types are pal, serum, and pac. An icon will display <img width="50" alt="Screenshot 2025-05-26 at 7 52 10 PM" src="screenshots/table-overview/serum-update.png" /> to indicate if there is an updated ALT Color file availalable on [Virtual Pinball Spreadsheet](https://virtualpinballspreadsheet.github.io).<BR>

<u>**ROM**</u><Br> 
Displays the ROM name for the table. 

<u>**Highscore Type**</u><Br> 
Displays the type of storage used for the highscores of this table. More information about this is in [Highscores](https://github.com/syd711/vpin-studio/wiki/Highscores).

<u>**Emulator**</u><Br>
Displays the emulator used to play this table. Emulators that are disabled in the frontend are marked as "(disabled)", their tables are still listed and their highscores tracked.

<u>**PinVol**</u><Br>
Displays the Primary and Secondary volume for this table if PinVol is installed and being used. The tooltip clarifies this further.<BR>
<img width="187" alt="Screenshot 2025-05-26 at 8 07 59 PM" src="screenshots/table-overview/pinvol-tooltip.png" />

<u>**Launcher**</u><Br>
Displays the currently configured launcher for this table. If an alternate launcher has been selected on the "Settings" tab of the [Table Data Manager](https://github.com/syd711/vpin-studio/wiki/Table-Data-Manager), it will display here. Otherwise, the default launcher will display. 

<u>**Date Added**</u><Br> 
Displays the date the table was added to the database. 

<u>**Comments**</u><Br> 
Displays text that has been entered into the "Comments" tab of the [Table Data Manager](https://github.com/syd711/vpin-studio/wiki/Table-Data-Manager).

### Context Menu

Right-clicking one or more tables gives you access to most of the table overview's functionality without going
through the toolbar. Actions marked **(bulk)** apply to every selected table at once; the rest only work on a single
selected table.

<img src="screenshots/table-overview-context-menu.png" width="400" />

_Table Overview Context Menu_

**Editing**
- **Edit Table Data** (Ctrl+O) - opens the [Table Data Manager](https://github.com/syd711/vpin-studio/wiki/Table-Data-Manager).
- **Edit Table Assets** (Ctrl+I) - opens the table's asset editor.
- **Toggle Asset Management View** (Ctrl+M) *(bulk)* - switches the table overview between its normal view and the asset management view.
- **Enable Table(s)** / **Disable Table(s)** (Alt+E, also Ctrl+Shift+A / Ctrl+Shift+D) *(bulk)* - activates or deactivates the selected tables.

**Virtual Pinball Spreadsheet**
- **Open VPS Entry** (Ctrl+D) - opens the table's matched entry on the Virtual Pinball Spreadsheet website.
- **Reset VPS Updates** (Ctrl+W) *(bulk)* - clears the "update available" indicator.
- **Reset Ratings** *(bulk)* - clears locally stored VPS ratings for the selected tables.

**VPin Mania** (if enabled, VPX tables only)
- **Open VPin Mania Entry** - opens the table's page on vpin-mania.net.
- **Synchronize Scores with VPin Mania** - see [VPin Mania](https://github.com/syd711/vpin-studio/wiki/Mania#synchronizing-tables--scores).

**Diagnostics**
- **Event Log** (Ctrl+E) - shows the log of the table's last play session, useful for troubleshooting highscore or iScored submission issues.
- **PinVol Settings** *(bulk)* - opens PinVol volume settings for the selected table(s).
- **Reload** (Ctrl+R) *(bulk)* - reloads table data from the frontend database.
- **Scan** (Ctrl+J) *(bulk)* - re-runs the [table scan](https://github.com/syd711/vpin-studio/wiki/Table-Scans).
- **Validate** *(bulk)* - re-runs [table validation](https://github.com/syd711/vpin-studio/wiki/Table-Validations).

<img src="screenshots/table-overview-event-log.png" width="600" />

_Event Log_

<img src="screenshots/table-overview-pinvol-settings.png" width="400" />

_PinVol Settings_

**Upload** (VPX tables only, submenu)
- **Upload and Import / Replace / Clone Table**
- Per-asset uploads: ALT Color File, ALT Sound Pack, Backglass, .cfg File, DMD Pack, .fpl File, .ini File, Media Pack, Music Pack, .nv File, .pov File, PUP Pack, .res File, ROMs.

**Table Lifecycle** (VPX tables only)
- **Launch** (Ctrl+L) - starts the table.
- **Backup Table(s)** (Ctrl+B) *(bulk)* - see [Table Backups](https://github.com/syd711/vpin-studio/wiki/Table-Backups).
- **Tag Table(s)** (Ctrl+T) *(bulk)* - see [Tagging Tables](#tagging-tables) below.
- **Move / Copy Table(s)** (Shift+F6) *(bulk)* - moves or copies tables to another VPX emulator, only shown if more than one VPX emulator is configured. See [VPX 10.8.1 Migration](https://github.com/syd711/vpin-studio/wiki/VPX-10.8.1-Migration).
- **Table Folder Media** *(bulk)* - VPX 10.8.1+ tables in their own folder, not in Standalone mode: **Import into PinUP Popper…** copies the `medias` folder next to the table into the frontend media folders, **Copy Frontend Media into the Table Folder** does the opposite. See [Table Folder Media](https://github.com/syd711/vpin-studio/wiki/VPX-10.8.1-Migration#table-folder-media).
- **Delete** (Delete key) *(bulk)*

The full shortcut list is also available under **Preferences -> Shortcuts**.

### Tagging Tables

**Tag Table(s)** opens a dialog with **Add Tags** and **Remove Tags** modes and an autocomplete tag field. It applies
to every currently selected table, so you can tag or untag a whole batch at once - handy for building
[playlists](https://github.com/syd711/vpin-studio/wiki/Playlists) or filtering the table overview by tag.

<img src="screenshots/table-overview-bulk-tagging.png" width="600" />

_Bulk Tagging_

### Media Converter

Available from the toolbar (rotate icon) for the currently selected table(s). Unlike the [Media Recorder](https://github.com/syd711/vpin-studio/wiki/Media-Recorder),
this doesn't create new media - it transforms existing media files for a chosen frontend screen in place. Pick a
**Screen** and a **Conversion** (Rotate Clockwise/Counter-Clockwise 90°, Rotate 180°, or Mute Volume for videos) and
press **Start Conversion**. On PinUP Popper installations, any of Popper's own `POPMedia_*.bat` conversion scripts
are offered here too. A results log is shown once the conversion finishes.

