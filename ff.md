# Description
Gives the player a forcefield.

# Parameters

| Name | Type | Default | Description |
| - | - | - | - |
| Player | String | | The player you want to give forcefield. |

# Responses

| Name | Type | Description | Solution |
| - | - | - | - |
|  Player argument Missing | Error  | There is nothing listed for the player argument  | Insert the player's name  | 
| `Player` is not a valid player | Error | Could not locate the specified player | Insert a valid player name |
| `Player`'s character does not exist | Error | The player's character could not be located | Check if the player's character has loaded in |
| `Player` given a forcefield | Success | The player's character was given a forcefield |