This one is a little untested as the entire setup of the routine was scattered so unsure if I have it all correctly - Arnie.

What this does is allow you to set up custom wild encounter tables that can be generated via floor scripts. it essentially is just a neater and more process efficient form of just using random with a bunch of branches.

  callasm <ASM#1>
  random 3
  copyvar var1 varResult
  addvar var1 7
  callasm <ASM#2>
  dowildbattle
  end

  var1 corresponds to the level that said Pokémon will spawn at.
  
ASM#1 - This ASM is what controls the table data.
```
    push  {r0-r4, lr}
    ldr   r0, wildenc
    mov   r3, #0xFF
    lsl   r3, r3, #8
    add   r3, r3, #0xFF
    mov   r4, #0
loop:
    add   r4, r4, #1
    add   r0, r0, #2
    ldrh  r1, [r0]
    cmp   r1, #0xFFFF
    bne   loop
    bl    <044EC8> @Random
    lsl   r0, r0, #16
    lsr   r0, r0, #16
    mov   r1, r4
    bl    <1E4684> @__umodsi3
    mov   r1, #2
    mul   r1, r0
    ldr   r0, wildenc
    add   r0, r0, r1
    ldrh  r1, [r0, #0]
    ldr   r0, =(0x020370B8)
    strh  r1, [r0, #0]
    pop   {r0-r4, pc}
wildenc:
    .word <data.customwildenc>
```	
Table data layout example:
 https://cdn.discordapp.com/attachments/1116807427967422525/1314260674272170064/Desktop_2024.12.05_-_16.56.54.02_edit2.mp4?ex=67ae17a2&is=67acc622&hm=9fc7fa07783610878bd0423fc16546d6c168f15c789191f8a3f34defe6fb8122&
	
ASM#2
```
push {r4, lr}
ldr r4, =(0x0803da35)
bl linker
ldr r0, =(0x0202402c)
ldr r1, =(0x020370b8)
ldrh r2, [r1, #2]
ldrh r1, [r1]
mov r3, #32
ldr r4, =(0x0803da55)
bl linker
pop {r4, pc}

linker:
bx r4```