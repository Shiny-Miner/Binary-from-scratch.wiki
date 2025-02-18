Credits: Arnie
```
    push  {r0-r4, lr}
    ldr   r0, [pc, <A20088>]  @ = 0x080568E1
    str   r0, [sp, #4]
    ldr   r1, [pc, <A2008C>]  @ = 0x03005008
    ldr   r1, [r1, #0]
    ldr   r0, [pc, <A20090>]  @ = 14924
    add   r1, r1, r0
    mov   r0, #4
    mov   r2, #0
    mov   r3, #0
    bl    <A20072>
    ldr   r1, [pc, <A2008C>]  @ = 0x03005008
    ldr   r1, [r1, #0]
    ldr   r0, [pc, <A20090>]  @ = 14924
    add   r1, r1, r0
    ldrb  r0, [r1, #0]
    cmp   r0, #255
    beq   <A20076>
    cmp   r0, #0
    beq   <A20076>
A2006E:
    pop   {r0-r4}
    pop   {pc}
A20072:
    ldr   r4, [pc, <A20094>]  @ = 0x0809D955
    bx    r4
A20076:
    ldr   r0, [pc, <A20098>]  @ = 0x08xxxxxx replace this with the offset where your default rival name is stored.
A20078:
    ldrb  r2, [r0, #0]
    strb  r2, [r1, #0]
    cmp   r2, #255
    beq   <A2006E>
    add   r0, r0, #1
    add   r1, r1, #1
    b     <A20078>
A20088:
    .word 0x080568E1
A2008C:
    .word 0x03005008
A20090:
    .word 0x00003A4C
A20094:
    .word 0x0809D955
A20098:
    .word 0x08xxxxxx
```	
use callasm <offset+1> in a script to access this.