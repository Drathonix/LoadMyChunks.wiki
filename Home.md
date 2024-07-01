# How To Load Your Chunks (Correctly)
1. Install the correct Load My Chunks mod jar and Architectury jar for your respective Minecraft version and mod loader.
2. Start the game.
3. Join a world.
4. Craft and place a Load My Chunks Chunk Loader.
5. Profit.

# How to Configure Load My Chunks.
Load My Chunks stores its config in config/loadmychunks.json

This file can't be commented so I'll explain each of the config fields here:

| Field                        | Default | Minimum | Maximum  | Description                                                                                                                                                     |
|------------------------------|---------|---------|----------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| msPerChunk                   | 5       | 0       | 1000     | The maximum time in milliseconds that a chunk can tick before it is considered 'overticked' and removed from force loading.                                     |
| delayBeforeReload            | 300     | 1       | 31536000 | The time in seconds that a chunk will be unforceloaded before it is reloaded and retimed.                                                                       |
| reloadGracePeriod            | 5       | 1       | 86400    | The time in seconds that a forceloaded chunk is immune to timing checks. Most chunks will take extra time on the first tick to loop through the block entities. |
| maxChunksPerPlayer           | 49      | 0       | 1000000  | The maximum chunks a player can load concurrently. Does not equal the number of chunk loader blocks they can place.                                             |
| lagometerNeedsChunkOwnership | false   | false   | true     | Whether the lagometer and chunkometer require chunk ownership to show chunk information. A chunk is owned only if a player has a chunk loader block in it.      |
| useDebugLogging              | false   | false   | true     | Enables logging of chunk forceload changes. You can also enable this feature using Log4J's configuration system on the 'loadmychunks' logger.        |                                                                                                         
| lagometerComputerExposureLevel| 2       | 0       | 2 | When 2: Usage allowed in all computers. When 1: Usage banned in turtles and pocket computers. When 0: Uage banned in all computers