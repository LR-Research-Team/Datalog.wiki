SCD is a sound container file format that is used in the trilogy for storing all of its audio files. the underlying audio stream can be of different formats like Vorbis, MP3, XMA, or ADPCM. the PC version SCDs all store the audio streams in Vorbis (for music) and ADPCM (for sfx and voiceovers). 

### Main Header section
| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| 0x0 | 0x4 | UInt32 | FourCC. Always 0x53454442 (SEDB, "Section Data Binary") |
| 0x4 | 0x4 | UInt32 | Resource FourCC, always SSCF |
| 0x8 | 0x4 | UInt32 | Unknown (Version ?, always 3) |
| 0xC | 0x2 | UInt16 | Unknown, always 1024 |
| 0xE | 0x2 | UInt16 | Unknown, always 48 |
| 0x10 | 0x4 | UInt32 | File size |
| 0x14 | 0x8 | UInt64[2] | Reserved, always null |
| 0x1C | 0x8 | UInt64[2] | Reserved, always null |
| 0x24 | 0x8 | UInt64[2] | Reserved, always null |
| 0x2C | 0x4 | UInt32 | Reserved, always null |

### Sub Header section
N.B.: The sub header begins from offset 0x30 onwards. as most parts of the sub header is not properly reversed yet, only the basic info required for audio extraction / replacement is given. offsets given here are all relative from the sub header start while the offsets given in the description column are absolute.
| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| 0x0 | 0x2 | UInt16 | Number of Unk-A chunks |
| 0x3 | 0x2 | UInt16 | Number of Unk-B chunks |
| 0x4 | 0x2 | UInt16 | Number of sound stream info offsets |
| 0x6 | 0x2 | UInt16 | Numbered sound folder id |
| 0x8 | 0x4 | UInt32 | Unk-B Chunk Table start |
| 0xC | 0x4 | UInt32 | [Info Table start](https://github.com/LR-Research-Team/Datalog/wiki/SCD/#info-table) |

#### Unk-A Chunk Table
This table begins from 0x50 (absolute) onwards and would contain 4 offsets for each Unk-A chunk in this file. music files (Vorbis type) will have just one Unk-A chunk which means one Unk-A chunk offset, while the non music files (ADPCM type) can have more than one Unk-A chunks. the secondary offsets will be null if there is only one Unk-A chunk.
| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| 0x50 | 0x4 | UInt32 | [Unk-A chunk Offset](https://github.com/LR-Research-Team/Datalog/wiki/SCD/#unk-a-section) |

#### Info Table
Depending on the number of stream info offsets, there should be a UInt32 offset for each sound stream info in the file. music files (Vorbis type) will have just one stream which means one stream info offset, while the non music files (ADPCM type) can have more than one stream so more than one stream info offset. do note that there can be info offsets that lead to dummy data or offset that do not have a valid audio stream related info.
| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| 0x00 | 0x4 | UInt32 | [Audio Info Offset](https://github.com/LR-Research-Team/Datalog/wiki/SCD/#audio-info-section) |
<br>


### Unk-A section
The Unk-A section offset is given in the [Unk-A Chunk Table](https://github.com/LR-Research-Team/Datalog/wiki/SCD/#unk-a-chunk-table).
| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| 0x8 | 0x4 | Float32 | SCD volume, volume of the file ingame |
| 0x12 | 0x4 | UInt32 | SCD file number, part of the filecode (Vorbis type only) |

### Audio Info section
The info section offset is given in the [Info Table](https://github.com/LR-Research-Team/Datalog/wiki/SCD/#info-table).
| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| 0x0 | 0x4 | UInt32 | Audio stream size |
| 0x4 | 0x4 | UInt32 | Number of Channels |
| 0x8 | 0x4 | UInt32 | Sample Rate |
| 0xC | 0x4 | UInt32 | Format flag, see [Flag info](https://github.com/LR-Research-Team/Datalog/wiki/SCD#flag-info) |
| 0x10 | 0x4 | UInt32 | Loop Start |
| 0x14 | 0x4 | UInt32 | Loop End |
| 0x18 | 0x4 | UInt32 | Decoder/MetaData/XORtable chunk size |

### Flag info
An UInt32 value is used to indicate the format of the underlying audio stream that is stored inside the SCD file. 
<br>Value ``6`` would indicate Vorbis
<br>Value ``12`` would indicate ADPCM

### Decoder/MetaData/XOR Table 
The Decoder/MetaData/XORtable chunk begins 4 bytes after its size offset in the [Audio Info Section](https://github.com/LR-Research-Team/Datalog/wiki/SCD/#audio-info-section). this offset isn't required for any stream extraction from Final Fantasy XIII, but is required for Vorbis type stream extraction from Final Fantasy XIII-2 and Lightning Returns: Final Fantasy XIII. 
| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| 0x0 | 0x2 | UInt16 | Encryption flag, always 8194 |
| 0x2 | 0x1 | UInt8 | UnXOR magic number |
| 0x3 | 0x1 | UInt8 | Reserved, always null |
| 0x4 | 0x4 | UInt32 | Unknown, sometimes null |
| 0x8 | 0x4 | UInt32 | Unknown, sometimes null |
| 0xC | 0x4 | UInt32 | Unknown, always 1036831949 |
| 0x10 | 0x4 | UInt32 | Ogg page table size |
| 0x14 | 0x4 | UInt32 | Vorbis Header size |
| 0x18 | 0x8 | UInt32[2] | Reserved, always null |

The data that immediately begins after the above offsets in the table are OggS page offsets, which lead to the start of an ``OggS`` page in the audio stream data. after these page offsets, the XOR'ed Vorbis header data begins and this will have to be UnXOR'ed with the UnXOR magic number. then the UnXOR'ed header data should be copied before the stream data into a new ``.ogg`` file. 

### Audio stream info
Vorbis type streams have the audio header, while the ADPCM ones do not. you have to manually generate a WAV ADPCM header with the necessary info given in the [Audio Info Section](https://github.com/LR-Research-Team/Datalog/wiki/SCD/#audio-info-section). 
<br><br>
**Conversion Notes:**
* Vorbis streams from the game aren't serialized. if you are trying to replace an existing vorbis type SCD file, then ensure that your vorbis converter doesn't serialize the converted audio file. you can use the **_VorbisEncoder_** tool that comes with the **_NovaChrysalia_** Mod manager to convert your audio track to vorbis.
* ADPCM streams from the game are block aligned to 44 and can support up to 256. if you are trying to replace an existing ADPCM type SCD file, then ensure that your ADPCM wav converter converts your audio file with a 256 block alignment or less. you also have to strip the WAV header from the file when adding it back into the SCD file.

<br>Final Fantasy XIII-2 and Lightning Returns: Final Fantasy XIII have its Vorbis type stream's header XOR'ed. you would have to use this XOR decoding logic to decode the header.
<br><br>
**XOR decoding logic:**
<br>Will be posted soon