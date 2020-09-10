# Description
Removes all the tools the player is holding or is in their backpack.

# Parameters

| Name | Type | Default | Description |
| - | - | - | - |
| Player | String | | The player you want to clear the tools of |

# Responses

| Name | Type | Description | Solution |
| - | - | - | - |
|  Player argument Missing | Error  | There is nothing listed for the player argument  | Insert the player's name  | 
| `Player` is not a valid player | Error | Could not locate the specified player | Insert a valid player name |
| Player's character does not exist | Error | The player's character has not loaded in yet | Ensure the player's character has loaded in and retry |
| The following tools were removed from `Player`... `Tools` | Success | The listed tools were unequipped &/ removed | |
| Player has no tools | Success | No tools were detected in the player's backpack or was holded | |

| Error giving f3x to `player` | Error | The f3x tool could not be cloned from Roblox and into the player's backpack | Check internet connection and try again |
| `Player` was given a f3x | Success | A f3x tool was cloned into the player's backpack |