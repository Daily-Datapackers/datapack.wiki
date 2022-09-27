# This page shows and explains all the loot tables

***
# Internal usage only

## Main

`rng.json` is used in the rng function to get a random number from a previously selected range.

***

# Special Items

## Tools

<img src="https://github.com/Daily-Datapackers/Builder-Tools-Textures/blob/main/assets/minecraft/textures/item/tools/block_selector.png" width="40">`Block Selector` With this tool you can select the blocks, that you want to edit.
- **Multi Selection:** Right-click to select all parkour blocks in a 3 block range.
- **Single Selection:** Shift-right-click to select the nearest parkour block in a 3 block range. (all other selected blocks will be deselected)
- **Deselect:** If there are no parkour blocks in a 3 block radius all selected blocks get deselected.

<br>**Command:** `/loot give @s loot tools:block_selector`

##

<img src="https://github.com/Daily-Datapackers/Builder-Tools-Textures/blob/main/assets/minecraft/textures/item/tools/info_getter.png" width="40">`Info Getter` Only if you single select a block you can read all it's settings<br>
<p><img src="https://i.imgur.com/aEituDW.png" width="400">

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
- right-clicking changes the selected settings:
    - **Parkour ID Setter:** Sets the parkour id of all selected blocks to %val.
    - **Toggle Active:** Changes the active state of a block and shows it with colored particles.
    - **Timer Setter:** Sets the timer duration of a block to %val. (If the timer is 0 it won't count and the block has to be triggerd with a trigger block)
    - **Timer Start Setter:** Sets the timer to %val. (If it's bigger than the timer it will snap back to 1)
    - **Misc Timer Setter:** Sets the misc timer to %val. This timer is not used by every block and has different effects depending on the block.

<br>**Command:** `/loot give @s loot tools:val_setter`

##

<img src="https://github.com/Daily-Datapackers/Builder-Tools-Textures/blob/main/assets/minecraft/textures/item/tools/blocktype_changer.png" width="40">`Blocktype Changer` This tool is used to change a parkour blocks main and secondary material (Every block can store a secondary material but not every block uses it). When changing you have to throw the new material on the block and place the blocktype changer on top.
- Using mainhand will change the main material.
- Using offhand will change the secondary material.

<br>**Command:** `/loot give @s loot tools:blocktype_changer`

## Minigames

<img src="https://github.com/Daily-Datapackers/Builder-Tools-Textures/blob/main/assets/minecraft/textures/item/blocks/toggle_block.png" width="40">`Toggle Block` This block switches between two states, solid and ghost.

<br>**Settings:**
- Parkour ID: The number of the parkour this block is used in.
- Main Block Material: The material of the placed block.
- Secondary Block Material: Not used.
- Activation state: If 0 not active. If 1 active.
- Timer: Time between changing states. If 0 timer won't count and the block has to activate with a trigger block.
- Timer Start: How much time already passed on the timer. (If it's bigger than the timer it will snap back to 1)
- Toggle State: If 0 state is solid. If 1 state is ghost.
 
<br>**Command:** `/loot give @s loot minigames:parkour_blocks/toggle_block`

##

<img src="https://github.com/Daily-Datapackers/Builder-Tools-Textures/blob/main/assets/minecraft/textures/item/blocks/snake_block.png" width="40">`Snake Block` This block, when triggered, will follow a path of light[level=0] blocks and will return to its start position when it can't find any. You can make loops but the end position cannot be the start position and the length cannot be longer than the path (for now).

<br>**Settings:**
- Parkour ID: The number of the parkour this block is used in.
- Main Block Material: The material of the placed blocks.
- Secondary Block Material: The material of the placed blocks. (If you add a secondary material it will switch every block between main and secondary material)
- Activation state: If 0 not active. If 1 active.
- Timer: Time between placing blocks.
- Timer Start: How much time already passed on the timer. (If it's bigger than the timer it will snap back to 1)
- Misc Timer: Length of the "snake". (If not set or set below 1, it will snap b to 1)
- Toggle State: If set to 1 it will start following the path. If set to 0 mid-path it will stop and continue from where it stopped when set to 1 again.

<br>**Command:** `/loot give @s loot minigames:parkour_blocks/snake_block`
