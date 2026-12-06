The player management helps you to map three-letter-highscore-acronyms to real names.
The VPin Studio supports two different types of players:

## Build-In Players

These players only exist on your VPin. If your VPin has no internet connection and
you play with friends and family, you can create players for them here.
The full name will then be shown in the player ranking and for newly created scores.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/players/offline-player.png?raw=true" width="800" />

The Build-In Players section supports the editing and deleting of players. The creation dialog for new players also comes with an avatar generator.
You can also upload your own avatar which will be cropped to the required dimensions after uploading.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/players/add-player.png?raw=true" width="500" />

The **VPin Default Player** checkbox marks the owner of the cabinet. The default player can't be deleted and is the
active player as long as no other player was selected.

If the [WOVP integration](https://github.com/syd711/vpin-studio/wiki/WOVP-Integration-%E2%80%90-World-Of-Virtual-Pinball-Challenges)
is enabled, the dialog also has a **World of Virtual Pinball** section for the API key of the player's WOVP account.
It is used to submit the player's scores from the pause menu.

## Active Player

If several people play on the cabinet, the **active player** is the one who is currently playing.
Tables that log only anonymous ("???") highscores credit the new score to the active player, and the
[achievements](https://github.com/syd711/vpin-studio/wiki/Achievements) of a game are recorded for the active player only.

With two or more players, the active player can be switched:

- in the window header of VPin Studio (left of the VPin Mania button), the menu lists all players
- on the cabinet with the **Switch Player** key (Preferences > Controller Setup), every press selects the next player
- in the pause menu: the first entry after "Continue" shows the active player, **Start** selects the next player
  (Preferences > Pause Menu > "Show player switcher")
- in the context menu of a player in this view ("Make Active Player")

The cabinet shows a notification with the name and the avatar of the new active player when it is switched on the
cabinet (key or pause menu), not for a switch in VPin Studio.
A switch during a game applies to that game: the player who is active when the game ends gets its highscore and
achievements.

By default the default player is active again when the VPin Studio Server or the frontend starts, e.g. when the cabinet
is switched on. Select **Remember the active player** in Preferences > Players to keep the selected player instead.

Anonymous highscores that were made before this feature existed stay with the default player.

## Discord Players

The more preferable solution is using a Discord server for your competitions and player mappings.
The VPin Studio has a detailed documentation how to setup a Discord bot and players.
Go to the preferences and read the section "Bot FAQ".

Alternatively also read the section [Discord Integration](https://github.com/syd711/vpin-studio/wiki/Discord-Integration).

## Player Highscores

For both players (Build-In and Discord players) the VPin Studio tries to resolve existing highscores that 
are available for the initials of the selected players. It is important that the initials from Discord users
and/or build-in players do not exist twice. If duplicates initials are found, the "Players" view will show a corresponding error message. 

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/players/player-scores.png?raw=true" width="600"/>

_Player Scores_

## Player Ranking

The ranking of a player is defined by the amount of highscores and competitions won.
For highscores, only the first three positions are taken into account. The amount of points given for every position
can be changed in the preferences of the VPin Studio.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/players/player-score-points.png?raw=true" width="450" />

_Scoring Points_

## Next Steps

- [Track the achievements of your players](https://github.com/syd711/vpin-studio/wiki/Achievements)
- [Create a competition](https://github.com/syd711/vpin-studio/wiki/Competitions)
