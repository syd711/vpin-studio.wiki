The "Table Asset Manager" dialog helps you to organize the media assets for every table.
It is opend via context menu or toolbar from the tables overview.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/asset-manager.png?raw=true" width="800" />

The dialog comes with an automated search for the selected frontend.
So if you have Popper selected, the dialog will automatically search for matching assets depending on the table name and the selected screen.
The same applies if you have selected PinballX. Once selected, you can simply press the "Download" button and the asset will be added for the active screen.

**Note that a sharing of assets between these two frontend types is not supported and not intended.**

Besides the frontend's own media, the search uses the
[media sources](https://github.com/syd711/vpin-studio/wiki/VPin-Studio-Preferences#media-sources) you have enabled, e.g.
your own folders or the [VPinPlay media library](https://github.com/syd711/vpin-studio/wiki/VPin-Studio-Preferences#vpinplay-media).
Disabled sources are not listed in the source selection.

Downloads show their progress. If a download fails, the existing media file is kept and the error is shown.


Depending on the selected screen, you have additional operations available, like 
- a full-screen option for the loading screeen
- empty audio assets to disable loading and launch sounds

Also, you can inspect the audio and video metadata of every downloaded assets.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/asset-manager-asset-info.png?raw=true" width="800" />

## Media Converter

An additional feature for the PinUP Popper frontend is the media conversion menu.
The menu shows all available conversion scripts located inside the **PinUPSystem\Recordings** folder of PinUP Popper, starting with the **POPMedia_** prefix. This means you can add your own scripts there which will be loaded the next time the VPin Studio Server starts.



<img src="screenshots/table-asset-manager-conversions.png" width="800" />

## Bulk Media Conversion

When switched into the asset view mode, the Studio can perform bulk media operations too. 
The corresponding conversion action will appear in the toolbar where the the target screen and operation can be selected.
Note that the action will be executed for all matching files found for the selected screen.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/bulk-conversion.png?raw=true" width="500" />
