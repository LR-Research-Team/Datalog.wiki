These are the main archive files that contain all of the game's data and always have a paired filelist file. the filename for this archive type have "white" in their filenames along with a platform code (eg .win32, .ps3). 
<br><br>The filelist file structure is the only thing that you would need to know if you want to extract each file from the white image file and so only the structs for that is given here.

# Final Fantasy XIII

#### Filelist Header section
| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| 0x0 | 0x4 | UInt32 | Chunk Info start Offset |
| 0x4 | 0x4 | UInt32 | Chunk data start offset |
| 0x8 | 0x4 | UInt32 | Total number of files |

#### File Entry section
| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| 0x0 | 0x4 | UInt32 | The File Code |
| 0x4 | 0x2 | UInt16 | Chunk number in which the file's path string is stored |
| 0x6 | 0x2 | UInt16 | Position of the file path string in the chunk |

#### Chunk Info section
| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| 0x0 | 0x4 | UInt32 | Chunk Uncompressed size |
| 0x4 | 0x4 | UInt32 | Chunk Compressed size |
| 0x8 | 0x4 | UInt32 | Chunk position, relative from Chunk data start offset |

A chunk is a collection of file path strings and they are all compressed with zlib compression. once you decompress the data of a single chunk, you will then see clear strings using which you can extract the files from the white image archive file.<br><br>

#### Chunk Data section
Here is how a single decompressed file path string looks like:
```
64:1000:2f5:mot/pc/sk_c005_va/t1.white.win32.bin
```
The ```:``` is used to separate the data into multiple parts and all of the numerical values at the first three parts would have to be converted from hexadecimal to decimal
| Value | Info | Description |
| --- | --- | --- |
| 0x64 | File Position in the white image BIN file | Convert 0x64 to decimal and multiply the converted value with 2048 | 
| 0x1000 | Uncompressed file size | Convert 0x1000 to decimal |
| 0x2F5 | Compressed file size | Convert 0x2F5 to decimal |

If the uncompressed value and the compressed value is similar, then the file is not compressed.


# Final Fantasy XIII-2 and Lightning Returns: Final Fantasy XIII

The filelist files of XIII-2 and Lightning Returns are encrypted and due to the presence of the encryption's header, the filelist header section and the rest of the important data starts from position 0x20 onwards. there are some offset differences in the File Entry section as well.

N.B: The filelist file has to be decrypted with the ffxiiicrypt tool first before reading the offsets.
#### Filelist Header section
| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| 0x20 | 0x4 | UInt32 | Chunk Info start Offset |
| 0x4 | 0x4 | UInt32 | Chunk data start offset |
| 0x8 | 0x4 | UInt32 | Total number of files |

#### File Entry section
| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| 0x0 | 0x4 | UInt32 | The File Code |
| 0x4 | 0x2 | UInt16 | Position of the file path string in the chunk |
| 0x6 | 0x2 | UInt16 | Unknown |

The position value of the file path string in the chunk can sometimes be above 32767 which is greater than a Int16 range. this usually happens for the file path strings present in the second chunk onwards and the value would not reset to zero as its the start of a new chunk. for such values, you would have to start reading from 0 onwards. 
<br>For example 32768 would be 0, 32819 would be 51 and so on.