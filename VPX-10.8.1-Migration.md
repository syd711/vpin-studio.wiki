Visual Pinball X 10.8.1 introduces a new file layout: instead of collecting everything in global folders (`Tables`, `VPinMAME\roms`, `VPinMAME\nvram`, `Music`, `User`, ...), **every table lives in its own folder** together with all its companion files. VPin Studio helps you migrate your tables into a VPX 10.8.1 installation with the **Move Table…** action.

> [!WARNING]
> **PinUP Popper does not support the new VPX 10.8.1 media structure yet.** Popper still reads its media (wheels, playfield videos, backglass videos, ...) from its own `POPMedia` folders. VPin Studio therefore keeps the table media in the PinUP Popper media folders of the target emulator for now and does **not** move it into the new `medias/` table subfolder. Once Popper supports the new structure, VPin Studio will follow.

> [!NOTE]
> The legacy file layout is still supported by VPX 10.8.1, but it is discouraged and support will likely be dropped at some point.

## Move Table…

The action is available in the context menu of the [Table Overview](https://github.com/syd711/vpin-studio/wiki/Table-Overview#context-menu) (shortcut **Shift+F6**). It is only shown when **more than one VPX emulator** is configured, e.g. your existing VPX installation and a new VPX 10.8.1 installation. If multiple tables are selected, the menu entry is named **Move Tables** and all selected tables are moved in one go.

Next to it, you find the **Clone Table** action (shortcut **Shift+F7**). It works exactly the same way, but keeps the original table in place and adds the copy with the suffix " (cloned)" to its display name. Cloning is a safe way to try out a table with VPX 10.8.1 before you move it for good.

### Dialog Options

| Option | Description |
|--------|-------------|
| **Target VPX Emulator** | The VPX emulator the table is moved to. For a single table, the emulator the table currently belongs to is not offered. The dialog shows the version of the selected emulator and which file layout it uses, see [File Layout of the Target Emulator](#file-layout-of-the-target-emulator). |
| **Move into a subfolder** | Places the table into its own new folder inside the tables folder of the target emulator. If the folder already exists, a unique name is generated. For a VPX 10.8.1 emulator, this option is always enabled and cannot be unchecked, as the table needs its own folder for its ROM, NVRAM and other files. For older VPX versions, it is optional. |
| **Subfolder naming pattern** | Only enabled if **Move into a subfolder** is checked. Defines the name of the new folder:<br>• **Table Name (Asset Basename)**: the table name, as used for the media files<br>• **Table Display Name**: the name shown in the frontend, e.g. `Twister (Sega 1996)`<br>• **Table Filename**: the filename of the .vpx file without its extension |

If **Move into a subfolder** is not checked, an existing subfolder of the table is preserved and a table located directly in the tables folder stays there.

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
4. **Only after all this succeeded**, the original table is deleted from the source emulator: the .vpx file, its `.directb2s`, `.pov`, `.ini`, `.vr.ini`, `.res`, `.vbs` files, its frontend media and the frontend entry.

ROMs, NVRAM files, PinMAME `.cfg` files, highscore files, ALT sound, ALT color, PUP packs, DMD packages and music files of a table in the shared layout are **only copied, never deleted** from the source. These files are usually shared by ROM name, so other tables of the source emulator may still need them. You can clean them up later, e.g. via the delete dialog of the table overview.

A table in the VPX 10.8.1 layout owns all files of its folder. When it is moved, its **whole table folder is deleted** once the move has succeeded, unless the folder still contains another table.

### How does VPin Studio detect the VPX 10.8.1 layout?

VPin Studio treats a table as using the VPX 10.8.1 layout if it is located in its own subfolder of the tables folder **and this subfolder contains a `pinmame` folder**. The **Move Table…** action always creates this folder when it moves a table to a VPX 10.8.1 emulator, even for tables without a ROM. For these tables, all lookups (ROM, NVRAM, highscores, ALT sound, ALT color, music, ...) and all later uploads use the folders next to the table.

Standalone installations without a VPinMAME folder (e.g. Linux or macOS) always use the VPX 10.8.1 layout for all tables.

### Which files are moved where?

In the following table, `<table folder>` is the folder of the moved .vpx file, `<table>` the name of the .vpx file without extension and `<rom>` the ROM name of the table.

| File | Action | VPX 10.8.0 or older (shared layout) | VPX 10.8.1 or newer |
|------|--------|------------------------------|--------------------------------------------|
| Table file (`.vpx`) | moved | `<tables folder>\[<subfolder>\]<table>.vpx` | `<table folder>\<table>.vpx` |
| Backglass (`.directb2s`) | moved | next to the table, `<table>.directb2s` | `<table folder>\<table>.directb2s` |
| Table settings (`.ini`) | moved | next to the table, `<table>.ini` | `<table folder>\<table>.ini` |
| VR table settings (`.vr.ini`) | moved | next to the table, `<table>.vr.ini` | `<table folder>\<table>.vr.ini` |
| Point of view (`.pov`) | moved | next to the table, `<table>.pov` | `<table folder>\<table>.pov` |
| Backglass resolution (`.res`) | moved | next to the table, `<table>.res` | `<table folder>\<table>.res` |
| Script override (`.vbs`) | deleted from source | - | - |
| Frontend media | moved | PinUP Popper media folders of the target emulator | PinUP Popper media folders of the target emulator (see warning above) |
| ROM (`<rom>.zip`) | copied | VPinMAME `roms` folder | `<table folder>\pinmame\roms\<rom>.zip` |
| NVRAM / highscores (`<rom>.nv`) | copied | VPinMAME `nvram` folder | `<table folder>\pinmame\nvram\<rom>.nv` |
| PinMAME settings (`<rom>.cfg`) | copied | VPinMAME `cfg` folder | `<table folder>\pinmame\cfg\<rom>.cfg` |
| EM highscore text file | copied | `<VPX installation>\User\` | `<table folder>\user\` |
| `VPReg.stg` (script highscores) | copied, never overwritten | `<VPX installation>\User\VPReg.stg` | `<table folder>\user\VPReg.stg` |
| ALT sound | copied | VPinMAME `altsound\<rom>\` | `<table folder>\altsound\<rom>\` |
| ALT color: Serum (`.cRZ`, `.cROM`) | copied | VPinMAME `altcolor\<rom>\` | `<table folder>\serum\<rom>\` |
| ALT color: VNI (`.vni`, `.pal`, `.pac`) | copied | VPinMAME `altcolor\<rom>\` | `<table folder>\vni\<rom>\` |
| PUP pack | copied | `PinUPSystem\PUPVideos\` (packs of the table folder are copied there) | `<table folder>\pupvideos\<pack>\` (also kept in `PUPVideos` for PinUP Popper) |
| FlexDMD / UltraDMD package | copied | `<table folder>\<name>.FlexDMD` or `.UltraDMD` | `<table folder>\<name>.FlexDMD` or `.UltraDMD` |
| DMD position (`DmdDevice.ini` entry) | copied | written into the `DmdDevice.ini` of the target emulator | written into the `DmdDevice.ini` of the target emulator |
| Music files referenced by the script | copied | `<VPX installation>\Music\...` | `<table folder>\music\...` |

The ALT color `backups` folders are copied along with the ALT color files. Music files keep their relative subfolder inside the music folder, e.g. `Music\MFDOOM\Attract1.mp3` becomes `<table folder>\music\MFDOOM\Attract1.mp3`. The `VPReg.stg` file holds the entries of all tables, so the whole file is copied; an existing file at the target is never overwritten.

When source and target resolve to the same file (e.g. a ROM folder shared by all VPX installations), nothing is copied.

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

The following guidelines are not used by VPX itself, but are proposed for frontends to allow a "zero install" deployment of tables. **PinUP Popper does not support them yet.**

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

## Next Steps

- [Check the moved tables for issues](https://github.com/syd711/vpin-studio/wiki/Table-Validations)
- [Enable live tracking for achievements](https://github.com/syd711/vpin-studio/wiki/Achievements#live-tracking-vpx-1081)
