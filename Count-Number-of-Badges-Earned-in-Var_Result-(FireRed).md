```CountBadgesForOverworldWhiteOutLossCalculationVarResult:
    push  {r3-r7, lr}
    mov   r4, #0
    lsl   r5, r4, #0
    ldr   r6, [pc, <sWhiteOutMoneyLossBadgeFlagIDs>]  @ = 0x0826D29E
    ldr   r7, [pc, <FlagGet>]  @ = 0x0806E6D1
BadgeFlagCheckLoop:
    lsl   r3, r5, #1
    ldrh  r0, [r6, r3]
    bl    <bxr7>
    cmp   r0, #0
    beq   <BadgeFlagNotSetContinueLoopOrExit>
    add   r4, r4, #1
    lsl   r4, r4, #24
    lsr   r4, r4, #24
BadgeFlagNotSetContinueLoopOrExit:
    add   r5, r5, #1
    cmp   r5, #8
    bne   <BadgeFlagCheckLoop>
    ldr   r3, [pc, <gSpecialVar_Result>]  @ = 0x020370D0
    strh  r4, [r3, #0]
    pop   {r3-r7, pc}
sWhiteOutMoneyLossBadgeFlagIDs:
    .word 0x0826D29E
FlagGet:
    .word 0x0806E6D1
gSpecialVar_Result:
    .word 0x020370D0
bxr7:
    bx    r7
```
Instructions:
Insert this routine into free space, then callasm to it's location + 1 in an event script to store the number of badges you have earned into Var_Result.