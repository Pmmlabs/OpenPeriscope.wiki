**Vidmanlive** is used for video broadcasting in Periscope app instead of previous **liveorigin** (RTMP).

Endpoint: `vidman-[region].periscope.tv` (region for example, `eu-central-1`)<br>
Port: 80

#### Traffic dump

On create broadcast: [pcapng (Wireshark)](https://github.com/Pmmlabs/OpenPeriscope/files/287727/periscope_create.pcapng.zip) | [Raw data](https://github.com/Pmmlabs/OpenPeriscope/files/287730/create.zip)<br>
On start streaming: [pcapng (Wireshark)](https://github.com/Pmmlabs/OpenPeriscope/files/287728/periscope_streamvideo.pcapng.zip) | [Raw data](https://github.com/Pmmlabs/OpenPeriscope/files/287729/streamvideo.zip)

### The protocol
Chart of communication in single TCP-session is following:

1. Client sends header to server
1. Server sends response to client
1. (optional) Client sends empty packets (filled with 0x2D bytes) until user clicks "Start broadcast" button
1. Client sends body (video) to server

#### Header
| Name | Number of bytes | Description |
|------|-----------------|-------------|
|  |  |  |
|  |  |  |
|  |  |  |

#### Server response
| Name | Number of bytes | Description |
|------|-----------------|-------------|
|  |  |  |
|  |  |  |
|  |  |  |

#### Body
| Name | Number of bytes | Description |
|------|-----------------|-------------|
|  |  |  |
|  |  |  |
|  |  |  |

### Bash command for testing

```
(cat header; sleep 5; cat body) | nc vidman-eu-central-1.periscope.tv 80
```