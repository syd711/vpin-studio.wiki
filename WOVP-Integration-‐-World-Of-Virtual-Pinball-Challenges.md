This articles describes how to setup the VPin Studio so that you can participate in World Of Virtual Pinball (WOVP) challenges.
For this setup, you need a WOVP account, which you can create here: https://worldofvirtualpinball.com/


## Get an API Key

In order to let you cabinet communicate with the WOVP website, you need an API key.
You find this key by clicking on your profile and got to the settings.

<img width="700" alt="image" src="screenshots/wovp-integration/wovp-profile-settings.png" />

There you find the API key section. Copy the key to your clipboard, and open the VPin Studio next.

<img width="700" alt="image" src="screenshots/wovp-integration/wovp-api-key.png" />

## Configure WOVP in Studio

Open the preferences in the VPin Studio and scroll down to the **World Of Virtual Pinball** section.
The API keys belong to the players of the VPin Studio: the **Account Settings** list all players
(see [Players](https://github.com/syd711/vpin-studio/wiki/Players)), paste the API key of each player's WOVP account there.
So you can register accounts for your whole family and friends. The WOVP account of a key is shown next to it
once WOVP has accepted the key, the shield button tests a key again.
If no players exist yet, create them first. The key can also be entered in the player dialog of the **Players** view.

API keys that were set up with an older version of the VPin Studio are assigned automatically: a single key goes to
the default player, several keys go to the players whose names match the WOVP accounts. Keys that could not be assigned are listed as **Unassigned API keys**:
choose the player for each of them.

<img width="700" alt="image" src="screenshots/wovp-integration/preferences-api-keys.png" />

The preferences page has some additional settings. We strongly recommend to auto-subscribe to new tables and also to automatically 
reset highscores for the participated tables. Note that this highscore reset **does not delete you highscores**. 
When a table is used for a WOVP challenge and the scores are resetted, a backup is created first which you can restore at any time.

<img width="700" alt="image" src="screenshots/wovp-integration/preferences-subscription-settings.png" />

## Configure Pause Menu

You highcores are submitted via the Pause Menu. We need to configure these next.
Note that you find a link to the "Pause Menu Preferences" also on the preferences page of WOVP.

Before configuring the Pause Menu, make sure you have configured the controller bindings in the section **Controller Setup**.

<img width="700"  alt="image" src="screenshots/wovp-integration/preferences-controller-setup.png" />

When configuring the Pause Menu, take care of the preferences how screenshots are taken.
Depending on your setup, you may only want to take a screenshot of the primary window (desktop mode) or from all screens.
The important thing here, is that the screen contains the highscore you achieved.

> **Highscores are send to WOVP via screenshots. An AI analysis the screenshot for the numeric score value and submit them by identifying
your account by the API key that was used.**


<img width="700" alt="image" src="screenshots/wovp-integration/preferences-pause-menu.png" />

## Real DMD Support

If you have a real DMD on your cabinet, no screenshot can be taken from this of course.
But thanks to the freezy DMD device software, the VPin Studio can grab the frames from the DMD and use these as screenshot.
To allow the Studio to read these frame captures, you need to enable the network stream in the **DMD Device** preferences.
You screenshots created in the pause menu should contain your DMD then too!

<img width="700" alt="image" src="screenshots/wovp-integration/preferences-dmd-device.png" />


## Configure Challenged Tables

Once everything is set up, you find the new competitions tab "WOVP competitions in the **Competition** area of the Studio.

<img width="700" alt="image" src="screenshots/wovp-integration/wovp-competitions-tab.png" />

Note that you do not need to add tables to the challenges yourself. The matching happens automatically and is explained in the next section.

> **The challenges are synchronized every hour. You can always press the reload button on the WOVP competitions view to synchronize them right away!**

"KO Battle Royale" challenges are shown as KO tournaments.


## Submit Scores

Highscores are submitted by the pause menu. Sending them is very easy.
**When you game is finished AND the highscore is visible on any screen, press the pause menu button**.
The pause menu takes a screenshot then and shows it in the WOVP pause menu item entry.
You can submit it from the by pressing the start button.
If several players have an API key, you can choose the player you would like to submit the score for: the score
is submitted with the API key of that player.


## Table Mapping and Troubleshooting

The matching between your tables and the tables that are competed on WOVP are linked by the Virtual Pinball Spreadsheet database: https://virtualpinballspreadsheet.github.io/

In order to detect if your cabinet has the corresponding table installed, **the table needs to have the correct VPS mapping set!**
Below you find an example for JP's Deadpool. The VPS mapping matches with the one on the WOVP website, therefore the table is automatically "activated" and part of the challenges.

<img width="600" alt="image" src="screenshots/wovp-integration/vps-mapping.png" />

**If you have selected the correct VPS entry and your table is still not matching**, then you very likely have not downloaded the correct VPX file for this table. An additional check is performed on the script source of every table, if it matches with the one that is expected. 


To sum this up. A table matches for the WOVP challenge if...
- it has the correct VPS matching.
- it has the correct table script / is the correct VPX file.
