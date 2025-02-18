Defa made an asm routine that gets the coordinates of an Object Event (aka overworld, Npc, pickup item...), if anyone needs it.
```
main:
    push  {r4-r5, lr}
    ldr   r0, varNpcId
    ldr   r4, =(0x0806E569) @VarGet
    bl    linker
    ldr   r4, =(0x0805E045) @GetObjectEventIdByLocalId
    bl    linker
    ldr   r1, =(0x02036E38) @gObjectEvents
    mov   r2, #36 @ObjectEvent struct size
    mul   r0, r2
    add   r5, r0, r1
    ldr   r4, =(0x0806E585) @VarSet
    ldr   r0, varXCoord
    ldrh  r1, [r5, #16] @x coord
    sub   r1, r1, #7 @MAP_OFFSET
    bl    linker
    ldr   r0, varYCoord
    ldrh  r1, [r5, #18] @y coord
    sub   r1, r1, #7
    bl    linker
    pop   {r4-r5, pc}
linker: bx r4
varNpcId: .word 0x00004000 @temp0
varXCoord: .word 0x00004001 @temp1
varYCoord: .word 0x00004002 @temp2
```
It reads temp0 for the Npc ID, stores the x coordinate in temp1 and y coordinate in temp2.
If you want to use different variables, at the bottom of the routine change "4000"/"4001"/"4002" to the variables of your choice