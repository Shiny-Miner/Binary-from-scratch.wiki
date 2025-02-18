GetCurrentMapType
```main:
    push  {r4, lr}
    ldr   r4, =(0x08056189) @GetCurrentMapType
    bl    linker
    ldr   r4, =(0x020370D0) @varResult
    strh  r0, [r4]
    pop   {r4, pc}
linker:
    bx    r4
```
Stores the map type in varResult (edited)

IsMapTypeOutdoors
```main:
    push  {r4, lr}
    ldr   r4, =(0x08056189) @GetCurrentMapType
    bl    linker
    ldr   r4, =(0x080561D9) @IsMapTypeOutdoors
    bl    linker
    ldr   r4, =(0x020370D0) @varResult
    strh  r0, [r4]
    pop   {r4, pc}
linker:
    bx    r4
```
varResult = 1 if outdoors, = 0 if not
isMapTypeIndoors
```main:
    push  {r4, lr}
    ldr   r4, =(0x08056189) @GetCurrentMapType
    bl    linker
    ldr   r4, =(0x0805621D) @IsMapTypeIndoors
    bl    linker
    ldr   r4, =(0x020370D0) @varResult
    strh  r0, [r4]
    pop   {r4, pc}
linker:
    bx    r4
```
varResult = 1 if indoors, = 0 if not
Get lastHealingLocation (used for Teleport and white out)
```main:
    push  {r0-r2, lr}
    ldr   r0, =(0x02025548) @lastHealingLocation
    ldr   r1, =(0x020370B8) @var0
    ldrb  r2, [r0, #0] @mapbank
    strh  r2, [r1, #0] @var0
    ldrb  r2, [r0, #1] @mapnumber
    strh  r2, [r1, #2] @var1
    ldrb  r2, [r0, #2] @warpid
    strh  r2, [r1, #4] @var2
    ldrb  r2, [r0, #4] @pos x
    strh  r2, [r1, #6] @var3
    ldrb  r2, [r0, #6] @pos y
    strh  r2, [r1, #8] @var4
    pop   {r0-r2, pc}
```
Stores map bank, map number, warp id, x coord and y coord in var0-1-2-3-4 respectively
none        0 (none)
town        1 (outdoors)
city        2 (outdoors)
route       3 (outdoors)
underground 4 (none)
underwater  5 (outdoors)
ocean_route 6 (outdoors)
unknown     7 (none)
indoor      8 (indoors)
secret_base 9 (indoors)

These are the map types. "none" means that they return 0 in varResult for both IsMapTypeOutdoors and IsMapTypeIndoors

