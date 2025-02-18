checkmoney, paymoney and givemoney do not accept variables as arguments. Instead, you can assign a value to var5 and usespecial2 varResult IsEnoughForCostInVar5 and special SubtractMoneyFromVar5, they are an hypothetical equivalent of "checkmoney var5 0" and "paymoney var5 0" respectively. For givemoney there is no corresponding special command, you would need an asm routine:
```main:
    push  {lr}
    ldr   r0, var
    ldr   r3, =(0x0806E569) @VarGet
    bl    linker
    mov   r1, r0 @var value as second arg for AddMoney
    ldr   r0, =(0x03005008) @gSaveBlock1ptr
    ldr   r0, [r0, #0]
    mov   r2, #164
    lsl   r2, r2, #2
    add   r0, r0, r2 @->money
    ldr   r3, =(0x0809FDA1) @AddMoney
    bl    linker
    pop   {pc}
linker: bx r3
var: .word 0x00008005 @var5
```
This adds the value of var5 to the player's money, an hypothetical "givemoney var5 0". At the bottom, in var: .word 0x00008005 you can change "8005" to any variable of your choice.