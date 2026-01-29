# Chunk Loaders

Load My Chunks has 17 different chunk loaders, although currently they all work the same (this may change in future versions)

Chunk Loaders only load one chunk, use F3+G to see chunk borders.

All Chunk Loaders have a [computercraft peripheral](https://github.com/Drathonix/LoadMyChunks/wiki/peripherals#lmc_chunk_loader).

# How Do Chunk Loaders Work?

Chunk Loaders force load chunks at all times barring specific conditions. Most importantly, they work without needing the player to be online. Forceloaded chunks are BlockEntity ticking and can be upgraded to be Entity and Random ticking, do be aware that without a player in the chunk hostile mobs will likely despawn very quickly. Whenever a chunk is loaded for the first time, it enters a temporary grace period where it is immune from being unforceloaded.

### Overticking

The primary mechanic of the mod is a concept known as "Overticking". Every forceloaded chunk has its time spent ticking block entities measured. At the end of block entity ticking, the chunk's tick time is compared against the serverside maximum tick time which is defaulted to 5 milliseconds. If a chunk exceeds the maximum permitted tick time, it will be considered overticked and will be unforceloaded for a serverside configurable duration. When the dormant period ends for a chunk, the chunk will be forceloaded again and enter the grace period.

## Why is There a Grace Period?

The grace period was added to account for the usually increased time needed to initialize block entities for the first time, as an example consider multiblock machine mods like mekanism. Multiblock machines need to do checks to make sure the multiblock still exists which can be straining.

## Useful Formulas

Calculating how much time (ms) a chunk would need to tick 20 times to reduce the TPS by (x)

ms=x*2.5
ms=x*50/20

Note here the assumption is that there are 20 ticks in a second and 50 ms per tick.