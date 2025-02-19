Go to offset 053B92, select up to the byte at 053BD9 (or in the "Length" textbox at bottom left corner of HMA window type "48"), select all the Thumb code, delete it and put this:
```    
    mov   r8, r5
    ldr   r3, Random
    bl    linker
    lsl   r0, r0, #16
    lsr   r0, r0, #16
    mov   r5, r0
    ldr   r3, Random
    bl    linker
    lsl   r0, r0, #16
    orr   r5, r0
    str   r5, [sp, #4]
    mov   r0, r6
    mov   r1, #0
    add   r2, sp, #4
    ldr   r3, SetMonData
    bl    linker
    mov   r5, r8
    b     <053BDA>
SetMonData:
    .word 0x0804037D
Random:
    .word 0x08044EC9
linker:
    bx r3
```
It will make all in-game trade Pokémon have random Personality value (thus Nature, but also a chance of being shiny) and random IVs.