# [FR] - ASM routine to hatch Eggs

About:
This routine, as the name implies, is used to hatch an Egg instantly. This routine will return 0 to LASTRESULT/varResult if the target Pokémon isn't an Egg, or will return 7 if the player press B-Button or Cancel in the Pokémon selection screen.

```
.text
.align 2
.thumb
.thumb_func

Main:
    push {r4-r5, lr}
    ldr r4, =(0x20370C0)
    ldrh r4, [r4]
    cmp r4, #0x7
    beq Cancel
    ldr r5, =(0x80BFC14 +1)
    bl Linker
    ldr r5, =(0x20370D0)
    ldrh r5, [r5]
    cmp r5, #0x0
    beq MonIsNotEgg
    cmp r5, #0x1
    beq MonIsEgg

MonIsEgg:
    ldr r5, =(0x8046FD4 +1)
    bl Linker
    pop {r4-r5, pc}

MonIsNotEgg:
    mov r4, #0x0
    strh r4, [r5]
    pop {r4-r5, pc}
  
Cancel:
    ldr r5, =(0x20370D0)
    mov r4, #0x7
    strh r4, [r5]
    pop {r4-r5, pc}

Linker:
    bx r5
```
## HMA sample script
```
Start:
faceplayer
lock
msgbox.yesno <auto>
{
I'm the Egg Hatcher. Do you want\nto hatch an Egg?
}
if.yes.goto <Yes>
if.no.goto <No>
release
end

Yes:
special ChoosePartyMon
waitstate
callasm 800151
if.compare.goto varResult == 0 <Cancel>
if.compare.goto varResult == 7 <No>
release
end

No:
msgbox.default <auto>
{
If you change your mind, talk to\nme again.
}
release
end

Cancel:
msgbox.default <auto>
{
Hey this isn't an Egg!
}
release
end
```
Thanks ❤️ from Zake