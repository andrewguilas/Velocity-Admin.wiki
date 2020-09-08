# Name

## Description
Changes the player's name over their head.

## Parameters

| Name | Type | Default | Description |
| - | - | - | - |
| Player | String | | The player you want to change the name of. |
| ID | Number | "" | The chosen name (no word limit). If blank, the player's name will be set to their default username. (Optional) |

## Responses

| Name | Type | Description | Solution |
| - | - | - | - |
|  Player argument Missing | Error  | There is nothing listed for the player argument  | Insert the player's name  | 
|  Could not filter name | Error  | There was an error requesting Roblox to filter the text  | Try again or insert in appropriate text | 
| `Player` is not a valid player | Error | Could not locate the specified player | Insert a valid player name |
| `Player`'s character does not exist | Error | The player's character could not be located | Check if the player's character has loaded in |
| `Player`'s name was changed to `Name` | Success | The player's name was changed | 
| `Player`'s custom name was removed. Now using the player name | Success | The player's name was set to their default username |