# Description
Kicks the player from the game with a reason.

# Parameters

| Name | Type | Default | Description |
| - | - | - | - |
| Player | String | | The player you want to kick |
| Reason | String | "" | Why you want to kick the player (optional) |

# Responses

| Name | Type | Description | Solution |
| - | - | - | - |
| Player argument Missing | Error  | There is nothing listed for the player argument  | Insert the player's name  | 
| Could not filter reason | Error | The server failed to send or receive a request to filter the reason | Check network and retry |
| `Player` is not a valid player | Error | Could not locate the specified player | Insert a valid player name ||
| `Player` was kicked for `reason` | Success | The player was kicked and received the reason message |
| `Player` was kicked | Success | The player was kicked with no reason message |
