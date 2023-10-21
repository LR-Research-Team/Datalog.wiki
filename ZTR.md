(Warning: Page is under construction)

ZTR (probably abbreviated as Zone Text Resource) is the text format used by the trilogy for storing all of its text data. each text or line has a corresponding text-id or line-id using which the game is able to display a text or line ingame. 

The string characters are stored in a custom compression algorithm which makes use of chunks that are called dictionaries. along with common readable string characters, there are also special string characters that determine how the line is supposed to look when rendered ingame.

This page refers to the text and the ids as lines and line-ids respectively.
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
| 0x50 | 0x4 | UInt32 | [Dictionary Chunk offset](https://github.com/LR-Research-Team/Datalog/wiki/ZTR#dictionary-chunk) |

There should be minimum two chunk offsets given in this table in any ZTR file. one offset for the line-ids dictionary chunk and the other for the line dictionary chunk. do note that the line-ids dictionary and line dictionary are different chunk names and should not be confused with each other.

The first offset would always be 0 and can be considered to be pointing to the first line-ids dictionary chunk. in some ZTR files, the line-ids can be stored in more than one dictionary chunk and collectively these chunks for the line-ids have to be considered as one single line-ids dictionary chunk. 

The maximum size each chunk supports is 4096 bytes and using this size and the decompressed line-ids size given in the header, you can compute how many chunks are used for storing the line-ids in a ZTR file. a null byte would be present to indicate the end of a line-id dictionary chunk. sometimes there would be more than one null byte for padding reasons and the next divisible by 2 position would be the start of the next chunk.

The remaining offsets after the first 0 offset, will have to be taken relatively from the start of the first line dictionary chunk. (the line id chunk or chunks is before this first chunk). lets say that the line-ids dictionary chunk ends at position 2000 and the second offset given in the table is 2500. seek 2500 bytes relatively from position 2000 and you will reach the start of the second line dictionary chunk. for the next line dictionary chunk offset, you have to go back to position 2000 and then seek according to the third offset given in the table.
<br>


### Line Info table
This offset table begins after the dictionary chunk table and according to the line count in the header, there would be four offsets for each line in the file.
| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| 0x0 | 0x1 | UInt8 | Dictionary Chunk number |
| 0x1 | 0x1 | UInt8 | Index in the dictionary chunk (not always used) |
| 0x2 | 0x2 | UInt16 | Line's start position in the string section |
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
If the first and second items are matching with another page's index value, then the item's value has to be taken as a pointer to that another page and use the first and second item values there as the string characters. the pointed page can further point to a previous page as well, so you have to somewhat rebuild the pages in memory when extracting the text data.

For example let's say there are 10 pages in a dictionary chunk and in page 4, the first item's value is 74 while the second item's value is 3. as there isn't a page with index 74, you have to take the string value associated with 74 which would be ``J``. the second item's value has to be considered as an index as there is a page with index 3. so go to page 3 and get both the first and second item values there which let's say are 111 and 121 respectively. as there aren't pages with index 111 and 121, you take the associated string values which would be ``o`` and ``y``. combine this together with the ``J`` value and you get the word ``Joy``.

Sometimes both the first and second item values can point to a page index which in turn can point to another page index as well. you have to go to the indexes in the order by which they are pointed, and get the first and second item values there. an item's pointed index value would always point to a previous page from that item's page.

#### Compressed strings
This section contains decompressed string characters and pointers to a page index. if the string character value matches with a page index value, 
then you have to go to that page in the dictionary and get the string values present there. an null byte string character would indicate the end of the chunk.
