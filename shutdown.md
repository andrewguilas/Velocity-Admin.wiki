# Description
Shuts down the server in a duration.

# Parameters

| Name | Type | Default | Description |
| - | - | - | - |
| Dekay | Number | | How long until the server is shut down (optional) |

# Responses

| Name | Type | Description | Solution |
| - | - | - | - |
| Delay must be a number | Error | The delay (optional) must be a number | Insert a valid number |
| Server shutting down in `duration` seconds | Success | All players were notified that the server would shut down in the specified duration |
| Server shutting down | Success | All players were notified that the server would shut down immediately |