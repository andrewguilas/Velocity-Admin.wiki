# Description
Checks if the player is in the group.

# Parameters

| Name | Type | Default | Description |
| - | - | - | - |
| Player | String/Number | | The player you want to check the age of. |

# Responses

| Name | Type | Description | Solution |
| - | - | - | - |
| Player argument Missing | Error | There is nothing listed for the player argument  | Insert the username/ID | 
| Group ID argument Missing | Error | There is nothing listed for the group argument  | Insert the group ID | 
| Player is not a valid player | Error | The player could not be found in the game | Insert a valid player name or player ID |
| Error checking if `Player Name` is in group `Ground Name` (`Group ID`) | Error | The server could not contact Roblox to check if the player is in the ground | Check network and retry |
| `Player` is in group `Ground Name` (`Group ID`) | Success | |
| `Player` is NOT in group `Ground Name` (`Group ID`) | Success | |