# Description
Announces a message to the entire server.

# Parameters

| Name | Type | Default | Description |
| - | - | - | - |
| Text | String | | The message that will be sent (optional) |

# Responses

| Name | Type | Description | Solution |
| - | - | - | - |
| Delay must be a number | Error | The delay (optional) must be a number | Insert a valid number |
| Server shutting down in `delay` seconds | Success | The server will shut down in the duration | |
| Server shutting down | Success | The server will shut down immediately | |