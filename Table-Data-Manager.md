## Table Data Manager

The Table Data Manager is the center where all table meta-data sources are gathered.
It helps you to configure every table correctly so that the highscores can be extracted (if supported).
Open it via double-click, the toolbar button, or **Ctrl+O** from the table overview.

<img width="650" alt="Table Data Manager" src="screenshots/table-data-manager/table-data-manager.png" />
<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/table-manager2.png?raw=true" width="650" />

The dialog is split into tabs: **Score Data** (see [Highscores](https://github.com/syd711/vpin-studio/wiki/Highscores)),
**Options** (see [Script Options](#script-options)), **Tags & Comments** (see [below](#comments--tags)), **Playlists**,
**Meta Data** (the auto-filled fields below), **Settings**, **Extras**, **Screens** (see [below](#screens)) and
**Statistics** (see [Table Statistics](https://github.com/syd711/vpin-studio/wiki/Table-Statistics#per-table-statistics)).

<img src="screenshots/table-data-manager-score-tab.png" width="650" />

_Score Data Tab_

<img src="screenshots/table-data-manager-statistics-tab.png" width="650" />

_Statistics Tab_

### Read-Only Mode

PinUP Popper locks its database while it is running, so the Table Data Manager opens **read-only** then, e.g. from the
**Statistics** or the competitions: a hint at the top says that changes can't be saved. When you open it from
**Library → Tables**, the "frontend is running" warning offers **Open Read-Only** besides stopping the frontend, so you
can check the data of a table without interrupting Popper.

### Renaming the Table Folder

The folder button next to the file name renames the folder of a VPX table that is located in its own folder. The
folder is renamed for all tables in it, and files named after the folder (e.g. the backglass, the `.info` file and the
media of the `medias` folder) are renamed too. See
[VPX 10.8.1 Migration](https://github.com/syd711/vpin-studio/wiki/VPX-10.8.1-Migration#renaming-a-table-folder).

### Auto-Filled Fields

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
- Details
- Tags

Auto-fill data is resolved from the table's [Virtual Pinball Spreadsheet](https://github.com/syd711/vpin-studio/wiki/Table-Sidebar#virtual-pinball-spreadsheet)
match. Use **Auto-Fill** (or **Auto-Fill All** when multiple tables are selected) to trigger it - a settings dialog
lets you choose exactly which of the fields above should be written, plus an **Overwrite existing values** option
that controls whether fields that already have a value get replaced or only blank fields get filled. This selection
is remembered for next time.

<img src="screenshots/table-data-manager-auto-fill.png" width="650" />

_Auto-Fill Settings_

### Comments & Tags

The **Tags & Comments** tab lets you keep personal notes on a table and add filterable tags.

Comments are shown as colored markers in the status column of the table overview. Three special prefixes are
recognized and can be inserted with one click: **//TODO** to mark a note as a task, **//ERROR** to mark it as an
error hint, and **//OUTDATED** to mark the table as outdated.

Tags are entered into a separate autocomplete field below the comment - start typing to get suggestions from tags
already used elsewhere, or create a new one. Tags can also be applied in bulk from the table overview; see
[Bulk Tagging](https://github.com/syd711/vpin-studio/wiki/Table-Overview#tagging-tables).

<img src="screenshots/table-data-manager-comments-tab.png" width="650" />

_Tags & Comments Tab_

### Screens

The **Screens** tab controls which frontend displays stay visible while a table is actually being played, overriding
the emulator-wide default for this one table. Normally all frontend screens (Backglass, DMD, Topper, etc.) hide once
a table launches into gameplay - checking a screen here keeps its window on top during gameplay instead.

- **Use Emulator Defaults** - clears any per-table override so the emulator's global setting applies.
- **Hide All** - forces every screen to hide during gameplay for this table, regardless of the emulator default.
- Individual checkboxes per screen (Topper, DMD, Backglass, Playfield, Music, Full DMD/Apron, Wheelbar, Loading,
  Other, Flyer, Help - only the screens your frontend actually supports are shown) let you keep specific displays
  on. The **Music** checkbox should only be used if the table actually plays files from its music folder.

<img src="screenshots/table-data-manager-screens-tab.png" width="650" />

_Screens Tab_

### Script Options

For VPX tables, the **Options** tab exposes any options the table's script declares via VPX 10.8's `Option()`
scripting feature - the same options you'd normally only be able to change by editing the script. Numeric options are
shown as sliders (with the script-declared min/max/step), and options with named choices are shown as dropdowns.
Values are **not** written back into the .vpx script - they're saved into the table's `.ini` file (the same file
described in [Table INI File](https://github.com/syd711/vpin-studio/wiki/Table-Sidebar#table-ini-file)), under a
`[TableOption]` section, which VPX reads at table load to override the script's declared defaults.

If a table's script doesn't use `Option()` calls, this tab will simply show no options to configure. Use **Reset to
Defaults** to clear all per-table overrides and fall back to the script's own defaults.

<img src="screenshots/table-data-manager-options-tab.png" width="650" />

_Script Options Tab_
