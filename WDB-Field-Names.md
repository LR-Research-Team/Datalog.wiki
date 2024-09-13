This page contains manually reversed field names for each WDB file from FINAL FANTASY XIII. as of now the field names are reversed and given only for some of the WDB files. more will be added to this page slowly when the field names are reversed.

<br>All the offsets values are in Big Endian order. 

## auto_clip.wdb
| Field | Type | Description |
| -- | -- | -- |
| sTitle | UInt32 | relative offset in !!string section |
| sTarget | UInt32 | relative offset in !!string section |
| sTarget2 | UInt32 | relative offset in !!string section |
| sText | UInt32 | relative offset in !!string section |
| sPicture | UInt32 | relative offset in !!string section |
| u4Category | Bits | Unsigned 4 bits |
| u7Sort | Bits | Unsigned 7 bits |
| u4Chapter | Bits | Unsigned 4 bits |

## bt_chainbonus.wdb
| Field | Type | Description |
| -- | -- | -- |
| u6WhoFrom | Bits | Unsigned 6 bits |
| u6When0 | Bits | Unsigned 6 bits |
| u6When1 | Bits | Unsigned 6 bits |
| u6When2 | Bits | Unsigned 6 bits |
| u6WhatState | Bits | Unsigned 6 bits |
| u6WhoTo | Bits | Unsigned 6 bits |
| u6DoWhat | Bits | Unsigned 6 bits |
| u6Where | Bits | Unsigned 6 bits |
| u6How | Bits | Unsigned 6 bits |
| u16Bonus | Bits | Unsigned 16 bits |

## bt_chara_prop.wdb
| Field | Type | Description |
| -- | -- | -- |
| sInfoStrId | UInt32 | relative offset in !!string section |
| sOpenCondArgS0 | UInt32 | relative offset in !!string section |
| u1NoLibra | Bits | Unsigned 1 bit |
| u8OpenCond | Bits | Unsigned 8 bits |
| u8AiOrderEn | Bits | Unsigned 8 bits |
| u8AiOrderJm | Bits | Unsigned 8 bits |
| u4FlavorAtk | Bits | Unsigned 4 bits |
| u4FlavorBla | Bits | Unsigned 4 bits |
| u4FlavorDef | Bits | Unsigned 4 bits |

## bt_constants.wdb
| Field | Type | Description |
| -- | -- | -- |
| iiVal | Int32 | int32 value |
| ffVal | Float32 | float value |
| ssVal | UInt32 | relative offset in !!string section |

## item.wdb
| Field | Type | Description |
| -- | -- | -- |
| sItemNameStringId | UInt32 | relative offset in !!string section |
| sHelpStringId | UInt32 | relative offset in !!string section |
| sScriptId | UInt32 | relative offset in !!string section |
| uPurchasePrice | UInt32 | uint32 value |
| uSellPrice | UInt32 | uint32 value |
| u8MenuIcon | Bits | Unsigned 8 bits |
| u8ItemCategory | Bits | Unsigned 8 bits |
| i16ScriptArg0 | Bits | Signed 16 bits | 
| i16ScriptArg1 | Bits | Signed 16 bits | 
| u1IsUseBattleMenu | Bits | Unsigned 1 bit |
| u1IsUseMenu | Bits | Unsigned 1 bit |
| u1IsDisposable | Bits | Unsigned 1 bit |
| u1IsSellable | Bits | Unsigned 1 bit |
| u5Rank | Bits | Unsigned 5 bits |
| u6Genre | Bits | Unsigned 6 bits |
| u1IsIgnoreGenre | Bits | Unsigned 1 bit |
| u16SortAllByKCategory | Bits | Unsigned 16 bits |
| u16SortCategoryByCategory | Bits | Unsigned 16 bits |
| u16Experience | Bits | Unsigned 16 bits |
| i16Mulitplier | Bits | Signed 16 bits |
| u1IsUseItemChange | Bits | Unsigned 1 bit |

## item_consume.wdb
| Field | Type | Description |
| -- | -- | -- |
| sAbilityId | UInt32 | relative offset in !!string section |
| sLearnAbilityId | UInt32 | relative offset in !!string section |
| u1IsUseRemodel | Bits | Unsigned 1 bit |
| u1IsUseGrow | Bits | Unsigned 1 bit |
| u16ConsumeAP | Bits | Unsigned 16 bits |

## monster_book.wdb
| Field | Type | Description |
| -- | -- | -- |
| u6MbookId | Bits | Unsigned 6 bits |
| u9SortId | Bits | Unsigned 9 bits |
| u9PictureId | Bits | Unsigned 9 bits |
| u1Unk | Bits | Unsigned 1 bit |

## movie_items.win32.wdb
N.B: also applies to movie_items.win32_us.wdb file
| Field | Type | Description |
| -- | -- | -- |
| sZoneName | UInt32 | relative offset in !!string section |
| uCinemaSize | UInt32 | uint32 value |
| uReserved | UInt32 | uint32 value |
| uCinemaStart | UInt32 | uint32 value |

The ps3 version of this file uses the uReserved and uCinemaStart fields together as an UInt64 value.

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

## special_ability.wdb
| Field | Type | Description |
| -- | -- | -- |
| sAbility | UInt32 | relative offset in !!string section |
| u6Genre | Bits | Unsigned 6 bits |
| u3Count | Bits | Unsigned 3 bits |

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