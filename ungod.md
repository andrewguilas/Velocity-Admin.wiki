# Description
Sets the player's health to the previous health before being goded.

# Parameters

| Name | Type | Default | Description |
| - | - | - | - |
| Player | String/Number | | The player you want to ungod (username/user ID) |

# Responses

| Name | Type | Description | Solution |
| - | - | - | - |
|  Player argument Missing | Error  | There is nothing listed for the player argument  | Insert the player's name  | 
| `Player` is not a valid player | Error | Could not locate the specified player | Insert a valid player name |
| `Player`'s character does not exist | Error | The player's character could not be found in the game | Wait for the player's character to load |
| `Player` is already ungoded | Success | No changes were made | |
| `Player` was ungoded | Success | The player's maxhealth and health was set to their corresponding stats before being goded | |