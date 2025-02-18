Credits: Ashingda

# Mimic Battles
Description : It creates Trainers having same pokemon as Player.
Code:
```.text
.align 2
.thumb
.thumb_func

@Use setflag 0xAF before the battle then use clearflag 0xAF after.
@Leaving the flag set will affect BOTH trainer and wild battles!
@--------------------------------------------------------------------

@Check
    mov r0, #0xAF                @Flag 0xAF
    push {r1-r7}
    ldr r2, =(0x806E6D0+1)        @FlagGet
    bl linker
    pop {r1-r7}
    cmp r0, #0x0                @Flag ? 0
    beq Original                @Equal: No Mimic

@Mimic
    mov r2, #0x0                @Position
    mov r3, #0x0                @Counter
loop:
    ldr r0, =(0x2024284)         @Source Pokemon (Your Pokemon)
    ldr r1, =(0x202402C)         @Target Pokemon (NPC Pokemon)
    
    add r0, r0, r2                @Add Source Position
    add r1, r1, r2                @Add Target Position
    
    ldr r0, [r0]                @Get Value of Source
    str r0, [r1]                @Set Value to Target

    add r2, #0x4                @Increase Counter
    add r3, #0x1
    cmp r3, #0x96                @Counter ? Limit
    bhs Original                @Break
    b loop                        @Else Loop

Original:
    ldr r2, =(0x823eac8)
    ldr r0, [r2]
    ldr r4, [sp, #0x20]
    ldr r2, [sp, #0x14]
    add r1, r4, r2
    lsl r1, r1, #0x3
    add r1, r1, r0
    add r1, #0x20
    ldrb r0, [r1, #0x0]
    
    ldr r2, =(0x80116ac+1)
    bx r2

linker:
    bx r2

.align 2```

Put 00 48 00 47 XX XX XX 08 at offset 0x1169C, where XXXXXX is pointer to the address of routline inserted above.
NOTE: Edit #AF to your desired flag in the above routline.
## How to use
Just setflag 0xAf in a trainer battle and have fun.