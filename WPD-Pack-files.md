The WPD pack files (not to be confused with the WDB string), is like a mini archive that can hold a lot of files inside it. they come in .bin, .wpd, .wpk, .xgr, .xfv, .xwb, and .xwp file extensions.
<br><br>Sometimes these files can also have a paired [IMGB](https://github.com/LR-Research-Team/Datalog/wiki/IMGB) file which can contain header less DDS texture or image related data for all txbh files ([SEDBtxb](https://github.com/LR-Research-Team/Datalog/wiki/TRB#sedbtxb) section only data), that are packed inside this archive file.

# Section Header

#### WPD Container
N.B.: This chunk is in Big Endian.
| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| 0x0 | 0x4 | UInt32| FourCC |
| 0x4 | 0x4 | UInt32| Record count |
| 0x8 | 0x8 | UInt32[2] | Reserved, always null |
| 0x10 | 0x10 | String | File Name, null bytes are padded if length is less than 0x10 |
| 0x20 | 0x4 | UInt32 | Data start offset | 
| 0x24 | 0x4 | UInt32 | Data size | 
| 0x28 | 0x4 | String | File Extension |
| 0x2C | 0x4 | UInt32 | Reserved, always null |