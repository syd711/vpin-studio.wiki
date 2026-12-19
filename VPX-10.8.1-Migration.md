Visual Pinball X 10.8.1 introduces a new file layout: instead of collecting everything in global folders (`Tables`, `VPinMAME\roms`, `VPinMAME\nvram`, `Music`, `User`, ...), **every table lives in its own folder** together with all its companion files. VPin Studio helps you migrate your tables into a VPX 10.8.1 installation with the **Move / Copy Table** action.

> [!WARNING]
> **PinUP Popper does not support the new VPX 10.8.1 media structure yet.** Popper still reads its media (wheels, playfield videos, backglass videos, ...) from its own `POPMedia` folders, while the built-in frontend of VPX 10.9 only reads the `medias/` folder next to the table. VPin Studio therefore keeps the table media in the PinUP Popper media folders of the target emulator and can copy it into the `medias/` folder of the table, or import a `medias/` folder into Popper, see [Table Folder Media](#table-folder-media).

> [!NOTE]
> The legacy file layout is still supported by VPX 10.8.1, but it is discouraged and support will likely be dropped at some point.

## Move Table…

The action **Move / Copy Table** is available in the context menu of the [Table Overview](https://github.com/syd711/vpin-studio/wiki/Table-Overview#context-menu) (shortcut **Shift+F6**). It is only shown when **more than one VPX emulator** is configured, e.g. your existing VPX installation and a new VPX 10.8.1 installation. If multiple tables of the same emulator are selected, the menu entry is named **Move / Copy Tables** and all selected tables are processed in one go.

The **Operation** of the dialog is either **Move** or **Copy**. A copy works exactly the same way, but keeps the original table in place and adds the copy with the suffix " (copy)" to its display name. Copying is a safe way to try out a table with VPX 10.8.1 or 10.9 before you move it for good. The dialog can be resized and remembers its size.

### Dialog Options

| Option | Description |
|--------|-------------|
| **Target VPX Emulator** | The VPX emulator the table is moved to. For a single table, the emulator the table currently belongs to is not offered. The dialog shows the version of the selected emulator and which file layout it uses, see [File Layout of the Target Emulator](#file-layout-of-the-target-emulator). |
| **Move into a subfolder** | Places the table into its own new folder inside the tables folder of the target emulator. If the folder already exists, a unique name is generated. For a VPX 10.8.1 emulator, this option is always enabled and cannot be unchecked, as the table needs its own folder for its ROM, NVRAM and other files. For older VPX versions, it is optional. |
| **Skip VPinMAME related files** | VPX 10.8.1 or newer only. The ROM, NVRAM, PinMAME `.cfg`, ALT sound and ALT color files are not placed next to the table, so it keeps using the shared VPinMAME folders. |
| **Copy the frontend media into the medias folder of the table (stand-alone format)** | VPX 10.8.1 or newer only. All frontend media of the table is additionally copied into the `medias` folder of the table as `(Type) <folder name>.ext`, see [Frontend Media and Information Files](#frontend-media-and-information-files). This includes every media file of a screen (Playfield, Backglass, DMD as `ScoreView`, FullDMD, Topper, Other, Logo, Wheel, GameHelp, GameInfo, Loading, Audio and AudioLaunch). If the target emulator has no media folder in the frontend, a move removes the original media afterwards; without this option, a move keeps the media of the source then. |
| **Copy the coin door settings (VPMKeys.vbs)** | Only shown if the `scripts\VPMKeys.vbs` of the target installation differs from the one of the source installation. VPX 10.9 has no setting for the coin door switches yet, they are still read from this file only. The previous file of the target is kept as `VPMKeys.vbs.bak`. |
| **Subfolder naming pattern** | Only enabled if **Move into a subfolder** is checked. Defines the name of the new folder:<br>• **Table Name (Asset Basename)**: the table name, as used for the media files<br>• **Table Display Name**: the name shown in the frontend, e.g. `Twister (Sega 1996)`<br>• **Table Filename**: the filename of the .vpx file without its extension |

Below the options, the dialog lists what has to be done by hand on the target installation, see [VPX 10.9](#vpx-109).

If **Move into a subfolder** is not checked, an existing subfolder of the table is preserved and a table located directly in the tables folder stays there.

If the table folder already exists in the tables folder of the target emulator, the dialog asks whether the files should be copied into the existing folder (**Overwrite** replaces files with the same name). Cancel it to choose another subfolder naming pattern.

### File Layout of the Target Emulator

The file layout is decided by the **version of the target emulator**. VPin Studio reads it from the file version of the VPX executable (e.g. `VPinballX_BGFX64.exe` → `10.8.1.3788`):

- **VPX 10.8.1 or newer**: the table gets its own subfolder, which uses the VPX 10.8.1 file layout. All files of the table except the frontend media are placed into this folder.
- **VPX 10.8.0 or older**: the shared layout is used. The ROM, NVRAM, ALT sound, ALT color, music and highscore files are placed into the shared folders of the installation (VPinMAME, Music, User), no matter whether the table is placed into a subfolder or not.

This works in both directions: a table moved from VPX 10.8.0 to 10.8.1 gets the new table folder structure, a table moved from VPX 10.8.1 back to 10.8.0 has its files placed into the VPinMAME folders again.

> [!IMPORTANT]
> With the VPX 10.8.1 layout, the ROM and NVRAM files are placed into the `pinmame` folder next to the table. VPX only finds them there if the **PinMAME plugin** of VPX 10.8.1 is used. The classic VPinMAME installation still reads its ROMs from the folders configured in its registry settings.

### What happens during a move?

1. The .vpx file is copied into the tables folder of the target emulator (into the new subfolder, if selected or required by VPX 10.8.1).
2. The table is added to the frontend for the target emulator. Its display name and the VPS table/version link are taken over.
3. The companion files and assets are copied (see below).
4. **Only after all this succeeded**, the original table is deleted from the source emulator: the .vpx file, its backglasses (`.directb2s`, `.B2SPro` with its `.B2SPro.displays.xml`), `.pov`, `.ini`, `.vr.ini`, `.res` (with its frame picture in the `_Frames` folder next to the backglass), `.vbs`, `.nix`, `.scv` and `.info` files, its frontend media and the frontend entry. A `.info` file named after the table folder is kept as long as other tables of the folder still use it.

If the table uses a ROM alias, the alias is taken over: for the VPX 10.8.1 layout it is written into `pinmame\alias.txt` of the table folder (VPX 10.9 ignores `VPMAlias.txt`), otherwise into the `VPMAlias.txt` of the target emulator.

ROMs, NVRAM files, PinMAME `.cfg` files, highscore files, ALT sound, ALT color, PUP packs, DMD packages and music files of a table in the shared layout are **only copied, never deleted** from the source. These files are usually shared by ROM name, so other tables of the source emulator may still need them. You can clean them up later, e.g. via the delete dialog of the table overview.

A table in the VPX 10.8.1 layout owns all files of its folder. All files and folders of it that are not listed below (rule sheets, `scripts`, `pinmame\memmaps`, `pinmame\gamedefs`, `medias`, ...) are copied too, except the `cache` folder and other `.vpx` files; existing files are never overwritten. Files named after the source folder are renamed after the new folder. When the table is moved, its **whole table folder is deleted** once the move has succeeded, unless the folder still contains another table.

### How does VPin Studio detect the VPX 10.8.1 layout?

VPin Studio treats a table as using the VPX 10.8.1 layout if it is located in its own subfolder of the tables folder **and this subfolder contains a `pinmame` folder**. The **Move / Copy Table** action always creates this folder (with its `roms` and `nvram` subfolders) when it moves a table to a VPX 10.8.1 emulator, even for tables without a ROM. A table uploaded into its own subfolder of a VPX 10.8.1 emulator gets it too, see [Table Uploads](#table-uploads). For these tables, all lookups (ROM, NVRAM, highscores, ALT sound, ALT color, music, ...) and all later uploads use the folders next to the table.

Standalone installations without a VPinMAME folder (e.g. Linux or macOS) always use the VPX 10.8.1 layout for all tables.

### Which files are moved where?

In the following table, `<table folder>` is the folder of the moved .vpx file, `<table>` the name of the .vpx file without extension and `<rom>` the ROM name of the table.

| File | Action | VPX 10.8.0 or older (shared layout) | VPX 10.8.1 or newer |
|------|--------|------------------------------|--------------------------------------------|
| Table file (`.vpx`) | moved | `<tables folder>\[<subfolder>\]<table>.vpx` | `<table folder>\<table>.vpx` |
| Backglass (`.directb2s`, `.B2SPro`) | moved, all versions incl. alternates like `<table> (1).directb2s` | next to the table, `<table>.directb2s` | `<table folder>\<table>.directb2s` |
| Parked backglasses (e.g. `<table>.BG`, `<table>.directb2s.bak`, recognized by their content) | copied | next to the table, with the same name suffix | VPX 10.9: the first one becomes `<table folder>\<table>.directb2s`, or a disabled version `<table> (1).directb2s` if the table already has a backglass. VPX 10.8.1: same name suffix as before |
| B2S Pro DMD positions (`.B2SPro.displays.xml`) | moved with its backglass | next to the table | `<table folder>\<table>.B2SPro.displays.xml` |
| Table settings (`.ini`) | moved | next to the table, `<table>.ini` | `<table folder>\<table>.ini` |
| VR table settings (`.vr.ini`) | moved | next to the table, `<table>.vr.ini` | `<table folder>\<table>.vr.ini` |
| Point of view (`.pov`) | moved | next to the table, `<table>.pov` | `<table folder>\<table>.pov` |
| Backglass resolution (`.res`) | moved | next to the table, `<table>.res` | `<table folder>\<table>.res` |
| Backglass frame (picture referenced by the `.res` file) | moved | `_Frames` folder next to the backglass | `<table folder>\_Frames\` |
| Script override (`.vbs`) | moved | next to the table, `<table>.vbs` | `<table folder>\<table>.vbs` |
| Nixie / ScoreView layout (`.nix`, `.scv`) | moved | next to the table | `<table folder>\<table>.nix`, `<table>.scv` |
| Information file (`.info`) | moved | next to the table | `<table folder>\<table>.info` |
| ROM alias | copied | `VPMAlias.txt` of the target emulator | `<table folder>\pinmame\alias.txt` |
| Frontend media | moved | PinUP Popper media folders of the target emulator | PinUP Popper media folders of the target emulator (see warning above) |
| ROM (`<rom>.zip`) | copied | VPinMAME `roms` folder | `<table folder>\pinmame\roms\<rom>.zip` |
| Parent ROM of a clone ROM (e.g. `afm_113.zip` for `afm_113b.zip`) | copied with the ROM | VPinMAME `roms` folder | `<table folder>\pinmame\roms\<parent>.zip` |
| NVRAM / highscores (`<rom>.nv`) | copied | VPinMAME `nvram` folder | `<table folder>\pinmame\nvram\<rom>.nv` |
| PinMAME settings (`<rom>.cfg`) | copied | VPinMAME `cfg` folder | `<table folder>\pinmame\cfg\<rom>.cfg` |
| EM highscore text file | copied | `<VPX installation>\User\` | `<table folder>\user\` |
| `VPReg.stg` (script highscores and settings) | only the entries of the table are copied | `<VPX installation>\User\VPReg.stg` | `<table folder>\user\VPReg.stg` |
| `VPReg.ini` (script highscores, VPX 10.9) | copied with the table folder | - | `<table folder>\user\VPReg.ini` |
| ALT sound | copied | VPinMAME `altsound\<rom>\` | `<table folder>\altsound\<rom>\` |
| ALT color: Serum (`.cRZ`, `.cROM`, `.cROMc`) | copied | VPinMAME `altcolor\<rom>\` | `<table folder>\serum\<rom>\` |
| ALT color: VNI (`.vni`, `.pal`, `.pac`) | copied | VPinMAME `altcolor\<rom>\` | `<table folder>\vni\<rom>\` |
| PUP pack | copied | `PinUPSystem\PUPVideos\` (packs of the table folder are copied there) | `<table folder>\pupvideos\<pack>\` (also kept in `PUPVideos` for PinUP Popper) |
| FlexDMD / UltraDMD package | copied | `<table folder>\<name>.FlexDMD` or `.UltraDMD` | `<table folder>\<name>.FlexDMD` or `.UltraDMD` |
| DMD position (`DmdDevice.ini` entry) | copied | written into the `DmdDevice.ini` of the target emulator | written into the `DmdDevice.ini` of the target emulator |
| Music files referenced by the script | copied | `<VPX installation>\Music\...` | `<table folder>\music\...` |

The ALT color `backups` folders are copied along with the ALT color files. Music files keep their relative subfolder inside the music folder, e.g. `Music\MFDOOM\Attract1.mp3` becomes `<table folder>\music\MFDOOM\Attract1.mp3`. The `VPReg.stg` file holds the entries of all tables, so only the entries of the moved table are copied into the
`VPReg.stg` of the target, which is created if needed; entries that already exist there are kept. The entries are found
by the names the table script passes to `SaveValue`, the ROM and the table name. This also applies to tables that only
save settings with the script. If none of these entries is found in a file that holds the highscores of the table, the
whole file is copied as before, unless the target already has one.

A clone ROM (e.g. `afm_113b.zip`) does not start without its parent ROM (`afm_113.zip`) next to it, so the parent ROM is
copied too, also when the shared ROM is copied next to a table.

Other tools "park" the backglass of a table, usually to let a PUP pack show the backglass instead: they rename it to
`<table>.BG`, `<table>.directb2s.bak`, `<table>.directb2s.disabled`, … These files are recognized by their content and
copied too. With VPX 10.9 the renderer priorities decide between PUP and B2S (see
[Display Windows](https://github.com/syd711/vpin-studio/wiki/System-Manager#display-windows)), so for a VPX 10.9 target
the first parked backglass becomes the backglass of the table again, or a disabled version if the table already has one.

When source and target resolve to the same file (e.g. a ROM folder shared by all VPX installations), nothing is copied.

## Table Uploads

For a VPX 10.8.1 or newer emulator, the [table upload](https://github.com/syd711/vpin-studio/wiki/Tables#table-uploads)
decides the layout with the option **Put it in its own subfolder**:

- **Selected** (default): the table gets its own folder with a `pinmame` folder (incl. `roms` and `nvram`), the ROM,
  NVRAM and other files of the archive are installed next to the table.
- **Not selected**: the table is placed directly into the tables folder and uses the shared `VPinMAME` folders. Note
  that VPX 10.9 does not read the shared `VPinMAME` folders unless they are set in `VPinballX.ini`, see
  [VPX 10.9 Settings and Folders](https://github.com/syd711/vpin-studio/wiki/System-Manager#vpx-109-settings-and-folders).

Your choice is remembered. The subfolder is required for emulators without a shared `VPinMAME` folder (e.g. Standalone
installations) and for archives that already use the VPX 10.8.1 file layout.

The **ROM**, **.nv** and **.cfg** uploads offer a table selection for VPX 10.8.1 and newer emulators: if the selected
table has its own `pinmame` folder, the files are installed there, otherwise (or with **Shared VPinMAME folder**) into
the shared `VPinMAME` folder.

## Table Folder Media

PinUP Popper only reads its own media folders, the built-in frontend of VPX 10.9 only the `medias` folder next to the
table. VPin Studio can transfer the media in both directions for tables in their own folder (VPX 10.8.1 or newer, not
in Standalone mode):

| Where | What it does |
|-------|--------------|
| **Table upload** | The `medias` folder of an archive is installed next to the table. The option **Also import the media of the table into PinUP Popper** (selected by default) copies it into the Popper media folders too. |
| **Table Importer** | Tables whose folder has a `medias` folder show the number of media files. The option **Import the media of the table folders into the frontend** copies them into the frontend media folders, existing media is kept. |
| Context menu **Table Folder Media → Import into PinUP Popper…** | Copies the `medias` folder of the selected tables into the Popper media folders, e.g. media captured with VPX. With **Replace existing media of these screens**, existing media of the same screens is replaced. |
| Context menu **Table Folder Media → Copy Frontend Media into the Table Folder** | Copies the frontend media of the selected tables into their `medias` folder as `(Type) <folder name>.ext`. |
| **System Manager → Emulators**, option **Also copy the media into the medias folder of the tables** | Keeps these copies up to date: when the media of a table in its own folder is changed in VPin Studio, the copy in the `medias` folder is updated. |

Files of the `medias` folder that were not created by VPin Studio are never changed.

## Renaming a Table Folder

The folder of a VPX table can be renamed in the
[Table Data Manager](https://github.com/syd711/vpin-studio/wiki/Table-Data-Manager): use the folder button next to the
file name. The folder is renamed for all tables in it. Files named after the folder, e.g. the backglass, the `.info`
file and the media of the `medias` folder, are renamed too. If a step fails, all changes are reverted.

Renaming the table file renames its `.nix` and `.scv` files too.

## VPX 10.8.1 Folder Structure

### Installation

A VPX 10.8.1 installation consists of three parts. Their location depends on the operating system:

| Part | Windows | macOS | Linux | Android & Meta Quest | iOS |
|------|---------|-------|-------|----------------------|-----|
| Application | `C:\Program Files\...` | `/Applications/VPinballX_BGFX.app/` | - | system application folder | system application folder |
| Settings | `C:\Users\<user>\AppData\Roaming\...` | `/Users/<user>/Library/Application Support/VPinballX` | `/home/<user>/.local/shared/VPinballX` | `/data/data/org.vpinball.app/files/` | the app's Documents folder |
| Tables | a user created folder inside `C:\Users\<user>\Documents\...` | a user created folder inside `/Users/<user>/Documents` | - | `/data/data/org.vpinball.app/files/` | the app's Documents folder |

Starting with VPX 10.8.1, the settings are stored in a subfolder per minor version (`10.8`, `10.9`, ...). This allows multiple minor versions to be installed on the same computer without conflicting settings.

### Settings

The settings consist of two files:

- `VPinballX.ini`: the global settings.
- An optional **table override** ini file, which is applied when the table is played. It is named after the table file or the folder containing the table, and only overrides selected settings of the global settings.

All settings can be adjusted with the in-game UI. When saving, you can choose whether the changes are saved globally or as table override. Overridden settings are marked with a circle and dot icon in the in-game UI.

### Table Folder

Each table is stored in **its own folder** together with its companion files. VPX, its plugins and third-party components search for companion files in three steps:

1. next to the table file, with a name matching the table file,
2. next to the table file, with a name matching the name of the folder containing the table,
3. finally, in a component specific legacy folder.

A file that is shared between multiple versions of the same table (e.g. the backglass) can therefore be named after the folder instead of the table file.

```
Table Name (Manufacturer Year)/              <= Dedicated folder holding all files of this table
├── Table file v1.1.vpx                      <= The main VPX file
├── Table file v1.1.ini                      <= Table setting overrides
├── Table file v1.1.vbs                      <= Optional script override
├── Table file v1.1.scv                      <= ScoreView plugin layout (falls back to the global scoreview folder)
├── Table file v1.0.vpx                      <= An older version, kept for reference
├── Table Name (Manufacturer Year).directb2s <= Backglass named after the folder, shared by all table versions
├── Table Name (Manufacturer Year).info      <= Information file with frontend data (see below)
├── Installation.txt                         <= Additional files provided by the table authors
├── Rulesheet.pdf
├── altsound/                                <= AltSound plugin: altsound files
│   └── <rom>/
├── cache/                                   <= Cache data written by VPX for smoother play
├── medias/                                  <= Frontend media (not used by PinUP Popper yet!)
│   ├── (Backglass) Table Name (Manufacturer Year).mp4
│   ├── (Playfield) Table Name (Manufacturer Year).mp4
│   ├── (Wheel) Table Name (Manufacturer Year).apng
│   └── ...
├── music/                                   <= Music loaded by the PlayMusic script command
│   └── ...
├── pinmame/                                 <= PinMAME plugin
│   ├── roms/
│   │   └── <rom>.zip
│   └── nvram/
│       └── <rom>.nv
├── pupvideos/                               <= PinUP Player plugin: PUP packs
│   └── <rom>/
├── scripts/                                 <= Additional scripts loaded by the table (searched besides the core scripts folder)
├── serum/                                   <= Serum plugin: colorization files
│   └── <rom>/
│       └── <rom>.crz
├── Table Name.UltraDMD/                     <= FlexDMD or UltraDMD content (name defined by the table script)
├── user/                                    <= Values saved by the table script
│   └── VPReg.stg
└── vni/                                     <= VNI plugin: colorization files
    └── <rom>/
        ├── <rom>.pal
        └── <rom>.vni
```

### Frontend Media and Information Files

The following guidelines are not used by VPX itself, but are proposed for frontends to allow a "zero install" deployment of tables. **PinUP Popper does not support them yet.** In **Standalone mode** (no frontend), VPin Studio reads and writes the table media in this `medias` folder (uploads, Asset Manager, media recorder, highscore cards, clone, move and delete). The DMD media is written as `(ScoreView)`, `(DMD)` is read as well.

- Frontend media is stored in the `medias` folder, named like the table file or folder and prefixed with the media type in brackets. The predefined media types are:
  - `(Playfield)`, `(Backglass)`, `(DMD)`, `(FullDMD)`, `(Topper)`, `(Other)`, `(RealDMD)`, `(RealColorDMD)`: media for the corresponding displays
  - `(Wheel)`, `(GameHelp)`, `(GameInfo)`, `(Loading)`: wheel image, rule card, game flyer, loading video
  - `(Audio)`, `(AudioLaunch)`: audio played when the table is shown or launched
- An information file with the `.info` extension contains the table's metadata as JSON. It acts as a distributed database, so that multiple frontends can share the same data. The `Info` section holds the static table information, the `User` section user related data:

```json
{
  "Info": {
    "Title": "...",
    "Description": "...",
    "Authors": ["xxx", "yyy"],
    "Manufacturer": "...",
    "Year": 2026,
    "VPSId": "...",
    "IPDBId": "..."
  },
  "User": {
    "Rating": 8,
    "Favorite": 0,
    "LastRun": "2023-11-18T23:00:00Z",
    "StartCount": 58,
    "RunTime": 11530,
    "Tags": ["xx", "yy"]
  }
}
```

<sub>The folder structure is based on the VPX 10.8.1 Beta documentation.</sub>

## VPX 10.9

VPX 10.9 replaces VPinMAME, the B2S Server, DMDExt, DOF and PinUP Player by **plugins**, which have to be enabled in
the in-game settings (F12 → Settings → Plugins). The files VPin Studio places next to a table in the VPX 10.8.1
layout are only used by these plugins. A good overview of the transition is the
[Transitioning to 10.9 from a 10.8 Install](https://github.com/dekay/vpinball-wiki/wiki/Transitioning-to-10.9-from-a-10.8-Install)
guide.

### Creating a VPX 10.9 Emulator

In PinUP Popper, VPX 10.9 is usually set up as an **additional emulator next to the existing VPX installation**, see the
[PinUP Popper VPX 10.9 setup](https://www.nailbuster.com/wikipinup/doku.php?id=vpinball109). In the
[System Manager](https://github.com/syd711/vpin-studio/wiki/System-Manager#adding-an-emulator), press **Create** and
select **Visual Pinball X 10.9** as emulator type. The new emulator is preset to:

- the installation folder `VisualPinball109` next to your existing VPX installation (e.g. `C:\vPinball\VisualPinball109`)
  with its `Tables` folder as games folder,
- launching `VPinballX_BGFX64.exe` with just `-play` (VPX 10.9 rejects `-Primary`, `-Minimized` and the true fullscreen
  options of the 10.8 launch script),
- the same media folder as the existing VPX emulator,
- no **Keep Displays** (VPX 10.9 draws the FullDMD itself) and no ROM folder (VPX 10.9 reads the ROMs from the table folder).

Install VPX 10.9 into this folder, then move or copy your tables with **Move / Copy Table** as described above.

### Setup Hints

The move/copy dialog checks the selected tables against the target installation and lists what has to be done by hand:

| Hint | What to do |
|------|------------|
| Plugin not enabled | The `VPinballX.ini` of the target (`%APPDATA%\VPinballX\10.9\`) does not enable a plugin the tables need: **PinMAME** (ROM tables), **B2S** (backglasses, also required for DOF), **PUP** (PUP packs), **Serum** / **VNI** (colorizations), **AltSound**. |
| PUP pack setup | A PUP pack has to be set up once for your screen layout: run the option batch file of the pack in its `pupvideos` folder or use the PUP pack options of VPin Studio. |
| B2S DMD | With the B2S plugin, the DMD has to be added to every backglass once: B2S plugin settings → Edit B2S → Add DMD → Automatically Position. Disable the **Nixie** plugin while doing so, it does not work well together with full DMD backglasses. Only listed for backglasses without a DMD. |
| `.B2SPro` backglasses | The B2S plugin of VPX only loads `.directb2s` files. Install the B2S Pro plugin or add a `.directb2s` file for the listed tables. |
| PAC colorizations | PAC files are not supported by any plugin. Disable the B2S plugin for these tables (table override), then VPX uses the legacy VPinMAME. |
| `DmdDevice.ini` | The DMD position copied into the `DmdDevice.ini` of the target is only used by the legacy VPinMAME / DMDExt, not by the DMDUtil plugin. |
| PINemHi | The PINemHi leaderboard does not support the VPX 10.9 plugins (they don't broadcast the ROM name). It only works for tables that are still played with the legacy VPinMAME. |

More things to know about VPX 10.9:

- **Highscores**: VPX 10.9 stores the values saved by a table script in `user\VPReg.ini` next to the table instead of
  `VPReg.stg` (a legacy `VPReg.stg` is still read). VPin Studio reads, resets, backs up and restores the highscores of
  both files. Highscore text files of EM tables are also looked up in the `user` folder next to the table and in the
  `user` folder of the tables folder (the guide recommends to copy the old `Visual Pinball\User` folder there).
- **Serum colorizations**: The Serum plugin of VPX 10.9 only loads `.cROMc` files, a `.cRZ` file is skipped. Tables of a
  VPX 10.9 emulator with only a `.cRZ` file get a [validation](https://github.com/syd711/vpin-studio/wiki/Table-Validations)
  warning. Get the `.cROMc` version of the colorization from its author (see VPS) and upload it in the **ALT Color**
  section.
- **Display windows**: The ScoreView, backglass and topper windows are filled by plugins (B2S, PUP, Nixie) in the order
  of their priorities. Check them in the [System Manager](https://github.com/syd711/vpin-studio/wiki/System-Manager#display-windows).
- **ROM aliases**: `VPMAlias.txt` is ignored, even if the PinMAME plugin points to the VPinMAME folder. Each table needs
  its alias in `pinmame\alias.txt` of its folder, which VPin Studio writes when moving a table and reads for its lookups.
- **Coin door**: The coin door switches are still configured in `scripts\VPMKeys.vbs` of the VPX installation. Use the
  option **Copy the coin door settings** to take over the file of your old installation.
- **Achievements live tracking**: The score-server plugin is built for one VPX version. After a VPX update to 10.9 in
  the same folder, VPin Studio uninstalls an incompatible plugin on startup (it crashed VPX on every table start), see
  [Achievements](https://github.com/syd711/vpin-studio/wiki/Achievements).
- **Built-in frontend**: The built-in frontend of VPX 10.9 reads the media of the `medias` folder next to the table,
  see [Table Folder Media](#table-folder-media).
- **B2S table settings**: The B2S Server keeps them in a single `B2STableSettings.xml` per ROM, so they apply to the
  moved table as well and nothing is copied.

## Next Steps

- [Check the moved tables for issues](https://github.com/syd711/vpin-studio/wiki/Table-Validations)
- [Enable live tracking for achievements](https://github.com/syd711/vpin-studio/wiki/Achievements#live-tracking-vpx-1081)
