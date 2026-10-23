The VPin Studio server supports 3rd-party integrations through webhooks.
This page shows which webhook events are available and how you can register them.


## Webhook Events

The list below shows the endpoints that webhooks can be registered for.
**Note that currently only unauthenticated HTTP calls are supported.**


| Endpoint           | Event   | Request Method  | Description                     |
| ------------------ | --------| ----------------| --------------------------------|
| Highscores         | UPDATE  | PUT             | If a highscore is updated, a registered webhook is called with a PUT request and an "id" parameter that contains the game id of the updated score. |
| Games              | CREATE  | POST            | If a game is imported into the frontend, a registered webhook is called with a POST request and an "id" parameter that contains the id of the new game. |
| Games              | UPDATE  | PUT             | If a game is updated, a registered webhook is called with a PUT request and an "id" parameter that contains the game id of the updated game. |
| Games              | DELETE  | DELETE          | If a game is deleted, a registered webhook is called with a DELETE request. The game id is appended as a URL segment to the registered webhook URL. |
| Players            | CREATE  | POST            | If a player is created, a registered webhook is called with a POST request and an "id" parameter that contains the id of the new player. |
| Players            | UPDATE  | PUT             | If a player is updated, a registered webhook is called with a PUT request and an "id" parameter that contains the id of the player. |
| Players            | DELETE  | DELETE          | If a player is deleted, a registered webhook is called with a DELETE request. The player id is appended as a URL segment to the registered webhook URL. |
| Pause              | UPDATE  | PUT             | If a table is paused (pause menu opened), a registered webhook is called with a PUT request and an "id" parameter that contains the game id of the paused table. |
| Unpause            | UPDATE  | PUT             | If a table is unpaused (pause menu closed), a registered webhook is called with a PUT request and an "id" parameter that contains the game id of the table. |
| Launch             | UPDATE  | PUT             | If a table is launched, a registered webhook is called with a PUT request and an "id" parameter that contains the game id of the launched table. |
| Exit               | UPDATE  | PUT             | If a table is exited, a registered webhook is called with a PUT request and an "id" parameter that contains the game id of the exited table. |


## Webhook Registration (UI)

Webhooks can be registered via the UI by opening the corresponding preferences.
**Note that webhook sets registered via the REST API are also shown here.**

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/preferences/webhooks.png?raw=true" width="700" />

The preferences let you manage different sets of webhooks, including their optional static parameters.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/preferences/webhooks-dialog.png?raw=true" width="600" />

## Webhook Registration (Programmatically)

In addition to the manual setup, webhooks can also be registered via a REST call to the Studio server.
The example below shows the JSON that needs to be passed to the REST endpoint

**http://_HOST_:8089/api/v1/webhooks**

via a POST call:

```
{
    "name": "my webhooks",
    "uuid": "1234567890",
    "enabled": true,
    "scores": {
        "endpoint": "http://localhost:8080/webhook/addScore",
        "parameters": {
            "roomID": 1,
            "customKey": "customValue"
        },
        "subscribe": ["update"]
    },
    "games": {
        "endpoint": "http://localhost:8080/webhook/games",
        "parameters": {
            "roomID": 1,
            "gameCategory": "arcade"
        },
        "subscribe": ["update", "delete", "create"]
    },
    "players": {
        "endpoint": "http://localhost:8080/webhook/players",
        "parameters": {
            "playerGroup": "VIP"
        },
        "subscribe": ["update", "delete", "create"]
    },
    "launch": {
        "endpoint": "http://localhost:8080/webhook/tableLaunched",
        "parameters": {
            "roomID": 1
        },
        "subscribe": ["update"]
    },
    "exit": {
        "endpoint": "http://localhost:8080/webhook/tableExited",
        "parameters": {
            "roomID": 1
        },
        "subscribe": ["update"]
    }
}
```

The "pause", "unpause", "launch" and "exit" webhook types follow the same structure as "games"/"players" (an "endpoint",
optional "parameters" and a "subscribe" list) and can be added to the same JSON payload. Use "pause" and "unpause" if you
want to be notified when a table is paused or resumed via the pause menu, and "launch" and "exit" if you want to be
notified when a table is started or closed.

You can delete a webhook set using a DELETE request with the given URL and the UUID of the set to delete: **http://_HOST_:8089/api/v1/webhooks/{uuid}**

### Field Details

| Field(s)           | Description                     |
| ------------------ | --------------------------------|
| name               | The name of the webhook set. Choose a meaningful name, since it is also shown and editable in the UI. |
| uuid               | The unique id of the webhook set. If a set with the given id already exists, it will be overwritten. |
| endpoint           | The webhook URL to be called. |
| parameters         | An optional map of fixed parameters. These are passed with all PUT and POST requests. |
| subscribe          | The event types to register the webhook for: update, delete and create. |

Note that the highscore, pause, unpause, launch and exit webhooks are only called for update events.


## Public API Endpoints

Since only ids are passed to the webhooks, a callback is required to retrieve the actual data.
The list below shows the endpoints that can be used to retrieve the data for the events that have been fired.


| URL                                             | Request Method   | Description                     | Status |
| ----------------------------------------------- | -----------------| --------------------------------| ------ |
| http://localhost:8089/api/v1/games              | GET              | Gets the list of all games registered in the frontend. | TBD: payload too large |
| http://localhost:8089/api/v1/games/{id}         | GET              | Gets the game with the given id. | TBD: payload too large |
| http://localhost:8089/api/v1/players            | GET              | Gets the list of all players. | |
| http://localhost:8089/api/v1/players/{id}       | GET              | Gets the player with the given id. | |
| http://localhost:8089/api/v1/games/scores/{id}  | GET              | Gets the latest highscore for the game with the given id. | |
