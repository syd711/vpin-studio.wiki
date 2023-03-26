While playing pinball is fun, playing with/against other people is even more fun. That's why the VPin Studio supports two different competition modes to get more fun out of your VPin.

## Offline Competitions

Offline competitions are created and played on solely one VPin. The intention of this competion type is to play with your friends and family or with your co-workers, depending on where your VPin is located. 
New offline competition can be created by clicking on the **Add** button on the **Offline Competitions** tab.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/competitions/offline-competitions-dialog.png?raw=true" width="600" />

_Create New Offline Competition_

Within the dialog, the start- and end-date, table, the optional discord channel and the table badge can be set.

After saving the competition has been saved, it is added to the list of competitions and shows the current state.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/competitions/offline-overview.png?raw=true" width="800" />

_Offline Competition Overview_

If a Discord channel has been selected, a notification is send once the competition starts.
Another one is send, once the competition is finished, including the announcement of the winner.

When new highscores are submitted, the initials of the player is mapped against the [build-in players](https://github.com/syd711/vpin-studio/wiki/Players#build-in-users) **and** the [Discord players](https://github.com/syd711/vpin-studio/wiki/Players#discord-users) of the server which has been selected for notifications.


## Discord Competitions

Discord competitions are actual online competition where different players compete with their own VPin against each other.
To start a competition, make sure to follow the given steps:

- Ensure that you have a working Discord bot (on your own server). See also how to [setup the VPin Studio Discord bot](https://github.com/syd711/vpin-studio/wiki/Discord-Integration#bot-setup).
- Decide on which Discord server the competition should take place. (Most likely every player has their own Discord server for their VPin, so everyone has to agree on one server to play on or create a separate one. Thanks to Discord, a new one is setup in no time).
- Create a **new** Discord Bot URL on the Discord developer portal and send this link to the admin of the server you want to compete on. Again, read how [setup the VPin Studio Discord bot](https://github.com/syd711/vpin-studio/wiki/Discord-Integration#bot-setup) for details about this. This way, all player bots will be available on the same server.
- Next, the admin of the server creates a new Discord competition and selects the table and duration of it. 

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/competitions/discord-competitions-dialog.png?raw=true" width="600" />

_Create Discord Competition Dialog_



- When the competition starts, the competition data is read into the **topic** of the selected Discord channel. **Other players can only join after the competition has been started!**.
- The other players can join the competition now by pressing the **Join** button on the **Discord Competitions** tab.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/competitions/discord-competitions-join-dialog.png?raw=true" width="600" />

_Join Discord Competition Dialog_


## How Discord Competitions Work

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/competitions/discord-competitions.png?raw=true" width="800" />


## Competition Badges