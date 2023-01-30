## Installation  
To use Neosoid you'll need to first download the latest version from [Releases](https://github.com/JanoschABR/neosoid/releases/).  
At the time of writing this the newest version is 3.0.0.
Make sure to choose the neosoid_X-X-X.zip and not the Source Code.

After downloading the zip file, extract all of it's contents into a folder.
The location of the folder does not matter.

## Setup
Neosoid is configured using command-line arguments.  
This means all the options we will be discussing later are simply appended to the command instead of being selected in a menu.

The options are specified using Key-Value pairs delimited by an equal sign. *(i.e. Key=Value)*
Following options are available for every service:
| Name  | Required | Example | Description |
| ------------- | ------------- | ------------- | ------------- |
| `service` | Yes | `pulsoid` | The identifier of the service to use. |
| `port` | Yes | `4444` | The port that the WebSocket will be opened on. |
| `debug` | No | `true` | Whether or not to enable debug output. |
| `minimize` | No | `true` | Whether or not to minimize the window on startup. |

## Important info about Pulsoid
If you are planning to use Pulsoid as your heartbeat provider, you have two options:
- The Pulsoid RPC
- The Pulsoid BRO-Plan API

If you are able to, I recommend using the BRO-Plan API, as using the RPC is technically against TOS and may get your account terminated.  
However since access to the API requires a monthly subscription to the BRO-Plan the RPC is the only free option.

## Pulsoid (using the RPC)
The service identifier is `pulsoid`.
| Name  | Required | Example | Description |
| ------------- | ------------- | ------------- | ------------- |
| `input` | Yes | `107d0897-2eaf-4fff-a479-beac03014738` | The ID or URL of the Pulsoid widget.  |

## Pulsoid (using the API)
The service identifier is `pulsoid-token`.
| Name  | Required | Example | Description |
| ------------- | ------------- | ------------- | ------------- |
| `token` | Yes | --- | The API token provided by Pulsoid.  |  

*Note: The token must have access to the `data:heart_rate:read` scope*

## Hyperate
The service identifier is `hyperate`.
| Name  | Required | Example | Description |
| ------------- | ------------- | ------------- | ------------- |
| `device` | Yes | `A06DE` | The device ID shown in the Hyperate app.  |