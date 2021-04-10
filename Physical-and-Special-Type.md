Pokemon attack/damage types are split between Physical (Attack Stat) and Special (Special Stat).  
We can find this information here [constants/type_constants.asm](../blob/master/constants/type_constants.asm) 

```diff
; Elemental types
NORMAL   EQU $00
FIGHTING EQU $01
FLYING   EQU $02
POISON   EQU $03
GROUND   EQU $04
ROCK     EQU $05
BIRD     EQU $06
BUG      EQU $07
GHOST    EQU $08
FIRE     EQU $14
WATER    EQU $15
GRASS    EQU $16
ELECTRIC EQU $17
PSYCHIC  EQU $18
ICE      EQU $19
DRAGON   EQU $1A
```