This page contains manually reversed field names for each WDB file from FINAL FANTASY XIII. all the offsets values are in Big Endian order.

## auto_clip.wdb
| Field | Type | Description |
| -- | -- | -- |
| sTitle | UInt32 | relative offset in !!string section |
| !!string_Unk1 | UInt32 | relative offset in !!string section |
| !!string_Unk2 | UInt32 | relative offset in !!string section |
| sText | UInt32 | relative offset in !!string section |
| sPicture | UInt32 | relative offset in !!string section |
| u4Category | Bits | Unsigned 4 bits |
| u7Sort | Bits | Unsigned 7 bits |
| u4Chapter | Bits | Unsigned 4 bits |

## monster_book.wdb
| Field | Type | Description |
| -- | -- | -- |
| u6MbookId | Bits | Unsigned 6 bits |
| u9SortId | Bits | Unsigned 9 bits |
| u9PictureId | Bits | Unsigned 9 bits |
| u8Unk1 | Bits | Unsigned 8 bits |

## movie_items.win32.wdb
N.B: also applies to movie_items.win32_us.wdb file
| Field | Type | Description |
| -- | -- | -- |
| sZoneName | UInt32 | relative offset in !!string section |
| uCinemaSize | UInt32 | uint32 value |
| Unk1 | UInt32 | uint32 value |
| uCinemaStart | UInt32 | uint32 value |

The ps3 version of this file uses the Unk1 and uCinemaStart fields together as an UInt64 value.

## savepoint.wdb
| Field | Type | Description |
| -- | -- | -- |
| sLoadScriptId | UInt32 | relative offset in !!string section |
| i17PartyPositionMarkerGroupIndex | Bits | Signed 17 bits | 
| u15SaveIconBackgroundImageIndex | Bits | Unsigned 15 bits |
| i16SaveIconOverrideImageIndex | Bits | Signed 16 bits |

## sound_fileid_dic.wdb
N.B: also applies to sound_fileid_dic_us.wdb file
| Field | Type | Description |
| -- | -- | -- |
| i31FileId | Bits | Signed 31 bits |
| u1IsStream | Bits | Unsigned 1 bit |

## sound_filename_dic.wdb
N.B: also applies to sound_filename_dic_us.wdb
| Field | Type | Description |
| -- | -- | -- |
| sResourceName | UInt32 | relative offset in !!string section |

## treasurebox.wdb
| Field | Type | Description |
| -- | -- | -- |
| sItemResourceId | UInt32 | relative offset in !!string section |
| iItemCount | Int32 | int32 value |
| sNextTreasureBoxResourceId | UInt32 | relative offset in !!string section |

## white.wdb
| Field | Type | Description |
| -- | -- | -- |
| fVal | Float32 | float value |
| iVal1 | Int32 | int32 value |
| sResourceName | UInt32 | relative offset in !!string section |
| fPosX | Float32 | float value |
| fPosY | Float32 | float value |
| fPosZ | Float32 | float value |

## zonelist.wdb
| Field | Type | Description |
| -- | -- | -- |
| fMovieTotalTimeSec | Float32 | float value |
| iImageSize | Int32 | int32 value |
| u8RefZoneNum0 | Bits | Unsigned 8 bits |
| u8RefZoneNum1 | Bits | Unsigned 8 bits |
| u8RefZoneNum2 | Bits | Unsigned 8 bits |
| u8RefZoneNum3 | Bits | Unsigned 8 bits |
| u8RefZoneNum4 | Bits | Unsigned 8 bits |
| u8RefZoneNum5 | Bits | Unsigned 8 bits |
| u8RefZoneNum6 | Bits | Unsigned 8 bits |
| u8RefZoneNum7 | Bits | Unsigned 8 bits |
| u8RefZoneNum8 | Bits | Unsigned 8 bits |
| u8RefZoneNum9 | Bits | Unsigned 8 bits |
| u8RefZoneNum10 | Bits | Unsigned 8 bits |
| u1OnDisk0 | Bits | Unsigned 1 bit |
| u1OnDisk1 | Bits | Unsigned 1 bit |
| u1OnDisk2 | Bits | Unsigned 1 bit |
| u1OnDisk3 | Bits | Unsigned 1 bit |
| u1On1stLayerPS3 | Bits | Unsigned 1 bit |
| u1On2ndtLayerPS3 | Bits | Unsigned 1 bit |

## z###.wdb
N.B: applies to the wdb files present inside each zone\z### folders
| Field | Type | Description |
| -- | -- | -- |
| iBaseNum | Int32 | int32 value |
| sName0 | UInt32 | relative offset in !!string section |
| sName1 | UInt32 | relative offset in !!string section |