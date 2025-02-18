# [FR] - Debug Fly ASM

Hex Code:
```70 B5 89 24 07 4E 08 4D 24 01 20 00 01 34 24 04
00 F0 11 F8 24 0C AC 42 F7 D1 04 48 04 4B 00 F0
09 F8 70 BD 81 E6 06 08 C3 08 00 00 F9 4E 0C 08
45 05 00 08 18 47 30 47```

Unassembled Code:
```Main:
    push {r4-r6, lr}
    mov r4, #0xFF
    lsl r4, #0x3
    add r4, #0x98
    mov r5, #0xFF
    lsl r5, #0x3
    add r5, #0xCB
    ldr r6, =(0x806E680 +1)
    b Loop

Loop:
    mov r0, r4
    bl Linker
    add r4, #0x1
    cmp r4, r5
    bne Loop
    ldr r0, =(0x80C4EF8 +1)
    ldr r6, =(0x8000544 +1)
    bl Linker
    pop {r4-r6, pc}

Linker:
    bx r6
```
## How To Use:
Insert the code in a free offset, then use callasm [Offset where you inserted it +1] in a script.

Warning!
This code sets all the the map flags without clearing them afterwards, so the player can always fly to any map. It's recommended to only use it for debugging. 