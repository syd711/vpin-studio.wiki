**In order for the pause menu to work, the game start and end events must be send to the VPin Studio Server.**
This is achieved via a customization of the game launch and exit scripts of the frontend.
The server should adapt these scripts **automatically**. If this has not happened, make sure to add the line

```
curl -X POST --data-urlencode "table=[GAMEFULLNAME]" --data-urlencode "emu=[DIREMU]" http://localhost:8089/service/gameLaunch
```

at the end of the emulators launch script and 

```
curl -X POST --data-urlencode "table=[GAMEFULLNAME]" --data-urlencode "emu=[DIREMU]" http://localhost:8089/service/gameExit
```

at the end of the game exit script.