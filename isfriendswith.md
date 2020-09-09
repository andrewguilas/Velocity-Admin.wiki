# Description
Checks if the player is friends with the user.

# Parameters

| Name | Type | Default | Description |
| - | - | - | - |
| Player | String/Number | | The player |
| User | String/Number | | The user |

# Responses

| Name | Type | Description | Solution |
| - | - | - | - |
| Player argument Missing | Error | There is nothing listed for the player argument  | Insert the player's username/ID | 
| User argument Missing | Error | There is nothing listed for the user argument  | Insert the username/ID | 
| Error finding username of `UserId` | Error | A request could not be sent or received to retrieve the username of the user ID from Roblox | Check network and retry |
| Error finding username of `Username` | Error | A request could not be sent or received to retrieve the user IDof the user ID from Roblox | Check network and retry |
| User is not a valid argument type | Error | The user argument is not a string or number | Insert a string or number |
| Player is not a valid player | Error | The player could not be found in the game | Insert a valid player name or player ID |
| `Player` is friends `User` | Success | |
| `Player` is NOT friends `User` | Success | |