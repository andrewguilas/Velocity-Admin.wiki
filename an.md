# Description
Announces a message to the entire server.

# Parameters

| Name | Type | Default | Description |
| - | - | - | - |
| Text | String | | The message that will be sent |

# Responses

| Name | Type | Description | Solution |
| - | - | - | - |
| Text argument Missing | Error | There is nothing listed for the text argument | Insert in a string | 
| Could not filter text | Error | A request could not be sent/received to and from Roblox servers to filter the reason | Check network |
| Announcement made: `text` | Success | All players were notified of the announcement | |