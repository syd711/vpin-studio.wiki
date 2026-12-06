The VPin-Studio comes with an overlay app that can be bound to a key and invoked
anytime the frontend is running.

The overlay app or dashboard gives you a brief summary about the "status" of your VPin.
It includes the active competitions, player ranking and latest scores, depending on the layout selected in the preferences.

The dashboard is shown on the cabinet only. In the VPin Studio client, the former dashboard view was replaced by
[Achievements](https://github.com/syd711/vpin-studio/wiki/Achievements).

The overlay is configured in **Preferences → Overlay** (see [Overlay Preferences](https://github.com/syd711/vpin-studio/wiki/VPin-Studio-Preferences#overlay-preferences)):
it can be shown when the frontend starts and with the overlay button. It is hidden when a table is launched, but the
overlay button still opens it during a game. **Test Overlay** shows it for 10 seconds.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/dashboard/vpin-dashboard.png?raw=true" width="700" />

_The VPin Studio Dashboard_

## Overlay App

The dashboard can not only be bound to a key, but also be started as a separate game out of the frontend.
For PinUP Popper, you have to perform the following steps for this.

1. Open the Windows explorer and visit the installation folder of the VPin-Studio server.
2. Right click the **VPin-Studio-App.exe** file and create a symbolic link.

    <img src="https://github.com/syd711/vpin-studio/blob/main/documentation/dashboard/overlay-app-link.png?raw=true" width="400" />

3. Copy the newly created link file into the game directory that is configured for you **PC Games** emulator. Make sure that the **PC Games** emulator is enabled in Popper and also check if the symbolic link has the correct file suffix.
4. Import the symbolic link as game into PinUP Popper

   <img src="https://github.com/syd711/vpin-studio/blob/main/documentation/dashboard/overlay-import.png?raw=true" width="700" />

5. Open **Games Manager** in PinUP Popper and filter for **PC Games**. **The important configuration you have to set here is settings the field "Custom Launch Param" to "VPin Studio Overlay" !!!**. PinUP Popper uses this parameter so that the app is properly terminated when the ESC key is pressed. 

   <img src="https://github.com/syd711/vpin-studio/blob/main/documentation/dashboard/overlay-game.png?raw=true" width="700" />
   

You can now add the game to a playlist (e.g. **Home**) and launch the PinUP menu.
Configure the app in the media manager by adding proper wheel icon.
You can download the following icon for this:

<img src="https://github.com/syd711/vpin-studio/blob/main/vpin-studio-ui/src/main/resources/de/mephisto/vpin/ui/logo-500.png?raw=true" width="200" />

When done, your Popper game select should contain an entry like this and you can start and exit the dashboard overlay.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/dashboard/dashboard-popper-app.png?raw=true" width="800" />



## Dashboard Customization

While the dashboard itself cannot be customized, you can select from a list of predefined layouts in the preferences.
Depending on the features you are using, different widgets are shown for each layout.

## Dashboard Widgets

### External Page

Embedding external pages into the dashboard is useful when you use a software like iScored.
You can embed your iScored scoreboard then and show it together with the dashboard. The address may be entered
without `https://`; the page is loaded once when the overlay is shown.

### Latest Highscore Widget

The latest highscores widget shows the recently created highscore, sorted by date.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/dashboard/latest-scores-widget.png?raw=true" width="700" />

_Latest Highscore Widget_


### Player Ranking Widget

The player ranking widget calculates the players rank, depending on how many first, second
and third places the player has achieved. 

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/dashboard/player-ranks-widget.png?raw=true" width="700" />

_Player Ranking Widget_

The total score of the player is calculated by a certain amount of points for every score position.
Additionally, the amount of competitions won by the player can also be taken into account.

These points can be customized in the Settings: **Preferences → Player ranking**

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/players/player-score-points.png?raw=true" width="500" />

_Player Ranking Points_


### Offline / Online Competition Widget

The competition widget shows all mandatory information about an active competition such as the name, start- and end-date and
the current highscore.

When the widget is used for the VPin overlay, the widget shows an additional row with the first place and some other additional data:

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/dashboard/offline-competitions-widget-full.png?raw=true" width="700" />
_Competition Widget Full View_

When used inside the VPin Studio, a compact view is used (the lower part is not visible):

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/dashboard/offline-competitions-widget.png?raw=true" width="700" />
_Competition Widget Compact View_