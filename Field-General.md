Name | NTA | JPN | GER | FRN | ITL | SPN | ENG | Byte Length | Notes
---- | --- | --- | --- | --- | --- | --- | --- | ----------- | -----
[HOTKEY](https://github.com/Zychronix/Dragoon-Modifier/wiki/Hotkey-Values) | 0x7A39C | 0x7909C | 0x7A684 | 0x0 | 0x0 | 0x7A6C4 | 0x7A5D4 | 2 | Contains the value for what buttons are currently pressed.
BATTLE_VALUE | 0xC6AE8 | 0xC5808 | 0xC6DD0 | 0x0 | 0x0 | 0xC6E10 | 0xC6D20 | 2 | Contains the value for the battle indicator. A value of 5120 will start battle. A value of 41215 is in battle.
DISC | 0xBC058 | 0xBAD58 | 0xBC340 | 0x0 | 0x0 | 0xBC380 | 0xBC290 | 1 | Current disc, value starts at 1.
CHAPTER | 0xBAC60 | 0xB9960 | 0xBAF48 | 0x0 | 0x0 | 0xBAF88 | 0xBAE98 | 1 | Current chapter, value starts at 0.
ENCOUNTER_ID | 0xBB0F8 | 0xB9DF8 | 0xBB3E0 | 0x0 | 0x0 | 0xBB420 | 0xBB330 | 2 | The value that determines what set of monsters spawn.
MAP | 0x52C30 | 0x51930 | 0x52F18 | 0x0 | 0x0 | 0x52F5C | 0x52E6C | 2 | What map you are currently on. 
PARTY_SLOT | 0xBAC50 | 0xB9950 | 0xBAF38 | 0x0 | 0x0 | 0xBAF78 | 0xBAE88 | 4 | Start of party slots. Add 0x4 to go to a different slot. No one in slot is 0xFFFFFFFF.
DRAGOON_SPIRITS | 0xBAD64 | 0xB9A64 | 0xBAF9C | 0x0 | 0x0 | 0xBB08C | 0xBAF9C | 1 | What dragoons you currently have, a bit based value.
IN_PARTY | 0xBAEF8 | 0xB9BF8 | 0x0 | 0x0 | 0x0 | 0xBB220 | 0xBB130 | 1 | The value that determined in party/don't select. +0x2C to switch characters. 0x0 Not in party, 0x3 in party, 0x23 in party don't select.
TIME_PLAYED | 0xBAC68 | 0xB9968 | 0x0 | 0x0 | 0x0 | 0xBAF90 | 0xBAEA0 | 4 | Time played, 1 second = value of 60.
MENU | 0xBDC38 | 0xBC938 | 0xBDF20 | 0x0 | 0x0 | 0x0 | 0xBDE70 | 1 | Menu type. Subtract 0x8 from this address to get the [Menu Screen](https://github.com/Zychronix/Dragoon-Modifier/wiki/Menu-Screen-Values) values.
[TRANSITION](https://github.com/Zychronix/Dragoon-Modifier/wiki/Screen-Transition-Values)| 0xCB430 | 0xCA150 | 0xCB718 | 0x0 | 0x0 | 0x0 | 0xCB668 | 1 | Screen transition values.