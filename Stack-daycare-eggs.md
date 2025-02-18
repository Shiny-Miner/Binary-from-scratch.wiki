This will allow your daycare to hold more than 1 egg at a time. The example script allows yout o withdraw multiple eggs at once.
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
bx r4
```
I used variable 0x4041 (the first unused variable HMA gives you if I recall correctly) to track the number of the eggs, feel free to change it in var: .word 0x00004041 at the bottom. I decided to set a limit of 100 eggs stacked, if you want to change it you can replace #100 in the fifth line (max value is 65535)

Go to offset 0459F4, change three bytes with the offset+1 of the routine, in little endian, plus 08 as fourth byte. If you put it at 724530, you will type 31 45 72 08

For debugging, or maybe you can leave it as a quality of life feature, go to offset 046326 and change 09 49 9E F1 70 F9 to 08 49 00 20 00 00. This will skip the random number that is compared with the compatibility score, it means that the game will always generate an egg after 256 steps instead of making it random. If the two Pokémon in the day care are not compatible, no egg will be generated.

Still for debugging, go to offset 04630C and change 12 D1 to 00 00. This skips the steps taken check, so the game tries to generate an egg every step instead of every 256. This, together with the edit above, makes the game generate an egg every step. 

---------------------------------------------------------

Example Script (HMA format):
```
section00:
  countPokemon
  if.compare.goto varResult = 6 <section01>
  setvar var0 0
  setvar var1 0
  setvar var3 1
  setvar var4 5
  setvar var5 5
  goto <section02>

section01:
  msgbox.npc <auto>
{
You need room in your team for at
least one Egg!
Come back when you've made room.
}
  release
  end

section02:
  countPokemon
  if.compare.goto varResult = 6 <section04>
  goto <section03>

section03:
  special GiveEggFromDaycare
  subvar 0x4041 1
  if.compare.goto 0x4041 == 0 <section08>
  goto <section02>

section04:
  special2 varResult 0x18
  if.compare.goto varResult > 0 <section05>
  setvar var2 0
  special 0x1A
  setvar var2 2
  special 0x1A
  special 0x62
  goto <section03>

section05:
  if.compare.goto var1 == 29 <section06>
  addvar var1 1
  goto <section04>

section06:
  if.compare.goto var0 == 24 <section07>
  addvar var0 1
  setvar var1 0
  goto <section04>

section07:
  buffernumber buffer1 0x4041
  msgbox.npc <auto>
{
You have no room in your team and
your boxes are full! Come back when
you've made room.
There are [buffer1] Eggs left.
}
  release
  end

section08:
  clearflag 0x266
  release
  end
```
If you changed the variable 0x4041 in the routine, use the same variable here (edit section03 and 07). Go to this script's section00 after checking if the game generated an egg.