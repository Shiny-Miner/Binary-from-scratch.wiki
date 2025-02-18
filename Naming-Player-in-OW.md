[FR] Naming Player in Overworld

Credits  : Modified by Sylinuser

Description : Some tutorial in Pokecommunity, you can callasm 0x09FC91 (Debug_NamingScreenPlayer) to name yourself in overworld.
But this has drawbacks, after naming player, the script is end, so you cannot continue the script.

using this, after naming player the script still continue (you can do setvar, flag, etc)

How to use it : Paste it on thumb editor of HMA
```
   push  {lr}
    sub   sp, #8
    ldr   r0, gSaveBlock2Ptr  @ = 0x0300500C
    ldr   r1, [r0, #0]
    ldrb  r2, [r1, #8]
    mov   r0, #0
    str   r0, [sp, #0]
    ldr   r0, ContinueScript @ = 0x080568E1
    str   r0, [sp, #4]
    mov   r0, #0
    mov   r3, #0
    bl    Naming
    add   sp, #8
    pop   {r0}
    bx    r0
gSaveBlock2Ptr:
    .word 0x0300500C
ContinueScript:
    .word 0x080568E1
Naming:
    push  {r0-r1}
    ldr   r0, DoNamingScreen  @ = 0x0809d955
    str   r0, [sp, #4]
    pop   {r0, pc}
DoNamingScreen:
    .word 0x0809d955
```
BE AWARE THAT BY DOING THIS YOUR POKEMON CAUGHT BEFORE THIS CHANGE WILL ACT AS IF THEY WERE TRADED, WITH THE BOOSTED EXP AND CHANCE TO NOT OBEY YOU.