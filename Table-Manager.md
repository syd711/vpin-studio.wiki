The table manager is kind of a simplified VPin Studio UI that is shipped with the VPin Studio.
It can be actived in the preferences so it can be started as a regular "game" out of PinUP popper.
The terms "table" and "archive" are used in a mixed context here. The term archive describes the "zipped" format
of a VPX table with all its assets, stored with the suffix _.vpa_ (Visual Pinball Archive).

To navigate inside the table manager, the regular "left", "right", "start" and "exit" buttons can be used.

It can be used to install and archive tables on the fly, without leaving Popper. 

## Table Manager Preferences

To make the Table Manager available to PinUP Popper, select a playlist in the preferences _*Table Management -> Tabel Manager*_.
After the playlist selection the manager will appear in the table selection of PinUP Popper.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/manager/preferences.png" width="600" />

_Table Manager Preferences_


## Table Installation

After started, the table manager offers the options to install a table from an existing archive
or to archive an existing table from the list of tables available in PinUP Popper. 
Use the left-/right flipper buttons to toggle between the options and press "start" to select the selected option.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/manager/install.png" width="800" />

_Table Installation Menu Option_

After selecting the mode, the archive selection is entered. The list of available table archives is shown here.
Note that *all* tables are shown here. So no matter if tables are available on the VPins harddisc or on a webserver,
they are listed here.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/manager/install-selection.png" width="800" />

_Archive Selection_

After the confirmation to install the selected table archive, the target playlist can be selected.
Note that only non SQL playlists are available for selection here. If the table should only be installed,
the playlist selection can be skipped too. In this case, the table will only be installed and is available in 
the PinUP Popper config menu.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/manager/playlist-selection.png" width="600" />

_Playlist Selection_

After the playlist confirmation, the installation begins.
The progress is tracked inside an additional toolbar visible at the bottom of the table manager.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/manager/installation.png" width="600" />

_Installation Progress_

The UI will jump back to the archive selection on the installation has been finished.


## Table Archiving

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/manager/archive.png" width="800" />

_Archive Menu Option_

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/manager/archive-selection.png" width="800" />

_Table Selection_

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/manager/archive-confirmation.png" width="600" />

_Archiving Confirmation_

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/manager/archiving.png" width="600" />

_Archiving Progress_
