This is the main format used for all database files from the trilogy. the format structure is similar to the [WPD Pack files](https://github.com/LR-Research-Team/Datalog/wiki/WPD-Pack-files) with some minor differences.

# Section Header

N.B.: The below sections are all in Big Endian.

#### WDB Header section
| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| 0x0 | 0x4 | UInt32| FourCC, Always 0x57504400 (WPD, "White Packed Data") |
| 0x4 | 0x4 | UInt32| Record count |
| 0x8 | 0x8 | UInt32[2] | Reserved, always null |

#### WDB Record info section
| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| 0x10 | 0x10 | String | Record Name, null bytes are added if string length is less than 0x10 |
| 0x20 | 0x4 | UInt32 | Record's data start offset | 
| 0x24 | 0x4 | UInt32 | Record's data size | 
| 0x28 | 0x8 | UInt32[2] | Reserved, always null |


## Database Structure
Each WDB file contains these common sections/records at the starting portion of the file. 
- [!!string](https://github.com/LR-Research-Team/Datalog/wiki/WDB#string)
- [!!strtypelist](https://github.com/LR-Research-Team/Datalog/wiki/WDB#strtypelist)
- [!!typelist](https://github.com/LR-Research-Team/Datalog/wiki/WDB#typelist)
- [!!version](https://github.com/LR-Research-Team/Datalog/wiki/WDB#version)

The structure underwent few changes in XIII-2 and LR where a section for the field names was introduced. this section gives information on how to parse each record's data and this being completely absent in XIII-1's wdb files, made parsing the wdb files from that game a bit difficult. the !!strtypelist section was changed to !!strtypelistb, while the !!typelist section got completely removed.

These following new sections were introduced:
- [!!sheetname](https://github.com/LR-Research-Team/Datalog/wiki/WDB#sheetname)
- [!structitem](https://github.com/LR-Research-Team/Datalog/wiki/WDB#structitem)
- [!structitemnum](https://github.com/LR-Research-Team/Datalog/wiki/WDB#structitemnum)
- [!!strArray](https://github.com/LR-Research-Team/Datalog/wiki/WDB#strArray)
- [!!strArrayInfo](https://github.com/LR-Research-Team/Datalog/wiki/WDB#strArrayInfo) 
- [!!strArrayList](https://github.com/LR-Research-Team/Datalog/wiki/WDB#strArrayList)

Do note that the !!strArray, !!strArrayInfo and the !!strArrayList are only present in some of the WDB files.

### !!string
Information will be added soon

### !!strtypelist
Information will be added soon

### !!typelist
Information will be added soon

### !!version
Information will be added soon

### !!sheetname
Information will be added soon

### !structitem
Information will be added soon

### !structitemnum
Information will be added soon

### !!strArray
Information will be added soon

### !!strArrayInfo
Information will be added soon

### !!strArrayList
Information will be added soon
