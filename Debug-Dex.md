Credits: Zake

# [FR] - Debug Dex ASM

Code:
```.align 2
.text
.thumb
.thumb_func

Main:
    push {r4-r6, lr}
    ldr r4, =(0x8088E74 +1)
    mov r5, #1
    ldr r6, DexCount

Loop:
    mov r0, r5
    mov r1, #2
    bl Linker
    mov r0, r5
    mov r1, #3
    bl Linker
    add r5, #1
    cmp r5, r6
    bne Loop
    pop {r4-r6, pc}

Linker:
    bx r4

.align 2
DexCount:
    .word 0x401 + 1
```
About:

Another debug function! This routine sets all pokedex flags to caught.

## How To Use:

First in DexCount: .word 0x401 + 1, change 0x401 to the national dex count of your hack in hexadecimal.
Insert the routine in a offset with free space. Then use callasm [Offset where you inserted it +1] in a script.