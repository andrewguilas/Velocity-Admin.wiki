# Description
Heals the player's health by an amount.

# Parameters

| Name | Type | Default | Description |
| - | - | - | - |
| Player | String/Number | | The player you want to heal (username/user ID) |
| Amount| Number| | The amount of health that will be given to the player |


# Responses

| Name | Type | Description | Solution |
| - | - | - | - |
| Player argument Missing | Error | There is nothing listed for the player argument  | Insert the player's name/ID  | 
| Amount argument Missing | Error | There is nothing listed for the amount argument  | Insert a number  | 
| `Amount` is not a number | Error | The argument for the "amount" parameter could not be transformed into a number | Insert a valid number |
| `Player` is not a valid player | Error | Could not locate the specified player | Insert a valid player name |
| `Player`'s character does not exist | Error | The player's character is not found in the game | Wait for the player's character to load in and retry |
| `Player` was healed by `Amount` HP | Success | The player's health increased by the amount | |