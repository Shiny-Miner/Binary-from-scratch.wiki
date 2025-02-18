Random Pokémon gets frozen v1.1
Script made by Defa, for Hex Maniac Advance
Pokémon Fire Red 1.0 + CFRU

--------------------------

```section0:
  countPokemon
  copyvar temp6 varResult
  setvar temp7 0
  setvar var4 0
  if.compare.goto temp6 > 0 <section1>

section1:
  special IsSelectedMonEgg
  if.yes.goto <section2>
  special2 varResult 0x65
  if.compare.goto varResult <= 0 <section2>
  special2 varResult 0x63
  if.compare.goto varResult == 32 <section2>
  copyvar var0 var4
  special 0xB0
  if.compare.goto var0 == 15 <section2>
  if.compare.goto var1 == 15 <section2>
  callasm <asmoffset>
  if.compare.goto varResult == 40 <section2>
  if.compare.goto varResult == 231 <section2>
  if.compare.call temp7 == 0 <section3>
  if.compare.call temp7 == 1 <section4>
  if.compare.call temp7 == 2 <section5>
  if.compare.call temp7 == 3 <section6>
  if.compare.call temp7 == 4 <section7>
  if.compare.call temp7 == 5 <section8>
  addvar temp7 1
  goto <section2>

section2:
  subvar temp6 1
  if.compare.goto temp6 <= 0 <section9>
  addvar var4 1
  goto <section1>

section9:
  if.compare.goto temp7 <= 0 <section10>
  random 0x4007
  if.compare.call varResult == 0 <section3>
  if.compare.call varResult == 1 <section4>
  if.compare.call varResult == 2 <section5>
  if.compare.call varResult == 3 <section6>
  if.compare.call varResult == 4 <section7>
  if.compare.call varResult == 5 <section8>
  copyvar var4 temp8
  setvar var5 32
  setvar var6 1
  special 0x64
  bufferpartyPokemon buffer1 0x8004
  sound se_m_icy_wind
  pause 22
  sound se_m_hail
  msgbox.default <auto>
{
[buffer1] is frozen!
}
  closeonkeypress
  end

section10:
  end

section3:
  copyvar temp8 temp0
  copyvar temp0 var4
  return

section4:
  copyvar temp8 temp1
  copyvar temp1 var4
  return

section5:
  copyvar temp8 temp2
  copyvar temp2 var4
  return

section6:
  copyvar temp8 temp3
  copyvar temp3 var4
  return

section7:
  copyvar temp8 temp4
  copyvar temp4 var4
  return

section8:
  copyvar temp8 temp5
  copyvar temp5 var4
  return
```
-----

Put this ASM routine into free space and note the
offset. It must end with 0, 4, 8 or C. In section1
replace "asmoffset" with the noted offset + 1.
(e.g. if you put this routine into offset 72A000,
the line will be "callasm <72A001>")
To add assembly code in HMA, select "Thumb" from
the Code Type dropdown menu.

-----
```
.text
.align 2
.thumb
.thumb_func


main:
    push {r0-r2, lr}
    ldr r1, =(0x20370C0) @var4, party mon index
    ldrh r1, [r1]
    mov r2, #0x64 @100, mon data struct
    mul r1, r1, r2
    ldr r0, =(0x2024284) @party
    add r0, r0, r1
    ldr r2, =(0x8040D38 +1) @GetMonAbility
    bl linker
    ldr r1, =(0x020370D0) @varResult
    strh r0, [r1]
    pop {r0-r2, pc}

linker:
    bx r2

.align 2
```

--------------------------

Explanation:

section0:
Number of Pokémon in party saved in temp6, used as
index for the following loop. temp7 explained below.
var4 is used to save the party Pokémon index.

section1:
Checks each Pokémon in party to exclude eggs, fainted,
already frozen, Ice Types and Abilities Magma Armor and
Comatose. Change "== 32" in line 6 with "> 0" if you
want to exclude all status conditions.
As it is now, a Pokémon with any other status condition
can get its status changed to frozen.
temp7 keeps track of how many Pokémon can be frozen and
is used to choose in which temp0-5 variable the index
of the party Pokémon is saved.
Refer to CFRU include/constants/abilities.h for
Abilities index.
If you want to add your own checks (Ability Shield Dust,
Covert Cloack held item etc.), write them before line
"if.compare.call temp7 == 0 <section3>".

