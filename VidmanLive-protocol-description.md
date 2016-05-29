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
Contains object in [AMF format](http://download.macromedia.com/pub/labs/amf/amf0_spec_121207.pdf)

| Name | Number of bytes | Description |
|------|-----------------|-------------|
|  | 41 |  |
|  | 1 | AMF_DATA_TYPE_STRING = 0x02 |
|  | 2 | Integer A, length of next string |
|  | 1 | AMF_DATA_TYPE_STRING = 0x02 |
|  | 2 | Integer A, length of next string |
| Stream name | A+1 | `stream_name` field of `createBroadcast` request, but `0xC3` is inserted at 101 position |
|  | 1 | AMF_DATA_TYPE_STRING = 0x02 |
|  | 2 | Integer, length of next string |
|  | 4 | "live" |
|  | 1 | AMF_DATA_TYPE_STRING = 0x02 |
|  | 2 | Integer B, length of next string |
| Credential | B+2 | `credential` field of `createBroadcast` request, but `C3` is inserted at 242 and 114 position |
| onMetaData |  | metadata object |

Pretty representation:
```JSON
{
  "onMetaData": {
    "frameHeight": 568,
    "trackinfo": [
      {
        "sampledescription": [
          {
            "sampletype": "H264"
          }
        ],
        "language": "eng",
        "description": "{H264CodecConfigInfo: codec:H264, profile:Main, level:2.1, frameSize:320x568, displaySize:320x568, crop: l:0 r:0 t:0 b:0}",

        "type": "video",  // after "t" in "type" goes "0xC5"
        "profile-level-id": "640015",
        "timescale": 90000,
        "sprop-parameter-sets": "Z2QAFazTBQEn5YBtChKcAA==,aO4G4sA"
      },
      {
        "config": "1208",
        "sampledescription": [
          {
            "sampletype": "mpeg4-generic"
          }
        ],
        "language": "eng",
        "description": "{AACFrame: codec:AAC, channels:1, frequency:44100, samplesPerFrame:1024, objectType:LC}",
        "type": "audio",
        "timescale": 90000
      }
    ],
    "audiocodecid": "mp4a",
    "frameWidth": 320,
    "rtpsessioninfo": {
      "name": "Live stream from Periscope",
      "connectiondata": "In IP4 0.0.0.0",
      "protocolversion": 0,
      "timing": "0 0" // after first "0" goes "0xC5"
    },
    "audiosamplerate": 44100,
    "height": 568,
    "width": 320,
    "displayWidth": 320,
    "videocodecid": "avc1",
    "displayHeight": 568,
    "audiochannels": 1
  }
}
```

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