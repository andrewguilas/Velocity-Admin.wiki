# Description
Changes the player's jump power.

# Parameters

| Name | Type | Default | Description |
| - | - | - | - |
| Player | String | | The player you want to change the jump power of |
| Amount | Number | | The amount you want to set the player's jump power to |

# Responses

| Name | Type | Description | Solution |
| - | - | - | - |
| Player argument Missing | Error  | There is nothing listed for the player argument  | Insert the player's name  | 
| Amount argument Missing | Error  | There is nothing listed for the amount argument  | Insert a number  | 
| `Player` is not a valid player | Error | Could not locate the specified player | Insert a valid player name |
| `Player`'s character does not exist | Error | The player's character has not loaded in yet | Ensure the player's character has loaded in and retry |
| `Player`'s jump power was changed to `Amount` | Success | | |