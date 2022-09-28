# This Pages shows you all the builder tool and how you use them.

## Parkour Block Tools

<img src="https://github.com/Daily-Datapackers/Builder-Tools-Textures/blob/main/assets/minecraft/textures/item/tools/block_selector.png" width="40">`Block Selector` With this tool you can select the blocks, that you want to edit.
- **Multi Selection:** Right-click to select all parkour blocks in a 3 block range.
- **Single Selection:** Shift-right-click to select the nearest parkour block in a 3 block range. (all other selected blocks will be deselected)
- **Deselect:** If there are no parkour blocks in a 3 block radius all selected blocks get deselected.

<br>**Command:** `/loot give @s loot tools:block_selector`

##

<img src="https://github.com/Daily-Datapackers/Builder-Tools-Textures/blob/main/assets/minecraft/textures/item/tools/info_getter.png" width="40">`Info Getter` Only if you single select a block you can read all it's settings<br>
<p><img src="https://i.imgur.com/aEituDW.png" width="400">
<br>If a setting is blank, it either isn't set or hasn't loaded yet. Settings like Home Position only load after activating the block for the first time.

<br>**Command:** `/loot give @s loot tools:info_getter`

##

<img src="https://github.com/Daily-Datapackers/Builder-Tools-Textures/blob/main/assets/minecraft/textures/item/tools/val_selector.png" width="40">`Val Selector` With the val selector you can set the %val score of the settings scoreboard.
- With a right click, it adds your current Rotation[1] to the score.
- By shift-right-clicking, you can set it back to 0.
- If you don't want to use this tool just set the score manually with the command `/scoreboard players set %val settings <number>`

<br>**Command:** `/loot give @s loot tools:val_selector`

##

<img src="https://github.com/Daily-Datapackers/Builder-Tools-Textures/blob/main/assets/minecraft/textures/item/tools/val_setter.png" width="40">`Val Setter` With this tool you can change the different settings of a block.
- Shift-right-clicking changes the settings of the tool.
- right-clicking sets the selected settings to the new value:
    - **Parkour ID Setter:** Sets the parkour id of all selected blocks to %val.
    - **Toggle Active:** Changes the active state of a block and shows it with colored particles.
    - **Timer 2 Setter:** Sets the timer 1 of a block to %val.
    - **Timer 2 Setter:** Sets the timer to %val. (If it's bigger than the timer it will snap back to 1)
    - **Timer 3 Setter:** Sets the misc timer to %val. This timer is not used by every block and has different effects depending on the 
block.
    - **Timer 4 Setter:** Sets the misc timer to %val. This timer is not used by every block and has different effects depending on the

<br>**Command:** `/loot give @s loot tools:val_setter`

##

<img src="https://github.com/Daily-Datapackers/Builder-Tools-Textures/blob/main/assets/minecraft/textures/item/tools/blocktype_changer.png" width="40">`Blocktype Changer` This tool is used to change a parkour blocks main and secondary material (Every block can store a secondary material but not every block uses it). When changing you have to drop the new material on the block and place the blocktype changer on top.
- Using mainhand will change the main material.
- Using offhand will change the secondary material. If you don't drop a new material on the block before placing the blocktype changer it sets the secondary material back to null,

<br>**Command:** `/loot give @s loot tools:blocktype_changer`