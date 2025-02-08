The VPin Studio server allows 3rd party integrations by using webhooks. 
This page shows which webhook events are available and how you can register them.


## Webhook Events

The list below shows the endpoint webhooks can be registered for.


| Endpoint           | Event   | Request Method  | Description                     |
| ------------------ | --------| ----------------| --------------------------------|
| Highscores         | UPDATE  | PUT             | If a highscore is updated, a registered webhook is called with a PUT request and an "id" parameter which contains the game id of the updated score.  |
| Games              | CREATE  | POST            | If a game is imported to the frontend, a registered webhook is called with a POST request and an "id" parameter which contains the id of the new game. |
| Games              | UPDATE  | PUT             | If a game is updated, a registered webhook is called with a PUT request and an "id" parameter which contains the game id of the updated game.  |
| Games              | DELETE  | DELETE          | If a game is deleted, a registered webhook is called with a DELETE request and an "id" parameter which is appended as URL segment to the registered webhook URL.   |
| Players            | CREATE  | POST            | If a player is created, a registered webhook is called with a POST request and an "id" parameter which contains the id of the new player. |
| Players            | UPDATE  | PUT             | If a player is updated, a registered webhook is called with a POST request and an "id" parameter which contains the id of the player. |
| Players            | DELETE  | DELETE          | If a player is deleted, a registered webhook is called with a DELETE request and an "id" parameter which is appended as URL segment to the registered webhook URL.   |


## Webhook Registration (UI)

## Webhook Registration (Programatically)

```
{
    "name": "my webhooks",
    "enabled": true,
    "scores": {
        "endpoint": "http://localhost:8080/webhook/addScore",
        "parameters": {
            "roomID": 1, 
            "customKey": "customValue"
        },
        "subscribe": ["delete", "create"]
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
    }
} 
```
