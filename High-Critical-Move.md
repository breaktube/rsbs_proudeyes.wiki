This tutorial is for how to add new priority moves to the game.  
If you want to have more than 255 moves in your hack, you will need to extend the move index to 2 bytes, which will also not be covered here.  
For this example, we'll be adding moves similar to `QUICK_ATTACK`.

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
- [Give move priority](#4-give-move-priority)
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
    const AQUA_JET     ; a6 ; New move
    const BULLET_PUNCH ; a7 ; New move
    const ICE_SHARD    ; a8 ; New move
    const MACH_PUNCH   ; a9 ; New move
    const SHADOW_SNEAK ; aa ; New move
```

## 2. Give the move a name

Next, we will put the text name that will be displayed.  
Go to [text/move_names.asm](../blob/master/text/move_names.asm), which should have the **MoveNames::** label, and add this:

```diff
    db "SLASH@"
    db "SUBSTITUTE@"
    db "STRUGGLE@"
    db "AQUA JET@"     ; Add this
    db "BULLET PUNCH@" ; Add this
    db "ICE SHARD@"    ; Add this
    db "MACH PUNCH@"   ; Add this
    db "SHADOW SNEAK@" ; Add this
```

`BULLET PUNCH` is 12 characters long.  
As a rule of thumb, try not to exceed 12 characters (e.g. `SELFDESTRUCT` or `SHADOW SNEAK`).  
I may be wrong but I believe 12 is the limit that will fit on screen w/o causing glitches.

## 3. Add move data

Now for the easy part.  
Go to [data/moves.asm](../blob/master/data/moves.asm), which should have the **Moves:** label.  
You will see a set of data dedicated to moves and their attributes.  
Now, as `AQUA JET` is effectively a variation of `QUICK_ATTACK`, let's find QUICK_ATTACK's data and copy that.  
Search for `QUICK_ATTACK`, or just copy this:

```diff
    move QUICK_ATTACK, NO_ADDITIONAL_EFFECT,    40, NORMAL,   100, 30
```
And paste it at the end of the move data, but change each to their correct type, like so:
```diff
    move QUICK_ATTACK, NO_ADDITIONAL_EFFECT,    40, WATER,    100, 30 ; AQUA JET    (Uses QUICK_ATTACK animation)
    move QUICK_ATTACK, NO_ADDITIONAL_EFFECT,    40, STEEL,    100, 30 ; BULLET PUNCH(Uses QUICK_ATTACK animation)
    move QUICK_ATTACK, NO_ADDITIONAL_EFFECT,    40, ICE,      100, 30 ; ICE SHARD   (Uses QUICK_ATTACK animation)
    move QUICK_ATTACK, NO_ADDITIONAL_EFFECT,    40, FIGHTING, 100, 30 ; MACH PUNCH  (Uses QUICK_ATTACK animation)
    move QUICK_ATTACK, NO_ADDITIONAL_EFFECT,    40, GHOST,    100, 30 ; SHADOW SNEAK(Uses QUICK_ATTACK animation)
```

Don't worry about `move QUICK_ATTACK`.  
All this means is that it uses QUICK_ATTACK's animation.  
As I said, moves and animations use the same constants.  
If you don't like this animation, replace `QUICK_ATTACK` with another move constant that is more suitable.  
With that, our move is officially in the game.  
Now we just need to add it to a moveset and put it in action.

## 4. Give move priority

Here is the tricky part...navigate to [engine/battle/core.asm](../blob/a75bb3c8fe8d0b581704d8d0efdbd8885181bc48/engine/battle/core.asm#L98)  
And here you can chose one of the following formulas : 
 
```diff
...
 SpecialEffectsCont:
 ; damaging moves whose effect is executed prior to damage calculation
 	db THRASH_PETAL_DANCE_EFFECT
 	db TRAPPING_EFFECT
	db -1

+IsPriorityMove:
+  ; a - move idx
+  ; returns: flags z if is priority move, nz otherwise
+  cp QUICK_ATTACK
+  ret z
+  cp AQUA_JET
+  ret z
+  cp BULLET_PUNCH
+  ret z
+  cp ICE_SHARD
+  ret z
+  cp MACH_PUNCH
+  ret z
+  cp SHADOW_SNEAK
+  ret

SlidePlayerAndEnemySilhouettesOnScreen:
	call LoadPlayerBackPic
...
```
Second formula that can be used :  

```diff
...
 SpecialEffectsCont:
 ; damaging moves whose effect is executed prior to damage calculation
 	db THRASH_PETAL_DANCE_EFFECT
 	db TRAPPING_EFFECT
	db -1

+IsPriorityMove:
+  ; clobbers b, hl
+  ; a: move idx
+  ; returns: flags c if not found, nc else
+  ld b, a
+  ld hl, .moveArray
+.loop
+  ld a, [hli]
+  and a
+  jr z, .done
+  cp b
+  jr nz, .loop
+  ret
+.done
+  scf
+  ret
+.moveArray:
+  db QUICK_ATTACK
+  db AQUA_JET
+  db BULLET_PUNCH
+  db ICE_SHARD
+  db MACH_PUNCH
+  db SHADOW_SNEAK
+  db 0 ; terminator

SlidePlayerAndEnemySilhouettesOnScreen:
	call LoadPlayerBackPic
...
```

Next, we will navigate here [engine/battle/core.asm](../blob/a75bb3c8fe8d0b581704d8d0efdbd8885181bc48/engine/battle/core.asm#L470) and replace `QUICK_ATTACK` with `IsPriorityMove` : 

```diff
...
 .noLinkBattle
	ld a, [wPlayerSelectedMove]
-	cp QUICK_ATTACK
+	call IsPriorityMove
	jr nz, .playerDidNotUseQuickAttack
	ld a, [wEnemySelectedMove]
-	cp QUICK_ATTACK
+	call IsPriorityMove
	jr z, .compareSpeed  ; if both used Quick Attack
	jp .playerMovesFirst ; if player used Quick Attack and enemy didn't
 .playerDidNotUseQuickAttack
	ld a, [wEnemySelectedMove]
-	cp QUICK_ATTACK
+	call IsPriorityMove
	jr z, .enemyMovesFirst ; if enemy used Quick Attack and player didn't
	ld a, [wPlayerSelectedMove]
	cp COUNTER
	jr nz, .playerDidNotUseCounter
	ld a, [wEnemySelectedMove]
	cp COUNTER
	jr z, .compareSpeed ; if both used Counter
	jr .enemyMovesFirst ; if player used Counter and enemy didn't
...
```


## 5. Add to movesets

There are multiple ways we can implement the move into the game.  
For now, I'm going to show you the most simple and easy methods, so that you can see your move in action right away.  
First, let's set our new move as a starter's first move so we can test it immediately. I am a sucker for Water-type starters, so I'll be using `Squirtle`.  
Go to [data/baseStats/squirtle.asm](../blob/a75bb3c8fe8d0b581704d8d0efdbd8885181bc48/data/baseStats/squirtle.asm#L14) and add the move like so:

```diff
...
 ; attacks known at lvl 0
 db TACKLE
 db TAIL_WHIP
-db 0
+db AQUA_JET
 db 0
...
```

When you start a new game, your `Squirtle` (or whichever inferior starter you chose) will have the new move right away, and it should work sufficiently.  
With that, let's go ahead and add it to `Kabuto`, since it is actually Kabuto's move. Go to [data/evos_moves.asm](../blob/a75bb3c8fe8d0b581704d8d0efdbd8885181bc48/data/evos_moves.asm#L1142), search for **KabutoEvosMoves:**, and add the move like so:

```diff
...
 KabutoEvosMoves:
 ; Evolutions
 	db EV_LEVEL, 40, KABUTOPS
 	db 0
 ; Learnset
 	db 34, ABSORB
+	db 35, AQUA_JET
	db 39, SLASH
	db 44, LEER
	db 49, HYDRO_PUMP
	db 0
...
```

This allows `Kabuto` to learn the move at Level 35. You can modify this as you see fit, but follow two rules:
1. Keep the levels in order. Meaning that if you change `AQUA_JET` to be learnt at Level 9, place it at the top of the list, as 9 comes before the others.
2. Don't put two moves at the same level. It is possible to manipulate your engine to be able to allow for multiple moves at the same level. If you have implemented such a change, disregard this rule. Otherwise, adhere to it.

There you have it! That's the simplest method for adding new moves to your ROM hack. Find me on the pret Discord server if you have any issues or if I've made any mistakes. Everything should be good to go though, and you're free to now add more moves as you see fit.