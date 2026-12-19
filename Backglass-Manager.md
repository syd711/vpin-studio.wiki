The Backglass Manager gives you an overview of every table's backglass (directb2s) configuration, so you can check,
fix and upload backglasses without going through PinUP Popper directly.

<img src="https://raw.githubusercontent.com/syd711/vpin-studio/main/documentation/tables/backglass-manager.png?raw=true" width="800"/>

_Backglass Manager_

## Overview

The table lists every table together with its backglass status: whether a directb2s file exists (and how many versions
are stored), whether it's matched to a table, and whether the backglass has a FullDMD region, a grill, a score element,
a .res file and a frame configured. Use the emulator dropdown or the search field in the toolbar to narrow down the list,
or filter by playlist.

<img src="screenshots/backglass-manager-main-screen.png" width="800" />

_Backglass Manager Main Screen_

## Filtering

Open the filter panel (toggle button in the toolbar) to narrow the list down further:

- **Emulator Filters** - restrict the list to one or more emulators
- **Backglass Filters** - Missing DMD Image, DMD Aspect Ratio not full DMD, Presence of Score Element, Backglass without Table
- **Settings Filters** - Grill Visibility, Backglass Hidden, B2S DMD Hidden, DMD Visibility

## Uploading a Backglass

Use the **Upload** button, or simply drag a `.zip`, `.rar`, `.7z` or `.directb2s` file onto the window to upload a new
backglass for the selected table. **Rename** renames the backglass file, including all of its stored versions (version suffixes like ` (1)` are
kept, a 4-digit year stays part of the name). The `.res` file is renamed too unless a table still uses the old name;
frame pictures are not renamed because the `.res` file references them by their full path.

<img src="screenshots/backglass-manager-drop-in-progress.png" width="800" />

_Dropping a Backglass File_

## B2S Pro Backglasses

`.B2SPro` backglasses can only be loaded by the [B2S Pro](https://github.com/KWildman69/B2S-Pro) server. If the
standard B2S server is installed, the Backglass Manager shows a warning for tables with a `.B2SPro` file (the standard
server shows the `.directb2s` file of the table instead, if there is one). Use **Change Server** to open the
[B2S Server tab](https://github.com/syd711/vpin-studio/wiki/System-Manager#b2s-server-and-b2s-pro) of the System
Manager and switch the server variant. The warning is not shown for VPX 10.9 emulators and can be switched off with
**B2S Pro support** under **Preferences → Validators & Tagging → Backglasses**.

The `.B2SPro.displays.xml` file with the DMD positions of a `.B2SPro` backglass is renamed, copied, deleted and backed
up together with its backglass, like the frame picture of the `.res` file (`_Frames` folder).

## Generating a .res File

The **.res Editor** button opens the .res Generator, which creates the `screenres`-based positioning file the backglass
server uses to place the backglass and DMD on your cabinet's real screens. Choose whether the backglass should be
stretched or centered, pick a **Frame Type** and an optional **Frame Picture**, and the generator computes the position
and size of the backglass and DMD relative to the frame using the values from `screenres.txt`. If no `screenres.txt` is
found yet, run `B2S_ScreenResIdentifier.exe` first and reload. A DMD position stored for the table itself is kept; the global DMD position
of `screenres.txt` is only used when the table has none.

Values given as percentages in `ScreenRes.txt` and `.res` files (e.g. `100%`) are converted to pixels for editing and
kept as they are when they have not been changed. The bulk conversion skips them, as they adapt to the screen.

<img src="screenshots/backglass-manager-res-generator-dialog.png" width="400" />

_.res File Generator_
