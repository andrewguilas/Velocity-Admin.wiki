# Description
Returns the player's rank & role in a group.

# Parameters

| Name | Type | Default | Description |
| - | - | - | - |
| Player | String/Number | | The player you want to check the age of. |

# Responses

| Name | Type | Description | Solution |
| - | - | - | - |
| Player argument Missing | Error | There is nothing listed for the player argument  | Insert the username/ID | 
| Group ID argument Missing | Error | There is nothing listed for the group ID argument  | Insert the group ID | 
| Group ID needs to be a number | Error | The argument for Group ID is not a number | Insert a number |
| Error retrieving group info | Error | Failed to retrieve group info or the group ID is not a valid group ID | Check network, insert a valid group ID, retry |
| Player is not a valid player | Error | The player could not be found in the game | Insert a valid player name or player ID |
| Error Retrieving `Player`'s role in `Group Name` (`Group ID`) | Error | Failed to retrieve the rank of the player in the group | Check network and retry |
| Error Retrieving `Player`'s rank in `Group Name` (`Group ID`) | Error | Failed to retrieve the rank of the player in the group | Check network and retry |
| Error checking if `Player` is in `GroupName` (`ID`) | Error | Failed to run logic | Check network and retry |
| `Player`'s role in `Group Name` (`Group ID`) is `Role` (`Rank`) | Success | |