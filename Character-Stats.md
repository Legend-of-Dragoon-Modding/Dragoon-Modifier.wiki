Character Stats are loaded into a table on the field.

Name | NTA | JPN | GER | FRN | ITL | SPN | ENG | Character Offset | Level Offset
---- | --- | --- | --- | --- | --- | --- | --- | ---------------- | ------------
CHAR_STAT_TABLE | 0x110DF4 | 0x10F588 | 0x0 | 0x0 | 0x0 | 0x1110A0 | 0x110F40 | 0x1E8 | 0x8

The table is disordered compared to the characters ID, they are listed in the following order.

Character | ID
--------- | --
Kongol | 7
Dart | 0
Haschel | 4
Meru | 6
Lavitz | 1
Rose | 3
Shana | 2

To traverse the table per character multiple the character offset by their position in the table above. To traverse through the levels use the character offset + (level offset * level).

Here is the layout of the table.

Byte | Byte Size | Name
---- | --------- | ----
0x1 | 2 | Max HP
0x3 | 1 | SPD
0x4 | 1 | AT
0x5 | 1 | MAT
0x6 | 1 | DF
0x7 | 1 | MDF
 
