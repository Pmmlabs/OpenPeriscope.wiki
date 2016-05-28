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
|  | 41 |  |
|  | 1 | AMF_DATA_TYPE_STRING = 0x02 |
|  | 2 | Integer A, length of next string |
| Stream name | A+1 | `stream_name` field of `createBroadcast` request, but `0xC3` is inserted at 101 position |
|  | 1 | AMF_DATA_TYPE_STRING = 0x02 |
|  | 2 | Integer, length of next string |
|  | 4 | "live" |
|  | 1 | AMF_DATA_TYPE_STRING = 0x02 |
|  | 2 | Integer B, length of next string |
|  | B+2 | `credential` field of `createBroadcast` request, but `C3` is inserted at 242 and 114 position |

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