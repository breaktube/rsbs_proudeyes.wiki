This tutorial is for how to add new priority moves to the game.  
If you want to have more than 255 moves in your hack, you will need to extend the move index to 2 bytes, which will also not be covered here.  
For this example, we'll be adding moves similar to `KARATE_CHOP`, `RAZOR_LEAF`, `CRABHAMMER`, and `SLASH`.

**DISCLAIMER:** Always backup your disassembly before editing anything.  
I, or anyone in the community, is not responsible for anything going awry.  
Always take care and be sure to report any issues or ask any questions if you are unsure.  
**ALSO:** This guide assumes you are using the latest build of redstarbluestar.  
Older versions may have Labels and/or data in other files or folders.  
When in doubt, search through your disassembly or ask for help.

## Contents
- [Define a move constant](#1-define-a-move-constant)
- [Give the move a name](#2-give-the-move-a-name)
- [Add move data](#3-add-move-data)
- [Give move high critical](#4-give-move-high-critical)
- [Add to movesets](#5-add-to-movesets)

## 1. Define a move constant

The first thing we will do is establish a constant value for our new move.  
Before doing that, we need to understand something:  
**MOVES use the same series of constants as their ANIMATIONS.**  
This is important to know for a couple of reasons.  
Now, before we do anything, let's make an adjustment to our constants.

Go to [constants/move_constants.asm](../blob/master/constants/move_constants.asm) and change this:

```diff
    const SLASH        ; a3
    const SUBSTITUTE   ; a4

NUM_ATTACKS EQU const_value + -1

    const STRUGGLE

    ; Moves do double duty as animation identifiers.

    const SHOWPIC_ANIM
```
to this:

```diff
    const SLASH        ; a3
    const SUBSTITUTE   ; a4
    const STRUGGLE     ; a5 ; < Move this here

NUM_ATTACKS EQU const_value ; Now implement this here
const_value = STRUGGLE + 1  ; remaining animations constants start after STRUGGLE, like before

    ; Moves do double duty as animation identifiers.

    const SHOWPIC_ANIM
```

This allows all following constants such as `SHOWPIC_ANIM` to retain their value, while allowing us to add more moves.  
Bear in mind that `STRUGGLE` needs to remain at its current index, so all new moves **SHOULD** follow `STRUGGLE`.  
You CAN put new moves before `STRUGGLE`, providing you remove an existing move to offset what you add. With that out of the way, add this:

```diff
    const SLASH        ; a3
    const SUBSTITUTE   ; a4
    const STRUGGLE     ; a5
    const POISON_TAIL  ; a6 ; New move
    const AIR_CUTTER   ; a7 ; New move
    const NIGHT_SLASH  ; a8 ; New move
    const SHADOW_CLAW  ; a9 ; New move
    const PSYCHO_CUT   ; aa ; New move
    const DRILL_RUN    ; ab ; New move
    const STONE_EDGE   ; ac ; New move
    const CROSS_CHOP   ; ad ; New move
    const LEAF_BLADE   ; ae ; New move
    const BLAZE_KICK   ; af ; New move
```

## 2. Give the move a name

Next, we will put the text name that will be displayed.  
Go to [text/move_names.asm](../blob/master/text/move_names.asm), which should have the **MoveNames::** label, and add this:

```diff
    db "SLASH@"
    db "SUBSTITUTE@"
    db "STRUGGLE@"
    db "POISON TAIL@" ; Add this
    db "AIR CUTTER@"  ; Add this
    db "NIGHT SLASH@" ; Add this
    db "SHADOW CLAW@" ; Add this
    db "PSYCHO CUT@"  ; Add this
    db "DRILL RUN@"   ; Add this
    db "STONE EDGE@"  ; Add this
    db "CROSS CHOP@"  ; Add this
    db "LEAF BLADE@"  ; Add this
    db "BLAZE KICK@"  ; Add this
```

`POISON TAIL` is 11 characters long.  
As a rule of thumb, try not to exceed 12 characters (e.g. `SELFDESTRUCT`).  
I may be wrong but I believe 12 is the limit that will fit on screen w/o causing glitches.

## 3. Add move data

Now for the easy part.  
Go to [data/moves.asm](../blob/master/data/moves.asm), which should have the **Moves:** label.  
You will see a set of data dedicated to moves and their attributes.  
Now, as `AIR CUTTER` is effectively a variation of `RAZOR_LEAF`, let's find RAZOR_LEAF's data and copy that.  
Search for `RAZOR_LEAF`, or just copy this:

```diff
    move RAZOR_LEAF,   NO_ADDITIONAL_EFFECT,    55, GRASS,     95, 25
```
And paste it at the end of the move data, but change each to their correct type, like so:
```diff
    move RAZOR_LEAF,   NO_ADDITIONAL_EFFECT,    55, FLYING,    95, 25 ; AIR CUTTER  (Uses RAZOR_LEAF animation)
    move RAZOR_LEAF,   NO_ADDITIONAL_EFFECT,    55, POISON,    95, 25 ; POISON TAIL (Uses RAZOR_LEAF animation)
```

Don't worry about `move RAZOR_LEAF`.  
All this means is that it uses RAZOR_LEAF's animation.  
As I said, moves and animations use the same constants.  
If you don't like this animation, replace `RAZOR_LEAF` with another move constant that is more suitable.  



Now, as `SHADOW CLAW` is effectively a variation of `SLASH`, let's find SLASH's data and copy that.  
Search for `SLASH`, or just copy this:

```diff
    move SLASH,        NO_ADDITIONAL_EFFECT,    70, NORMAL,   100, 20
```
And paste it at the end of the move data, but change each to their correct type, like so:
```diff
    move SLASH,        NO_ADDITIONAL_EFFECT,    70, GHOST,    100, 20 ; SHADOW CLAW  (Uses SLASH animation)
    move SLASH,        NO_ADDITIONAL_EFFECT,    70, PSYCHIC,  100, 20 ; PSYCHO CUT   (Uses SLASH animation)
    move SLASH,        NO_ADDITIONAL_EFFECT,    70, DARK,     100, 20 ; NIGHT SLASH  (Uses SLASH animation)
```

Don't worry about `move SLASH`.  
All this means is that it uses SLASH's animation.  
As I said, moves and animations use the same constants.  
If you don't like this animation, replace `SLASH` with another move constant that is more suitable.  




Now, as `LEAF BLADE` is effectively a variation of `CRABHAMMER`, let's find CRABHAMMER's data and copy that.  
Search for `CRABHAMMER`, or just copy this:

```diff
    move CRABHAMMER,   NO_ADDITIONAL_EFFECT,    90, WATER,     85, 10
```
And paste it at the end of the move data, but change each to their correct type, like so:
```diff
    move CRABHAMMER,   NO_ADDITIONAL_EFFECT,    90, GRASS,     85, 10 ; LEAF BLADE  (Uses CRABHAMMER animation)
    move CRABHAMMER,   NO_ADDITIONAL_EFFECT,    90, GROUND,    85, 10 ; DRILL RUN   (Uses CRABHAMMER animation)
    move CRABHAMMER,   NO_ADDITIONAL_EFFECT,    90, ROCK,      85, 10 ; STONE EDGE  (Uses CRABHAMMER animation)
    move CRABHAMMER,   NO_ADDITIONAL_EFFECT,    90, FIGHTING,  85, 10 ; CROSS CHOP  (Uses CRABHAMMER animation)
    move CRABHAMMER,   NO_ADDITIONAL_EFFECT,    90, FIRE,      85, 10 ; BLAZE KICK  (Uses CRABHAMMER animation)
```

Don't worry about `move CRABHAMMER`.  
All this means is that it uses CRABHAMMER's animation.  
As I said, moves and animations use the same constants.  
If you don't like this animation, replace `CRABHAMMER` with another move constant that is more suitable.  

With that, our moves are officially in the game.  
Now we just need to add it to a moveset and put it in action.

## 4. Give move high critical

Here is the tricky part...navigate to [engine/battle/core.asm](../blob/a75bb3c8fe8d0b581704d8d0efdbd8885181bc48/engine/battle/core.asm#L4822)  :
 
```diff
...
; high critical hit moves
HighCriticalMoves:
	db KARATE_CHOP
	db RAZOR_LEAF
	db CRABHAMMER
	db SLASH
	db $FF
...
```

We can find all of the moves that have a higher critical hit chance. 
Now, lets add our new higher critical hit moves to this list  :

```diff
...
; high critical hit moves
 HighCriticalMoves:
 	db KARATE_CHOP
	db RAZOR_LEAF
	db CRABHAMMER
	db SLASH
+	db POISON_TAIL
+	db AIR_CUTTER
+	db NIGHT_SLASH
+	db SHADOW_CLAW
+	db PSYCHO_CUT
+	db DRILL_RUN
+	db STONE_EDGE
+	db CROSS_CHOP
+	db LEAF_BLADE
+	db BLAZE_KICK
	db $FF
...
```

There are also unused high critical hit data located here  [engine/battle/core.asm](../blob/a75bb3c8fe8d0b581704d8d0efdbd8885181bc48/engine/battle/core.asm#L4747)  

```diff
...
UnusedHighCriticalMoves:
	db KARATE_CHOP
	db RAZOR_LEAF
	db CRABHAMMER
	db SLASH
	db $FF
...
```

## 5. Add to movesets

There are multiple ways we can implement the move into the game.  
For now, I'm going to show you the most simple and easy methods, so that you can see your move in action right away.  
First, let's set our new move as a common PKMN's first move so we can test it immediately. I am a sucker for Flying-type PKMN, so I'll be using `PIDGEY`.  
Go to [data/baseStats/pidgey.asm](../blob/a75bb3c8fe8d0b581704d8d0efdbd8885181bc48/data/baseStats/pidgey.asm#L14) and add the move like so:

```diff
...
 ; attacks known at lvl 0
 db GUST
-db 0
+db AIR_CUTTER
 db 0
 db 0
...
```

When you play the game, `PIDGEY` will have the new move right away, and it should work sufficiently.  
With that, let's go ahead and add it to `ZUBAT`, since it is actually ZUBAT's move. Go to [data/evos_moves.asm](../blob/a75bb3c8fe8d0b581704d8d0efdbd8885181bc48/data/evos_moves.asm#L1332), search for **ZubatEvosMoves:**, and add the move like so:

```diff
...
 ZubatEvosMoves:
 ; Evolutions
	db EV_LEVEL, 22, GOLBAT
	db 0
 ; Learnset
	db 10, SUPERSONIC
	db 15, BITE
	db 21, CONFUSE_RAY
	db 28, WING_ATTACK
+	db 31, AIR_CUTTER
	db 36, HAZE
	db 0
...
```

This allows `ZUBAT` to learn the move at Level 31. You can modify this as you see fit, but follow two rules:
1. Keep the levels in order. Meaning that if you change `AIR_CUTTER` to be learnt at Level 9, place it at the top of the list, as 9 comes before the others.
2. Don't put two moves at the same level. It is possible to manipulate your engine to be able to allow for multiple moves at the same level. If you have implemented such a change, disregard this rule. Otherwise, adhere to it.

There you have it! That's the simplest method for adding new moves to your ROM hack. Find me on the pret Discord server if you have any issues or if I've made any mistakes. Everything should be good to go though, and you're free to now add more moves as you see fit.