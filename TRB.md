The TRB files are containers with various sections used to define the model (textures, shaders, skeleton, geometry etc). A binary template for this file format can be found [here](https://github.com/LR-Research-Team/010-binary-templates/tree/main/Model%20formats).

## Sections

### Section Header

The following header is for all the different sections.

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| 0x0 | 0x4 | UInt32| FourCC. Always 0x53454442 (SEDB, "Square enix database" ?) |
| 0x4 | 0x4 | UInt32| Resource FourCC, gives the section type |
| 0x8 | 0x4 | UInt32 | Version |
| 0xC | 0x2 | UInt16 (BE) | Resource type 2, seems to define a subtype |
| 0xE | 0x2 | UInt16 | Header size, gives the section data offset |
| 0x10 | 0x4 | UInt32 | Section size, header included |
| 0x14 | 0x1C | UInt32[7] | Reserved, always null |

### Section Types

#### SEDBRES

This section is used to define and encapsulate all the other ones. It contains information such as the sections count, offsets and other info. To avoid confusion, sections contained in this one will be called "subsections".

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| 0x0 | 0x30 | SectionHeader| The header of this section |
| 0x30 | 0x4 | UInt32| File paths count, this should match the subsection count |
| 0x34 | 0x4 | UInt32| File paths offset, relative to the beginning of the first subsection |
| 0x38 | 0x4 | UInt32| Subsection count |
| 0x3C | 0x4 | UInt32| FourCC. Always 0x627274 (brt, "trb" in LE) |

Next are the actual subsection definitions, which are 0x10 in length (their numbers are equal to the subsection count read above) :

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| 0x0 | 0x4 | UInt32| Subsection index, increments 1 by 1 |
| 0x4 | 0x4 | UInt32| Subsection offset, relative to the beginning of the first subsection |
| 0x8 | 0x4 | UInt32| Subsection size |
| 0xC | 0x4 | UInt32| Subsection type 2 (not sure) |

--------------------------------

#### SEDBtxb

--------------------------------

#### SEDBshd

--------------------------------

#### SEDBwrb

--------------------------------

#### SEDBSKL

--------------------------------

#### SEDBelb

--------------------------------

#### SEDBPHB

--------------------------------