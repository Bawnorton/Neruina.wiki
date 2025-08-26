## Neruina
Neruina is a mod which prevents most ticking exceptions from occurring and stops them from locking you out of your world.

### TL;DR
Something broke, Neruina prevent that thing from crashing and bricking your game. The cause should be addressed by opening your log and sharing the crash with the mod author, or if you're using a modpack, share it with the modpack creator.

### Where did the actions go? (2.x -> 3.x)
<details>
<summary>Expand</summary>

TL;DR
You need to be OP to receive them, run `/neruina show_suspended` to view them again.

If you used Neruina 2.x the actions were sent to all players regardless of whether they could perform the actions or not, leading to unrecognized command errors, in 3.x only those who have permission to run the actions will see the actions, so raise your permission level to the minimum specified in the config, default 2, and you'll receive them. Run `/neruina show_suspended` to get previously suspended entries re-sent in chat as a list, clicking on the each entry will produce the actions for that entry.

</details>

### What is a "Ticking Exception"?

First, let's start with what it means for something to "tick". 

In games such as Minecraft, the game state is calculated many times a second, when the calculation starts it is the beginning of a tick, at the end of the calculation the end of the tick is reached and then the next one starts. 
In Minecraft, the game tries to do this calculation 20 times a second (ticks per second aka TPS), thus, the game runs at 20TPS in ideal circumstances, if this calculation takes too long, the TPS will drop as it takes longer to do the necessary calculations done in a tick.

In Minecraft, ticks calculate entity state updates (movement, damage, ai, etc..), block entity updates (like furnace cooking or daylight sensor checking for light), items in the inventory (such as compasses which need to point to the player's spawn) and more. 

If something goes wrong during this process, an exception (Java's name for error) is thrown and the game crashes. Understandably this is annoying, but the more annoying part is that when you try to re-enter the world the exception is thrown again and you crash again. This is because ticks start immediately when the game loads and whenever an entity, block or item loads, it starts ticking too, this type of exception is known as a "Ticking Exception".

The traditional method for resolving ticking exceptions is to prevent the ticking thing from loading. 
- If it is an entity, this can be done by killing the entity as quickly as possible via `/kill @e[type=namespace:entity_id]` while the world is loading. 
- If it is a block, you can edit region files to remove the chunk that contains the block.
- If it is an item, you can edit inventory files to remove the item or clear the player's inventory.

Unfortunately, a side effect of this is deleting more than what is causing the problem, thus, typically progress is lost.

#### Neo/Forge Settings

Neo/Forge provides two options in their `forge-server.toml` config called `removeErroringEntities` (ticking entities) and `removeErroringTileEntities` (ticking block entities) which serve the same purpose as Neruina, but are more destructive (will remove erroring things rather than suspend them). Neruina was originally a Fabric-only mod, but due to popular demand and minimal increase in development time, it was ported to Forge and then to NeoForge.

### How does Neruina handle Ticking Exceptions?
Neruina wraps the main tick methods for blocks, entities and items, then catches any exceptions that are thrown and handles them depending on what threw the exception:
- If it was an Entity, Neruina suspends it and allows operator users to choose whether the entity should be killed or try to allow it to resume ticking. The config option `auto_kill_ticking_entities` can be set to `true` to kill immediately instead of suspending.
- If it was a Block Entity, Neruina will remove the ticking part of the block but not the block itself, the block inventory (if it has one) and the state will remain but no longer update. For example, if Neruina does this to a hopper, the hopper will not be able to transfer items. An operator can try to resume the ticking of the block entity, or it can be picked up and placed down again to resume ticking.
- If it was a Block that ticked from a random tick (like farmland or copper), that block will not be allowed to tick in that position until an operator tries to resume it or it's picked up and placed down again.
- If it was an Item, Neruina will prevent that item from ticking in its current slot, if it is moved, the item will try to tick again and Neruina will catch it.
- If it was a Player, one of two things happen:
    - If the Player is on a server the player will be kicked to ensure the server does not crash.
    - If the Player is in a single-player world, unfortunately, there is not much that can be done other than editing player files, Neruina will re-throw the exception and allow the game to crash.

Neruina tries its best to prevent the loss of items or progress, understandably this isn't always possible but it's better than you being locked out of your world.

If too many ticking exceptions happen in a short time Neruina will deliberately crash the game, see [Too Many Ticking Exceptions](https://github.com/Bawnorton/Neruina/wiki/Too-Many-Ticking-Exceptions) for more information.

### What to do next?
Neruina has prevented your game from crashing, but it is just a bandaid, you should address the cause by viewing your `latest.log` and looking for what exception was thrown and reporting it to the respective mod author, or modpack author. If you don't know what you're looking for, you can head over to the [Fabric](https://discord.com/invite/v6v4pMv) or [NeoForge](https://discord.gg/UvedJ9m) discord servers and people there will be able to help identify which mod you should report the error to.
