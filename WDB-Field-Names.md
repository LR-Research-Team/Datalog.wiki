This page contains manually reversed field names for each WDB file from FINAL FANTASY XIII. all the offsets have to be parsed in Big Endian format.

## auto_clip.wdb
| Field | Type | Description |
| -- | -- | -- |
| sTitle | UInt32 | relative offset in !!string section |
| Unk1 | UInt32 | relative offset in !!string section |
| Unk2 | UInt32 | relative offset in !!string section |
| sText | UInt32 | relative offset in !!string section |
| sPicture | UInt32 | relative offset in !!string section |
| u4Category | Bits | Unsigned 4 bits |
| u7Sort | Bits | Unsigned 7 bits |
| u21Chapter | Bits | Unsigned 21 bits |

## movie_items.win32.wdb
N.B: also applies to movie_items.win32_us.wdb file
| Field | Type | Description |
| -- | -- | -- |
| sWMPName | UInt32 | relative offset in !!string section |
| uCinemaSize | UInt32 | uint32 value |
| Unk1 | UInt32 | Reserved, always null |
| uCinemaStart | UInt32 | uint32 value, the ps3 version of this file makes use of the previous offset and this one as an UInt64 offset |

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
| Unk1 | UInt32 | relative offset in !!string section |

## white.wdb
| Field | Type | Description |
| -- | -- | -- |
| fVal | Float32 | float value |
| iVal1 | Int32 | int32 value |
| sResourceName | UInt32 | relative offset in !!string section |
| fPosX | Float32 | float value |
| fPosY | Float32 | float value |
| fPosZ | Float32 | float value |