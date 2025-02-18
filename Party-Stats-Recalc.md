This will allow you to do an entire party stats recalculation. This can be useful for EV training level 100 pokémon, for example.

Store in free space and then call by using callasm <offset+1>
```
main:
    push  {r4, lr}
    ldr   r2, =(0x08040C3D) @CalculatePlayerPartyCount
    bl linker
    lsl   r0, r0, #24
    lsr   r0, r0, #24
    cmp   r0, #0 @failsafe check
    beq   end @do nothing if party is empty
    mov   r4, r0 @save party count
loop:
    sub   r4, r4, #1
    ldr   r0, =(0x02024284) @gPlayerParty
    mov   r1, #100
    mul   r1, r4
    add   r0, r0, r1
    ldr   r2, =(0x0803E47D) @CalculateMonStats
    bl linker
    cmp   r4, #0
    bne   loop
end:
    pop   {r4, pc}
linker:
    bx r2```