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
| 0x18 | 0x4 | UInt32 | [MetaData/Encoder/XOR chunk](https://github.com/LR-Research-Team/Datalog/wiki/SCD#metadataencoderxor-chunk) size |

### Flag info
An UInt32 value is used to indicate the format of the underlying audio stream that is stored inside the SCD file. 
<br>Value ``6`` would indicate Vorbis
<br>Value ``12`` would indicate ADPCM

### MetaData/Encoder/XOR chunk
This chunk begins 4 bytes after its size offset in the [Audio Info Section](https://github.com/LR-Research-Team/Datalog/wiki/SCD/#audio-info-section). this offset isn't required for any stream extraction from Final Fantasy XIII, but is required for Vorbis type stream extraction from Final Fantasy XIII-2 and Lightning Returns: Final Fantasy XIII.
| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| 0x0 | 0x2 | UInt16 | Encryption flag, always 8194 |
| 0x2 | 0x1 | UInt8 | UnXOR magic number |
| 0x3 | 0x1 | UInt8 | Reserved, always null |
| 0x4 | 0x4 | UInt32 | Reserved, always null |
| 0x8 | 0x4 | UInt32 | Unknown |
| 0xC | 0x4 | UInt32 | Unknown, always 1036831949 |
| 0x10 | 0x4 | UInt32 | Ogg page table size |
| 0x14 | 0x4 | UInt32 | Vorbis Header size, also applies for the XOR'ed data |
| 0x18 | 0x4 | UInt32 | Unknown |
| 0x1C | 0x4 | UInt32 | Unknown |

The rest of the data in this chunk are the ``OggS`` page offsets and the XOR'ed vorbis header. each page offset will lead to the start of an ``OggS`` page in the audio stream data while the XOR'ed vorbis header data has to be UnXOR'ed to get a valid vorbis header for the audio stream data. 

You can get the relative start position of the XOR'ed header data from this MetaData/Encoder/XOR chunk with this formulae: 
<br>XOR'ed data start = Ogg page table size + 32 

Refer to the UnXOR'ing logic present in the [Audio stream info](https://github.com/LR-Research-Team/Datalog/wiki/SCD#audio-stream-info) section for UnXOR'ing the header data.


### Audio stream info
Vorbis type streams have the audio header, while the ADPCM ones do not. you have to manually generate a WAV ADPCM header with the necessary info given in the [Audio Info Section](https://github.com/LR-Research-Team/Datalog/wiki/SCD/#audio-info-section). 
<br><br>
**Conversion Notes:**
* Vorbis streams from the game aren't serialized. if you are trying to replace an existing vorbis type SCD file, then ensure that your vorbis converter doesn't serialize the converted audio file. you can use the **_VorbisEncoder_** tool that comes with the **_NovaChrysalia_** Mod manager to convert your audio track to vorbis.
* ADPCM streams from the game are block aligned to 44 and can support up to 256. if you are trying to replace an existing ADPCM type SCD file, then ensure that your ADPCM wav converter converts your audio file with a 256 block alignment or less. you also have to strip the WAV header from the file when adding it back into the SCD file.

<br>Final Fantasy XIII-2 and Lightning Returns: Final Fantasy XIII have its Vorbis type stream's header XOR'ed. you would have to use this following logic below to decrypt the header:
<br><br>
**UnXOR'ing logic:**
<br>We will use the file "music_Academia.win32.scd" from Final Fantasy XIII-2 JP audio data as an example to explain the logic.

* Lets take the UnXOR magic number from the [MetaData/Encoder/XOR chunk](https://github.com/LR-Research-Team/Datalog/wiki/SCD#metadataencoderxor-chunk) of this file. this number will be ``0x36``. 
* Go to the XOR'ed data start position in this file and take the first byte here which will be ``0x79``.
* XOR ``0x79`` with the magic number ``0x36`` and we get ``0x4F``. this would be our first UnXOR'ed vorbis header byte.
* Do the same for the rest of the bytes in the XOR'ed data and once you have completely UnXOR'ed the data, copy the UnXOR'ed bytes into a new empty file. 
* Now copy the audio stream data after the UnXOR'ed bytes into this new file and save the file with a ``.ogg`` extension. this should now allow you to open/play the file in any media player that support the vorbis format.