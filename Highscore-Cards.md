> **The term "frontend" in this section is used for PinUP Popper or PinballX**.

The VPin Studio comes with a highscore card editor and generator.
The highscore images are updated on every table start or exit if the user has generated a new highscore.
If the table has not been exited before shutdown, the VPin Server will will re-check the highscore status,
send Discord notifications if required and configured and re-generetes the highscore card.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/cards/cards.png?raw=true" width="800" />

_The VPin Highscore Card Editor_

The editor supports multiple editing options, like font types, font sizes, headlines and spacings.
The check if the layout works, the editor provides a sample selectors which shows all tables that currently have 
a highscore.

> Note that for newly installed tables no highscore may be available until the table is played for the first time.

If you still miss a table here, check the "Tables" metadata section if the ROM name is configured properly and highscore data is available.

By default, the VPin Studio tries to resolve a default picture for every table.
For more details about this resolving, see section [Default Backgrounds](https://github.com/syd711/vpin-studio/wiki/Tables#default-background)
int the [Tables](https://github.com/syd711/vpin-studio/wiki/Tables) section.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/cards/default-background.png?raw=true" width="600" />

_The Default Background View_

To enable the highscore generation, a valid frontend target screen must be selected in the preferences under _*Highscore Preferences -> Card Preferences*_.

> If a screen has been selected, but the corresponding key binding isn't configured in PinUP Popper, an additional error messsage will be shown.
> In that case, open the *PinUP Popper Config* tool, select _*Popper Setup -> Controller Setup*_ and add a key binding that matches the selected screen.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/cards/preferences.png?raw=true" width="600" />


### Default Background

The "Default Background" section shows the background image that is used when a highscore card
is generated for the table or when a competition image is generated.
The default image is resolved in this order:

* Check if the table is using a _directb2s_ file. If the file is available, extract the background image from it.
* If not _directb2s_ file is found, the video or image of Popper's media configuration is taken from screen "Backglass". The VPin Studio Server extracts an image from the video if one is available there.
* If none of the previous media is found, the PUP pack of the table (if available) is analyzed. If a default video for the backglass can be determined, an image is extracted from this video. (Because this can result in rather unexpected results, this is the last option).

Alternatively, the upload action can be used to set a default image manually.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/default-background-view.png?raw=true" width="600"/>

