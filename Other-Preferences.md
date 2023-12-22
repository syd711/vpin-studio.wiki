This page gives a brief summary about other preferences not related to the existing sections.

## Automatic Shutdown

The automatic shutdown option is a useful tool when you want to make sure that your VPin isn't turned on and idle for too long.
If the VPin does not register a key input for _n_ minutes, it will shutdown automatically.
Note that this shutdown countdown is resetted for every HTTP request that is done by the VPin Studio.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/preferences/auto-shutdown.png" width="600" />

## Automatic Startup

In case you having troubles setting up the auto-start of the Vpin-Server, follow the these steps.

- Open the auto-start folder the cabinet is using.
- Create a new file called **vpin-studio-server.bat**
- Add the following code into the file and correct the path if your installation differes from this example:

```
cd /D C:\vPinball\VPin-Studio\.
server.bat
```





## Overlay Preferences

The overlay dashboard can be shown on startup of the VPin for via an additional button.
The keybinding can be customized here.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/preferences/overlay-key.png" width="600" />


## Overlay Designs

You can choose from different designs for your overlay. The designs differ in the widgets that are displayed.
Additionally, you can choose a design with an embedded external URL. This can be used e.g. to embed a iscored.info dashboard.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/preferences/overlay-designs.png" width="700" />

## Reset Settings

We've all been there: a table crashed and we have to restart VPX and/or Popper somehow.
With this shortcut, all these processes are killed and PinUP Popper is restarted.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/preferences/popper-reset.png" width="600" />

