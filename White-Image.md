These are the main archive files that contain all of the game's data and always have a paired filelist file. the filename for this archive type have "white" in their filenames along with a platform code (eg .win32, .ps3). 
<br><br>The filelist file structure is the only thing that you would need to know if you want to extract each file from the white image file and so only the structs for that is given here.

# Final Fantasy XIII

#### Filelist Header section
| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| 0x0 | 0x4 | UInt32 | Chunk Info start Offset |
| 0x4 | 0x4 | UInt32 | Chunk data start offset |
| 0x8 | 0x4 | UInt32 | Total number of files |

#### File Info section
| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| | | | |
| | | | |
| | | | |

#### Chunk Info section
| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| 0x0 | 0x4 | UInt32 | Chunk Uncompressed size |
| 0x4 | 0x4 | UInt32 | Chunk Compressed size |
| 0x8 | 0x4 | UInt32 | Chunk position, relative from Chunk data start offset |

A chunk is a collection of file path strings and they are all compressed with zlib compression. once you decompress the data i.e a single chunk, you will then see clear strings using which you can extract the said file from the white image archive file.

#### Chunk Data section




# Final Fantasy XIII-2 and Lightning Returns: Final Fantasy XIII

The filelist files of XIII-2 and Lightning Returns are encrypted and due to that, the header section is slightly rearranged.