This asm should allow you to change gender throughout the course of gameplay.

store in free space and call using callasm <offset+1>
--------------------------------------------------------
push {r4-r5, lr}

ldr r4, =(0x0300500C) @gSaveBlock2ptr

ldr r4, [r4]

mov r5, #0 @set to male, change to 1 for female

strb r5, [r4, #8] @PLAYERGENDER

pop {r4-r5, pc} ``
--------------------------------------

On a technical level you can select a value as high as 5, however slots 2 through 5 are used for things such as maintaining compatibility with other games during link battles, and the Old man catching tutorial.

--------------------------------------------------------------------------------------------------------------------
This one allows yout o control gender by setting or clearing a flag.


```push {r4-r5, lr}
ldr r0, flag
ldr r4, =(0x0806E6D1) @FlagGet
bl linker
ldr r4, =(0x0300500C) @gSaveBlock2ptr
ldr r4, [r4]
strb r0, [r4, #8] @->playerGender
pop {r4-r5, pc}

linker: bx r4
flag: .word 0x00000001```

USAGE: clearflag 0x0001 for male, setflag 0x0001 for female, before callasm