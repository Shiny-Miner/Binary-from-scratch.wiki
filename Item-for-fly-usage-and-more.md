Credits: Zake

This will allow you to make an item that will access the flight map.
 
``` push {r4, lr}
    ldr r0, =(0x80C4EF8 +1)
    ldr r4, =(0x8000544 +1)
    bl Linker
    pop {r4, pc}

Linker:
    bx r4
```
All you have to do is insert this routine in a free space, call it in a script by using callasm <offset where you inserted + 1>, then follow this tutorial https://github.com/haven1433/HexManiacAdvance/wiki/Making-Scripts-Callable-from-Items to give funcionality to the item with the script