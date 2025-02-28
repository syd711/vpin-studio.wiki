In order to support features like the **Pause Menu**, the **Event Log** or the **automatic highscore card generation**, the VPin Studio server needs to stay informed about the status of the frontend (e.g. PinUP Popper). Also, features like the dashboard overlay, which can be shown on startup of the frontend/PinUP Popper, this event must somehow communicated to the VPin Studio server too. In general, the following events are must be detected:

- Frontend start
- Frontend exit
- Table launch
- Table exit

This section explains how these the frontend communicates these events to the VPin Studio server and how the server is using these.


> **_curl_ Commands**:
In general, all events of the frontend are communicated to the VPin Studio server via **curl** commands. **curl** is a command line tool which executes http calls. Since the VPin Studio server is nothing else than a HTTP server, this tool (which is part of every Windows installation) is used to notify the server about status updates of tables or the frontend.

## Frontend Launch Event

#### Usage: The event is used to show the dashboard overlay if the user has configured the dashboard to be shown on startup.

#### Details

The VPin Studio server automatically adds a **curl** call into the **StartUP** script of PinUP Popper or other frontend, so the server knows when the frontend has been started. You can lookup this call e.g. in the **Global Settings** of PinUP Popper.

<img src="https://github.com/user-attachments/assets/03bf706b-e679-43c4-ab06-ff7e14445034" width="800" />

If the VPin Studio server is launched **after** the frontend, it checks if a corresponding process already exists and notifies the listeners for this event, e.g. shows the dashboard.

## Table Launch/Exit Events

#### Usage: These events are required to start and finish the writing of the table's **Event Log**. These events are also used to remember the active table so that the **Pause Menu** knows for which table to be opened. The **exit event** is also used to trigger the automatic highscore generation (a few seconds after the table has been exited) and to trigger notifications.

#### Details

To communicate the table launch and exit events to the VPin Studio server, the game launch and exit scripts of the frontend are **automatically** written. If this has not happened, make sure to add the line

```
curl -X POST --data-urlencode "table=[GAMEFULLNAME]" --data-urlencode "emu=[DIREMU]" http://localhost:8089/service/gameLaunch
```

at the end of the emulators launch script and 

```
curl -X POST --data-urlencode "table=[GAMEFULLNAME]" --data-urlencode "emu=[DIREMU]" http://localhost:8089/service/gameExit
```

at the end of the game exit script. The result should look like the screenshot below.

![image](https://github.com/user-attachments/assets/d68ced30-056a-4ef2-bc10-718f806d4d93)


## Troubleshooting

If your pause menu or the automatic highscore card generation does not work, please revisit the emulator script changes that are shown above.
Both **curl** calls must be part of the scripts in order for these features to work.

Also make sure that the **curl** command can actuall be executed. E.g. it may happen that another command before the exit curl command call block the execution of the remaining exit script. You can try to move the curl call up in the script in that case.

