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

### Layer Editor

The card layout is built from independent layers, each with its own settings panel and an eye icon to toggle its
visibility. Most layers share a **position sub-editor** (X/Y position, width/height, and horizontal/vertical
alignment) which you can also adjust by dragging the layer directly on the card preview.

- **Background** - a solid color, the table's [default background](#default-background), or a fallback image of
  your choice, with optional grayscale, alpha, brighten/darken and blur post-processing.

  <img src="screenshots/layer-editor-background-layer.png" width="300" />

- **Frame** - an optional border (size, radius, color) and margins around the card, plus zoom/pan controls for the
  background image and an optional frame overlay image.

  <img src="screenshots/layer-editor-frame-layer.png" width="300" />

- **Manufacturer** - the manufacturer logo, with options to use the historical (year-appropriate) logo and to keep
  its aspect ratio.

  <img src="screenshots/layer-editor-manufacturer-layer.png" width="300" />

- **Other Media** - embeds one of the table's other frontend media screens (e.g. DMD, Topper, GameInfo) as an
  additional image on the card.

  <img src="screenshots/layer-editor-other-media-layer.png" width="300" />

- **Overlay** - plays a full-card video/image (e.g. a table's DMD screen) as an animated overlay while the card is shown.

  <img src="screenshots/layer-editor-overlay-layer.png" width="300" />

- **Scores** - the highscore list itself: font and color (with a separate color for friends' scores if
  [VPin Mania](https://github.com/syd711/vpin-studio/wiki/Mania) social features are enabled), row spacing, maximum
  number of scores shown, and toggles for rendering raw/unformatted scores, friends' highscores, rank positions and score dates.

  <img src="screenshots/layer-editor-scores-layer.png" width="300" />

- **Table Name** - font and color (or match the score color automatically), and whether to use the VPS name instead
  of the display name, optionally including manufacturer and year.

  <img src="screenshots/layer-editor-table-name-layer.png" width="300" />

- **Title** - a free-text title with its own font and color.

  <img src="screenshots/layer-editor-title-layer.png" width="300" />

- **Wheel** - size and position of the table's wheel icon (always kept square).

  <img src="screenshots/layer-editor-wheel-layer.png" width="300" />

Use the **"Apply selected font settings to all templates"** option next to the Scores/Table Name/Title font pickers
to copy a font choice across every template at once instead of one by one.

> Note that for newly installed tables no highscore may be available until the table is played for the first time.

If you still miss a table here, check the "Tables" metadata section if the ROM name is configured properly and highscore data is available.

By default, the VPin Studio tries to resolve a default picture for every table.
For more details about this resolving, see the [Default Background](#default-background) section below.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/cards/default-background.png?raw=true" width="600" />

_The Default Background View_

To enable the highscore generation, a valid frontend target screen must be selected in the preferences under _*Highscore Preferences -> Card Preferences*_.
In Standalone mode (no frontend), these preferences are available too, the cards are saved into the `medias` folder of the table.

> If a screen has been selected, but the corresponding key binding isn't configured in PinUP Popper, an additional error messsage will be shown.
> In that case, open the *PinUP Popper Config* tool, select _*Popper Setup -> Controller Setup*_ and add a key binding that matches the selected screen.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/cards/preferences.png?raw=true" width="600" />

The card resolution is also configured here. It determines the output size of highscore cards and the background
images extracted from backglass files and other media - changing it re-generates the default background of every
table and may break existing highscore card layouts.

<img src="screenshots/preferences-highscore-card-format.png" width="600" />

_Highscore Card Resolution_

### Default Background

The "Default Background" section shows the background image that is used when a highscore card
is generated for the table or when a competition image is generated.
The default image is resolved in this order:

* Check if the table is using a _directb2s_ file. If the file is available, extract the background image from it.
* If not _directb2s_ file is found, the video or image of Popper's media configuration is taken from screen "Backglass". The VPin Studio Server extracts an image from the video if one is available there.
* If none of the previous media is found, the PUP pack of the table (if available) is analyzed. If a default video for the backglass can be determined, an image is extracted from this video. (Because this can result in rather unexpected results, this is the last option).

Alternatively, the upload action can be used to set a default image manually.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/tables/default-background-view.png?raw=true" width="600"/>

