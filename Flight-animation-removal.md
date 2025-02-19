
What this does is allow you to disable the center bar that shows the Pokémon when accessing the flight menu via a Callasm command

Go to 086E40 and change 00 B5 01 1C 09 06 09 0E to 00 4A 10 47 XX XX XX 08, where "XX XX XX" is the offset+1 in little endian of this routine

```main:
    push  {lr}
    mov   r1, r0
    lsl   r1, r1, #24
    lsr   r1, r1, #24
    ldr   r3, sFlyOutFEF
    ldr   r2, gTasks
    lsl   r0, r1, #2
    add   r0, r0, r1
    lsl   r0, r0, #3
    add   r0, r0, r2
    mov   r2, #8
    ldrsh r1, [r0, r2]
    lsl   r1, r1, #2
    add   r1, r1, r3
    mov   r8, r1
    mov   r9, r0
    ldr   r0, tempflag1
    ldr   r3, FlagGet
    bl    linkerb
    mov   r1, r8
    cmp   r0, #1
    beq   skip
    ldr   r1, [r1, #0]
    b     end
skip:
    ldr   r1, [r1, #8]
end:
    mov   r0, r9
    bl    linker
    pop   {r0}
    bx    r0
sFlyOutFEF: @FieldEffectFuncs
    .word 0x083CC178
gTasks:
    .word 0x03005090
tempflag1:
    .word 0x00000001
FlagGet:
    .word 0x0806E6D1
linker: @bl <1E3BAC> in vanilla routine
    bx    r1
linkerb:
    bx    r3
```
Put setflag 0x0001 before calling Fly asm

This skips the first two animations, "FieldMovePose" (the player holding the Poké Ball up) and "ShowMon" (the black bar with the scrolling Pokémon sprite)