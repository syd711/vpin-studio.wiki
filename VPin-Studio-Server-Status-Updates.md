In order to support features like the **Pause Menu**, the **Event Log** or the **automatic highscore card generation**, the VPin Studio server needs to stay informed about the status of the frontend (e.g. PinUP Popper). Also, features like the dashboard overlay, which can be shown on startup of the frontend/PinUP Popper, this event must somehow communicated to the VPin Studio server too. In general, the following events are must be detected:

- Frontend start
- Frontend exit
- Table launch
- Table exit

This section explains how these the frontend communicates these events to the VPin Studio server and how the server is using these.

**_curl_ Commands**

In general, all events of the frontend are communicated to the VPin Studio server via **curl** commands. **curl** is a command line tool which executes http calls. Since the VPin Studio server is nothing else than a HTTP server, this tool (which is part of every Windows installation) is used to notify the server about status updates of tables or the frontend.

Let's take a close look on each event:


## Frontend Launch Event

#### Usage: 

The frontend launch event is generated via 

<img src="https://github.com/user-attachments/assets/03bf706b-e679-43c4-ab06-ff7e14445034" width="800" />


the game start and end events must be send to the VPin Studio Server.**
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