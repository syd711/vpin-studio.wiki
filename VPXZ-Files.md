The VPin Studio supports the packaging of .vpxz files and installing these on mobile devices.

For a comprehensive instruction into this topic you should watch the video from Major Frenchy:
https://www.youtube.com/watch?v=Iq39Znmg6GM

In this section we will explain how you can create .vpxz files via Studio and install them on your mobile device.

## Enable VPXZ File Support

The VPXZ view is disabled by default. Open **Preferences → VPX Mobile** and enable the VPXZ file support. The view
is then available as **VPX Mobile** in the left navigation (`F7`).

To let VPin Studio talk to the VPX mobile app, enable the web server in the app and enter its IP address and port
(shown in the preferences of the VPX app) under **Mobile Device Settings**.

Under **Package Content** you choose which files are added to a .vpxz file. The table file itself is always included:

| Option | Files |
|---|---|
| ROM | `pinmame/roms` |
| NVRam (highscores and settings) | `pinmame/nvram` |
| Table script (.vbs), Table settings (.ini), Point of view (.pov), Resolution (.res) | the table's files |
| Backglass (.directb2s) | the table's backglass |
| Colorization (Serum, VNI, PAL) | `pinmame/altcolor/<rom>/` |

Music and ALT sound are not packaged. The .vpxz files are stored in the **VPXZ Repositories** configured on the same page.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/vpxz/preferences.png?raw=true" width="800" />

## Bundle VPXZ Files

Once enabled, you can bundle every table from the table overview into a vpxz archive. The created file is visible in the VPXZ view afterwards.
Note that some tables require additional patching so that they can run on a mobile device.
Luckily, these are already provided by https://github.com/jsm174/vpx-standalone-scripts and downloaded via Studio.
**So if the table you like to bundle is listed in the VPX standalone scripts, make sure to select the matching entry.**

After pressing "Create" the vpxz file is bundled as a job. Check **Overwrite Existing .vpxz Files** to replace an
existing file; if the bundling fails or is cancelled, an existing file is kept. Files that can't be read make the
bundling fail instead of creating an incomplete archive. A standalone script replaces the table's own `.vbs` in the
archive.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/vpxz/package-dialog.png?raw=true" width="600" />



## Install VPXZ Files

The installation of the vpxz files on your mobile device is easy. The bottom status bar shows if your device is connected.
Press **Install on Device** and the file is uploaded and installed. Only one installation runs at a time and it can be
cancelled. The status icon of the vpxz file switches to green when the installation was successful; if it failed, the
error is shown.

**The table will be available on your device using the wheel icon of the table** and you should be able to play it.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/vpxz/vpxz-view.png?raw=true" width="800" />