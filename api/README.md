# Kings League API

REST API built with [Hono](https://honojs.dev/) and deployed on [Cloudflare Workers](https://workers.cloudflare.com/).

Base URL: `https://api.kingsleague.dev`

> **Note:** The API was taken offline following a cease and desist request from Kosmos Holdings. This document reflects the endpoints as they existed during the project's active period.

---

## Endpoints

### Root

#### `GET /`

Returns a list of all available endpoints and their descriptions.

**Response**

```json
[
  {
    "endpoint": "/leaderboard",
    "description": "Returns the Kings League leaderboard",
    "parameters": [
      {
        "name": "team",
        "endpoint": "/leaderboard/:teamId",
        "description": "Return the Kings League leaderboard information for a team by his id"
      }
    ]
  }
]
```

---

### Leaderboard

#### `GET /leaderboard`

Returns the full Kings League standings table.

**Response** `200 OK`

```json
[
  {
    "wins": 3,
    "losses": 0,
    "scoredGoals": 10,
    "concededGoals": 4,
    "yellowCards": 3,
    "redCards": 1,
    "team": {
      "id": "saiyans-fc",
      "name": "Saiyans FC",
      "color": "#1932e0",
      "image": "https://kingsleague.dev/teams/logos/saiyans-fc.svg",
      "imageWhite": "https://kingsleague.dev/teams/logos/saiyans-fc-inverse.svg",
      "url": "https://kingsleague.pro/team/saiyans-fc/",
      "channel": "https://twitch.tv/thegrefg"
    }
  }
]
```

#### `GET /leaderboard/:teamId`

Returns leaderboard stats for a single team.

**Path parameters**

| Parameter | Type   | Description           |
| --------- | ------ | --------------------- |
| `teamId`  | string | Team ID (e.g. `1k`)   |

**Response** `200 OK` — leaderboard entry object (same shape as above)

**Response** `404 Not Found`

```json
{ "message": "Team not found" }
```

---

### Teams

#### `GET /teams`

Returns all Kings League teams.

**Response** `200 OK`

```json
[
  {
    "id": "saiyans-fc",
    "name": "Saiyans FC",
    "color": "#1932e0",
    "image": "https://kingsleague.dev/teams/logos/saiyans-fc.svg",
    "imageWhite": "https://kingsleague.dev/teams/logos/saiyans-fc-inverse.svg",
    "url": "https://kingsleague.pro/team/saiyans-fc/",
    "channel": "https://twitch.tv/thegrefg",
    "socialNetworks": ["https://www.twitch.tv/thegrefg"],
    "players": [
      {
        "id": "saiyans-fc-16",
        "dorsalName": "Alfaya Jr.",
        "fullName": "Victor Alfaya",
        "role": "jugador 11",
        "image": "saiyans-fc-alfaya-jr.webp",
        "stats": {}
      }
    ]
  }
]
```

#### `GET /teams/:id`

Returns a single team by ID.

**Path parameters**

| Parameter | Type   | Description           |
| --------- | ------ | --------------------- |
| `id`      | string | Team ID (e.g. `1k`)   |

**Response** `200 OK` — team object (same shape as above)

**Response** `404 Not Found`

```json
{ "message": "Team not found" }
```

#### `GET /teams/:id/players/:playerId`

Returns a single player from a team.

**Path parameters**

| Parameter  | Type   | Description                             |
| ---------- | ------ | --------------------------------------- |
| `id`       | string | Team ID                                 |
| `playerId` | string | Player number within the team (e.g. `1`) |

**Response** `200 OK`

```json
{
  "id": "saiyans-fc-1",
  "dorsalName": "Portero",
  "fullName": "John Doe",
  "role": "portero",
  "image": "saiyans-fc-portero.webp",
  "stats": {}
}
```

**Response** `404 Not Found`

```json
{ "message": "Team not found" }
```

#### `GET /teams/:id/players-12`

Returns the Player 12 (crowd representative) for a team.

**Path parameters**

| Parameter | Type   | Description |
| --------- | ------ | ----------- |
| `id`      | string | Team ID     |

**Response** `200 OK`

```json
[
  {
    "team": { "id": "saiyans-fc" },
    "name": "Player Name",
    "image": "player-image.webp"
  }
]
```

**Response** `404 Not Found`

```json
{ "message": "Players for team saiyans-fc not found" }
```

---

### Presidents

#### `GET /presidents`

Returns all Kings League presidents.

**Response** `200 OK`

```json
[
  {
    "id": "iker-casillas",
    "name": "Iker Casillas",
    "image": "https://kingsleague.dev/presidents/iker-casillas.webp",
    "teamId": "1k"
  },
  {
    "id": "ibai-llanos",
    "name": "Ibai Llanos",
    "image": "https://kingsleague.dev/presidents/ibai-llanos.webp",
    "teamId": "porcinos-fc"
  }
]
```

#### `GET /presidents/:id`

Returns a single president by ID.

**Path parameters**

| Parameter | Type   | Description                             |
| --------- | ------ | --------------------------------------- |
| `id`      | string | President ID (e.g. `iker-casillas`)     |

**Response** `200 OK` — president object (same shape as above)

**Response** `404 Not Found`

```json
{ "message": "President not found" }
```

---

### Coaches

#### `GET /coaches`

Returns all Kings League coaches.

**Response** `200 OK`

```json
[
  {
    "teamName": "Saiyans FC",
    "name": "Coach Name",
    "image": "https://kingsleague.dev/coaches/coach-name.webp"
  }
]
```

#### `GET /coaches/:teamId`

Returns the coach for a specific team.

**Path parameters**

| Parameter | Type   | Description           |
| --------- | ------ | --------------------- |
| `teamId`  | string | Team ID (e.g. `1k`)   |

**Response** `200 OK` — coach object (same shape as above)

**Response** `404 Not Found`

```json
{ "message": "Coach not found" }
```

---

### Top Scorers

#### `GET /top-scorers`

Returns all Kings League top scorers, ordered by ranking.

**Response** `200 OK`

```json
[
  {
    "ranking": "1",
    "name": "Player Name",
    "team": "saiyans-fc",
    "goals": 12,
    "image": "player-image.webp"
  }
]
```

#### `GET /top-scorers/:rank`

Returns a single top scorer by rank.

**Path parameters**

| Parameter | Type   | Description              |
| --------- | ------ | ------------------------ |
| `rank`    | string | Ranking position (e.g. `1`) |

**Response** `200 OK` — top scorer object (same shape as above)

**Response** `404 Not Found`

```json
{ "message": "Top scorer not found" }
```

---

### Top Assists

#### `GET /top-assists`

Returns all Kings League top assist providers.

**Response** `200 OK`

```json
[
  {
    "rank": "1",
    "name": "Player Name",
    "team": "saiyans-fc",
    "assists": 7,
    "image": "player-image.webp"
  }
]
```

#### `GET /top-assists/:rank`

Returns a single top assister by rank.

**Path parameters**

| Parameter | Type   | Description              |
| --------- | ------ | ------------------------ |
| `rank`    | string | Ranking position (e.g. `1`) |

**Response** `200 OK` — top assister object (same shape as above)

**Response** `404 Not Found`

```json
{ "message": "Top assister not found" }
```

---

### Top Statistics

#### `GET /top-statistics`

Returns aggregate top statistics across the Kings League.

**Response** `200 OK`

```json
{
  "topScorer": { "name": "Player Name", "goals": 12 },
  "topAssister": { "name": "Player Name", "assists": 7 }
}
```

---

### MVP

#### `GET /mvp`

Returns all Kings League Most Valuable Players.

**Response** `200 OK`

```json
[
  {
    "name": "Player Name",
    "team": "saiyans-fc",
    "image": "player-image.webp",
    "week": 1
  }
]
```

---

### Schedule

#### `GET /schedule`

Returns the full match schedule including results for completed matches.

**Response** `200 OK`

```json
[
  {
    "week": 1,
    "matches": [
      {
        "home": { "id": "saiyans-fc", "name": "Saiyans FC" },
        "away": { "id": "porcinos-fc", "name": "Porcinos FC" },
        "homeScore": 3,
        "awayScore": 1,
        "date": "2023-01-07T18:00:00.000Z"
      }
    ]
  }
]
```

---

### Players 12

#### `GET /players-12`

Returns all Kings League Players 12 (crowd representatives) across all teams.

**Response** `200 OK`

```json
[
  {
    "team": { "id": "saiyans-fc" },
    "name": "Player Name",
    "image": "player-image.webp"
  }
]
```

---

## Error responses

All endpoints return a consistent error shape when a resource is not found:

```json
{ "message": "Not Found" }
```

Trailing slashes are automatically redirected to the canonical URL without a trailing slash.

---

## Running locally

```bash
npm install
npm run dev
```

The API runs on Cloudflare Workers via [Wrangler](https://developers.cloudflare.com/workers/wrangler/). See [wrangler.toml](../wrangler.toml) for configuration.
