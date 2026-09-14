The iScored integration of the VPin Studio allows you to automatically submit highscores to the game room of your 
or your friends' iScored account.

## iScored Table Lineup

In oder to use iScored, the administrator of a competition first has to set up the line up of tables
inside the iScored administration view:

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/iscored/lineup.png?raw=true" width="800" />

The configuration of the lineup itself is pretty easy and well documented in iscored.info.
The important part here are the **tags**. 

**An iScored table is linked with your cabinet VPX table though the Virtual Pinball Spreadsheet mapping.**

To configure this mapping, you have to copy the VPS link of a table into the **tags** field of the iScored table.
You find the copy button for this URL in various parts of the VPin Studio.

**Do not copy the original VPS URL from the browser. Only the VPin-Studio URLs contains the table version(!) information.**

**Table Asset Manager**

Use these actions to copy the correct VPS table URL:

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/iscored/vps-copy.png?raw=true" width="600" />

**VPS Section**

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/iscored/vps-copy-section.png?raw=true" width="600" />

**VPS Table Overview Details**

In case you have the table not installed yet, you can also copy the link from the VPS table overview:

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/iscored/vps-copy-overview.png?raw=true" width="800" />

## iScored Options

In order to allow the score submissions, make sure that the game room is public and public score entries are allowed.
Also remember the public URL of the game room.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/iscored/iscored-prefs.png?raw=true" width="800" />


## VPin Studio Setup

You can now use the public game room URL for **iScored subscriptions** and **tournaments**.
Open the preferences and go to the iScored game rooms section.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/preferences/iscored.png?raw=true" width="800" />

Add a new game room and paste the URL into the game room URL field.
Make sure that there are no validation errors. 
If you select the "Synchronization" checkbox, all games room games will be automatically synchronized with the tables on your cabinet.
This way, you don't have to deal with the subscription. The server will take care of that.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/iscored/iscored-dialog.png?raw=true" width="600" />

In addition to that, the playlist manager provides a template for iScored competed tables.
You can select the template for SQL playlists in the playlist manager.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/iscored/iscored-playlist.png?raw=true" width="800" />


## Disabling Tables

If you want temporarily disable the score submission to iScord for a specific table, you can add the tag **vps:disabled**
to the list of tags in the lineup section of iScored. The VPin Studio will ignore score submissions when this flag is set.


## Single Score Submissions

If you want to allow only score submission for a table for every user, you can add the tag **vps:singlescore** to the list of tags in the lineup section of iScored. The VPin Studio will check if the user has an existing score and will post no further updates until the flag has or the existing highscore has been removed.


## Multi Score Submissions

iScored allows a player to submit multiple scores. If you want to multi-score submission for a table for every user, you can add the tag **vps:multiscore** to the list of tags in the lineup section of iScored. The VPin Studio will skip the check if the user has an existing score then.

## iScored Playlists

iScored Game Rooms can be configured with tags. This means you can auto-tag tables that are matched against one of the Game Rooms. The configuration dialog for a Game Room has an additional "Tags" field. These table tags are added or removed when the game room is synchronized. 

<img width="700" alt="image" src="https://github.com/user-attachments/assets/ef1e9316-ab95-4236-a390-9f202fde9bf3" />

E.g. you can add the tag _Syd711_ and create a new SQL playlist with _SELECT * FROM Games WHERE visible=1 AND EMUID = 1 AND tags like '%Syd711%' AND TourneyID like '%iscored%' ORDER BY GameDisplay_. This allows you to create separate playlists for every iScored Game Room.

<img width="700" height="1066" alt="image" src="https://github.com/user-attachments/assets/6c9be51c-a323-410e-9d7b-c3abdf6278b9" />



## My highscores are not submitted to the iScored Game Room!

The highscore submission to iScored may fail for various reasons. 
- You must have created a player in the players section. **This player must have the initials of your highscore.**
- You need to create a new highscore. So once you see the highscore on the newly generated highscore card or you see the corresponding notification on table exit, the iScored highscore submission is triggered too.
- The highscore submission to iScored is skipped if you already have a higher score on the Game Room board **and** the multi-scoring is not enabled (default)...
- **or** the highscore submission to iScored is skipped if only a single score submission is allowed.
- The table's VPS mapping does not map with the VPS url the Game Room table is tagged with.

For an easier troubleshooting, go to the table overview and select **Event Log** from the table you want to check the highscore for.
It will show the log of the last "session" with this table and should reveal why or why not a score was posted to iScored.
<img width="760" height="542" alt="image" src="https://github.com/user-attachments/assets/e41b4708-59bc-49b6-9e72-8e418d2c876b" />
