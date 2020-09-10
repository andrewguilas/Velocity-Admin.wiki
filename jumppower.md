# Description
Gives the player f3x.

# Parameters

| Name | Type | Default | Description |
| - | - | - | - |
| Player | String | | The player who will receive the f3x tool |

# Responses

| Name | Type | Description | Solution |
| - | - | - | - |
|  Player argument Missing | Error  | There is nothing listed for the player argument  | Insert the player's name  | 
| `Player` is not a valid player | Error | Could not locate the specified player | Insert a valid player name |
| Error giving f3x to `player` | Error | The f3x tool could not be cloned from Roblox and into the player's backpack | Check internet connection and try again |
| `Player` was given a f3x | Success | A f3x tool was cloned into the player's backpack |