# Redis Integration for Unity Platformer

This document explains how we integrated a Redis database to store player statistics (Time, Kills, Gems, Score) using a Dockerized environment and Unity's HTTP system.

## 1. Infrastructure Setup (Docker)

Since Unity uses `UnityWebRequest` (HTTP), we use **Webdis**, a middleware that translates HTTP requests into Redis commands.

### How to Run the Database
Before playing the game, you must run the following commands in your terminal to start the server:

```bash
# 1. Start the Redis Database
docker run -d --name redis-db redis

# 2. Start Webdis (HTTP Interface) linked to the Database
docker run -d -p 7379:7379 --link redis-db:redis -e REDIS_HOST=redis anapsix/webdis
```

*   **Test URL:** Open [http://localhost:7379/GET/test](http://localhost:7379/GET/test) in your browser.
*   If you see a JSON response, the server is ready.

---

## 2. Unity Architecture

We chose **HTTP (REST)** over a native Redis TCP client to avoid complex DLL dependency management in Unity.

### Core Scripts

| Script Name | Responsibility |
| :--- | :--- |
| **`RedisManager.cs`** | Handles `UnityWebRequest`. Sends JSON data to `http://localhost:7379/SET/...`. |
| **`LevelStats.cs`** | A pure Data Model (Class) that holds the stats (`time`, `kills`, `gems`) to be serialized into JSON. |
| **`GameStats.cs`** | A static global tracker. Counts Kills/Gems during gameplay and calculates the final Score based on level totals. |

### Integration Points

1.  **Tracking Stats:**
    *   **Kills:** Incremented in `PlayerEnemyCollision.cs` (only when enemy health hits 0).
    *   **Gems:** Incremented in `PlayerTokenCollision.cs` upon collection.
    
2.  **Saving Data:**
    *   When the player enters the **VictoryZone**, the `VictoryZone.cs` script triggers `RedisManager.SaveStats()`.
    *   It gathers current data from `GameStats`, converts it to JSON, and pushes it to Redis.

---

## 3. Data Structure

The data is stored in Redis using the **Key-Value** format.

*   **Key:** `stats:PlayerName` (e.g., `stats:Player1`)
*   **Value:** A JSON String containing the run details.

**Example JSON stored in DB:**
```json
{
  "playerName": "Player1",
  "timeElapsed": 45.5,
  "kills": 3,
  "gems": 12,
  "percentage": 100.0,
  "score": 850
}
```

---

## 4. Troubleshooting

*   **Error 503 Service Unavailable:** 
    *   This means Webdis is running, but the Redis DB is stopped. 
    *   **Fix:** Run `docker rm -f $(docker ps -a -q)` to clear containers, then run the two setup commands again.
*   **Game Lag on Win:** 
    *   The `RedisManager` uses a Coroutine (`IEnumerator`), so saving is asynchronous and will not freeze the game.