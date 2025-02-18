This allows you to do a givepokemon while storing the values as tempvars.
```
main:
    push  {r4-r6, lr}
    ldr   r0, temp1 @level
    ldr   r4, VarGet
    bl    linker
    mov   r5, r0 @save level
    ldr   r0, temp2 @item
    bl    linker
    mov   r6, r0 @save item
    ldr   r0, temp0 @species
    bl    linker
    mov   r1, r5 @get level
    mov   r2, r6 @get item
    ldr   r4, ScriptGiveMon
    bl    linker
    ldr   r1, varResult
    strh  r1, [r0] @0 = to party, 1 = to pc
    pop   {r4-r6, pc}
VarGet:
    .word 0x0806E569
ScriptGiveMon:
    .word 0x080A011D
varResult:
    .word 0x020370D0
temp0:
    .word 0x00004000
temp1:
    .word 0x00004001
temp2:
    .word 0x00004002
linker:
    bx    r4
```
Set temp0 to the species, temp1 to the level, temp2 to the item, then callasm <offset+1>. It sets varResult to 0 if the Pokémon is added to the team, or to 1 if it is sent to a Pc box