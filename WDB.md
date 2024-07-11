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
This section contains strings used by each record stored in the WDB file. each string is terminated by a null value. 
Each record would contain one or more fields with a relative offset in this section. sometimes a record's string offset would point to a null terminator value in this section and this would indicate that the particular field in that record has no string.

### !!strtypelist
This section contains specific values that indicate how each 4bytes field of a record's data is supposed to be parsed. each 4bytes field (UInt32) value in this section would contain the parsing value. in the !!strtypelistb section (introduced from XIII-2 and LR), instead of using 4bytes, a single byte is used for storing the value.

| Value | Description | Comments |
| -- | -- | -- |
| 0 | Bitpacked field | denotes more than one field or a single Signed integer type field |
| 1 | Floating point type field | denotes a single field with a floating point value |
| 2 | !!string offset type field | denotes a single field with a UInt32 relative offset in the !!string section |
| 3 | UInt32 type field | denotes a single field with a UInt32 value |

Do note that one of the ps3 version's WDB file, uses the same value `3` to also denote a 64bit unsigned integer.  

### !!typelist
Information will be added soon

### !!version
This section contains a 4bytes field that potentially holds some sort of version number or id. 

### !!sheetname
This section contain a string (null terminated), that gives a brief idea about the type of records that are stored in the WDB file.

### !structitem
The section contains one or more strings (each null terminated) which are all the field names for each record's data, that are stored in the WDB file.

### !structitemnum
This section contains a UInt32 value that indicates the total number of fields used in the WDB file. you can also use this value to determine the number of field names, present in the !structitem section.

### !!strArray
Information will be added soon

### !!strArrayInfo
Information will be added soon

### !!strArrayList
Information will be added soon
