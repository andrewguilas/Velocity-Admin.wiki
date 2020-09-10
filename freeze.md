# Description
Makes the player immovable.

# Parameters

| Name | Type | Default | Description |
| - | - | - | - |
| Player | String | | The player you want to freeze |

# Responses

| Name | Type | Description | Solution |
| - | - | - | - |
|  Player argument Missing | Error  | There is nothing listed for the player argument  | Insert the player's name  | 
| `Player` is not a valid player | Error | Could not locate the specified player | Insert a valid player name |
| `Player`'s character does not exist | Error | The player's character has not loaded in yet | Ensure the player's character has loaded in and retry |
| `Player` was frozen | Success | The player cannot move at all | |