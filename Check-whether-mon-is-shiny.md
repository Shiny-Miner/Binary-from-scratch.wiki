Credits: Defa

This is a pre-compiled binary , and is used to check whether a Pokémon is shiny or not.

Insert the following into a free space offset that ends in 0, 4, 8 or C:

```C0 B5 06 4E 36 78 64 27 7E 43 05 48 80 19 05 4E 00 F0 0C F8 04 4E 30 80 C0 BD 00 00 C0 70 03 02 84 42 02 02 71 44 04 08 D0 70 03 02 30 47```

Call by using Callasm <offset+1>

This will read var4 for party Pokémon index (special ChoosePartyMon sets the index in var4, or can be done manually by setting var4 yourself), returns in varResult 0 if not shiny or 1 if shiny.