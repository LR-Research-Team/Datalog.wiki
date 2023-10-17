These are the main archive files that contain all of the game's data and always have a paired filelist file. the filename for this archive type have "white" in their filenames along with a platform code (eg .win32, .ps3, and .x360). 
<br><br>The filelist file structure is the only thing that you would need to know if you want to extract or repack files from the white image file and so only the structs for that is given here.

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

The filecode contains information that determines how the game is supposed to parse the file. this code contains info that determine the file type, the file id or number, and its category or group.

#### Chunk Info section
| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| 0x0 | 0x4 | UInt32 | Chunk Uncompressed size |
| 0x4 | 0x4 | UInt32 | Chunk Compressed size |
| 0x8 | 0x4 | UInt32 | Chunk position, relative from Chunk data start offset |

A chunk is a collection of file path strings that contain the filepath, file position, and the size of the file inside the white image archive file. each chunk is zlib compressed and you would have to decompress it to get readable file path strings.<br><br>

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
| mot/pc/sk_c005_va/t1.white.win32.bin | Virtual file path | The virtual file path string |

Most of the files inside the white_img archive are compressed with zlib compression while few of the files aren't compressed. if the uncompressed and the compressed values given in the string is similar, then that file is not compressed in the archive. 

When rebuilding the archive, you have to ensure that the position at which you are placing a file is divisible by 2048. if the position isn't divisible, then add some null bytes till the next closest divisible by 2048 position value.


# Final Fantasy XIII-2 and Lightning Returns: Final Fantasy XIII

The filelist files of XIII-2 and Lightning Returns are encrypted and due to the presence of the encryption's header, the filelist header section and the rest of the important data starts from position 0x20 onwards. the main header and the chunk info sections are the same as seen in the first game with the only difference being in the File Entry section. 

The filelist file has to be decrypted with the ffxiiicrypt tool first before you begin reading the necessary offsets. do note that some of the filelist files aren't encrypted and you can determine this by checking if the encryption header is present in the filelist file.

#### Filelist Encryption header
| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| 0x0 | 0x10 | UInt32[4] | Encryption related bytes ?? |
| 0x10 | 0x4 | UInt32 (BE) | Filelist data size |
| 0x14 | 0x4 | UInt32 | Encryption tag. value is always 501232760 |
| 0x18 | 0x8 | UInt32[2] | Reserved, always null |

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
| 0x6 | 0x1 | UInt8 | Chunk number in which the file's path string is stored |
| 0x7 | 0x1 | UInt8 | Unknown |

The position value of the file path string in the chunk can sometimes be above 32767 which is greater than a Int16 range. this usually happens for the file path strings present in the second chunk and the value would not reset to 0 as its the start of a new chunk. the chunk number offset would not change to the next chunk number and will remain the same value as the previous chunk value.
 
Now for the position values, you would have to start reading from 0 onwards when you encounter a value that is 32767 or greater.
For example 32768 would be 0, 32819 would be 51 and so on. you get the value 32819 by increasing 32768 with 51.

The position value will again reset to 0 for all the string positions in the next chunk, then begin with the 32768 range onwards for the following chunk and once again reset to 0 after that. whenever the position value has reset to 0, the chunk number also increases by 1. one way by which you can figure out how the value is to be used for getting the position is to read the position value and see if its 32767 or greater.
<br>
#### Filelist Encryption Footer
The following offsets are present at the end of the filelist file and is part of the encryption.
| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| 0x0 | 0x4 | UInt32 | Filelist data size. same as the encryption header but in LE |
| 0x4 | 0x4 | UInt32 | Filelist checksum. use the ffxiiicrypt tool to calculate |

If you are rebuilding the filelist file, then make sure to update the filelist data size values present in the header section, footer sections and the checksum. the size of the filelist data has to be divisible by 8 and if its not divisible, then add some null bytes at the end to pad the size to the next closest divisible by 8 value. 

For calculating the checksum with the ffxiiicrypt tool, you have to take the filelist data size with the padded bytes, the main 32 bytes encryption header and get the total of these values in a hexadecimal form. then provide them along with the decrypted filelist file as arguments to the ffxiiicrypt tool. 

For example lets say our filelist data size along with the 32 bytes encryption header is 281088. the hexadecimal conversion of this number would be 44a00. you would then run the ffxiiicrypt tool with these following arguments:
```
ffxiiicrypt -c "FilelistFilePath" 00044a00 write 
```
The only thing that you have to change from the above arguments would be the `"FilelistFilePath"` (should be in quotes) and the `00044a00` hexadecimal value. this hexadecimal value of the filelist size has to be 8 digits and if its not eight digits, then pad some zeroes from the left to your value to make it eight digits.

After writing the checksum, encrypt the filelist file with the ffxiiicrypt tool's encryption function.