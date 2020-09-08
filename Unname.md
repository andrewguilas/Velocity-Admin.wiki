# Unname

## Description
Changes the player's name to their default name.

## Parameters

| Name | Type | Default | Description |
| - | - | - | - |
| Player | String | | The player you want to reset the name of. |

## Responses

| Name | Type | Description | Solution |
| - | - | - | - |
|  Player argument Missing | Error  | There is nothing listed for the player argument  | Insert the player's name  | 
| `Player` is not a valid player | Error | Could not locate the specified player | Insert a valid player name |
| `Player`'s character does not exist | Error | The player's character could not be located | Check if the player's character has loaded in |
| `Player`'s custom name was removed. Now using the player name | Success | The player's name was set to their default username |