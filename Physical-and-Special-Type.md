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

From the range $00 to $13  
The attack type will be calculated at Physical.  
From the range $14 to $1A  
The attack type will be calculated at Special.  
Lets make FIRE and DRAGON type Physical  
While making GHOST type Special. 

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
-GHOST    EQU $08
+FIRE     EQU $08
+DRAGON   EQU $09
-FIRE     EQU $14
+GHOST    EQU $14
 WATER    EQU $15
 GRASS    EQU $16
 ELECTRIC EQU $17
 PSYCHIC  EQU $18
 ICE      EQU $19
-DRAGON   EQU $1A
```

Now lets add DARK and STEEL type as Physical 
And also add FAIRY type as Special. 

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
 FIRE     EQU $08
 DRAGON   EQU $09
+DARK     EQU $0A
+STEEK    EQU $0B
 GHOST    EQU $14
 WATER    EQU $15
 GRASS    EQU $16
 ELECTRIC EQU $17
 PSYCHIC  EQU $18
 ICE      EQU $19
+FAIRY    EQU $1A
```