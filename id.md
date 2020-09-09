# Description
Returns the player's user ID.

# Parameters

| Name | Type | Default | Description |
| - | - | - | - |
| Player | String/Number | | TThe player you want to check the ID of. |

# Responses

| Name | Type | Description | Solution |
| - | - | - | - |
| Player argument Missing | Error | There is nothing listed for the player argument  | Insert the username/ID | 
| Player is not a valid player | Error | The player could not be found in the game | Insert a valid player name or player ID |
| `Player`'s user ID is `ID`. | Success | The player's user ID was returned | | 