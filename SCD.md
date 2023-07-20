**Warning:** Page is under construction
<br><br>
SCD is a sound container file format that is used in the trilogy for storing all of its audio files. the underlying audio stream can be of different formats like Vorbis, MP3, XMA, or ADPCM. the PC version SCDs all store the audio streams in Vorbis (for music) and ADPCM (for sfx and voiceovers). 
<br><br>As the sub header structure varies in all the three games, it is written separately under the respective game's section.

## Common Offsets
### Header section
| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| 0x0 | 0x4 | UInt32 | FourCC. Always 0x53454442 (SEDB, "Section Data Binary") |
| 0x4 | 0x4 | UInt32 | Resource FourCC, always SSCF |
| 0x8 | 0x4 | UInt32 | Unknown, always 3 |
| 0xC | 0x2 | UInt16 | Unknown, (Version ?, always 1024) |
| 0xE | 0x2 | UInt16 | Unknown, always 48 |
| 0x10 | 0x4 | UInt32 | File size |
| 0x14 | 0x8 | UInt64[2] | Reserved, always null |
| 0x1C | 0x8 | UInt64[2] | Reserved, always null |
| 0x24 | 0x8 | UInt64[2] | Reserved, always null |
| 0x2C | 0x4 | UInt32 | Reserved, always null |

### Audio Info section
The info section offset is given in the Sub header.
| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| 0x0 | 0x4 | UInt32 | Audio stream size |
| 0x4 | 0x4 | UInt32 | Number of Channels |
| 0x8 | 0x4 | UInt32 | Sample Rate |
| 0xC | 0x4 | UInt32 | Format flag, see [Flag info](https://github.com/LR-Research-Team/Datalog/wiki/SCD#flag-info) |
| 0x10 | 0x4 | UInt32 | Loop Start |
| 0x14 | 0x4 | UInt32 | Loop End |
| 0x18 | 0x4 | UInt32 | Decoder/MetaData/XOR table? chunk size |

The Decoder/MetaData/XOR table? chunk begins 4 bytes after its size offset

#### Flag info
An UInt32 value is used to indicate the format of the underlying audio stream that is stored inside the SCD file. 
<br>Value ``6`` would indicate Vorbis
<br>Value ``12`` would indicate ADPCM

#### Audio stream info
Vorbis type streams have the audio header, while the ADPCM ones do not. you have to manually generate a WAV ADPCM header with the necessary info given in the [Audio Info Section](https://github.com/LR-Research-Team/Datalog/wiki/SCD/_edit#audio-info-section)
<br>Final Fantasy XIII-2 and Lightning Returns: Final Fantasy XIII have its Vorbis type stream's header XORd. these SCD files also have a XOR table by which you would have to decode the header.

# Final Fantasy XIII
N.B.: Most parts of the sub header is not properly reversed yet. only the basic info required for audio extraction is given.
### Sub Header section
| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| 0x0 | 0x4 | UInt32 | Unknown, always 65537 |
| 0x4 | 0x2 | UInt16 | Unknown, always 1 |
| 0x6 | 0x2 | UInt16 | Unknown, 0 on ADPCM stream & 8000 on vorbis stream |
| 0x8 | 0x4 | UInt32 | Unknown, always 96 |
| 0xC | 0x4 | UInt32 | Unknown, always 112 |
| 0x10 | 0x4 | UInt32 | Unknown, always 128 |
| 0x14 | 0x4 | UInt32 | Reserved, always null |
| 0x18 | 0x4 | UInt32 | Unknown, always 144 |
| 0x1C | 0x4 | UInt32 | Unknown, 0 on vorbis stream |
| 0x20 | 0x4 | UInt32 | Unknown, always 160 |
| 0x24 | 0xC | UInt32[3] | Reserved, always null |
| 0x30 | 0x4 | UInt32 | Unknown, always 192 |
| 0x34 | 0xC | UInt32[3] | Reserved, always null |
| 0x40 | 0x4 | UInt32 | [Audio Info Offset](https://github.com/LR-Research-Team/Datalog/wiki/SCD/_edit#audio-info-section) |
| 0x44 | 0xC | UInt32[3]| Reserved, always null |
| 0x50 | 0x4 | UInt32 | Unknown sub chunk 1 offset |
| 0x54| 0x4| UInt32[3]| Reserved, always null |
| 0x60 | 0x4| UInt32 | Unknown sub chunk 2 offset |
| 0x64 | 0x4 | UInt32[3] | Reserved, always null |
| 0x70 | 0x2 | UInt16 | Unknown, 1025 on ADPCM stream & 257 on vorbis stream |
| 0x72 | 0x2 | UInt16 | Unknown, always 384 |
| 0x74 | 0x2 | UInt32 | Unknown, 0 on ADPCM stream & 33 on vorbis stream |
| 0x78 | 0x4 | Float32 | SCD volume, volume of the file ingame |
| 0x7C | 0x4 | UInt32 | SCD file number or id, part of the filecode |
| 0x80| 0x4 | UInt64[2] | Reserved, always null |


# Final Fantasy XIII-2
N.B.: Most parts of the sub header is not properly reversed yet. only the basic info required for audio extraction is given.
### Sub Header section
| Offset | Size | Type | Description |
| --- | --- | --- | --- |


# Lightning Returns: Final Fantasy XIII
N.B.: Most parts of the sub header is not properly reversed yet. only the basic info required for audio extraction is given.
### Sub Header section
| Offset | Size | Type | Description |
| --- | --- | --- | --- |