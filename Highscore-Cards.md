The VPin Studio comes with a highscore card editor and generator.
The highscore images are updated on every table start or exit if the user has generated a new highscore.
If the table has not been exited before shutdown, the VPin Server will will re-check the highscore status,
send Discord notifications if required and configured and re-generetes the highscore card.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/cards/cards.png" width="800" />

_The VPin Highscore Card Editor_

The editor supports multiple editing options, like font types, font sizes, headlines and spacings.
The check if the layout works, the editor provides a sample selectors which shows all tables that currently have 
a highscore.

_*Note that for newly installed tables no highscore may be available until the table is played for the first time.*_

If you still miss a table here, check the "Tables" metadata section if the ROM name is configured properly and highscore data is available.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/cards/sample-selector.png" width="400" />

_Sample Selector_

By default, the VPin Studio tries to resolve a default picture for every table.
For more details about this resolving, see section [Default Backgrounds](https://github.com/syd711/vpin-studio/wiki/Tables#default-background)
int the [Tables](https://github.com/syd711/vpin-studio/wiki/Tables) section.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/cards/default-background.png" width="600" />

_The Default Background View_

To enable the highscore generation, a valid Popper target screen must be selected in the preferences under _*Highscore Preferences -> Card Preferences*_.
If a screen has been selected, but the corresponding key binding isn't configured in PinUP Popper, an additional error messsage will be shown.
In that case, open the *PinUP Popper Config* tool, select _*Popper Setup -> Controller Setup*_ and add a key binding that matches the selected screen.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/cards/preferences.png" width="600" />