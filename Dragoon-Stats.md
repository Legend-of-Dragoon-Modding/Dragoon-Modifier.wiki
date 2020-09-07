Dragoon Stats are loaded into a table on the field.

Name | NTA | JPN | GER | FRN | ITL | SPN | ENG | Character Offset | Level Offset
---- | --- | --- | --- | --- | --- | --- | --- | ---------------- | ------------
DRAGOON_TABLE | 0x111B4C | 0x1102E0 | 0x0 | 0x0 | 0x0 | 0x111DF8 | 0x111C98 | 0x30 | 0x8

The table is disordered compared to the characters ID, they are listed in the following order.

Character | ID
--------- | --
Albert | 5
Kongol | 7
Dart | 0
Haschel | 4
Meru | 6
Miranda | 8
Lavitz | 1
Rose | 3
Shana | 2

To traverse the table per character multiple the character offset by their position in the table above (0 start). To traverse through the levels use the character offset + (level offset * level).

Here is the layout of the table.

Byte | Byte Size | Name
---- | --------- | ----
0x01 | 2 | Max MP
0x03 | 1 | [Spell Learned](https://github.com/Zychronix/Dragoon-Modifier/wiki/Dragoon-Spell-Values)
0x05 | 1 | D-AT
0x06 | 1 | D-MAT
0x07 | 1 | D-DF
0x08 | 1 | D-MDF