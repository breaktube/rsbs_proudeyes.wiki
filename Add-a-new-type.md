This tutorial is for how to add new types for Pokemon or moves. 
For this example, we'll be adding the Dark, Steel, and Fairy type to this hack.

## Contents
- [Define a type constant](#1-define-a-type-constant)
- [Give the type a name](#2-give-the-type-a-name)
- [List the type matchups](#3-list-the-type-matchups)
- [Update Pokemon types](#4-update-pokemon-types)
- [Update move types](#5-update-move-types)

## 1. Define a type constant

Gen I was before the Physical/Special split, so any types with an index number less than $14 are physical, and anything greater than or equal to it is special. 
Let's include Dark type as Type $1B, Steel type as Type $1C, and Fairy type as Type $1D.

Note that with Physical/Special Split, placement in the list won't matter.

Edit [constants/type_constants.asm](../blob/master/constants/type_constants.asm):

```diff
 ; Elemental types
 NORMAL   EQU $00
 FIGHTING EQU $01
 FLYING   EQU $02
 POISON   EQU $03
 GROUND   EQU $04
 ROCK     EQU $05
 BUG      EQU $07
 GHOST    EQU $08
 FIRE     EQU $14
 WATER    EQU $15
 GRASS    EQU $16
 ELECTRIC EQU $17
 PSYCHIC  EQU $18
 ICE      EQU $19
 DRAGON   EQU $1A
+DARK     EQU $1B
+STEEL    EQU $1C
+FAIRY    EQU $1D
  TYPES_END EQU const_value
```

## 2. Give the type a name
In this sections we will add all three as 
dw .Dark 
.Dark:     db "DARK@"
dw .Steel 
.Steel:     db "STEEL@"
dw .Fairy 
.Fairy:     db "FAIRY@"
Edit [text/type_names.asm](../blob/master/text/type_names.asm):

```diff
TypeNames:

	 dw .Normal
	 dw .Fighting
	 dw .Flying
	 dw .Poison
	 dw .Ground
	 dw .Rock
	 dw .Bird
	 dw .Bug
	 dw .Ghost

	 dw .Normal
	 dw .Normal
	 dw .Normal
	 dw .Normal
	 dw .Normal
	 dw .Normal
	 dw .Normal
	 dw .Normal
	 dw .Normal
	 dw .Normal
	 dw .Normal

	 dw .Fire
	 dw .Water
	 dw .Grass
	 dw .Electric
	 dw .Psychic
 	 dw .Ice
 	 dw .Dragon
+        dw .Dark
+        dw .Steel
+        dw .Fairy

 .Normal:   db "NORMAL@"
 .Fighting: db "FIGHTING@"
 .Flying:   db "FLYING@"
 .Poison:   db "POISON@"
 .Fire:     db "FIRE@"
 .Water:    db "WATER@"
 .Grass:    db "GRASS@"
 .Electric: db "ELECTRIC@"
 .Psychic:  db "PSYCHIC@"
 .Ice:      db "ICE@"
 .Ground:   db "GROUND@"
 .Rock:     db "ROCK@"
 .Bird:     db "BIRD@"
 .Bug:      db "BUG@"
 .Ghost:    db "GHOST@"
 .Dragon:   db "DRAGON@"
+.Dark:     db "DARK@"
+.Steel:    db "STEEL@"
+.Fairy:    db "FAIRY@"
```
Repeat this for any move.
Make sure the top pointer table is in the same order as the move IDs.

## 3. List the type matchups

Here, we have a set format. For each non-normal type interaction, there is an entry in this list with the attacker, defender, and then multiplier listed. You'll need to add entries if you want your move to have any special interactions with other types.

Edit [data/type_effects.asm](../blob/master/data/type_effects.asm):

```diff

 TypeEffects:
 ; format: attacking type, defending type, damage multiplier
 ; the multiplier is a (decimal) fixed-point number:
 ;     20 is ×2.0
 ;     05 is ×0.5
 ;     00 is ×0
         db WATER,FIRE,20
	 db FIRE,GRASS,20
         ...
        db ICE,DRAGON,20
	db DRAGON,DRAGON,20
+       db FIGHTING,DARK,20
+       db PSYCHIC,DARK,00
+       db BUG,DARK,20
+       db GHOST,DARK,05
+       db DARK,FIGHTING,05
+       db DARK,PSYCHIC,20
+       db DARK,GHOST,20
+       db DARK,DARK,05
+       db DARK,FAIRY,05
+       db NORMAL,STEEL,05
+       db FIRE,STEEL,05
+       db GRASS,STEEL,05
+       db ICE,STEEL,05
+       db FIGHTING,STEEL,20
+       db POISON,STEEL,00
+       db GROUND,STEEL,20
+       db FLYING,STEEL,05
+       db PSYCHIC,STEEL,05
+       db BUG,STEEL,05
+       db ROCK,STEEL,05
+       db DRAGON,STEEL,05
+       db STEEL,FIRE,05
+       db STEEL,WATER,05
+       db STEEL,ELECTRIC,05
+       db STEEL,ICE,20
+       db STEEL,ROCK,20
+       db STEEL,STEEL,05
+       db STEEL,FAIRY,20
+       db FIGHTING,FAIRY,05
+       db POISON,FAIRY,20
+       db BUG,FAIRY,05
+       db DRAGON,FAIRY,00
+       db FAIRY,FIRE,05
+       db FAIRY,FIGHTING,20
+       db FAIRY,POISON,05
+       db FAIRY,DRAGON,20
+       db FAIRY,DARK,20
+       db FAIRY,STEEL,05
        db $ff
```
## 4. Update Pokemon Types
Technically, no Gen I Pokemon in their base form had the Dark type retrofitted onto them. 
So, as an example, we'll show some that gained STEEL & FAIRY Types later on.
Edit the following in [data/baseStats/](../blob/master/data/baseStats/):
- [clefairy.asm](../blob/master/data/baseStats/clefairy.asm):
```diff
 db DEX_CLEFAIRY
 ...
 db 60 ; base special
+db FAIRY ; species type 1
+db FAIRY ; species type 2 
-db NORMAL ; species type 1
-db NORMAL ; species type 2
 ...
```
- [clefable.asm](../blob/master/data/baseStats/clefable.asm):
```diff
 db DEX_CLEFABLE
 ...
 db 85 ; base special
+db FAIRY ; species type 1
+db FAIRY ; species type 2 
-db NORMAL ; species type 1
-db NORMAL ; species type 2
 ...
```
- [jigglypuff.asm](../blob/master/data/baseStats/jigglypuff.asm):
```diff
 db DEX_JIGGLYPUFF
 ...
 db 25 ; base special
 db NORMAL ; species type 1
+db FAIRY  ; species type 2 
-db NORMAL ; species type 2
 ...
```
- [wigglytuff.asm](../blob/master/data/baseStats/wigglytuff.asm):
```diff
 db DEX_WIGGLYTUFF
 ...
 db 50 ; base special
 db NORMAL ; species type 1
+db FAIRY  ; species type 2 
-db NORMAL ; species type 2
 ...
```
- [mrmime.asm](../blob/master/data/baseStats/mrmime.asm):
```diff
 db DEX_MR_MIME
 ...
 db 100 ; base special
 db PSYCHIC ; species type 1
+db FAIRY   ; species type 2 
-db PSYCHIC ; species type 2
 ...
```
- [magnemite.asm](../blob/master/data/baseStats/magnemite.asm):
```diff
 db DEX_MAGNEMITE
 ...
 db 95 ; base special
 db ELECTRIC ; species type 1
+db STEEL    ; species type 2 
-db ELECTRIC ; species type 2
 ...
```
- [magneton.asm](../blob/master/data/baseStats/magneton.asm):
```diff
 db DEX_MAGNETON
 ...
 db 120 ; base special
 db ELECTRIC ; species type 1
+db STEEL    ; species type 2 
-db ELECTRIC ; species type 2
 ...
```

## 5. Update the move types
Luckily, one move in Gen I did get retrofitted to be Dark type in Gen II onwards. 
Let's change the moves KARATE_CHOP, GUST, and BITE. 
So, edit the type column in [data/moves.asm](../blob/master/data/moves.asm):
```diff
 Moves:
 ; Characteristics of each move.

 move: macro
	 db \1 ; animation (interchangeable with move id)
	 db \2 ; effect
	 db \3 ; power
	 db \4 ; type
	 db \5 percent ; accuracy
	 db \6 ; pp
 endm

	move POUND,        NO_ADDITIONAL_EFFECT,        40, NORMAL,   100, 35
MoveEnd:
+       move KARATE_CHOP,  NO_ADDITIONAL_EFFECT,        50, FIGHTING,   100, 25
-       move KARATE_CHOP,  NO_ADDITIONAL_EFFECT,        50, NORMAL,   100, 25
	move DOUBLESLAP,   TWO_TO_FIVE_ATTACKS_EFFECT,  15, NORMAL,    85, 10
        ...
	move CUT,          NO_ADDITIONAL_EFFECT,        50, NORMAL,    95, 30
+       move GUST,         NO_ADDITIONAL_EFFECT,        40, FLYING,   100, 35
-       move GUST,         NO_ADDITIONAL_EFFECT,        40, NORMAL,   100, 35
	move WING_ATTACK,  NO_ADDITIONAL_EFFECT,        35, FLYING,   100, 35
        ...
	move LEER,         DEFENSE_DOWN1_EFFECT,         0, NORMAL,   100, 30
+       move BITE,         FLINCH_SIDE_EFFECT1,         60, DARK,   100, 25
-       move BITE,         FLINCH_SIDE_EFFECT1,         60, NORMAL,   100, 25
	move GROWL,        ATTACK_DOWN1_EFFECT,          0, NORMAL,   100, 40
        ...
 	move STRUGGLE,     RECOIL_EFFECT,               50, NORMAL,   100, 10
```

As of now, we have added all that is needed for the Dark type to function. 
I'd recommend adding some Dark-type Pokemon and moves in order to truly create a polished Dark type.
For adding the Steel and Fairy types, the same steps are done as above, but instead of what changes you made above, you would make the changes that apply to your type. 