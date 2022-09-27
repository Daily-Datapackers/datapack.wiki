# This page shows and explains all scoreboards

If you create a new one please write an explanation for it in this list.

## Free to use Scoreboards (as long as it makes sense)

`temp` is a temporary storage for scores. Temporary means that the scores will be used in the same function or tick at least. If you need to store the score longer than that you should use another unique scoreboard.

##

`settings` is to set the settings of some things. Currently only used by %val to select a number that gets transferred to the blocksettings of parkour blocks.

##

`minigames.timer<number>` is a timer for all minigames stuff. If you need a timer more just add one in "minigames:load.mcfunction". Please keep the timer name format the same: the word timer with the next higher number directly attached.

##

`c.id` is the id of a cosmetic entity (aec, ridden by armor stand). The ce automatically gets the same id assigned to it, as the player that spawns it.

##

`c.cosmetics` can be used for everything that has to do with cosmetics and can use `fake players`, currently only used by `%rotation`.

***

## Scoreboards that shouldn't be touched unless you know what you are doing

`player.id` is the id of the player, players get a unique id assigned as soon as they join the world! This scoreboard is **read-only**.

##

`hub.rejoin` is used to reactivate a player's cosmetics when rejoining.

##

`c.equipped_cosmetic` stores the id of the cosmetic the player is currently using.

##

`whack_a_frog.id` is used in the "Whack a Frog" minigame to select the frogs to play their animation.

##

`parkour.id` is the id of parkours that used at least 1 special parkour block. It is used to target and activate/deactivate all the blocks in a parkour.

##

`parkour.block_id` is the id of a special parkour block. It's used to target them with other special blocks like trigger blocks or with command blocks. 

##

`parkour.active` if 0 the special block is deactivated. Only if 1 it activates its timer or if the timer is 0 is triggerable.

##

`parkour.toggle` is mostly used to trigger a special blocks actions(snake block starts moving) or determine it's state(0 toggle block visible, 1 toggle block invisible).