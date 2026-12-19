While playing pinball is fun, playing with/against other people is even more fun. That's why the VPin Studio supports offline competitions to get more fun out of your VPin.
For online competitions, see [iScored](https://github.com/syd711/vpin-studio/wiki/iScored), [World Of Virtual Pinball Challenges](https://github.com/syd711/vpin-studio/wiki/WOVP-Integration-%E2%80%90-World-Of-Virtual-Pinball-Challenges) and the [VPin Mania Discord Bot](https://github.com/syd711/vpin-studio/wiki/VPin-Mania-Discord-Bot).
VPin Mania and WOVP challenges are synchronized every hour, use **Reload** on their competition tab for an immediate sync.

## Offline Competitions

Offline competitions are created and played on solely one VPin. The intention of this competition type is to play with your friends and family or with your co-workers, depending on where your VPin is located.
New offline competitions can be created by clicking on the **Add** button on the **Offline Competitions** tab.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/competitions/offline-competitions-dialog.png?raw=true" width="600" />

_Create New Offline Competition_

Within the dialog, the start and end date, table, the optional Discord channel and the table badge can be set.

After the competition has been saved, it is added to the list of competitions and shows the current state.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/competitions/offline-overview.png?raw=true" width="800" />

_Offline Competition Overview_

If a Discord channel has been selected, a notification is sent once the competition starts.
Another one is sent once the competition is finished, including the announcement of the winner.

When new highscores are submitted, the initials of the player are mapped against the [built-in players](https://github.com/syd711/vpin-studio/wiki/Players#build-in-players) **and** the [Discord players](https://github.com/syd711/vpin-studio/wiki/Players#discord-players) of the server which has been selected for notifications.

Note that only tables are supported for selection which have a recorded highscore. So either the nvram extraction with pinemhi must have been executed successfully at least once, or the table must have an EM or VPReg.stg entry.

## Competition Badges

When creating a competition, an additional badge icon can be attached to the wheel icon of a table. If the table's wheel icon
is already augmented at the time of the selection (because it is used in another parallel competition), the badge selection is ignored
when the competition starts. The badge is automatically removed when the competition is finished.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/competitions/badges.png?raw=true" width="400" />
