# Description
Bans a player from all places for a duration.

# Parameters

| Name | Type | Default | Description |
| - | - | - | - |
| Player | String/Number | | The player you want to ban (username/userID) |
| Length | String | | How long the place will be banned for (suffixes: s, m, h, d, w, m, y, forever) |
| Reason | String | "" | Why you want to ban the player (optional) |

# Responses

| Name | Type | Description | Solution |
| - | - | - | - |
| Player argument Missing | Error | There is nothing listed for the player argument  | Insert the player's name  | 
| Length is not a valid length | Error | The argument listed for the length parameter could not be converted into a duration | Insert a valid number followed by a valid suffix |
| Could not filter reason | Error | The server failed to send or receive a request to filter the reason | Check network and retry |
| `Player` is not a valid player | Error | Could not locate the specified player | Insert a valid player name | |
| Error calling data stores | Error | A request to retrieve the datastore from Roblox could not be sent or received | Check network |
| `Player` was banned from all servers (duration: `length`) for `reason` | Success | The player was kicked and received the reason message. They cannot join any place anymore. |
| `Player` was banned from all servers (duration: `length`) | Success | The player was kicked with no reason message. They cannot join any place anymore. |
