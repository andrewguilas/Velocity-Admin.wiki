# Description
Displays the status to the entire server. Won't be removed unless called.

# Parameters

| Name | Type | Default | Description |
| - | - | - | - |
| Text | String | | The status that will be displayed indefinitely |

# Responses

| Name | Type | Description | Solution |
| - | - | - | - |
| Text argument Missing | Error | There is nothing listed for the text argument | Insert in a string | 
| Could not filter text | Error | A request could not be sent/received to and from Roblox servers to filter the reason | Check network |
| Status was made: `text` | Success | The status was displayed for all players | |