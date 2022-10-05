# This Pages shows you all the builder tool and how you use them.

## Parkour Block Tools

<img src="https://github.com/Daily-Datapackers/wiki_resources/blob/main/datapack/block_selector.png" width="60">`Block Selector` With this tool you can select the blocks, that you want to edit.
- **Multi Selection:** Right-click to select all parkour blocks in a 3 block range.
- **Single Selection:** Shift-right-click to select the nearest parkour block in a 3 block range. (all other selected blocks will be deselected)
- **Deselect:** If there are no parkour blocks in a 3 block radius all selected blocks get deselected.

<br>**Command:** `/loot give @s loot tools:block_selector`

##

<img src="https://github.com/Daily-Datapackers/wiki_resources/blob/main/datapack/info_getter.png" width="60">`Info Getter` Only if you single select a block you can read all it's settings<br>
<p><img src="https://github.com/Daily-Datapackers/wiki_resources/blob/main/datapack/info_getter_example_image.png" width="400">
<br>If a setting is blank, it either isn't set or hasn't loaded yet. Settings like Home Position only load after activating the block for the first time.

<br>**Command:** `/loot give @s loot tools:info_getter`

##

<img src="https://github.com/Daily-Datapackers/wiki_resources/blob/main/datapack/val_selector.png" width="60">`Val Selector` With the val selector you can set the %val score of the settings scoreboard.
- With a right click, it adds your current Rotation[1] to the score.
- By shift-right-clicking, you can set it back to 0.
- If you don't want to use this tool just set the score manually with the command `/scoreboard players set %val settings <number>`

<br>**Command:** `/loot give @s loot tools:val_selector`

##

<img src="https://github.com/Daily-Datapackers/wiki_resources/blob/main/datapack/val_setter.png" width="60">`Val Setter` With this tool you can change the different settings of a block.
- Shift-right-clicking changes the settings of the tool.
- right-clicking sets the selected settings to the new value:
    - **Parkour ID Setter:** Sets the parkour id of all selected blocks to %val.
    - **Toggle Active:** Changes the active state of a block and shows it with colored particles.
    - **Timer 1 Setter:** Sets timer 1 to %val.
    - **Timer 2 Setter:** Sets timer 2 to %val.
    - **Timer 3 Setter:** Sets timer 3 to %val. Not used by every block and has different effects depending on the block.
    - **Timer 4 Setter:** Sets timer 4 to %val. Not used by every block and has different effects depending on the block.

<br>**Command:** `/loot give @s loot tools:val_setter`

##

<img src="https://github.com/Daily-Datapackers/wiki_resources/blob/main/datapack/blocktype_changer.png" width="60">`Blocktype Changer` This tool is used to change a parkour blocks main and secondary material (Every block can store a secondary material but not every block uses it). When changing you have to drop the new material on the block and place the blocktype changer on top.
- Using mainhand will change the main material.
- Using offhand will change the secondary material. If you don't drop a new material on the block before placing the blocktype changer it sets the secondary material back to null,

<br>**Command:** `/loot give @s loot tools:blocktype_changer`

##

<img src="https://github.com/Daily-Datapackers/wiki_resources/blob/main/datapack/linking_tool.png" width="60">`Linking Tool` You use this tool to link a special parkour block to trigger blocks or link two teleport blocks. You have to select all the trigger blocks you want to use and then stand on the block that you want to connect to the trigger blocks, or single select a teleport block and stand on the teleport block you want to link. With a right-click, the parkour block sends some particles in the air and all selected trigger/teleport blocks will suck the particles in.

<br>**Command:** `/loot give @s loot tools:linking_tool`

## Dont Stop Running Tools

**Checkpoints**<br>
<img src="https://github.com/Daily-Datapackers/wiki_resources/blob/main/datapack/checkpoint.png" width="60">`Checkpoint` When you step on it, it will get you spawnpoint.
To configure checkpoint respawn rotation, check `Checkpoint Setter`

<br>**Command:** 
```mcfunction
loot give @s loot tools:checkpoint
```
_**[I'll update checkpoints, in this state, they are kinda buggy!]**_

<img src="https://github.com/Daily-Datapackers/wiki_resources/blob/main/datapack/checkpoint_setter.png" width="60">`Checkpoint Setter` You can set a rotation, that the player will respawn. To use it, stand on the pressureplate, and be positioned like you want the player to be when respawned. **You need to be STANDING on the checkpoint**

<br>**Command:** 
```mcfunction
loot give @s loot tools:checkpoint_setter
```