section2:
Loops back to section1 or ends the loop.

section9:
Line 1 ends the script if there are no Pokémon that
can be frozen. Line 2 and 3 will be converted by HMA
in "if.no.call" and "if.yes.call", do not worry, they
function the same. The sound effects are the ones
played when a Pokémon gets frozen in battle.

section10:
When there are no more Pokémon in party that can be
frozen, the script gets here. You can use a msgbox
for debugging if you need, or make something happen
when the whole party is frozen.

section3-8:
While looping section1, line 2 saves the party Pokémon
index in temp0-5. You can see these variables like an
array. Line 1 is not needed.
While running section9, line 1 retrieves the randomly
chose party Pokémon index from the "temp0-5 array".
Line 2 is not needed.

I could have made six more sections and separate
line 1 and line 2, but I thought that would make the
script even longer than it already is, not to mention
the extra offsets, so to save a bit of space I just
used one more variable (temp8) to be able to combine
those pairs of lines of code in one section each,
while of course not making them interfere with either
section1 or section9. Just trust me, it's bug-free!

ASM routine:
Checks the Ability of the Pokémon and stores its
index in varResult.

--------------------------

The concept is that when the player enters an ice cave,
a random Pokémon gets the frozen status effect every
(for example) 30 seconds, unless the player finds a
warm place, for example a campfire. To do this, you
need to run "special 0x46" in a map script to start
the timer, when the player enters the cave. Then you
need a walking script with a code like this:

section0:
special2 varResult 0x4A
if.compare.goto varResult >= 30 <section1>

section1:
special 0x47
special 0x46
goto <random Pokémon gets frozen offset>

In section0, the timer is checked every step. If 30
seconds have passed, it goes to section1, where the
timer resets and this script is run. You can change
30 with any number you like, of course.

--------------------------

You can customize this script by inflicting any
status or damage to a random Pokémon, for example you
can inflict burn while the player is in a volcanic map
or steps on a "hot" (lava?) tile, or inflict poison
while the player is walking in a swamp, or inflict
damage when the player steps on a trap or walks
through some thorns in a thick forest.

You can extend this by giving multiple tiers of
suffering - ehmmm I mean debuffs to your party. For
example instead of freezing a Pokémon, you can inflict
frostbite if your romhack has it implemented; then if
the whole party is frostbitten, a random Pokémon gets
frozen. If you feel really cruel, here is tier 3: when
the whole party is frozen, a random Pokémon faints.
If your romhack becomes famous, watch your favourite
YouTubers loose their Pokémon one after the other in
their nuzlocke run! Eheheh (-:

Aside from inflicting a status condition, you can use
this script to have an array of "eligible" Pokémon,
if you need to count the ones you need or exclude
those you don't need. Think about the mechanic of
Sky Battle for example.

--------------------------

v1.1 update:
-Added a check in section0 to skip the script if the
player has no Pokémon in party (would freeze the game
otherwise);
-Added two checks in section1 to exclude Ice Type and
Pokémon with Abilities Magma Armor and Comatose;
-Added sound effect in section9.

--------------------------

ASM to determine Pokémon Ability:
```
.text
.align 2
.thumb
.thumb_func


main:
    push {r0-r2, lr}
    ldr r1, =(0x20370C0) @var4, party mon index
    ldrh r1, [r1]
    mov r2, #0x64 @100, mon data struct
    mul r1, r1, r2
    ldr r0, =(0x2024284) @party
    add r0, r0, r1
    ldr r2, =(0x8040D38 +1) @GetMonAbility
    bl linker
    ldr r1, =(0x020370D0) @varResult
    strh r0, [r1]
    pop {r0-r2, pc}

linker:
    bx r2

.align 2
```
--------------------------

Credits:

Arnie, Vivì, Zake, for making me improve the script;
Touched, Blah, Shiny Quagsire, knizz on
pokecommunity.com and eMMe97 on
pokehack.altervista.org for assembly tutorials.

--------------------------

Thanks for using my script!
Have fun with making your romhack <3

Defa
(-:
