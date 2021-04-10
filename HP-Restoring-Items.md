Lets start by visiting to line 1074  [engine/items/items.asm](../blob/a75bb3c8fe8d0b581704d8d0efdbd8885181bc48/engine/items/items.asm#L1074)

```diff
.notUsingSoftboiled2
	ld a, [wcf91]
	cp SODA_POP
	ld b, 60 ; Soda Pop heal amount
	jr z, .addHealAmount
	ld b, 80 ; Lemonade heal amount
	jr nc, .addHealAmount
	cp FRESH_WATER
	ld b, 50 ; Fresh Water heal amount
	jr z, .addHealAmount
	cp SUPER_POTION
	ld b, 200 ; Hyper Potion heal amount
	jr c, .addHealAmount
	ld b, 50 ; Super Potion heal amount
	jr z, .addHealAmount
	ld b, 20 ; Potion heal amount
```
Above displays how many health-points(HP) each item recovers.  
Now let's try to change the values : 

We want to change SODA_POP from healing 60HP to healing 80HP;

We want to change LEMONADE from healing 80HP to healing 120HP;

We want to change FRESH_WATER from healing 50HP to healing 40HP;

We want to change HYPER_POTION from healing 200HP to healing 180HP;

We want to change SUPER_POTION from healing 50HP to healing 60HP;

```diff
.notUsingSoftboiled2
	ld a, [wcf91]
	cp SODA_POP
+       ld b, 80 ; Soda Pop heal amount
-       ld b, 60 ; Soda Pop heal amount
	jr z, .addHealAmount
+       ld b, 120 ; Lemonade heal amount
-       ld b, 80  ; Lemonade heal amount
	jr nc, .addHealAmount
	cp FRESH_WATER
+       ld b, 40 ; Fresh Water heal amount
-       ld b, 50 ; Fresh Water heal amount
	jr z, .addHealAmount
	cp SUPER_POTION
+       ld b, 180 ; Hyper Potion heal amount
-       ld b, 200 ; Hyper Potion heal amount
	jr c, .addHealAmount
+       ld b, 60 ; Super Potion heal amount
-       ld b, 50 ; Super Potion heal amount
	jr z, .addHealAmount
	ld b, 20 ; Potion heal amount
```