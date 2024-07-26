## Cabinet Settings

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/preferences/name-and-avatar.png?raw=true" width="600" />


## Client Settings

The client settings page offers different options to adapt the appearance of the VPin Studio client, such as enabling/disabling
the available emulators:

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/preferences/emulators.png?raw=true" width="500" />

_Emulator Settings_

Additionally, the available **Table Overview** columns and sections can be toggled on/off:

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/preferences/ui-options.png?raw=true" width="700" />

_Table Overview Settings_


The **Network Share**

You can configure the system folder buttons (yellow icons) so that these are available on remote clients too.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/preferences/network-share.png?raw=true" width="700" />


## Server Settings

### Automatic Shutdown

The automatic shutdown option is a useful tool when you want to make sure that your VPin isn't turned on and idle for too long.
If the VPin does not register a key input for _n_ minutes, it will shutdown automatically.
Note that this shutdown countdown is resetted for every HTTP request that is done by the VPin Studio.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/preferences/auto-shutdown.png?raw=true" width="600" />

### Server Options

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/preferences/server-options.png?raw=true" width="600" />

## Controller Setup

The controller setup must be started on the cabinet itself. It configures the keys for the pause menu and overlay.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/preferences/controller-setup.png?raw=true" width="600" />

You can also bind a **reset key** which will kill all emulators and restart the frontend.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/preferences/controller-bindings.png?raw=true" width="600" />


## Pause Menu Preferences

The pause menu is a custom menu that is used to pause VPX and show additional information about the table that is currently played.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/pause-menu/menu1.png?raw=true" width="400" />

The menu item are created using the existing assets from the "help", "other2" and "info" folders of PinUP Popper.
Note that **all** assets from these folders are loaded and provided as individual menu items in the menu.
These assets can be images or videos. The menu will show or play them once the menu is selected.

Additionally, the Virtual-Pinball-Spreadsheet is used to look up available tutorials for the table and provide YouTube menu entries for them.

<img src="https://raw.githubusercontent.com/syd711/vpin-studio/main/documentation/preferences/pause-menu.png?raw=true" width="700" />

Note that it is recommended to have Chrome installed on the VPin in order for the YouTube videos to be played.
You can use the internal browser instead but there is currently the issue, that the loading spinner of YouTube won't disappear in this browser.

#### Pause Menu & Tutorial Videos

The pause menu can embed tutorial videos from YouTube.
In order for these video to appear in the pause menu navigation, you have to make sure, that the VPS mapping table is set.
You can do that inside the **Table Data Manager** or in the VPS sidebar section, because these tutorial videos are mapped
in the Virtual Pinball Spreadsheet.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/vps/vps-mapping.png?raw=true" width="600" />

## Overlay Preferences

The overlay dashboard can be shown on startup of the VPin for via an additional button.
The button for the overlay must have been mapped in the **Controller** preferences.

### Overlay Designs

You can choose from different designs for your overlay. The designs differ in the widgets that are displayed.
Additionally, you can choose a design with an embedded external URL. This can be used e.g. to embed a iscored.info dashboard.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/preferences/overlay-designs.png?raw=true" width="700" />


## Notifications

//TODO

## Repositories

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/preferences/repositories.png?raw=true" width="600" />


Note that inside the preferences, the cabinet's local repository cannot be customized. This repository must exist to create and restore backups. 
But the settings allow to create new HTTP repositories which point to a folder on a HTTP server. This folder may be protected with basic HTTP authentication, but this is optional.

To fill the HTTP repository with your backups, you have to upload your backups from your local backup folder to the configured HTTP server:

- Open a tool to upload files to your HTTP server, e.g. **Total Commander** if your server works with FTP.
- Open the folder "resources/archives/backups/Visual Pinball X" of your VPin Studio installation.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/repositories/backup-resources.png?raw=true" width="400" />

- Select all **.vpinzip** and all **.json** files and the **descriptor.json** for uploading OR use the **Bundle** option from the toolbar.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/repositories/ftp-upload.png?raw=true" width="600" />

When finished, you can select the HTTP repository view in the VPin Studio's and you will the the tables you have uploaded.
You now can first download and then install every of these tables anytime again.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/repositories/copy-from-repository.png?raw=true" width="600" />

**IMPORTANT REMARKS**

- The file **descriptor.json** contains the full list of tables to be displayed when the repository view for this folders is read. So if the files of the HTTP folder do not match with this file, adapt the JSON data inside it manually.
- You can only use the downloaded backups for the designated VPin installation. The VPBM archives only work with the configured target key, so you cannot distribute the archives to "random" installations.


