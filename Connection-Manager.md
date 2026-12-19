> **The term "frontend" in this section is used for PinUP Popper or PinballX**.

## Remote Connections

The VPin Studio with the VPin Studio Server is a client-server architecture: You can connect to your cabinet where the 
the VPin Studio server is running by connecting to it from another computer.

By default, the VPin Studio will try to connect to the server running on *localhost*. If this attempt is not successful
or the "Disconnect" button is pressed, the connection manager window is visible again.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/remote/connection-manager.png?raw=true" width="700" />

_Connection Manager_

You can create additional connections here by entering the matching IP of the cabinet the Studio should connect to.
The connections are stored automatically, so that you can re-connect with one click the next time.
Cabinets on the same network are also auto-discovered and offered here. Each cabinet is listed once, and **This PC**
is always shown when a VPin Studio Server runs on this computer. On macOS, the saved connections are checked before
localhost on startup.

If a saved connection appears to be asleep, a Wake-on-LAN button shows up for it so you can power the cabinet back
on remotely - see [Wake-On-Lan Support](https://github.com/syd711/vpin-studio/wiki/Wake-On-Lan-Support) for how to
configure this. A woken cabinet is shown as online as soon as its server has started.

### Switching Cabinets

While you are connected, the settings menu of the toolbar lists your other saved connections above **Disconnect**, so
you can switch to another cabinet directly. When you are connected to a remote cabinet and a server runs on your own
computer, **This PC** switches back to it.

## Maintenance Mode

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/misc/maintenance-btn.png?raw=true" width="700" />

_Maintenance Mode Button_

The maintenance mode can only be used when the VPin Studio is used from remote. If enabled, a full screen window will
open indicating the maintenance mode. When entered, all VPX and PinUP processes will be terminated.

When the maintenance mode is ended, the frontend will be restarted automatically.
You can disable this setting in the "Server Preferences" section.

> You can exchange the maintenance video by replacing the corresponding video file in the **resources** folder of the server installation.
