This will allow you to load and store your current map and mapbank in var0 and var1 respectively.

```.text
.align 2
.thumb
.thumb_func

main:
  push {r0-r1, lr}
  ldr r0, =(0x02031DBC) @current map bank
  ldrh r0, [r0]
  ldr r1, =(0x020370B8) @var0
  strh r0, [r1]
  ldr r0, =(0x02031DBD) @current map number
  ldrh r0, [r0]
  ldr r1, =(0x020370BA) @var1
  strh r0, [r1]
  pop {r0-r1, pc}```

Map bank stored in var0 and map number stored in var1