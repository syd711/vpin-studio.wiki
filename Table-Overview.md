The Table Overview is the primary screen of Vpin Studio and allows users to see at a glance many of the details related to their collection of virtual pinball tables.  It's main task is to see, validate and improve the resolved configuration and media assets for every table. The data is populated by a Table Scan.

<img width="810" alt="Table Overview" src="https://github.com/user-attachments/assets/07840435-af3e-4c74-9dd0-a928f03f57bd" /><BR />
_Table Overview Screen_

### Columns

<u>**Status**</u><Br>The status column indicates the status relative to the screen validators that are configured.
A green check   See [Table Validations](https://github.com/syd711/vpin-studio/wiki/Table-Validations) for more info. A 
<img width="26" alt="Screenshot 2025-05-27 at 8 15 37 AM" src="https://github.com/user-attachments/assets/626cdcbe-0075-4dc6-8083-66c112ce9013" /> indicates there is a comment for this table. 


<u>**Display Name**</u><Br>Displays the Screen Name field from the [Tabe Data Manager](https://github.com/syd711/vpin-studio/wiki/Table-Data-Manager).

<u>**Version**</u><Br>Displays the version number from the [Tabe Data Manager](https://github.com/syd711/vpin-studio/wiki/Table-Data-Manager) and will have a green arrow if there is a differing version on the [Virtual Pinball Spreadsheet](https://virtualpinballspreadsheet.github.io).

<u>**Last Update**</u><Br>Displays the date the last update was applied to this table in the database. If a change is made in the [Tabe Data Manager](https://github.com/syd711/vpin-studio/wiki/Table-Data-Manager) this date will update. 


<u>**VPS Status**</u><Br>
The first section will display a <img width="18" alt="Screenshot 2025-05-26 at 7 20 32 PM" src="https://github.com/user-attachments/assets/9d3d7f38-2d9b-4283-b3f2-09934b2a68b8" /> if there is a match to a [Virtual Pinball Spreadsheet](https://virtualpinballspreadsheet.github.io) table selected in the [Tabe Data Manager](https://github.com/syd711/vpin-studio/wiki/Table-Data-Manager). The tooltip will show the matched table name.<BR> <BR> 
The second section will display a <img width="18" alt="Screenshot 2025-05-26 at 7 20 32 PM" src="https://github.com/user-attachments/assets/9d3d7f38-2d9b-4283-b3f2-09934b2a68b8" /> if there is a match to a specific version of a table on [Virtual Pinball Spreadsheet](https://virtualpinballspreadsheet.github.io) selected in the [Tabe Data Manager](https://github.com/syd711/vpin-studio/wiki/Table-Data-Manager). The tooltip will show the matched VPS Table Version.<BR> <BR>
The third section indicates if the table or assets have updates available on [Virtual Pinball Spreadsheet](https://virtualpinballspreadsheet.github.io). <BR> 
Viewing the tooltip will display additional information. <BR>
<img width="50%" alt="VPS Status Updates Tooltip" src="https://github.com/user-attachments/assets/f5578cdb-a291-420b-ad15-41ee356dec81" />

This indicator can be reset from the context (right-click) menu by selecting "Reset VPS Updates".

<u>**Patch Version**</u><Br>
Displays the patch version number from the [Tabe Data Manager](https://github.com/syd711/vpin-studio/wiki/Table-Data-Manager). 

<u>**Rating**</u><Br> 
This can be used to pretend you are [John Green](https://www.wnycstudios.org/podcasts/anthropocene-reviewed) and give a rating to the table on a 5-star scale.  

<u>**Playlists**</u><Br> 
Displays the icons for the [playlists](https://github.com/syd711/vpin-studio/wiki/Playlists) this table is currently associated with. 

<u>**Backglass**</u><Br> 
Will display a <img width="18" alt="Screenshot 2025-05-26 at 7 20 32 PM" src="https://github.com/user-attachments/assets/9d3d7f38-2d9b-4283-b3f2-09934b2a68b8" /> if there is a backglass file present. The tooltip will give the file name and location on the cabinet. 

<u>**PUP Pack**</u><Br> 
Will display a <img width="18" alt="Screenshot 2025-05-26 at 7 20 32 PM" src="https://github.com/user-attachments/assets/9d3d7f38-2d9b-4283-b3f2-09934b2a68b8" /> if there is a PUP Pack folder present. The tooltip will give the PUP Pack folder location on the cabinet. 

<u>**INI*</u><Br> 
Will display a <img width="18" alt="Screenshot 2025-05-26 at 7 20 32 PM" src="https://github.com/user-attachments/assets/9d3d7f38-2d9b-4283-b3f2-09934b2a68b8" /> if there is an INI file present. The tooltip will give the file name and location on the cabinet. 

<u>**RES*</u><Br> 
Will display a <img width="18" alt="Screenshot 2025-05-26 at 7 20 32 PM" src="https://github.com/user-attachments/assets/9d3d7f38-2d9b-4283-b3f2-09934b2a68b8" /> if there is an RES file present. The tooltip will give the file name and location on the cabinet. 

<u>**POV*</u><Br> 
Will display a <img width="18" alt="Screenshot 2025-05-26 at 7 20 32 PM" src="https://github.com/user-attachments/assets/9d3d7f38-2d9b-4283-b3f2-09934b2a68b8" /> if there is an POV file present. The tooltip will give the file name and location on the cabinet. 

<u>**ALT Sound**</u><Br> 
Will display a <img width="18" alt="Screenshot 2025-05-26 at 7 20 32 PM" src="https://github.com/user-attachments/assets/9d3d7f38-2d9b-4283-b3f2-09934b2a68b8" /> if there is an ALT Sound present. 

<u>**ALT Color**</u><Br> 
Displays the type of ALT Color file if there is one present. Possible types are pal, serum, and pac. An icon will display <img width="50" alt="Screenshot 2025-05-26 at 7 52 10 PM" src="https://github.com/user-attachments/assets/a0eadf5e-624a-4a97-80d9-c929fe730fb3" /> to indicate if there is an updated ALT Color file availalable on [Virtual Pinball Spreadsheet](https://virtualpinballspreadsheet.github.io).<BR>

<u>**ROM**</u><Br> 
Displays the ROM name for the table. 

<u>**Highscore Type**</u><Br> 
Displays the type of storage used for the highscores of this table. More information about this is in [Highscores](https://github.com/syd711/vpin-studio/wiki/Highscores).

<u>**Emulator**</u><Br>
Displays the emulator used to play this table.

<u>**PinVol**</u><Br>
Displays the Primary and Secondary volume for this table if PinVol is installed and being used. The tooltip clarifies this further.<BR>
<img width="187" alt="Screenshot 2025-05-26 at 8 07 59 PM" src="https://github.com/user-attachments/assets/18648909-8fe2-421a-bcf9-4a07a4e17887" />

<u>**Launcher**</u><Br>
Displays the currently configured launcher for this table. If an alternate launcher has been selected on the "Settings" tab of the [Table Data Manager](https://github.com/syd711/vpin-studio/wiki/Table-Data-Manager), it will display here. Otherwise, the default launcher will display. 

<u>**Date Added**</u><Br> 
Displays the date the table was added to the database. 

<u>**Comments**</u><Br> 
Displays text that has been entered into the "Comments" tab of the [Tabe Data Manager](https://github.com/syd711/vpin-studio/wiki/Table-Data-Manager).





