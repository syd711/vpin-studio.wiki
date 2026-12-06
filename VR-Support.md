VPin Studio includes experimental VR mode support that allows you to run your pinball tables in a VR headset. When VR mode is active, the application automatically swaps the emulator launch script and key configuration files so that VPinball X starts in VR rather than desktop mode.

> **Note:** VR support is currently in an experimental state and requires additional testing. Use with care on production cabinets.

---

## VR Preferences

The VR preferences panel is where you configure VR support for your cabinet. It is accessible from the main preferences dialog.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/vr/vr-settings.png?raw=true" width="750" />

### Enabling VR Support

The **VR Support Enabled** checkbox activates the VR feature system-wide. When unchecked, the VR toggle button in the toolbar is hidden and VR mode cannot be activated. You must enable this before doing any other VR configuration. Unchecking it while VR mode is on turns VR mode off first.

### VR Mode Config Files

VR mode requires two emulator configuration files to be provided in their VR versions:

| File | Purpose |
|------|---------|
| `dmddevice.ini` | Controls DMD display behavior in VR mode |
| `vpinballx.ini` | VPinball X settings optimized for VR |

For each supported VPX emulator (selectable via the emulator dropdown), you upload a VR-specific version of these files using the **Upload** buttons. Only files with the expected name (`dmddevice.ini`, `VPinballX.ini`, case doesn't matter) are accepted. Each file is shown as **(not uploaded)** or, while the VR version is in place, as **(active)**. **Edit** opens the current VR version in the text editor. A file uploaded while VR mode is on is put in place right away.

When VR mode is toggled on, VPin Studio renames the original file to `<file>.desktop` and copies the uploaded VR version in its place. When VR mode is toggled off, the active VR file is copied back to the uploaded VR version (so changes VPinball X saved during the VR session are kept) and the original file is restored. Backups named `<file>.vr` from older versions are still restored.

### VR Mode Switch / Controller Input

The **Configure Controller Inputs** button opens the button recorder dialog, where you can map a hardware button or controller input to trigger the VR mode toggle. This lets you switch between desktop and VR modes directly from your cabinet without touching the PC. The key works while the frontend or a table is running; a notification shows the new mode.

---

## VR Toggle Button (Toolbar)

The toolbar contains a **VR Mode** toggle button that lets you enable or disable VR mode with a single click.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/vr/vr-button.png?raw=true" width="450" />

The button is only visible when VR support has been enabled in the VR preferences. Its icon changes color to reflect the current state:

| State | Icon Color |
|-------|-----------|
| VR mode **off** | Gray |
| VR mode **on** | Green |

Clicking the button triggers the full VR toggle sequence (see [What Happens When VR Mode Is Toggled](#what-happens-when-vr-mode-is-toggled) below).

---

## VR Launch Script Tab (Emulators)

Each VPX emulator in the emulator settings panel has an additional **VR Launch Script** tab alongside the standard **Launch Script** and **Exit Script** tabs.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/vr/vr-emulator.png?raw=true" width="650" />

This tab contains a script editor (identical in structure to the regular Launch Script tab) where you define the launch command used when VR mode is active. A typical VR launch script points VPinball X to a VR-specific executable or passes VR-specific command-line arguments.

### Behavior

- The **VR Launch Script** tab is only available for VPX emulators. It is disabled (grayed out) for all other emulator types.
- While VR mode is **active**, the regular **Launch Script** tab is **read-only** (its tab tooltip tells you why), because the VR launch script is in place. Changes of the VR launch script are applied right away.
- The script is saved per emulator and stored in the VPin Studio database.

---

## VR Table .ini Files

VPinball X reads table settings from the `.ini` file next to the table (`<table>.ini`). Settings that work on the desktop, e.g. for the camera or the playfield view, often don't work in VR. You can give a table its own VR `.ini` file, which is used instead of the table's `.ini` file while VR mode is on.

The VR `.ini` file is stored next to the table as `<table>.vr.ini`. VPinball X itself never reads this file. VPin Studio puts it in place when the table is started in VR mode.

### Creating a VR .ini File

When VR support is enabled, the table data section of the table sidebar shows the **VR .ini File** entry below the `.ini`, `.res` and `.pov` files:

| Button | Action |
|--------|--------|
| **Copy** | Creates `<table>.vr.ini` as a copy of the table's `.ini` file. If the table has no `.ini` file, an empty file is created. |
| **Edit** | Opens the VR `.ini` file in the text editor. |
| **Delete** | Deletes the VR `.ini` file. |

The VR `.ini` file can't be created or deleted while the table is being played in VR mode.

### Table Launch and Exit

The VR `.ini` file is only used when VR support is enabled, VR mode is on, the table is a VPX table and the table has a `<table>.vr.ini` file. In all other cases, the table is started with its `.ini` file as usual.

When the table is started:

1. The table's `.ini` file is renamed to `<table>.ini.desktop`.
2. The VR `.ini` file `<table>.vr.ini` is renamed to `<table>.ini`.

This happens before the frontend starts VPinball X, so the table always starts with the VR settings.

When the table is exited, the files are renamed back:

1. The active `<table>.ini` (the VR version) is renamed to `<table>.vr.ini`. Changes that VPinball X saved during the VR session are kept in the VR `.ini` file.
2. `<table>.ini.desktop` is renamed back to `<table>.ini`.

The exit is handled even if VR mode was turned off while the table was running.

Tables started from VPin Studio with the play button also get their VR `.ini` file. They are started directly with VPinball X, so the VR launch script of the frontend is not used for them (a warning is written to the server log in VR mode). There is no exit event for these tables, so their `.ini` file is restored in one of the ways described below.

### Recovery

VPin Studio keeps a list of all tables whose VR `.ini` file is in place in `resources/vr/active-table-ini-swaps.txt`. If the exit event is missed, e.g. because VPinball X crashed, the original `.ini` files are restored:

- when VR mode is turned off,
- when the frontend is started, exited or restarted, as long as no table is running,
- when another table is started,
- when the VPin Studio Server is started.

### Table Operations and Backups

The VR `.ini` file belongs to its table:

- Renaming, cloning, moving and deleting a table also renames, clones, moves and deletes its VR `.ini` file. It is deleted together with the table's `.ini` file.
- Table backups include the VR `.ini` file when the `.ini` option is enabled in the backup settings. When the backup is restored, the file is restored as `<table>.vr.ini` and doesn't replace the table's `.ini` file. A backup that is created while the table is played in VR mode still contains both files with their correct names.
- Uploading a file that ends with `.vr.ini` as the `.ini` file of a table installs it as the table's VR `.ini` file.

### Logging

Every file that is renamed, copied or deleted when VR mode is toggled or a table is started or exited is written to the server log, together with the reason when a file is skipped. The entries for the table `.ini` files start with `[VR ini]`.

---

## What Happens When VR Mode Is Toggled

Toggling VR mode triggers an automated sequence that reconfigures all VPX emulators simultaneously. The steps are:

### Enabling VR Mode

1. **Preference saved** — `VRSettings.vrEnabled` is set to `true` and written to the database.
2. **Launch script swapped** — For each VPX emulator:
   - The current launch script is backed up internally (stored in `EmulatorDetails.originalLaunchScript`).
   - The VR launch script (stored in `EmulatorDetails.vrLaunchScript`) is applied as the active launch script.
3. **Config files swapped** — For each VPX emulator, two files are replaced:
   - The original `dmddevice.ini` is renamed to `dmddevice.ini.desktop`.
   - The uploaded VR version of `dmddevice.ini` is copied into place.
   - The same process is applied to `vpinballx.ini`.
   - Every swap is recorded in `resources/vr/active-file-swaps.txt`, so it can be reverted even after a crash.
4. **Emulator cache cleared** — The in-memory emulator cache is invalidated so all subsequent reads reflect the new configuration.
5. **UI updated** — The toolbar button icon turns green. The regular launch script becomes read-only while VR mode is running.

### Disabling VR Mode

1. **Preference saved** — `VRSettings.vrEnabled` is set to `false` and written to the database.
2. **Launch script restored** — The backed-up original launch script is applied to each VPX emulator.
3. **Config files restored** — For each VPX emulator:
   - The current `dmddevice.ini` (VR version) is copied back to the uploaded VR version and removed.
   - `dmddevice.ini.desktop` is renamed back to `dmddevice.ini`.
   - The same process is applied to `vpinballx.ini`.
4. **Emulator cache cleared.**
5. **Table .ini files restored** — Tables whose VR `.ini` file is still in place get their original `.ini` file back (see [Recovery](#recovery)).
6. **UI updated** — The toolbar button icon returns to gray. The launch script becomes editable again.

---

## File System Layout

VR replacement files are stored under the VPin Studio resources directory:

```
resources/
└── vr/
    ├── active-file-swaps.txt       ← emulator files whose VR version is in place
    ├── active-table-ini-swaps.txt  ← tables whose VR .ini file is in place (exists only while one is)
    └── {emulatorId}/
        ├── dmddevice.ini      ← uploaded VR version
        └── vpinballx.ini      ← uploaded VR version
```

Emulator files while VR mode is on:

```
<emulator install path>/
├── dmddevice.ini              ← active file (VR version while VR is on)
├── dmddevice.ini.desktop      ← original file (exists only while VR is on)
├── vpinballx.ini              ← active file (VR version while VR is on)
└── vpinballx.ini.desktop      ← original file (exists only while VR is on)
```

Table `.ini` files, next to the table:

```
<tables folder>/
├── <table>.vpx
├── <table>.ini                ← table settings (VR version while the table is played in VR)
├── <table>.vr.ini             ← VR version (renamed to <table>.ini while the table is played in VR)
└── <table>.ini.desktop        ← original <table>.ini (exists only while the table is played in VR)
```
