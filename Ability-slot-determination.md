Credits: Defa

they made an asm routine that returns a party Pokémon's Ability slot

Paste into free space and then use by calling callasm <offset+1>.
```
.text
.align 2
.thumb
.thumb_func

main:
    push  {r0-r4, lr}
    ldr   r1, =(0x020370C0) @var4, party mon index
    ldrb  r1, [r1]
    mov   r2, #0x64 @100, mon data struct
    mul   r1, r1, r2
    ldr   r0, =(0x02024284) @party
    add   r0, r0, r1
    mov   r4, r0 @save slot
    mov   r1, #0x2E @46, REQ_ABILITY
    ldr   r3, =(0x0803FBE8 +1) @GetMonData
    bl    linker
    cmp   r0, #0x0 @ 0 = regular; 1 = hidden
    beq   regularability
    mov   r0, #0x2
    b     end

regularability:
    mov   r0, r4 @retrieve slot
    mov   r1, #0x0 @0, REQ_PERSONALITY
    ldr   r3, =(0x0803FBE8 +1) @GetMonData
    bl    linker
    mov   r1, #0x1
    and   r0, r1 @ 0 = slot 1; 1 = slot 2

end:
    ldr   r2, =(0x020370D0) @varResult
    strh  r0, [r2]
    pop   {r0-r4, pc}

linker:
    bx    r3

.align 2
```

It checks var4 for the party Pokémon index (0 to 5), then it sets varResult to:
0 = Ability slot 1
1 = Ability slot 2
2 = Hidden Ability