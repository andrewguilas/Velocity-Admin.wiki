# Description
Teleports player1 to player2.

# Parameters

| Name | Type | Default | Description |
| - | - | - | - |
| Player1 | String | | The player who will be teleported. |
| Player2 | String | | Where player1 will be teleported to. |

# Responses

| Name | Type | Description | Solution |
| - | - | - | - |
| Player1 Argument Missing | Error | There is nothing listed for the player1 argument  | Insert the player's name  | 
| Player2 Argument Missing | Error | There is nothing listed for the player2 argument  | Insert the player's name  | 
| `Player2` does not exist | Error | The second player could not be located | Insert a valid player2 name |
| `Player2`'s character does not exist | Error | The second player's character has not loaded in | Ensure the player and character has loaded, try again |
| `Player` is not a valid player | Error | Could not locate the player1 | Insert a valid player name |
| `Player1`'s character does not exist | Error | Player's 2 character hasn't loaded in yet | Ensure the player and character has loaded, try again |
| `Player` was teleported to `Player2 | Success | Player1's character was moved to Player2's location | |