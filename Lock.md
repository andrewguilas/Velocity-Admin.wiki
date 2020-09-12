# Description
Locks the server preventing incoming people from joining with a reason.

# Parameters

| Name | Type | Default | Description |
| - | - | - | - |
| Reason| String | | Why the server is locked (optional) |

# Responses

| Name | Type | Description | Solution |
| - | - | - | - |
| Could not filter Reason | Error | A request could not be sent/received to and from Roblox servers to filter the reason | Check network |
| Server locked for `reason` | Success | Player cannot join the server anymore. They will be shown the reason upon attempting to join | |
| Server locked | Success | Player cannot join the server anymore. | |