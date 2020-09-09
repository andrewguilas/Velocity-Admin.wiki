# Description
Gives the player a sword.

# Parameters

| Name | Type | Default | Description |
| - | - | - | - |
| Player | String | | The player who will receive the sword. |

# Responses

| Name | Type | Description | Solution |
| - | - | - | - |
|  Player argument Missing | Error  | There is nothing listed for the player argument  | Insert the player's name  | 
| `Player` is not a valid player | Error | Could not locate the specified player | Insert a valid player name |
| Error giving sword to `player` | Error | The sword could not be cloned from Roblox and into the player's backpack | Check internet connection and try again |
| `Player` was given a sword | Success | A sword was cloned into the player's backpack |