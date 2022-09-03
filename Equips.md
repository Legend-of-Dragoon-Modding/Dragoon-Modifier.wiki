Equips are loaded into a table on the field.

Name | NTA | JPN | GER | FRN | ITL | SPN | ENG | Item Offset
---- | --- | --- | --- | --- | --- | --- | --- | -----------
ITEM_TABLE | 0x111FF1 | 0x110785 | 0x0 | 0x0 | 0x0 | 0x11229D | 0x11213D | 0x1C

Here is the layout of the table.

Everything in this table is a single byte.

Position | Name | Notes
-------- | ---- | -----
0x1 | [Type](https://github.com/Zychronix/Dragoon-Modifier/wiki/Item-Type-Values)
0x3 | [Who Equips](https://github.com/Zychronix/Dragoon-Modifier/wiki/Who-Equips-Values)
0x4 | [Element](https://github.com/Zychronix/Dragoon-Modifier/wiki/Element-Values)
0x6 | Half [Element](https://github.com/Zychronix/Dragoon-Modifier/wiki/Element-Values) | Flag Type
0x7 | [Element](https://github.com/Zychronix/Dragoon-Modifier/wiki/Element-Values) Immunity | Flag Type
0x8 | [Status](https://github.com/Zychronix/Dragoon-Modifier/wiki/Status-Effect-Values) Resist
0xA | AT | AT is split into two for a total of 510
0xF | SPD
0x10 | AT | AT is split into two for a total of 510
0x11 | MAT
0x12 | DF
0x13 | MDF
0x14 | A-HIT
0x15 | M-HIT
0x16 | A-AV
0x17 | M-AV
0x19 | [Status](https://github.com/Zychronix/Dragoon-Modifier/wiki/Status-Effect-Values) on Hit
0x1B | [Status](https://github.com/Zychronix/Dragoon-Modifier/wiki/Status-Effect-Values) on Hit Chance | Percentage
