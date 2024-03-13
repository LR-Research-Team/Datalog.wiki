ZTR (probably abbreviated as Zone Text Resource) is the text format used by the trilogy for storing all of its text data. each text or line has a corresponding text-id or line-id using which the game is able to display a text or line ingame. 

The string characters are stored in a compressed form which makes use of chunks that can be considered a dictionary. some of the string characters also denote special symbols or character combinations, that determine how a line is supposed to look when rendered ingame. see the [Encoding keys](https://github.com/LR-Research-Team/Datalog/wiki/ZTR/#encoding-keys-list) section in this page for better understanding this concept.

This page will refer to the text and the ids as lines and line-ids respectively.
<br>

N.B.: The below sections are all in Big Endian.

### Header section
| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| 0x0 | 0x8 | UInt32| magic |
| 0x8 | 0x4 | UInt32 | Line count |
| 0xC | 0x4 | UInt32 | Decompressed line-ids size |
| 0x10 | 0x4 | UInt32 | Number of Dictionary chunk offsets |
<br>

### Dictionary chunk table
This offset table begins from 0x14 (absolute) onwards and would contain 4 offsets for each dictionary chunk in the file. 
| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| 0x50 | 0x4 | UInt32 | [Dictionary Chunk](https://github.com/LR-Research-Team/Datalog/wiki/ZTR#dictionary-chunk) offset |

There would be minimum two chunk offsets given in this table in any ZTR file. one offset for the line-ids dictionary chunk and the other for the line dictionary chunk.

The first offset would always be ``0`` and can be considered to be pointing to the first line-ids dictionary chunk. in some ZTR files, the line-ids can be stored in more than one dictionary chunk and the table will not have offsets for the secondary line-ids dictionary chunks. so you have to collectively consider these line-ids chunks as only one chunk.

The maximum amount of strings that a single dictionary chunk can hold is 4096 bytes and by using this size and the decompressed line-ids size in the [header](https://github.com/LR-Research-Team/Datalog/wiki/ZTR/#header-section), you can compute how many chunks are used in total for storing the line-ids in the ZTR file. do note that the 4096 bytes is the amount of string data that is present in the Dictionary Chunk and its trailing [Compressed strings section](https://github.com/LR-Research-Team/Datalog/wiki/ZTR/#compressed-strings). the next line-ids dictionary chunk would begin right after the first one's Compressed strings section has ended. 

The remaining offsets after the first 0 offset, will have to be taken relatively from the start of the first line dictionary chunk. (the line id chunk or chunks is located before this first chunk). lets say that the line-ids dictionary chunk ends at position 2428 and the second offset given in the table is ``2452``. by seeking 2452 bytes relatively from position 2428, you will reach the start of the second line dictionary chunk. now for the next line dictionary chunk offset, you have to go back to position 2428 and then seek according to the third offset value given in the table.
<br>


### Line Info table
This offset table begins after the dictionary chunk table and according to the line count in the header, there would be four offsets for each line in the file.
| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| 0x0 | 0x1 | UInt8 | Dictionary Chunk number |
| 0x1 | 0x1 | UInt8 | Start position in page |
| 0x2 | 0x2 | UInt16 | Line's relative start position in the Compressed strings section |

Sometimes a line's starting string characters will begin in between a dictionary page. if the "Start position in page" value is lets say 2, then you have to take the characters from the dictionary page's second position onwards. as this is somewhat tricky to explain, its recommended to rebuild the dictionary pages in memory to make sense of this value. 
<br>

### Dictionary Chunk

This chunk has two sub chunks. a [Pages](https://github.com/LR-Research-Team/Datalog/wiki/ZTR#pages) chunk and a [Compressed strings](https://github.com/LR-Research-Team/Datalog/wiki/ZTR#compressed-strings) chunk

| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| 0x0 | 0x4 | UInt32 | Dictionary Size |
| 0x4 | Dictionary Size | String/Index value | Dictionary values |


#### Pages
| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| 0x0 | 0x1 | UInt8 | Page Index |
| 0x1 | 0x1 | UInt8 | First item (Page index / string character) |
| 0x2 | 0x1 | UInt8 | Second item (Page index / string character) |

The index value of the next page can sometimes skip one or two numbers. for instance after 7, the next page's index would be 9.

The First and Second item values have to be taken either as a page index number or as a string character. 
If the first and second items are matching with another page's index value, then the item's value has to be taken as a pointer to that another page and use the first and second item values from there as the string characters. the pointed page can further point to a previous page as well, so you have to somewhat rebuild the pages in memory when extracting the text data. 

For more information, refer to the [Decompression logic](https://github.com/LR-Research-Team/Datalog/wiki/ZTR/#decompression-logic).
<br>

#### Compressed strings
This section contains decompressed string characters and pointers to a page index. if the string character value matches with a page index value, 
then you have to go to that page in the dictionary and get the string values present there.

#### Decompression logic
Let's say that a byte value in the [Compressed strings section](https://github.com/LR-Research-Team/Datalog/wiki/ZTR/#compressed-strings) is ``4`` and there are 10 pages in the dictionary chunk above. each page has a index from 0 to 10. so you have to consider the value 4 as a pointer to the page with index 4 in the dictionary. 

Now in page 4 of the dictionary, the first item's value is 74 while the second item's value is 3. as there isn't a page with index 74, you have to take the string value associated with 74 which would be ``J``. the second item's value has to be considered as an index since there is a page with index 3. so go to page 3 and get both the first and second item values there which let's say are 111 and 121 respectively. as there aren't pages with index 111 and 121, you take the associated string values which would be ``o`` and ``y``. combine this together with the ``J`` value and you get the word ``Joy``.

Sometimes both the first and second item values can point to a page index which in turn can point to another page index as well. you have to go to the indexes in the order by which they are pointed, and get the first and second item values there. if an item's value is pointing to an index, it will always point to a previous page from that item's page.

## Encoding Keys list

The game uses shift-jis encoding for all latin alphabets based languages and Japanese, while big5 and euc-kr encodings are used for Chinese and Korean languages respectively. do note that not all characters from shift-jis, big5, and euc-kr are used in these games. you would have to refer to each game's font image files to check whether the character can be used by the game or not.

Sometimes, the game also uses separate set of keys for Chinese and Korean languages. there will be a small important info given here before the beginning of a table.

-- Newer keys will be added to the list once they are found --


## Common

### Single byte keys
These keys represent special conditions that are taken into account by the games when displaying them.

| Byte | Key |
| --- | --- |
| 0x00 | {End} |
| 0x01 | {Escape} |
| 0x02 | {Italic} |
| 0x03 | {StraightLine} |
| 0x04 | {Article} |
| 0x05 | {ArticleMany} |
| 0xFF | {FF} |


### Characters byte keys
These keys are used for representing special characters that are present only in latin encodings. as all the encodings supported by the games lacks these special characters, these keys are used for representing them thereby allowing the games to use them in all of its encodings.

#### Group 1
**Important:** For English (us), French (fr), German (gr), Italian (it), Japanese (jp), and Spanish (sp) ztr files.
| Byte | Key / Char |
| --- | --- |
| 0x85, 0x40 | {€} |
| 0x85, 0x42 | {‚} |
| 0x85, 0x44 | {„} |
| 0x85, 0x45 | {…} |
| 0x85, 0x46 | {†} |
| 0x85, 0x47 | {‡} |
| 0x85, 0x49 | {‰} |
| 0x85, 0x4A | {Š} |
| 0x85, 0x4B | {‹} |
| 0x85, 0x4C | {Œ} |
| 0x85, 0x4E | {Ž} |
| 0x85, 0x51 | {‘} |
| 0x85, 0x52 | {’} |
| 0x85, 0x53 | {“} |
| 0x85, 0x54 | {”} |
| 0x85, 0x55 | {•} |
| 0x85, 0x56 | {-} |
| 0x85, 0x57 | {—} |
| 0x85, 0x59 | {™} |
| 0x85, 0x5A | {š} |
| 0x85, 0x5B | {›} |
| 0x85, 0x5C | {œ} |
| 0x85, 0x5E | {ž} |
| 0x85, 0x5F | {Ÿ} |
| 0x85, 0x61 | {¡} |
| 0x85, 0x62 | {¢} |
| 0x85, 0x63 | {£} |
| 0x85, 0x64 | {¤} |
| 0x85, 0x65 | {¥} |
| 0x85, 0x66 | {¦} |
| 0x85, 0x67 | {§} |
| 0x85, 0x68 | {¨} |
| 0x85, 0x69 | {©} |
| 0x85, 0x6A | {ª} |
| 0x85, 0x6B | {«} |
| 0x85, 0x6C | {¬} |
| 0x85, 0x6E | {®} |
| 0x85, 0x6F | {¯} |
| 0x85, 0x70 | {°} |
| 0x85, 0x71 | {±} |
| 0x85, 0x72 | {²} |
| 0x85, 0x73 | {³} |
| 0x85, 0x74 | {´} |
| 0x85, 0x75 | {µ} |
| 0x85, 0x76 | {¶} |
| 0x85, 0x77 | {·} |
| 0x85, 0x78 | {¸} |
| 0x85, 0x79 | {¹} |
| 0x85, 0x7A | {º} |
| 0x85, 0x7B | {»} |
| 0x85, 0x7C | {¼} |
| 0x85, 0x7D | {½} |
| 0x85, 0x7E | {¾} |
| 0x85, 0x7F | {¿} |
| 0x85, 0x9F | {À} |
| 0x85, 0x81 | {Á} |
| 0x85, 0x82 | {Â} |
| 0x85, 0x83 | {Ã} |
| 0x85, 0x84 | {Ä} |
| 0x85, 0x85 | {Å} |
| 0x85, 0x86 | {Æ} |
| 0x85, 0x87 | {Ç} |
| 0x85, 0x88 | {È} |
| 0x85, 0x89 | {É} |
| 0x85, 0x8A | {Ê} |
| 0x85, 0x8B | {Ë} |
| 0x85, 0x8C | {Ì} |
| 0x85, 0x8D | {Í} |
| 0x85, 0x8E | {Î} |
| 0x85, 0x8F | {Ï} |
| 0x85, 0x90 | {Ð} |
| 0x85, 0x91 | {Ñ} |
| 0x85, 0x92 | {Ò} |
| 0x85, 0x93 | {Ó} |
| 0x85, 0x94 | {Ô} |
| 0x85, 0x95 | {Õ} |
| 0x85, 0x96 | {Ö} |
| 0x85, 0xB6 | {×} |
| 0x85, 0x98 | {Ø} |
| 0x85, 0x99 | {Ù} |
| 0x85, 0x9A | {Ú} |
| 0x85, 0x9B | {Û} |
| 0x85, 0x9C | {Ü} |
| 0x85, 0x9D | {Ý} |
| 0x85, 0xBD | {Þ} |
| 0x85, 0xBE | {ß} |
| 0x85, 0xBF | {à} |
| 0x85, 0xC0 | {á} |
| 0x85, 0xC1 | {â} |
| 0x85, 0xC2 | {ã} |
| 0x85, 0xC3 | {ä} |
| 0x85, 0xC4 | {å} |
| 0x85, 0xC5 | {æ} |
| 0x85, 0xC6 | {ç} |
| 0x85, 0xC7 | {è} |
| 0x85, 0xC8 | {é} |
| 0x85, 0xC9 | {ê} |
| 0x85, 0xCA | {ë} |
| 0x85, 0xCB | {ì} |
| 0x85, 0xCC | {í} |
| 0x85, 0xCD | {î} |
| 0x85, 0xCE | {ï} |
| 0x85, 0xCF | {ð} |
| 0x85, 0xD0 | {ñ} |
| 0x85, 0xD1 | {ò} |
| 0x85, 0xD2 | {ó} |
| 0x85, 0xD3 | {ô} |
| 0x85, 0xD4 | {õ} |
| 0x85, 0xD5 | {ö} |
| 0x85, 0xD6 | {÷} |
| 0x85, 0xD7 | {ø} |
| 0x85, 0xD8 | {ù} |
| 0x85, 0xD9 | {ú} |
| 0x85, 0xDA | {û} |
| 0x85, 0xDB | {ü} |
| 0x85, 0xDC | {ý} |
| 0x85, 0xDD | {þ} |
| 0x85, 0xDE | {ÿ} |

#### Group 2
**Important:** For Chinese (ch) and Korean (kr) ztr files.
| Byte | Key / Char |
| --- | --- |
| 0x80, 0x40 | {€} |
| 0x80, 0x42 | {‚} |
| 0x80, 0x44 | {„} |
| 0x80, 0x45 | {…} |
| 0x80, 0x46 | {†} |
| 0x80, 0x47 | {‡} |
| 0x80, 0x49 | {‰} |
| 0x80, 0x4A | {Š} |
| 0x80, 0x4B | {‹} |
| 0x80, 0x4C | {Œ} |
| 0x80, 0x4E | {Ž} |
| 0x80, 0x51 | {‘} |
| 0x80, 0x52 | {’} |
| 0x80, 0x53 | {“} |
| 0x80, 0x54 | {”} |
| 0x80, 0x55 | {•} |
| 0x80, 0x56 | {-} |
| 0x80, 0x57 | {—} |
| 0x80, 0x59 | {™} |
| 0x80, 0x5A | {š} |
| 0x80, 0x5B | {›} |
| 0x80, 0x5C | {œ} |
| 0x80, 0x5E | {ž} |
| 0x80, 0x5F | {Ÿ} |
| 0x80, 0x61 | {¡} |
| 0x80, 0x62 | {¢} |
| 0x80, 0x63 | {£} |
| 0x80, 0x64 | {¤} |
| 0x80, 0x65 | {¥} |
| 0x80, 0x66 | {¦} |
| 0x80, 0x67 | {§} |
| 0x80, 0x68 | {¨} |
| 0x80, 0x69 | {©} |
| 0x80, 0x6A | {ª} |
| 0x80, 0x6B | {«} |
| 0x80, 0x6C | {¬} |
| 0x80, 0x6E | {®} |
| 0x80, 0x6F | {¯} |
| 0x80, 0x70 | {°} |
| 0x80, 0x71 | {±} |
| 0x80, 0x72 | {²} |
| 0x80, 0x73 | {³} |
| 0x80, 0x74 | {´} |
| 0x80, 0x75 | {µ} |
| 0x80, 0x76 | {¶} |
| 0x80, 0x77 | {·} |
| 0x80, 0x78 | {¸} |
| 0x80, 0x79 | {¹} |
| 0x80, 0x7A | {º} |
| 0x80, 0x7B | {»} |
| 0x80, 0x7C | {¼} |
| 0x80, 0x7D | {½} |
| 0x80, 0x7E | {¾} |
| 0x80, 0x7F | {¿} |
| 0x80, 0x9F | {À} |
| 0x80, 0x81 | {Á} |
| 0x80, 0x82 | {Â} |
| 0x80, 0x83 | {Ã} |
| 0x80, 0x84 | {Ä} |
| 0x80, 0x85 | {Å} |
| 0x80, 0x86 | {Æ} |
| 0x80, 0x87 | {Ç} |
| 0x80, 0x88 | {È} |
| 0x80, 0x89 | {É} |
| 0x80, 0x8A | {Ê} |
| 0x80, 0x8B | {Ë} |
| 0x80, 0x8C | {Ì} |
| 0x80, 0x8D | {Í} |
| 0x80, 0x8E | {Î} |
| 0x80, 0x8F | {Ï} |
| 0x80, 0x90 | {Ð} |
| 0x80, 0x91 | {Ñ} |
| 0x80, 0x92 | {Ò} |
| 0x80, 0x93 | {Ó} |
| 0x80, 0x94 | {Ô} |
| 0x80, 0x95 | {Õ} |
| 0x80, 0x96 | {Ö} |
| 0x80, 0xB6 | {×} |
| 0x80, 0x98 | {Ø} |
| 0x80, 0x99 | {Ù} |
| 0x80, 0x9A | {Ú} |
| 0x80, 0x9B | {Û} |
| 0x80, 0x9C | {Ü} |
| 0x80, 0x9D | {Ý} |
| 0x80, 0xBD | {Þ} |
| 0x80, 0xBE | {ß} |
| 0x80, 0xBF | {à} |
| 0x80, 0xC0 | {á} |
| 0x80, 0xC1 | {â} |
| 0x80, 0xC2 | {ã} |
| 0x80, 0xC3 | {ä} |
| 0x80, 0xC4 | {å} |
| 0x80, 0xC5 | {æ} |
| 0x80, 0xC6 | {ç} |
| 0x80, 0xC7 | {è} |
| 0x80, 0xC8 | {é} |
| 0x80, 0xC9 | {ê} |
| 0x80, 0xCA | {ë} |
| 0x80, 0xCB | {ì} |
| 0x80, 0xCC | {í} |
| 0x80, 0xCD | {î} |
| 0x80, 0xCE | {ï} |
| 0x80, 0xCF | {ð} |
| 0x80, 0xD0 | {ñ} |
| 0x80, 0xD1 | {ò} |
| 0x80, 0xD2 | {ó} |
| 0x80, 0xD3 | {ô} |
| 0x80, 0xD4 | {õ} |
| 0x80, 0xD5 | {ö} |
| 0x80, 0xD6 | {÷} |
| 0x80, 0xD7 | {ø} |
| 0x80, 0xD8 | {ù} |
| 0x80, 0xD9 | {ú} |
| 0x80, 0xDA | {û} |
| 0x80, 0xDB | {ü} |
| 0x80, 0xDC | {ý} |
| 0x80, 0xDD | {þ} |
| 0x80, 0xDE | {ÿ} |


### Similar character byte keys
N.B.: These are duplicate keys that are used for representing special characters present in latin only encodings.
| Byte | Key | Character |
| --- | --- | --- |
| 0x85, 0x80 | {SimChara85 80} | ¿ |
| 0x85, 0xA0 | {SimChara85 A0} | Á |
| 0x85, 0xA1 | {SimChara85 A1} | Â |
| 0x85, 0xA2 | {SimChara85 A2} | Ã |
| 0x85, 0xA3 | {SimChara85 A3} | Ä |
| 0x85, 0xA4 | {SimChara85 A4} | Å |
| 0x85, 0xA5 | {SimChara85 A5} | Æ |
| 0x85, 0xA6 | {SimChara85 A6} | Ç |
| 0x85, 0xA7 | {SimChara85 A7} | È |
| 0x85, 0xA8 | {SimChara85 A8} | É |
| 0x85, 0xA9 | {SimChara85 A9} | Ê |
| 0x85, 0xAA | {SimChara85 AA} | Ë |
| 0x85, 0xAB | {SimChara85 AB} | Ì |
| 0x85, 0xAC | {SimChara85 AC} | Í |
| 0x85, 0xAD | {SimChara85 AD} | Î |
| 0x85, 0xAE | {SimChara85 AE} | Ï |
| 0x85, 0xAF | {SimChara85 AF} | Ð |
| 0x85, 0xB0 | {SimChara85 B0} | Ñ |
| 0x85, 0xB1 | {SimChara85 B1} | Ò |
| 0x85, 0xB2 | {SimChara85 B2} | Ó |
| 0x85, 0xB3 | {SimChara85 B3} | Ô |
| 0x85, 0xB4 | {SimChara85 B4} | Õ |
| 0x85, 0xB5 | {SimChara85 B5} | Ö |
| 0x85, 0xB7 | {SimChara85 B7} | Ø |
| 0x85, 0xB8 | {SimChara85 B8} | Ù |
| 0x85, 0xB9 | {SimChara85 B9} | Ú |
| 0x85, 0xBA | {SimChara85 BA} | Û |
| 0x85, 0xBB | {SimChara85 BB} | Ü |
| 0x85, 0xBC | {SimChara85 BC} | Ý |

### Special byte keys
Just like the [Single byte keys](https://github.com/LR-Research-Team/Datalog/wiki/ZTR/#single-byte-keys), these keys also represent special conditions that are taken into account by the games when displaying them.

#### Group 1
**Important:** For English (us), French (fr), German (gr), Italian (it), Japanese (jp), and Spanish (sp) ztr files.
| Byte | Key |
| --- | --- |
| 0x40, 0x70 | {Text NewPage} |
| 0x40, 0x72 | {Text NewLine} |
| 0x85, 0x60 | {Text Tab} | 		   
| 0xF4, 0x40 | {Entity 1} |
| 0xF4, 0x41 | {Entity 2} |
| 0xF4, 0x42 | {Entity 3} |
| 0xF4, 0x43 | {Entity 4} | 		   
| 0xF6, 0x40 | {Key Entity} | 		   
| 0xF7, 0x40 | {Counter Type 1} |
| 0xF7, 0x41 | {Counter Type 2} |

#### Group 2
**Important:** For Chinese (ch) ztr files.
| Byte | Key |
| --- | --- |
| 0x40, 0x70 | {Text NewPage} |
| 0x40, 0x72 | {Text NewLine} |
| 0x85, 0x60 | {Text Tab} |
| 0xFC, 0x40 | {Entity 1} |
| 0xFC, 0x41 | {Entity 2} |
| 0xFC, 0x42 | {Entity 3} |
| 0xFC, 0x43 | {Entity 4} |
| 0xFD, 0x40 | {Counter Type 1} |
| 0xFD, 0x41 | {Counter Type 2} |

#### Group 3
**Important:** For Korean (kr) ztr files.
| Byte | Key |
| --- | --- |
| 0x40, 0x70 | {Text NewPage} |
| 0x40, 0x72 | {Text NewLine} |
| 0x85, 0x60 | {Text Tab} |
| 0xAA, 0xA1 | {Entity 1} |
| 0xAA, 0xA2 | {Entity 2} |
| 0xAA, 0xA3 | {Entity 3} |
| 0xAA, 0xA4 | {Entity 4} |
| 0xAB, 0xA1 | {Counter Type 1} |
| 0xAB, 0xA2 | {Counter Type 2} |


### Unknown byte keys
N.B.: The purpose of these two byte keys are unknown.
| Byte | Key |
| --- | --- |
| 0x81, 0x40 | {Unk81 40} |
| 0xFA, 0x20 | {UnkFA 20} |
| 0xFF, 0x86 | {UnkFF 86} |
| 0xFF, 0x90 | {UnkFF 90} |
| 0xFF, 0x91 | {UnkFF 91} |
| 0xFF, 0x93 | {UnkFF 93} |
| 0xFF, 0x94 | {UnkFF 94} |
| 0xFF, 0x99 | {UnkFF 99} |
| 0xFF, 0x9A | {UnkFF 9A} |
| 0xFF, 0x9B | {UnkFF 9B} |
| 0xFF, 0x9D | {UnkFF 9D} |
| 0xFF, 0x9E | {UnkFF 9E} |
| 0xFF, 0xA9 | {UnkFF A9} |
| 0xFF, 0xC9 | {UnkFF C9} |
| 0xFF, 0xD0 | {UnkFF D0} |
| 0xFF, 0xD3 | {UnkFF D3} |
| 0xFF, 0xDA | {UnkFF DA} |
| 0xFF, 0xE0 | {UnkFF E0} |

### Unknown2 byte keys
N.B.: The purpose of these two byte keys are unknown.
| Byte | Key |
| --- | --- |
| 0xF1, 0x78 | {Unk2_F1 78} |
| 0xF4, 0x44 | {Unk2_F4 44} |
| 0xF4, 0x46 | {Unk2_F4 46} |
| 0xF4, 0x48 | {Unk2_F4 48} |
| 0xF4, 0x60 | {Unk2_F4 60} |
| 0xF6, 0x60 | {Unk2_F6 60} |
| 0xF7, 0x42 | {Unk2_F7 42} |


## XIII-1 

### Color keys

The color keys indicate the color with which a particular portion of text is displayed ingame.

N.B.: The ones that begin with 'Ex' are semi transparent colors which are mostly unused by the game.

#### Group 1
**Important:** For English (us), French (fr), German (gr), Italian (it), Japanese (jp), and Spanish (sp) ztr files.
| Bytes | Key |
| --- | --- |
| 0xF9, 0x32 | {Color Ex00} |
| 0xF9, 0x33 | {Color Ex01} |
| 0xF9, 0x34 | {Color Ex02} |
| 0xF9, 0x35 | {Color Ex03} |
| 0xF9, 0x36 | {Color Ex04} |
| 0xF9, 0x37 | {Color Ex05} |
| 0xF9, 0x38 | {Color Ex06} |
| 0xF9, 0x39 | {Color Ex07} |
| 0xF9, 0x3A | {Color Ex08} |
| 0xF9, 0x3B | {Color Ex09} |
| 0xF9, 0x3C | {Color Ex10} |
| 0xF9, 0x3D | {Color Ex11} |
| 0xF9, 0x3E | {Color Ex12} |
| 0xF9, 0x3F | {Color Ex13} |
| 0xF9, 0x40 | {Color White} |
| 0xF9, 0x41 | {Color IceBlue} |
| 0xF9, 0x42 | {Color Gold} |
| 0xF9, 0x43 | {Color LightRed} |
| 0xF9, 0x44 | {Color Yellow} |
| 0xF9, 0x45 | {Color Green} |
| 0xF9, 0x46 | {Color Gray} |
| 0xF9, 0x47 | {Color LightGold} |
| 0xF9, 0x48 | {Color Rose} |
| 0xF9, 0x49 | {Color Purple} |
| 0xF9, 0x4A | {Color DarkYellow} |
| 0xF9, 0x4B | {Color Gray2} |
| 0xF9, 0x4C | {Color Voilet} |
| 0xF9, 0x4D | {Color LightGreen} |
| 0xF9, 0x4F | {Color Ex14} |
| 0xF9, 0x50 | {Color Ex15} |
| 0xF9, 0x51 | {Color Ex16} |
| 0xF9, 0x52 | {Color Ex17} |
| 0xF9, 0x53 | {Color Ex18} |
| 0xF9, 0x54 | {Color Ex19} |
| 0xF9, 0x55 | {Color Ex20} |
| 0xF9, 0x56 | {Color Ex21} |
| 0xF9, 0x57 | {Color Ex22} |
| 0xF9, 0x58 | {Color Ex23} |
| 0xF9, 0x59 | {Color Ex24} |
| 0xF9, 0x5A | {Color Ex25} |
| 0xF9, 0x5B | {Color Ex26} |
| 0xF9, 0x5E | {Color Ex27} |
| 0xF9, 0x5F | {Color Ex28} |

#### Group 2
**Important:** For Chinese (ch) ztr files.
| Bytes | Key |
| --- | --- |
| 0xFE, 0x32 | {Color Ex00} |
| 0xFE, 0x33 | {Color Ex01} |
| 0xFE, 0x34 | {Color Ex02} |
| 0xFE, 0x35 | {Color Ex03} |
| 0xFE, 0x36 | {Color Ex04} |
| 0xFE, 0x37 | {Color Ex05} |
| 0xFE, 0x38 | {Color Ex06} |
| 0xFE, 0x39 | {Color Ex07} |
| 0xFE, 0x3A | {Color Ex08} |
| 0xFE, 0x3B | {Color Ex09} |
| 0xFE, 0x3C | {Color Ex10} |
| 0xFE, 0x3D | {Color Ex11} |
| 0xFE, 0x3E | {Color Ex12} |
| 0xFE, 0x3F | {Color Ex13} |
| 0xFE, 0x40 | {Color White} |
| 0xFE, 0x41 | {Color IceBlue} |
| 0xFE, 0x42 | {Color Gold} |
| 0xFE, 0x43 | {Color LightRed} |
| 0xFE, 0x44 | {Color Yellow} |
| 0xFE, 0x45 | {Color Green} |
| 0xFE, 0x46 | {Color Gray} |
| 0xFE, 0x47 | {Color LightGold} |
| 0xFE, 0x48 | {Color Rose} |
| 0xFE, 0x49 | {Color Purple} |
| 0xFE, 0x4A | {Color DarkYellow} |
| 0xFE, 0x4B | {Color Gray2} |
| 0xFE, 0x4C | {Color Voilet} |
| 0xFE, 0x4D | {Color LightGreen} |
| 0xFE, 0x4F | {Color Ex14} |
| 0xFE, 0x50 | {Color Ex15} |
| 0xFE, 0x51 | {Color Ex16} |
| 0xFE, 0x52 | {Color Ex17} |
| 0xFE, 0x53 | {Color Ex18} |
| 0xFE, 0x54 | {Color Ex19} |
| 0xFE, 0x55 | {Color Ex20} |
| 0xFE, 0x56 | {Color Ex21} |
| 0xFE, 0x57 | {Color Ex22} |
| 0xFE, 0x58 | {Color Ex23} |
| 0xFE, 0x59 | {Color Ex24} |
| 0xFE, 0x5A | {Color Ex25} |
| 0xFE, 0x5B | {Color Ex26} |
| 0xFE, 0x5E | {Color Ex27} |
| 0xFE, 0x5F | {Color Ex28} |

#### Group 3
**Important:** For Korean (kr) ztr files.
| Bytes | Key |
| --- | --- |
| 0xAC, 0x93 | {Color Ex00} |
| 0xAC, 0x94 | {Color Ex01} |
| 0xAC, 0x95 | {Color Ex02} |
| 0xAC, 0x96 | {Color Ex03} |
| 0xAC, 0x97 | {Color Ex04} |
| 0xAC, 0x98 | {Color Ex05} |
| 0xAC, 0x99 | {Color Ex06} |
| 0xAC, 0x9A | {Color Ex07} |
| 0xAC, 0x9B | {Color Ex08} |
| 0xAC, 0x9C | {Color Ex09} |
| 0xAC, 0x9D | {Color Ex10} |
| 0xAC, 0x9E | {Color Ex11} |
| 0xAC, 0x9F | {Color Ex12} |
| 0xAC, 0xA0 | {Color Ex13} |
| 0xAC, 0xA1 | {Color White} |
| 0xAC, 0xA2 | {Color IceBlue} |
| 0xAC, 0xA3 | {Color Gold} |
| 0xAC, 0xA4 | {Color LightRed} |
| 0xAC, 0xA5 | {Color Yellow} |
| 0xAC, 0xA6 | {Color Green} |
| 0xAC, 0xA7 | {Color Gray} |
| 0xAC, 0xA8 | {Color LightGold} |
| 0xAC, 0xA9 | {Color Rose} |
| 0xAC, 0xAA | {Color Purple} |
| 0xAC, 0xAB | {Color DarkYellow} |
| 0xAC, 0xAC | {Color Gray2} |
| 0xAC, 0xAD | {Color Voilet} |
| 0xAC, 0xAE | {Color LightGreen} |
| 0xAC, 0xB0 | {Color Ex14} |
| 0xAC, 0xB1 | {Color Ex15} |
| 0xAC, 0xB2 | {Color Ex16} |
| 0xAC, 0xB3 | {Color Ex17} |
| 0xAC, 0xB4 | {Color Ex18} |
| 0xAC, 0xB5 | {Color Ex19} |
| 0xAC, 0xB6 | {Color Ex20} |
| 0xAC, 0xB7 | {Color Ex21} |
| 0xAC, 0xB8 | {Color Ex22} |
| 0xAC, 0xB9 | {Color Ex23} |
| 0xAC, 0xBA | {Color Ex24} |
| 0xAC, 0xBB | {Color Ex25} |
| 0xAC, 0xBC | {Color Ex26} |
| 0xAC, 0xBF | {Color Ex27} |
| 0xAC, 0xC0 | {Color Ex28} |

### Button prompt keys

These keys are used for representing controller button icons.

#### Group 1
**Important:** For English (us), French (fr), German (gr), Italian (it), Japanese (jp), and Spanish (sp) ztr files.
| Bytes | Key |
| --- | --- |
| 0xF1, 0x40 | {Btn A} |
| 0xF1, 0x41 | {Btn B} |
| 0xF1, 0x42 | {Btn X} |
| 0xF1, 0x43 | {Btn Y} |
| 0xF1, 0x44 | {Btn Start} | 
| 0xF1, 0x45 | {Btn Back} | 
| 0xF1, 0x46 | {Btn LB} | 
| 0xF1, 0x47 | {Btn RB} | 
| 0xF1, 0x48 | {Btn LT} | 
| 0xF1, 0x49 | {Btn RT} | 
| 0xF1, 0x4A | {Btn DPadLeft} | 
| 0xF1, 0x4B | {Btn DPadDown} | 
| 0xF1, 0x4C | {Btn DPadRight} | 
| 0xF1, 0x4D | {Btn DPadUp} | 
| 0xF1, 0x4E | {Btn LSLeft} | 
| 0xF1, 0x4F | {Btn LSDown} | 
| 0xF1, 0x50 | {Btn LSRight} | 
| 0xF1, 0x51 | {Btn LSUp} | 
| 0xF1, 0x52 | {Btn LSLeftRight} | 
| 0xF1, 0x53 | {Btn LSUpDown} | 
| 0xF1, 0x54 | {Btn LSPress} | 
| 0xF1, 0x55 | {Btn RSPress} | 
| 0xF1, 0x56 | {Btn RSLeft} | 
| 0xF1, 0x57 | {Btn RSDown} | 
| 0xF1, 0x58 | {Btn RSRight} | 
| 0xF1, 0x59 | {Btn RSUp} | 
| 0xF1, 0x5A | {Btn RSLeftRight} | 
| 0xF1, 0x5B | {Btn RSUpDown} | 
| 0xF1, 0x5C | {Btn LStick} | 
| 0xF1, 0x5D | {Btn RStick} | 
| 0xF1, 0x5E | {Btn DPadUpDown} | 
| 0xF1, 0x5F | {Btn DPadLeftRight} | 
| 0xF1, 0x60 | {Btn DPad} |

#### Group 2
**Important:** For Chinese (ch) ztr files.
| Bytes | Key |
| --- | --- |
| 0xFA, 0x49 | {Btn A} | 
| 0xFA, 0x4A | {Btn B} | 
| 0xFA, 0x4B | {Btn X} | 
| 0xFA, 0x4C | {Btn Y} | 
| 0xFA, 0x4D | {Btn Start} | 
| 0xFA, 0x4E | {Btn Back} | 
| 0xFA, 0x4F | {Btn LB} | 
| 0xFA, 0x50 | {Btn RB} | 
| 0xFA, 0x51 | {Btn LT} | 
| 0xFA, 0x52 | {Btn RT} | 
| 0xFA, 0x53 | {Btn DPadLeft} | 
| 0xFA, 0x54 | {Btn DPadDown} | 
| 0xFA, 0x55 | {Btn DPadRight} | 
| 0xFA, 0x56 | {Btn DPadUp} | 
| 0xFA, 0x57 | {Btn LSLeft} | 
| 0xFA, 0x58 | {Btn LSDown} | 
| 0xFA, 0x59 | {Btn LSRight} | 
| 0xFA, 0x5A | {Btn LSUp} | 
| 0xFA, 0x5B | {Btn LSLeftRight} | 
| 0xFA, 0x5C | {Btn LSUpDown} | 
| 0xFA, 0x5D | {Btn LSPress} | 
| 0xFA, 0x5E | {Btn RSPress} | 
| 0xFA, 0x5F | {Btn RSLeft} | 
| 0xFA, 0x60 | {Btn RSDown} | 
| 0xFA, 0x61 | {Btn RSRight} | 
| 0xFA, 0x62 | {Btn RSUp} | 
| 0xFA, 0x63 | {Btn RSLeftRight} | 
| 0xFA, 0x64 | {Btn RSUpDown} | 
| 0xFA, 0x65 | {Btn LStick} | 
| 0xFA, 0x66 | {Btn RStick} | 
| 0xFA, 0x67 | {Btn DPadUpDown} | 
| 0xFA, 0x68 | {Btn DPadLeftRight} | 
| 0xFA, 0x69 | {Btn DPad} |

#### Group 3
**Important:** For Korean (kr) ztr files.
| Bytes | Key |
| --- | --- |
| 0xC9, 0xAA | {Btn A} | 
| 0xC9, 0xAB | {Btn B} | 
| 0xC9, 0xAC | {Btn X} | 
| 0xC9, 0xAD | {Btn Y} | 
| 0xC9, 0xAE | {Btn Start} | 
| 0xC9, 0xAF | {Btn Back} | 
| 0xC9, 0xB0 | {Btn LB} | 
| 0xC9, 0xB1 | {Btn RB} | 
| 0xC9, 0xB2 | {Btn LT} | 
| 0xC9, 0xB3 | {Btn RT} | 
| 0xC9, 0xB4 | {Btn DPadLeft} | 
| 0xC9, 0xB5 | {Btn DPadDown} | 
| 0xC9, 0xB6 | {Btn DPadRight} | 
| 0xC9, 0xB7 | {Btn DPadUp} | 
| 0xC9, 0xB8 | {Btn LSLeft} | 
| 0xC9, 0xB9 | {Btn LSDown} | 
| 0xC9, 0xBA | {Btn LSRight} | 
| 0xC9, 0xBB | {Btn LSUp} | 
| 0xC9, 0xBC | {Btn LSLeftRight} | 
| 0xC9, 0xBD | {Btn LSUpDown} | 
| 0xC9, 0xBE | {Btn LSPress} | 
| 0xC9, 0xBF | {Btn RSPress} | 
| 0xC9, 0xC0 | {Btn RSLeft} | 
| 0xC9, 0xC1 | {Btn RSDown} | 
| 0xC9, 0xC2 | {Btn RSRight} | 
| 0xC9, 0xC3 | {Btn RSUp} | 
| 0xC9, 0xC4 | {Btn RSLeftRight} | 
| 0xC9, 0xC5 | {Btn RSUpDown} | 
| 0xC9, 0xC6 | {Btn LStick} | 
| 0xC9, 0xC7 | {Btn RStick} | 
| 0xC9, 0xC8 | {Btn DPadUpDown} | 
| 0xC9, 0xC9 | {Btn DPadLeftRight} | 
| 0xC9, 0xCA | {Btn DPad} |


## XIII-2

### Button prompt keys

These keys are used for representing controller button icons.

#### Group 1
**Important:** For English (us), French (fr), German (gr), Italian (it), Japanese (jp), and Spanish (sp) ztr files.
| Bytes | Key |
| --- | --- |
| 0xF1, 0x40 | {Btn A} | 
| 0xF1, 0x41 | {Btn B} | 
| 0xF1, 0x42 | {Btn X} | 
| 0xF1, 0x43 | {Btn Y} | 
| 0xF1, 0x44 | {Btn Start} | 
| 0xF1, 0x45 | {Btn Back} | 
| 0xF1, 0x46 | {Btn LB} | 
| 0xF1, 0x47 | {Btn RB} | 
| 0xF1, 0x48 | {Btn LT} | 
| 0xF1, 0x49 | {Btn RT} | 
| 0xF1, 0x4A | {Btn DPadLeft} | 
| 0xF1, 0x4B | {Btn DPadDown} | 
| 0xF1, 0x4C | {Btn DPadRight} | 
| 0xF1, 0x4D | {Btn DPadUp} | 
| 0xF1, 0x4E | {Btn LSLeft} | 
| 0xF1, 0x4F | {Btn LSDown} | 
| 0xF1, 0x50 | {Btn LSRight} | 
| 0xF1, 0x51 | {Btn LSUp} | 
| 0xF1, 0x52 | {Btn LSLeftRight} | 
| 0xF1, 0x53 | {Btn LSUpDown} | 
| 0xF1, 0x54 | {Btn LSPress} | 
| 0xF1, 0x55 | {Btn RSPress} | 
| 0xF1, 0x56 | {Btn RSLeft} | 
| 0xF1, 0x57 | {Btn RSDown} | 
| 0xF1, 0x58 | {Btn RSRight} | 
| 0xF1, 0x59 | {Btn RSUp} | 
| 0xF1, 0x5A | {Btn RSLeftRight} | 
| 0xF1, 0x5B | {Btn RSUpDown} | 
| 0xF1, 0x5C | {Btn LStick} | 
| 0xF1, 0x5D | {Btn RStick} | 
| 0xF1, 0x5E | {Btn DPadUpDown} | 
| 0xF1, 0x5F | {Btn DPadLeftRight} | 
| 0xF1, 0x60 | {Btn DPad} |

#### Group 2
**Important:** For Chinese (ch) ztr files.
| Bytes | Key |
| --- | --- |
| 0xFA, 0xA1 | {Btn A} | 
| 0xFA, 0xA2 | {Btn B} | 
| 0xFA, 0xA3 | {Btn X} | 
| 0xFA, 0xA4 | {Btn Y} | 
| 0xFA, 0xA5 | {Btn Start} | 
| 0xFA, 0xA6 | {Btn Back} | 
| 0xFA, 0xA7 | {Btn LB} | 
| 0xFA, 0xA8 | {Btn RB} | 
| 0xFA, 0xA9 | {Btn LT} | 
| 0xFA, 0xAA | {Btn RT} | 
| 0xFA, 0xAB | {Btn DPadLeft} | 
| 0xFA, 0xAC | {Btn DPadDown} | 
| 0xFA, 0xAD | {Btn DPadRight} | 
| 0xFA, 0xAE | {Btn DPadUp} | 
| 0xFA, 0xAF | {Btn LSLeft} | 
| 0xFA, 0xB0 | {Btn LSDown} | 
| 0xFA, 0xB1 | {Btn LSRight} | 
| 0xFA, 0xB2 | {Btn LSUp} | 
| 0xFA, 0xB3 | {Btn LSLeftRight} | 
| 0xFA, 0xB4 | {Btn LSUpDown} | 
| 0xFA, 0xB5 | {Btn LSPress} | 
| 0xFA, 0xB6 | {Btn RSPress} | 
| 0xFA, 0xB7 | {Btn RSLeft} | 
| 0xFA, 0xB8 | {Btn RSDown} | 
| 0xFA, 0xB9 | {Btn RSRight} | 
| 0xFA, 0xBA | {Btn RSUp} | 
| 0xFA, 0xBB | {Btn RSLeftRight} | 
| 0xFA, 0xBC | {Btn RSUpDown} | 
| 0xFA, 0xBD | {Btn LStick} | 
| 0xFA, 0xBE | {Btn RStick} | 
| 0xFA, 0xBF | {Btn DPadUpDown} | 
| 0xFA, 0xC0 | {Btn DPadLeftRight} | 
| 0xFA, 0xC1 | {Btn DPad} |

#### Group 3
**Important:** For Korean (kr) ztr files.
| Bytes | Key |
| --- | --- |
| 0xC9, 0xD0 | {Btn A} | 
| 0xC9, 0xD1 | {Btn B} | 
| 0xC9, 0xD2 | {Btn X} | 
| 0xC9, 0xD3 | {Btn Y} | 
| 0xC9, 0xD4 | {Btn Start} | 
| 0xC9, 0xD5 | {Btn Back} | 
| 0xC9, 0xD6 | {Btn LB} | 
| 0xC9, 0xD7 | {Btn RB} | 
| 0xC9, 0xD8 | {Btn LT} | 
| 0xC9, 0xD9 | {Btn RT} | 
| 0xC9, 0xDA | {Btn DPadLeft} | 
| 0xC9, 0xDB | {Btn DPadDown} | 
| 0xC9, 0xDC | {Btn DPadRight} | 
| 0xC9, 0xDD | {Btn DPadUp} | 
| 0xC9, 0xDE | {Btn LSLeft} | 
| 0xC9, 0xDF | {Btn LSDown} | 
| 0xC9, 0xE0 | {Btn LSRight} | 
| 0xC9, 0xE1 | {Btn LSUp} | 
| 0xC9, 0xE2 | {Btn LSLeftRight} | 
| 0xC9, 0xE3 | {Btn LSUpDown} | 
| 0xC9, 0xE4 | {Btn LSPress} | 
| 0xC9, 0xE5 | {Btn RSPress} | 
| 0xC9, 0xE6 | {Btn RSLeft} | 
| 0xC9, 0xE7 | {Btn RSDown} | 
| 0xC9, 0xE8 | {Btn RSRight} | 
| 0xC9, 0xE9 | {Btn RSUp} | 
| 0xC9, 0xEA | {Btn RSLeftRight} | 
| 0xC9, 0xEB | {Btn RSUpDown} | 
| 0xC9, 0xEC | {Btn LStick} | 
| 0xC9, 0xED | {Btn RStick} | 
| 0xC9, 0xEE | {Btn DPadUpDown} | 
| 0xC9, 0xEF | {Btn DPadLeftRight} | 
| 0xC9, 0xF0 | {Btn DPad} |


## XIII-LR

### Button prompt keys

These keys are used for representing controller button icons.

N.B.: Keys {Btn B_2} and (Btn A_2} are duplicates of keys {Btn B} and {Btn A} respectively

#### Group 1
**Important:** For English (us), French (fr), German (gr), Italian (it), Japanese (jp), and Spanish (sp) ztr files.
| Bytes | Key |
| --- | --- |
| 0xF1, 0x40 | {Btn A} | 
| 0xF1, 0x41 | {Btn B} | 
| 0xF1, 0x42 | {Btn X} | 
| 0xF1, 0x43 | {Btn Y} | 
| 0xF1, 0x44 | {Btn Start} | 
| 0xF1, 0x45 | {Btn Back} | 
| 0xF1, 0x46 | {Btn LB} | 
| 0xF1, 0x47 | {Btn RB} | 
| 0xF1, 0x48 | {Btn LT} | 
| 0xF1, 0x49 | {Btn RT} | 
| 0xF1, 0x4A | {Btn DPadLeft} | 
| 0xF1, 0x4B | {Btn DPadDown} | 
| 0xF1, 0x4C | {Btn DPadRight} | 
| 0xF1, 0x4D | {Btn DPadUp} | 
| 0xF1, 0x4E | {Btn LSLeft} | 
| 0xF1, 0x4F | {Btn LSDown} | 
| 0xF1, 0x50 | {Btn LSRight} | 
| 0xF1, 0x51 | {Btn LSUp} | 
| 0xF1, 0x52 | {Btn LSLeftRight} | 
| 0xF1, 0x53 | {Btn LSUpDown} | 
| 0xF1, 0x54 | {Btn L3Press} | 
| 0xF1, 0x55 | {Btn R3Press} | 
| 0xF1, 0x56 | {Btn RSLeft} | 
| 0xF1, 0x57 | {Btn RSDown} | 
| 0xF1, 0x58 | {Btn RSRight} | 
| 0xF1, 0x59 | {Btn RSUp} | 
| 0xF1, 0x5A | {Btn RSLeftRight} | 
| 0xF1, 0x5B | {Btn RSUpDown} | 
| 0xF1, 0x5C | {Btn LStick} | 
| 0xF1, 0x5D | {Btn RStick} | 
| 0xF1, 0x5E | {Btn DPadLeftRight} | 
| 0xF1, 0x5F | {Btn DPadUpDown} | 
| 0xF1, 0x60 | {Btn DPad} | 
| 0xF1, 0x61 | {Btn B_2} | 
| 0xF1, 0x62 | {Btn A_2} |

#### Group 2
**Important:** For Chinese (ch) ztr files.
| Bytes | Key |
| --- | --- |
| 0xFA, 0xA1 | {Btn A} | 
| 0xFA, 0xA2 | {Btn B} | 
| 0xFA, 0xA3 | {Btn X} | 
| 0xFA, 0xA4 | {Btn Y} | 
| 0xFA, 0xA5 | {Btn Start} | 
| 0xFA, 0xA6 | {Btn Back} | 
| 0xFA, 0xA7 | {Btn LB} | 
| 0xFA, 0xA8 | {Btn RB} | 
| 0xFA, 0xA9 | {Btn LT} | 
| 0xFA, 0xAA | {Btn RT} | 
| 0xFA, 0xAB | {Btn DPadLeft} | 
| 0xFA, 0xAC | {Btn DPadDown} | 
| 0xFA, 0xAD | {Btn DPadRight} | 
| 0xFA, 0xAE | {Btn DPadUp} | 
| 0xFA, 0xAF | {Btn LSLeft} | 
| 0xFA, 0xB0 | {Btn LSDown} | 
| 0xFA, 0xB1 | {Btn LSRight} | 
| 0xFA, 0xB2 | {Btn LSUp} | 
| 0xFA, 0xB3 | {Btn LSLeftRight} | 
| 0xFA, 0xB4 | {Btn LSUpDown} | 
| 0xFA, 0xB5 | {Btn L3Press} | 
| 0xFA, 0xB6 | {Btn R3Press} | 
| 0xFA, 0xB7 | {Btn RSLeft} | 
| 0xFA, 0xB8 | {Btn RSDown} | 
| 0xFA, 0xB9 | {Btn RSRight} | 
| 0xFA, 0xBA | {Btn RSUp} | 
| 0xFA, 0xBB | {Btn RSLeftRight} | 
| 0xFA, 0xBC | {Btn RSUpDown} | 
| 0xFA, 0xBD | {Btn LStick} | 
| 0xFA, 0xBE | {Btn RStick} | 
| 0xFA, 0xBF | {Btn DPadLeftRight} | 
| 0xFA, 0xC0 | {Btn DPadUpDown} | 
| 0xFA, 0xC1 | {Btn DPad} | 
| 0xFA, 0xC2 | {Btn B_2} | 
| 0xFA, 0xC3 | {Btn A_2} |

#### Group 3
**Important:** For Korean (kr) ztr files.
| Bytes | Key |
| --- | --- |
| 0xC9, 0xD0 | {Btn A} | 
| 0xC9, 0xD1 | {Btn B} | 
| 0xC9, 0xD2 | {Btn X} | 
| 0xC9, 0xD3 | {Btn Y} | 
| 0xC9, 0xD4 | {Btn Start} | 
| 0xC9, 0xD5 | {Btn Back} | 
| 0xC9, 0xD6 | {Btn LB} | 
| 0xC9, 0xD7 | {Btn RB} | 
| 0xC9, 0xD8 | {Btn LT} | 
| 0xC9, 0xD9 | {Btn RT} | 
| 0xC9, 0xDA | {Btn DPadLeft} | 
| 0xC9, 0xDB | {Btn DPadDown} | 
| 0xC9, 0xDC | {Btn DPadRight} | 
| 0xC9, 0xDD | {Btn DPadUp} | 
| 0xC9, 0xDE | {Btn LSLeft} | 
| 0xC9, 0xDF | {Btn LSDown} | 
| 0xC9, 0xE0 | {Btn LSRight} | 
| 0xC9, 0xE1 | {Btn LSUp} | 
| 0xC9, 0xE2 | {Btn LSLeftRight} | 
| 0xC9, 0xE3 | {Btn LSUpDown} | 
| 0xC9, 0xE4 | {Btn L3Press} | 
| 0xC9, 0xE5 | {Btn R3Press} | 
| 0xC9, 0xE6 | {Btn RSLeft} | 
| 0xC9, 0xE7 | {Btn RSDown} | 
| 0xC9, 0xE8 | {Btn RSRight} | 
| 0xC9, 0xE9 | {Btn RSUp} | 
| 0xC9, 0xEA | {Btn RSLeftRight} | 
| 0xC9, 0xEB | {Btn RSUpDown} | 
| 0xC9, 0xEC | {Btn LStick} | 
| 0xC9, 0xED | {Btn RStick} | 
| 0xC9, 0xEE | {Btn DPadLeftRight} | 
| 0xC9, 0xEF | {Btn DPadUpDown} | 
| 0xC9, 0xF0 | {Btn DPad} | 
| 0xC9, 0xF1 | {Btn B_2} | 
| 0xC9, 0xF2 | {Btn A_2} |


## Common (XIII-2 and XIII-LR)

### Color keys

The color keys indicate the color with which a particular portion of text is displayed ingame.

#### Group 1
**Important:** For English (us), French (fr), German (gr), Italian (it), Japanese (jp), and Spanish (sp) ztr files.
| Bytes | Key |
| --- | --- |
| 0xF9, 0x40 | {Color White} | 
| 0xF9, 0x41 | {Color IceBlue} | 
| 0xF9, 0x42 | {Color Gold} | 
| 0xF9, 0x43 | {Color LightRed} | 
| 0xF9, 0x44 | {Color Yellow} | 
| 0xF9, 0x45 | {Color Green} | 
| 0xF9, 0x46 | {Color Gray} | 
| 0xF9, 0x47 | {Color LightGold} | 
| 0xF9, 0x48 | {Color Rose} | 
| 0xF9, 0x49 | {Color Purple} | 
| 0xF9, 0x4A | {Color DarkYellow} | 
| 0xF9, 0x4B | {Color Gray2} | 
| 0xF9, 0x4C | {Color Voilet} | 
| 0xF9, 0x4D | {Color LightGreen} | 
| 0xF9, 0x4E | {Color Sapphire} | 
| 0xF9, 0x4F | {Color Voilet2} | 
| 0xF9, 0x50 | {Color OliveGreen} | 
| 0xF9, 0x51 | {Color DarkCyan} | 
| 0xF9, 0x52 | {Color Lavender} | 
| 0xF9, 0x53 | {Color Brown} | 
| 0xF9, 0x54 | {Color Gold2} | 
| 0xF9, 0x55 | {Color Gold3} | 
| 0xF9, 0x56 | {Color DarkGray} | 
| 0xF9, 0x57 | {Color DarkRed} | 
| 0xF9, 0x58 | {Color Jade} | 
| 0xF9, 0x59 | {Color SmokeGray} | 
| 0xF9, 0x5A | {Color DarkGold} | 
| 0xF9, 0x5B | {Color Magenta} | 
| 0xF9, 0x5C | {Color PureWhite} | 
| 0xF9, 0x5D | {Color Orange} | 
| 0xF9, 0x5E | {Color NavyBlue} | 

#### Group 2
**Important:** For Chinese (ch) ztr files.
| Bytes | Key |
| --- | --- |
| 0xFE, 0x40 | {Color White} | 
| 0xFE, 0x41 | {Color IceBlue} | 
| 0xFE, 0x42 | {Color Gold} | 
| 0xFE, 0x43 | {Color LightRed} | 
| 0xFE, 0x44 | {Color Yellow} | 
| 0xFE, 0x45 | {Color Green} | 
| 0xFE, 0x46 | {Color Gray} | 
| 0xFE, 0x47 | {Color LightGold} | 
| 0xFE, 0x48 | {Color Rose} | 
| 0xFE, 0x49 | {Color Purple} | 
| 0xFE, 0x4A | {Color DarkYellow} |
| 0xFE, 0x4B | {Color Gray2} | 
| 0xFE, 0x4C | {Color Voilet} | 
| 0xFE, 0x4D | {Color LightGreen} |
| 0xFE, 0x4E | {Color Sapphire} | 
| 0xFE, 0x4F | {Color Voilet2} | 
| 0xFE, 0x50 | {Color OliveGreen} |
| 0xFE, 0x51 | {Color DarkCyan} | 
| 0xFE, 0x52 | {Color Lavender} | 
| 0xFE, 0x53 | {Color Brown} | 
| 0xFE, 0x54 | {Color Gold2} | 
| 0xFE, 0x55 | {Color Gold3} | 
| 0xFE, 0x56 | {Color DarkGray} | 
| 0xFE, 0x57 | {Color DarkRed} | 
| 0xFE, 0x58 | {Color Jade} | 
| 0xFE, 0x59 | {Color SmokeGray} | 
| 0xFE, 0x5A | {Color DarkGold} | 
| 0xFE, 0x5B | {Color Magenta} | 
| 0xFE, 0x5C | {Color PureWhite} | 
| 0xFE, 0x5D | {Color Orange} | 
| 0xFE, 0x5E | {Color NavyBlue} | 

#### Group 3
**Important:** For Korean (kr) ztr files.
| Bytes | Key |
| --- | --- |
| 0xAC, 0xA1 | {Color White} | 
| 0xAC, 0xA2 | {Color IceBlue} | 
| 0xAC, 0xA3 | {Color Gold} | 
| 0xAC, 0xA4 | {Color LightRed} | 
| 0xAC, 0xA5 | {Color Yellow} | 
| 0xAC, 0xA6 | {Color Green} | 
| 0xAC, 0xA7 | {Color Gray} | 
| 0xAC, 0xA8 | {Color LightGold} | 
| 0xAC, 0xA9 | {Color Rose} | 
| 0xAC, 0xAA | {Color Purple} | 
| 0xAC, 0xAB | {Color DarkYellow} | 
| 0xAC, 0xAC | {Color Gray2} | 
| 0xAC, 0xAD | {Color Voilet} | 
| 0xAC, 0xAE | {Color LightGreen} | 
| 0xAC, 0xAF | {Color Sapphire} | 
| 0xAC, 0xB0 | {Color Voilet2} | 
| 0xAC, 0xB1 | {Color OliveGreen} | 
| 0xAC, 0xB2 | {Color DarkCyan} | 
| 0xAC, 0xB3 | {Color Lavender} | 
| 0xAC, 0xB4 | {Color Brown} | 
| 0xAC, 0xB5 | {Color Gold2} | 
| 0xAC, 0xB6 | {Color Gold3} | 
| 0xAC, 0xB7 | {Color DarkGray} | 
| 0xAC, 0xB8 | {Color DarkRed} | 
| 0xAC, 0xB9 | {Color Jade} | 
| 0xAC, 0xBA | {Color SmokeGray} | 
| 0xAC, 0xBB | {Color DarkGold} | 
| 0xAC, 0xBC | {Color Magenta} | 
| 0xAC, 0xBD | {Color PureWhite} | 
| 0xAC, 0xBE | {Color Orange} | 
| 0xAC, 0xBF | {Color NavyBlue} | 