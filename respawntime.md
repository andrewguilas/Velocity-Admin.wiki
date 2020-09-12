# Description
Changes the default respawn time for all players.

# Parameters

| Name | Type | Default | Description |
| - | - | - | - |
| Duration | Number | | How long it will take for a player to respawn. |

# Responses

| Name | Type | Description | Solution |
| - | - | - | - |
| Duration argument Missing | Error | There is nothing listed for the Duration argument  | Insert in a number | 
| Duration needs to be a number | Error | The argument for duration is not a number | Insert a number |
| Respawn duration changed to `duration` | Success | Players who die will now respawn in the specified duration | |