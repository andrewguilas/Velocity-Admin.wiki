# Description
Sets the player's health to infinite.

# Parameters

| Name | Type | Default | Description |
| - | - | - | - |
| Player | String/Number | | The player you want to god (username/user ID) |

# Responses

| Name | Type | Description | Solution |
| - | - | - | - |
|  Player argument Missing | Error  | There is nothing listed for the player argument  | Insert the player's name  | 
| `Player` is not a valid player | Error | Could not locate the specified player | Insert a valid player name |
| `Player`'s character does not exist | Error | The player's character could not be found in the game | Wait for the player's character to load |
| `Player` is already goded | Success | No changes were made | |
| `Player` was goded | Success | The player's health was set to infinite and cannot be damaged | |