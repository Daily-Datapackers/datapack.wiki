# This page teaches you how you can create new cosmetics with and without custom models and paricles

***

## For Cosmetics that require an entity:
 
In "tick.mcfunction" add
```mcfunction
execute as @e[type=armor_stand,scores={c.equipped_cosmetic=<cosmetic_id>}] at @s run function cosmetic:<cosmetic_name>/main
```

Make a new folder and give it the name of your cosmetic
In that folder add:
  `unequip.mcfunction`,
 
  `equip.mcfunction`,
 
  `main.mcfunction`,
 
  `add_custom_model.mcfunction`
 
In "unequip.mcfunction" put:
```mcfunction
tellraw @s {"text":"Succesfully unequipped cosmetic \"<Cosmetic Name>\"!","color":"green"}
scoreboard players set @s c.equipped_cosmetic 0
execute at @s run kill @e[type=armor_stand,tag=c.cosmeticarmorstand,limit=1,sort=nearest,distance=..0.5]
execute at @s run kill @e[type=area_effect_cloud,tag=c.cosmeticentity,limit=1,sort=nearest,distance=..0.5]

```
     
In "equip.mcfunction" put:
```mcfunction
execute if entity @s[scores={c.equipped_cosmetic=0}] run tellraw @s {"text":"Equipped \"<Cosmetic Name>\" cosmetic!","color":"green"}
execute if entity @s[scores={c.equipped_cosmetic=1..}] run tellraw @s {"text":"Changed cosmetic to \"<Cosmetic Name>\"!","color":"green"}
execute unless entity @s[scores={c.equipped_cosmetic=10001..}] run function cosmetics:summon_ce
scoreboard players set @s c.equipped_cosmetic <cosmetic_id>
```
 
In "main.mcfunction" put:
```mcfunction
function cosmetics:<cosmetic_name>/add_custom_model
```
Aside from that you can put pretty much whatever you want here but keep in mind that all commands in this function are run AS and AT the cosmetic armor stand

In "add_custom_model.mcfunction" put: 
```mcfunction
item replace entity @s armor.head with jigsaw{CustomModelData:1000}
# before you use any number make sure that it isn't used in this file: https://github.com/Daily-Datapackers/resources/blob/main/resourcepack/assets/minecraft/models/item/jigsaw.json
tag @s add c.custom_model
```


***

## For cosmetics that don’t require an entity:

In "particle_cosmetics.mcfunction" add
```mcfunction
execute if @s[tag=c.<c.cosmetic_name>] run function cosmetic:<cosmetic_name>/main
```

Make a new folder and give it the name of your cosmetic
In that folder add:

  `unequip.mcfunction`,
 
  `equip.mcfunction`,
 
  `main.mcfunction`
 
 In "unequip.mcfunction" put:
```mcfunction
tellraw @s {"text":"Succesfully unequipped cosmetic \"<Cosmetic Name>\"!","color":"green"}

scoreboard players set @s c.equipped_cosmetic 0
```

In "equip.mcfunction" put:
```mcfunction
execute if entity @s[scores={c.equipped_cosmetic=0}] run tellraw @s {"text":"Equipped \"<Cosmeetic Name>\" cosmetic!","color":"green"}
execute if entity @s[scores={c.equipped_cosmetic=1..}] run tellraw @s {"text":"Changed cosmetic to \"<Cosmeetic Name>\"!","color":"green"}
scoreboard players set @s c.equipped_cosmetic <cosmetic_id>
execute at @s run kill @e[type=armor_stand,tag=c.cosmeticarmorstand,limit=1,sort=nearest,distance=..0.5]
execute at @s run kill @e[type=area_effect_cloud,tag=c.cosmeticentity,limit=1,sort=nearest,distance=..0.5]
```

Put your particle commands in "main.mcfunction", these will be run AS and AT the player.
If you want your particles to rotate execute them `rotated as @e[type=marker,tag=c.rotator]`!