# Removehats

## Description
Removes all the accessories on the player.

## Parameters

| Name | Type | Default | Description |
| - | - | - | - |
| Player | String | | The player you want to remove all the accessories of |

## Responses

| Name | Type | Description | Solution |
| - | - | - | - |
|  Player argument Missing | Error  | There is nothing listed for the player argument  | Insert the player's name  | 
| `Player` is not a valid player | Error | Could not locate the specified player | Insert a valid player name |
| `Player`'s character does not exist | Error | The player's character could not be located | Check if the player's character has loaded in |
| Removed the follow accessories from `Player`... `Accessories` | Success | Lists the accessories that were removed from the player |
| No accessories detected for `Player` | Success | No accesories were detected onthe player |