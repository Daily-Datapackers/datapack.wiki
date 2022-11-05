<img src="https://github.com/Daily-Datapackers/wiki_resources/blob/main/datapack/trigger_block.png" width="60">`Trigger Block` Used to trigger blocks which don’t have a timer set

<br>**Settings:**
- **Parkour ID:**
- **Activation state:** 0 = inactive, 1 = active
- **Toggle State:** 0 = can trigger other blocks, 1 = can't trigger other blocks
- **Timer 1:** Time that already passed since toggled back
- **Timer 2:** Time till it toggles back after activating. (If its 0, it won't toggle back)
- **Timer 3:** Time that already passed till reactivating the trigger block.
- **Timer 4:** Time till you can use this trigger again. (If its 0, it will be single use only, but can be used again the next time the map is activated)

<br>**Command:** `/loot give @s loot minigames:parkour_blocks/trigger_block`

##

<img src="https://github.com/Daily-Datapackers/wiki_resources/blob/main/datapack/toggle_block.png" width="60">`Toggle Block` This block switches between two states, solid and ghost.

<br>**Settings:**
- **Parkour ID:** The number of the parkour this block is part of.
- **Main Block Material:** The material of the placed block.
- **Secondary Block Material:** Not used.
- **Activation state:** If 0 not active. If 1 is active.
- **Toggle State:** If 0 state is solid. If 1 state is ghost.
- **Timer 1:** How much time already passed on the timer. (If set bigger than timer2, it will be set equal to timer 2)
- **Timer 2:** Time between changing states. If 0 timer won't count and the block has to activate with a trigger block.
 
<br>**Command:** `/loot give @s loot minigames:parkour_blocks/toggle_block`

##

<img src="https://github.com/Daily-Datapackers/wiki_resources/blob/main/datapack/snake_block.png" width="60">`Snake Block` This block, when triggered, will follow a path of light[level=0] blocks and will return to its start position when it can't find any. You can make loops but the end position cannot be the start position and the length cannot be longer than the path (for now).

<br>**Settings:**
- **Parkour ID:** The number of the parkour this block is part of.
- **Main Block Material:** The material of the placed blocks.
- **Secondary Block Material:** The material of the placed blocks. (If you add a secondary material it will switch every block between main and secondary material)
- **Activation state:** If 0 not active. If 1 is active.
- **Toggle State:** If set to 1 it will start following the path. If set to 0 mid-path it will stop and continue from where it stopped when set to 1 again.
- **Timer 1:** How much time already passed on the timer. (If set bigger than timer2, it will be set equal to timer 2)
- **Timer 2:** Time between placing blocks. 
- **Timer 3:** Length of the "snake". (If not set or set below 1, it will snap to 1)

<br>**Command:** `/loot give @s loot minigames:parkour_blocks/snake_block`

##

<img src="https://github.com/Daily-Datapackers/wiki_resources/blob/main/datapack/fan_block.png" width="60">`Fan Block` **[UNDER DEVELOPMENT AGAIN]** This Block will fling you up in the air if you stand on it.

<br>**Settings:**
- **Parkour ID:** The number of the parkour this block is part of.
- **Activation state:** If 0 not active. If 1 is active.
- **Timer 4:** How high this block will give you the levitation effect. (Levitation throws you a bit higher, because of momentum)

<br>**Command:** `/loot give @s loot minigames:parkour_blocks/fan_block`

##

<img src="https://github.com/Daily-Datapackers/wiki_resources/blob/main/datapack/teleport_block.png" width="60">`Teleport Block` This block will teleport you to a linked teleport block and back.

<br>**Settings:**
- **Parkour ID:** The number of the parkour this block is part of.
- **Activation state:** If 0 not active. If 1 is active.
- **Timer 4:** This decides if it is a single(0), or multi(1) use teleporter.

<br>**Command:** `/loot give @s loot minigames:parkour_blocks/teleport_block`

##

<img src="https://github.com/Daily-Datapackers/wiki_resources/blob/main/datapack/death_block.png" width="60">`Death Block` The death block will kill any player that steps on it.

<br>**Settings:**
- **Activation state:** If 0 not active. If 1 is active.

<br>**Command:** `/loot give @s loot minigames:parkour_blocks/death_block`


##

<img src="https://github.com/Daily-Datapackers/wiki_resources/blob/main/datapack/ceiling_block_sticky.png" width="60"> <img src="https://github.com/Daily-Datapackers/wiki_resources/blob/main/datapack/ceiling_block_release.png" width="60">`Ceiling Block` The ceiling block has two parts. One that sticks you to the ceiling(honey) and one that washes the honey off an let's you down again(water). While stuck to the ceiling you get a custom block on your head, that looks like honey.  

<br>**Settings:**
- **Activation state:** If 0 not active. If 1 is active.

<br>**Command:** `/loot give @s loot minigames:parkour_blocks/ceiling_block_sticky`
<br>**Command:** `/loot give @s loot minigames:parkour_blocks/ceiling_block_release`

