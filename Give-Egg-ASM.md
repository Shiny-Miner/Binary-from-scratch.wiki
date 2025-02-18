```main:
    push  {r0-r5, lr}
    ldr   r0, table
    mov   r3, #0xFF
    lsl   r3, r3, #8
    add   r3, r3, #0xFF @FFFF, table end
    mov   r4, #0 @loop index
loop:
    add   r4, r4, #1 @i++
    add   r0, r0, #2 @next row
    ldrh  r1, [r0]
    cmp   r1, r3
    bne   loop
    ldr   r5, =(0x08044EC9) @Random
    bl    linker
    lsl   r0, r0, #16
    lsr   r0, r0, #16
    mov   r1, r4
    ldr   r5, =(0x081E4685) @__umodsi3
    bl    linker
    mov   r1, #2
    mul   r1, r0
    ldr   r0, table
    ldrh  r2, [r0, r1]
    ldr   r0, =(0x020370D0) @varResult
    strh  r2, [r0]
    pop   {r0-r5, pc}
linker:
    bx    r5
table:
    .word <data.oneoff_gift_eggs>
```	
Add this into free space, note the offset, then in your script write this:

  callasm <offset+1>
  giveEgg 0x800D

Replace "offset+1" with the offset where you put the asm routine, adding 1
In your script you don't need random, my routine automatically checks when the table ends. You need two FF bytes at the end of the table to mark its end.
The routine first checks how many Pokémon there are in the table, then generates a random number based on the Pokémon number (same as the script command random N), then stores the Pokémon index into varResult, which is 0x800D, so you use this variable as argument in giveEgg 
With this, you can freely edit, add or remove Pokémon from the table, you won't need to update the routine (or the script)