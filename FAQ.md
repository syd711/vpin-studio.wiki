#### I got encoding problems on my highscore cards!

Users have reported whitespace problems for their generated highscore cards.
You can fix this by settings a comma as number separator in your windows settings.
See also: https://forums.gameex.com/forums/topic/26335-scores-files-text-from-pinemhi-contains-strange-characters-as-thousands-separator/


![](./region-settings.png)

#### I want to use directb2s backgrounds, but my files are located in another folder!

By default, the service assumes that these files are located in the __Tables__ folder
of Visual Pinball. If you only want to use the files for the background of your highscore cards,
check the __resources/env.properties__ file and change the path there.
Note that you have to restart the service/UI to apply the change.