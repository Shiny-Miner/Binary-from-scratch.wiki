Credits: Defa

# This routine will allow you to select a Pokémon, and it will check to see if it has a particular move.
```
.text
.align 2
.thumb
.thumb_func

main:
    push  {r0-r6, lr}
        ldr   r4, =(0x020370B8) @var0
        ldrh  r4, [r4]
    ldr   r1, =(0x020370C0) @var4, party mon index
    ldrb  r1, [r1]
    mov   r2, #0x64 @100, mon data struct
    mul   r1, r1, r2
    ldr   r0, =(0x02024284) @party
    add   r0, r0, r1
        mov   r6, r0 @save slot
        mov   r5, #0x0 @loop index

loop:
    mov   r1, #0xD @13, MON_DATA_MOVE1
        add   r1, r1, r5 @move slot
    ldr   r3, =(0x0803FBE8 +1) @GetMonData
    bl    linker
        cmp   r0, r4 @compares move index to var0
    beq   hasmove
        add   r5, r5, #0x1 @i++
        cmp   r5, #0x4 @end loop, mon does not know move
        beq   nomove
        mov   r0, r6 @load slot
        b     loop

hasmove:
        mov   r0, #0x1
        b     end

nomove:
        mov   r0, #0x0

end:
    ldr   r2, =(0x020370D0) @varResult
    strh  r0, [r2]
    pop   {r0-r6, pc}

linker:
    bx    r3

.align 2
```
-------------------------------------------------------

## Example Script (HMA format):

Set var0 to the move index (check moves table in HMA) and var4 to the party pokemon slot (ChoosePartyMon compatible)

```special ChoosePartyMon
  waitstate
  setvar var0 33
  callasm <offset+1>
  buffernumber buffer1 0x800D
  msgbox.default <auto>
{
[buffer1]
}
  closeonkeypress
  end
```
33 is Tackle, <offset+1> is the asm routine offset + 1 as usual. The routine returns in varResult 0 if the pokemon doesn't know the move, or 1 if it knows the move.