> [!WARNING]
> The Lua API is still a work in progress, any of these functions may not be fully implemented. <br>
## Lua API
> [!TIP] 
> All of the Lua Api operates as Java objects on the plugin-side. This means that most, if not all, of the methods should be available for usage.

In the API's current state, this is just documentation and planning for future functionality.

### Vector3

<details><br>

- `Vector3.x` → `number`
- `Vector3.y` → `number`
- `Vector3.z` → `number`

</details>

### Player
<details><br>

- `Player:getUUID()` → `string`
- `Player:getName()` → `string`
- `Player:getHealth()` → `number`
- `Player:setHealth(health)` → `nil`
- `Player:getWorld()` → `string`
- `Player:getLocation()` → `Vector3`
- `Player:teleport(position)` → `nil`
- `Player:teleport(position, worldName)` → `nil`
- `Player:teleport(x, y, z)` → `nil`
- `Player:sendMessage(message)` → `nil`
- `Player:isSneaking()` → `bool`
- `Player:setSneaking(sneak)` → `nil`
- `Player:isSprinting()` → `bool`
- ~~`Player:playNote`~~
- ~~`Player:playSound`~~
- ~~`Player:stopSound`~~
- ~~`Player:showTitle`~~
- ~~`Player:hideTitle`~~
- `Player:setPlayerTime(time, relative)` → `nil`
- `Player:getPlayerTime()` → `numer`
- `Player:resetPlayerTime()` → `nil`
- ~~`Player:setPlayerWeather(weather)` → `nil`~~

</details>

### GameBuilder

<details><br>

- `GameBuilder:setDisplayName(name)` → `nil`
- `GameBuilder:registerCallback(event, function (Game, args...))` → `nil`

</details>

##### Game Events

> [!IMPORTANT]
> These events will **only** fire for players that are the game that is passed to the callback.


| Event Name            | Arguments                    |
|-----------------------|------------------------------|
|`ON_GAME_START`        | `game`                       |
|`ON_GAME_END`          | `game`                       |
|`ON_GAME_TICK`         | `game`                       |
|`ON_PLAYER_JOIN_QUEUE` | `game`, `player`             |
|`ON_PLAYER_LEAVE_QUEUE`| `game`, `player`             |
|`ON_PLAYER_DEATH`      | `game`, `player`, `cause`    |
|`ON_PLAYER_SPAWN`      | `game`, `player`, `position` |
|`ON_PLAYER_LEAVE_GAME` | `game`, `player`             |
|`ON_PLAYER_DISCONNECT` | `game`, `player`, `reason`   |

More planned

### Game


# Script Environment
## (Constants) `_G.Time`
| Key        | Value   |
| :--------- | ------: |
| `DAY`      |     `0` |
| `NOON`     |  `6000` |
| `SUNSET`   | `12000` |
| `NIGHT`    | `13000` |
| `MIDNIGHT` | `18000` |
| `SUNRISE`  | `23000` |
