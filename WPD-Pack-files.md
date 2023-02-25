Format description area

# Section Header

#### WPD Container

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