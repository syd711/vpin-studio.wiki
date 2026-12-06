Webhooks send an HTTP call to your own endpoint whenever something happens on the cabinet. Use them to integrate
VPin Studio with home automation (Home Assistant, Node-RED, n8n, IFTTT, …) or your own services.

Webhooks are configured in **Preferences → Integrations**. A **webhook set** has a name, an "Enabled" flag and one
webhook per event source. Disabled sets and webhooks without endpoint URL are not called.

## Webhook Registration (UI)

Webhook sets registered via the REST API are also shown here.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/preferences/webhooks.png?raw=true" width="700" />

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/preferences/webhooks-dialog.png?raw=true" width="600" />

## Event sources

| Webhook | `type` | Events | `id` |
|---|---|---|---|
| Games | `game` | create (new table found or uploaded), update (you saved the table data, the VPS link or the version), delete (table deleted from the frontend) | game id |
| Highscores | `score` | update, once per changed highscore position | **game id** |
| Players | `player` | create, update, delete | player id |
| Game Pause / Unpause | `pause` / `unpause` | update (pause menu shown / hidden) | game id |
| Table Launch / Exit | `launch` / `exit` | update | game id |

Only the event types checked for a webhook are sent. Internal updates of a table (highscore event logs, VPS update
checks, launches) don't send a "game update".

## Requests

| Event | Method | URL | Body |
|---|---|---|---|
| create | `POST` | endpoint | JSON payload |
| update | `PUT` (or `POST`, see "Update Method") | endpoint | JSON payload |
| delete | `DELETE` | `<endpoint>/<id>`, custom parameters as query parameters | none |

Each webhook can add **custom parameters** (`key=value;key=value`, sent in the payload) and **HTTP headers**
(`Name=Value;…`, e.g. `Authorization=Bearer <token>`). A value may contain `=`.

A call counts as successful if the endpoint answers with a 2xx status, the response body is ignored. Connect timeout
is 5 s, the request timeout 10 s. A receiver that can't be reached is retried once after 2 s. Calls to the same
endpoint are sent one after another in event order.

Use **Send Test** to send a sample call (`"test": true`, `"id": 0`). The result of the last call of every webhook is
shown below it.

## Payload

```json
{
  "type": "score",
  "event": "update",
  "timestamp": "2026-11-29T14:20:00.123Z",
  "webhookSet": "Home Assistant",
  "data": {
    "game": {
      "id": 42,
      "name": "Attack from Mars",
      "gameName": "Attack from Mars (Bally 1995)",
      "fileName": "Attack from Mars (Bally 1995).vpx",
      "rom": "afm_113b",
      "emulatorId": 1,
      "emulator": "Visual Pinball X",
      "vpsTableId": "…",
      "vpsVersionId": "…"
    },
    "position": 1,
    "score": 7500000000,
    "formattedScore": "7.500.000.000",
    "initials": "ABC",
    "player": "Alice",
    "oldScore": 6200000000,
    "oldInitials": "XYZ",
    "scoreCount": 4,
    "origin": "USER_INITIATED"
  },
  "token": "my-custom-parameter",
  "id": 42
}
```

- `id` and the custom parameters are sent exactly as in older versions. `type`, `event`, `timestamp`, `webhookSet`,
  `data` (and `test`) were added in a later version.
- A custom parameter with the name of an added field wins over that field. `id` always wins.
- `data` for `game`, `pause`, `unpause`, `launch` and `exit` contains the game fields shown above, for `player` the
  fields `id`, `name` and `initials`. Delete calls have no `data`.

## Webhook Registration (Programmatically)

Webhook sets can also be managed with REST calls to the VPin Studio Server, e.g. from a setup script:

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v1/webhooks` | All webhook sets |
| `POST` | `/api/v1/webhooks` | Create or replace a set (matched by `uuid`, generated when missing; `name` is required) |
| `DELETE` | `/api/v1/webhooks/{uuid}` | Delete a set, `false` if it doesn't exist |
| `POST` | `/api/v1/webhooks/test` | Send a sample call: `{"type": "game", "eventType": "update", "webhook": {…}}` |
| `GET` | `/api/v1/webhooks/status` | The result of the last call of every webhook since the server start |

Example for `POST http://<host>:8089/api/v1/webhooks`:

```json
{
  "name": "Home Assistant",
  "uuid": "1234567890",
  "enabled": true,
  "scores": {
    "endpoint": "http://homeassistant:8123/api/webhook/vpin-score",
    "parameters": { "roomID": 1 },
    "headers": { "Authorization": "Bearer <token>" },
    "subscribe": ["update"]
  },
  "games": {
    "endpoint": "http://localhost:8080/webhook/games",
    "subscribe": ["create", "update", "delete"],
    "updateMethod": "POST"
  },
  "players": { "endpoint": "http://localhost:8080/webhook/players", "subscribe": ["create", "update", "delete"] },
  "launch": { "endpoint": "http://localhost:8080/webhook/tableLaunched", "subscribe": ["update"] },
  "exit": { "endpoint": "http://localhost:8080/webhook/tableExited", "subscribe": ["update"] }
}
```

| Field | Description |
|---|---|
| `name` | Name of the set, shown and editable in the preferences (required). |
| `uuid` | Id of the set. An existing set with the same id is replaced; generated when missing. |
| `enabled` | Disabled sets are not called. |
| `scores`, `games`, `players`, `pause`, `unpause`, `launch`, `exit` | One webhook per event source, all optional. |
| `endpoint` | The URL to call. |
| `parameters` | Optional custom parameters, added to the payload (query parameters for delete calls). |
| `headers` | Optional HTTP headers, e.g. for authentication. |
| `subscribe` | The event types to send: `create`, `update`, `delete`. Highscores, pause, unpause, launch and exit only have `update`. |
| `updateMethod` | `PUT` (default) or `POST` for update calls. |

## Public API Endpoints

The payload already contains the most important data. If you need more, these endpoints return the full objects:

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v1/games/{id}` | The game with the given id |
| `GET` | `/api/v1/games/scores/{id}` | The latest highscores of the game with the given id |
| `GET` | `/api/v1/players` | All players |
| `GET` | `/api/v1/players/{id}` | The player with the given id |

Like the rest of the REST API, these calls are not authenticated: everybody in your network can use them.
