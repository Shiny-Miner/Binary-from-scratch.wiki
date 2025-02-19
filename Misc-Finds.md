| Research | From | Big description |
| --- | --- | ---|
| ShowPokepic boxes removed (safe) | Zake, Shiny Miner | Removes the boxes from save pokepic command, other multichoices work fine. |
| Remove overwrite save (extra warning) while saving | Yave Yu | Much has been said now lmao |




# Start
## ShowPokePic boxws removed
Goto 0x9D2F0 and paste these bytes:
```
F0 B5 47 46 80 B4 00 04 00 0C 80 46 09 06 0F 0E 12 06 16 0E 04 48 74 F0 65 FB 00 06 00 0E 01 28 04 D1 01 20 53 E0 00 00 D5 D6 09 08 23 4C 20 1C DA F7 B2 F9 00 06 00 0E FF 28 47 D1 F9 04 A0 20 80 03 09 18 09 14 F2 04 12 18 12 14 40 46 00 23 E6 F7 16 FB 05 1C 2D 06 2D 0E 20 1C 50 21 DA F7 65 F8 04 1C 24 06 24 0E 38 1C 31 1C 08 22 08 23 13 49 A3 00 1B 19 DB 00 5B 18 00 06 00 0E 00 21 58 82 19 81 40 46 58 81 9D 81 0E 4C 29 01 49 19 89 00 20 1C 1C 30 08 18 0B 4A 02 60 09 19 4A 79 0D 20 40 42 10 40 48 71 98 7C 01 21 5A F0 D8 F9 00 20 59 F0 FF F9 01 20 09 E0 00 00 89 D2 09 08 90 50 00 03 3C 06 02 02 0D 76 00 08 00 20 08 BC 98 46 F0 BC 02 BC 08 47 FF FF FF FF
```
Nothing more to say! Save and test!
## Remove overwrite save (extra warning) while saving

At offset 0x06F874 put 56
Thats it!


