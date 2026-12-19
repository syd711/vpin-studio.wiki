## Overview

- [Why does my Studio use so much CPU?](https://github.com/syd711/vpin-studio/wiki/Troubleshooting#why-does-the-studio-use-so-much-cpu)
- [I got encoding problems on my highscore cards!](https://github.com/syd711/vpin-studio/wiki/Troubleshooting#i-got-encoding-problems-on-my-highscore-cards)
- [How to change the background video for the maintenance mode?](https://github.com/syd711/vpin-studio/wiki/Troubleshooting#how-to-change-the-background-video-for-the-maintenance-mode)
- [I have multiple VPX emulators, but Studio uses the wrong one!
](https://github.com/syd711/vpin-studio/wiki/Troubleshooting#i-have-multiple-vpx-emulators-but-studio-uses-the-wrong-one)
- [Updating the Studio does not work!](https://github.com/syd711/vpin-studio/wiki/Troubleshooting#updating-the-vpin-studio-does-not-work)
- [The server is causing high cpu-usage by Windows Defender!](https://github.com/syd711/vpin-studio/wiki/Troubleshooting#the-server-is-causing-high-cpu-usage-by-windows-defender)
- [Why are my tables/emulators are not detected?](https://github.com/syd711/vpin-studio/wiki/Troubleshooting#why-are-my-tablesemulators-not-detected)
- [Why do my transparent highscore cards have a black background?](https://github.com/syd711/vpin-studio/wiki/Troubleshooting#why-do-my-transparent-highscore-cards-have-a-black-background)
- [How can I select a screenshot in VPX?](https://github.com/syd711/vpin-studio/wiki/Troubleshooting#how-can-i-select-a-screenshot-in-vpx)
- [I can't remote connect to my cabinet!](https://github.com/syd711/vpin-studio/wiki/Troubleshooting#i-cant-remote-connect-to-my-cabinet)
- [My controller and keyboard inputs are not detected!](https://github.com/syd711/vpin-studio/wiki/Troubleshooting#my-controller-and-keyboard-inputs-are-not-detected)
- [Why is the Pause Menu not shown?](https://github.com/syd711/vpin-studio/wiki/Troubleshooting#why-is-the-pause-menu-not-shown)
- [The Visual Pinball Backup Manager (VPBM) does not find a .net installation](https://github.com/syd711/vpin-studio/wiki/Troubleshooting#the-visual-pinball-backup-managervpbm-does-not-find-a-net-installation)
- [ROM based highscores are not resolved!](https://github.com/syd711/vpin-studio/wiki/Troubleshooting#rom-based-highscores-are-not-resolved)
- [My highscores are not submitted to the iScored Game Room!](https://github.com/syd711/vpin-studio/wiki/iScored#my-highscores-are-not-submitted-to-the-iscored-game-room)
- [How to fix the auto-start of the VPin Studio Server](https://github.com/syd711/vpin-studio/wiki/Troubleshooting#how-to-fix-the-auto-startup-of-the-vpin-server)
- [Some dialogs are too small and the close button is not visible!](https://github.com/syd711/vpin-studio/wiki/Troubleshooting#my-dialogs-are-too-small-the-close-button-is-not-visible)
- [My VPX folder is not resolved correctly](https://github.com/syd711/vpin-studio/wiki/Troubleshooting#my-vpx-folder-is-not-resolved-correctly)

### Why does the Studio use so much CPU?

The reason for this is the media preview. Depending on the assets configured for a table, it will start several video playbacks in parallel which causes the high CPU load. To avoid this, use the "preview" checkbox in the header of this section and only use the preview when applicable. 

As an alternative, you can also use preview icon which appears on hover for the selected Popper screen.

**Note that through issues with the Java Media Framework which I'm using for playing videos, the CPU usage remains high even after disabling the preview. The only workaround right now is to restart the Studio.**

### I got encoding problems on my highscore cards!

Users have reported whitespace problems for their generated highscore cards.
You can fix this by settings a comma as number separator in your windows settings.
See also: https://forums.gameex.com/forums/topic/26335-scores-files-text-from-pinemhi-contains-strange-characters-as-thousands-separator/

![](./region-settings.png)

**Similar to this**

It seems to a common problem that the number separator for the French locale is a whitespace, not "not a real one", because it is some unicode character. I'm trying to handle this as good as possible and have added some fixes here, but the most secure fix for the Studio Server is this one:

Edit the file **VPin-Studio-Server.l4j.ini** that is located in the installation directory of the VPin-Studio Server and set another locale there manually. The example there is set to en/US, but you can also switch to en/GB or de/DE.  Right now this value is relevant for the default date formats and number format (comma vs. dot).


**Important**
If you ran into this issue, you have to delete all highscores that have been recorded for **nvram** based tables.
In the table overview, sort the tables by the highscore type, select all **nvram** based tables and press the **Delete** button from the toolbar or context menu.

In the **Delete Dialog** select the **Highscores** and confirm the deletion. This will not delete the actual scores from the table, but the previously recorded entries and will make sure, that new highscores are detected properly.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/highscores/delete-scores.png" width="400" />

Additionally, make sure that the Popper screen you are using from Popper does refresh.
**The highscore cards are re-generated ~6 seconds after table exit and Popper will not refresh the score screen after that! You have to re-select the table after this time for this.**


### How to change the background video for the maintenance mode?

The image/video is located in the resources folder of the VPin Studio Server: **resources/maintenance.jpg** or **resources/maintenance.mp4**
You can exchange the image or video with another one as long as the name is the same.
You can choose a higher or lower resolution too, the image will be scaled accordingly.
Make sure to delete the video or image that should not be used, e.g. if you want to use an image only, delete the existing .mp4 file.


### I have multiple VPX emulators, but Studio uses the wrong one!

Some users run mulitple VPX emulators, e.g. for VR. You can tell the VPin Studio Server to use another VPX emulator by adding the keyword "default" to the description.

### Updating the VPin Studio does not work!

If the update process does not work for some reason, go to https://github.com/syd711/vpin-studio/releases and download the **VPin-Studio.zip** and **VPin-Studio-Server.zip** files from the lastest release. 
Extract both zip filese inside the installation folder of the VPin Studio and overwrite the existing files. After that, you can just double-click the **VPin-Studio-Server.exe** to start the server.

**An update only consists of these two .exe files!**. 
So whenever you need to update the client or the server, you only need to replace the .exe file.


### The Server is causing high CPU usage by Windows Defender
If you notice a high CPU usage on the cabinet start, I may be caused the **vpin-studio-server.exe** scanned by the Windows Defender.
**This may also block updates!!!**
You can exclude the file or installation folder by following these instructions:

https://support.microsoft.com/en-us/windows/add-an-exclusion-to-windows-security-811816c0-4dfd-af4a-47e4-c301afe13b26#:~:text=Go%20to%20Start%20%3E%20Settings%20%3E%20Update,%2C%20file%20types%2C%20or%20process.

### Why are my tables/emulators not detected?

Unlike described in the PinUP Popper UI, you have to configure all fields for VPX emulators so that they are picked up by the Studio Server.
This includes:
- Games Folder
- Media Folder
- Roms Folder

After changing/settings these, make sure that you restart the server (you can terminate the Server using the system tray). 
<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/misc/tray.png" width="400" />

### Why do my transparent highscore cards have a black background?

When showing the highscore cards via Popper, make sure that you have enabled the transparency in Popper.
Open the "PinUP Popper Setup". Switch to tab "Popper Setup" and select "Screens/Theme".
The screen settings for the menu are shown by default. You can toggle the transparency checkboxes there:

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/misc/popper-transparency.png" width="800" />

### How can I select a screenshot in VPX?

Open a table and select the table details.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/misc/vpx-screenshot-1.png" width="500" />

In the screenshots combo-box, search for an asset that seems to be the playfield.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/misc/vpx-screenshot-2.png" width="650" />


### I can't remote connect to my cabinet!

In the installation file, check the file vpin-studio-server.log. Search for a message like:
> 10-09 19:04:41.803 INFO  [main]d.m.v.s.i.InputEventService - Server Address: DESKTOP-PV49J1G/192.168.178.129

Check if the IP matches.

Also, disable the firewall on you cabinet in case this one blocks the incoming requests.
**The server runs on port 8089, this one must be open.**

An additional issue some user experienced is that a Window update may have switched some firewall settings.
Go into the Windows firewall settings and allow the port on the **private** network. It might be set to the public network only.

### My controller and keyboard inputs are not detected!

The server uses its own library to detect keyboard and controller events.
For this, an additional .dll file is automatically copied into into the runtime environment of the server.
Because of permission problems, this action may failed.
Download the file https://github.com/syd711/vpin-studio/blob/main/resources/jvm/jinput-dx8_64.dll and copy it into
the **win32/java/bin** folder of the VPin Studio server. 
Restart the server and the inputs should work afterwards.

### Why is the Pause Menu not shown?

First, make sure that the pause menu is bound to a key mapping.
Go to the preferences and configure the key bindings in the controller preferences.
You need to do this **on the cabinet**, not remote.

<img src="https://raw.githubusercontent.com/syd711/vpin-studio/refs/heads/main/documentation/preferences/controller-bindings.png" width="600" alt="" />

Once the keybinding is set, the pause menu should show up when the corresponding button is pressed **during a game**.

**Do not bind the pause menu to key 'P'**: VPX is using 'P' for pause too, so this would result in a double 'P' key event and therefore the game won't be paused / the pause menu won't show.

**The pause menu won't work in combination with VPX's `EnableTrueFullScreen`.** So you have have this line you your emulator start script:
```SET FSMODE=EnableTrueFullScreen``` 
you need to replace with with
```SET FSMODE=DisableTrueFullScreen```
to make the pause menu work.

**Note that for the GL version of VPX the menu comes up with a delay**. 
This is caused by VPX GL which eagerly tries to keep the window focus.

**In order for the pause menu to work, the game start and end events must be send to the VPin Studio Server.**
This is achieved via a customization of the game launch and exit scripts of the frontend.
The server should adapt these scripts **automatically**. If this has not happened, make sure to add the line

```
curl -X POST --data-urlencode "table=[GAMEFULLNAME]" --data-urlencode "emu=[DIREMU]" http://localhost:8089/service/gameLaunch
```

at the end of the emulators launch script and 

```
curl -X POST --data-urlencode "table=[GAMEFULLNAME]" --data-urlencode "emu=[DIREMU]" http://localhost:8089/service/gameExit
```

at the end of the game exit script.

### The Visual Pinball Backup Manager(VPBM) does not find a .net installation

Download and install this version of the .net framework:

https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/runtime-desktop-6.0.16-windows-x64-installer?cid=getdotnetcore

### ROM based highscores are not resolved!

In case no highscore is resolved for a ROM based table (where the highscore resolving is known to work), your pinemhi configuration may got broken. The result is, that only a blue hint box is shown in the highscore section and the event log of the table shows some error message from pinemhi.

Check that you have a valid **pinemhi.ini** file located in the installation folder of the server in **<VPIN_STUDIO_INSTALLATION>/resources/pinemhi/**.
If the file does not exist or is broken, download a clean copy here: https://github.com/syd711/vpin-studio/blob/main/resources/pinemhi/pinemhi.ini

Another reason for the pinemhi not working is that a virus scanner blocks the **pinemhi.ini** file. You should exclude the VPin Studio installation from the virus scanner to solve other possible issues too: https://github.com/syd711/vpin-studio/wiki/Troubleshooting#the-server-is-causing-high-cpu-usage-by-windows-defender

**The server needs to be restarted after the file has been replaced or updated!**.

### How to fix the auto-startup of the VPin Server

In case the VPin Server does not start automatically, usually a critical error happened during the startup. But there might be cases where the registration for the autostart has failed (when there is not autostart entry in the autostart list of the task-manager). You can fix this problem manually on your cabinet by executing the following steps:

- Press `Windows+R`
- Enter the command `shell:startup` and press `Enter`
- The autostart folder of the cabinet users opens, copy the file `VPin-Studio-Server.bat` which is located in the installation directory of VPin-Studio into that folder.
- Make sure that the file `server.vbs` is located in the installation folder of the server. If not, create a new file and paste the code below into it:

```
Dim WShell
Set WShell = CreateObject("WScript.Shell")
WShell.CurrentDirectory = "C:\vPinball\VPin-Studio\."
WShell.Run "VPin-Studio-Server.exe", 0
Set WShell = Nothing
```
- Ensure that the path inside it matches with your installation folder.

The VPin-Studio Server should launch then on the next reboot.

### My dialogs are too small, the close button is not visible!

Because the dialog size and position is always persisted, it may happen after updates that dialogs become too small. This happens because functionality of a dialog has been extended or redesigned and requires more space. 

**Open "Preferences" -> "Client Settings". You will find a button at the bottom to reset the dialogs.** If this doesn't help, follow the steps below.

The workaround here is to delete the file **config/settings.properties**, located in the installation directory of the client. This will reset all dialogs and fixes the problem. **This fix is also applicable when the Studio window is not visible anymore, but shown in the taskbar.**

### My VPX folder is not resolved correctly.

The path is resolved through registry entries of VPX. If these entries are missing a fallback path is used as best guess which might not match the one of your system.
The workaround is to open the file _system.properties_ and add the following entry there:

```vpx.installationDir=C:\\vPinball\\VisualPinball```

Change the path so that is matches with your system and restart the server so that the folder is read.
### VPX crashes when I launch a table from the Studio

If VPX crashes after a table has been launched from VPin Studio, an alert shows the reason (or the exit code), the
module VPX crashed in and the location of the `crash.txt` report VPX has written. Attach this file when you report the
problem to the table author or the VPX developers.

A common cause after an update to VPX 10.9 is the score-server plugin of the
[achievements live tracking](https://github.com/syd711/vpin-studio/wiki/Achievements), which is built for one VPX
version: VPin Studio uninstalls an incompatible plugin on startup.

### The server installation does not finish

If the server does not start within 3 minutes after **Install Service**, the installation stops waiting and shows
an error. Check the server log in the `logs` folder of the installation.
