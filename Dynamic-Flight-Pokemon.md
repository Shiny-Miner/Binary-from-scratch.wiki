This will allow you to modify what Pokémon is shown during the on screen animation when using Fly through a seperate ASM code. Instructions on use are below.
```
main:
    push  {r4-r6, lr}
    ldr   r5, gFieldEffectArguments
    ldr   r0, [r5, #0]
    mov   r6, #128
    lsl   r6, r6, #24
    and   r6, r0
    lsl   r0, r0, #24
    lsr   r0, r0, #24
    mov   r1, #100
    mov   r4, r0
    mul   r4, r1
    ldr   r0, gPlayerParty
    add   r4, r4, r0
    ldr   r0, tempflag1
    ldr   r3, FlagGet
    bl    linker
    cmp   r0, #0
    beq   skip
    ldr   r0, tempflag1
    ldr   r3, FlagClear
    bl    linker
    ldr   r0, temp0
    ldr   r3, VarGet
    bl    linker
    cmp   r0, #0
    bne   set
skip:
    mov   r0, r4
    mov   r1, #11
    ldr   r3, GetMonData
    bl    linker
set:
    str   r0, [r5, #0]
    mov   r0, r4
    mov   r1, #1
    ldr   r3, GetMonData
    bl    linker
    str   r0, [r5, #4]
    mov   r0, r4
    mov   r1, #0
    ldr   r3, GetMonData
    bl    linker
    str   r0, [r5, #8]
    ldr   r0, [r5, #0]
    orr   r0, r6
    str   r0, [r5, #0]
    mov   r0, #6
    ldr   r3, FieldEffectStart
    bl    linker
    mov   r0, #59
    ldr   r3, FieldEffectALR
    bl    linker
    mov   r0, #0
    pop   {r4-r6}
    pop   {r1}
    bx    r1
gFieldEffectArguments:
    .word 0x020386E0
gPlayerParty:
    .word 0x02024284
tempflag1:
    .word 0x00000001
temp0:
    .word 0x00004000
GetMonData:
    .word 0x0803FBE9
FieldEffectStart:
    .word 0x08083445
FieldEffectALR: @ActiveListRemove
    .word 0x080837FD
FlagGet:
    .word 0x0806E6D1
FlagClear:
    .word 0x0806E6A9
VarGet:
    .word 0x0806E569
linker:
     bx   r3
	 
```
Go to 086084 and change 70 B5 14 4D 28 68 80 26 to 00 48 00 47 XX XX XX 08, where XX XX XX is the noted offset+1 in little endian.

To show a custom Pokémon, put setflag 0x0001 and setvar temp0 X, where X is the Pokémon index in data.pokemon.stats, then call the routine for Fly.
This also works for other Field Moves called by a routine, like Teleport, and you can put setflag and setvar before doanimation in scripts like the Cut Tree or Strength ones, bypassing setanimation (in this case I advise you to put clearflag 0x0001 and setvar temp0 0 after doanimation to avoid possible issues).
