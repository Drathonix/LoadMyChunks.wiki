# Computer Craft Peripherals

Load My Chunks currently has two peripherals:

### lmc_lagometer

Present in all Lagometer blocks, extended by the lmc_chunk_loader peripheral

| Function                             | Description                                                                    |
|--------------------------------------|--------------------------------------------------------------------------------|
| getChunkLastTickDuration(): Integer  | Returns chunk's last time in MS tick time.                                     |
| getChunkTickDurationLimit(): Integer | Returns the server side chunk tick time limit.                                 |
| getChunkLastTickRatio(): Ratio       | Returns getChunkLastTickDuration()/getChunkTickDurationLimit() range of [0-1]. |
| "getChunkCooldownTime(): Integer     | Returns the time left in a chunk's cooldown.                                   |
| "isChunkOnCooldown(): Boolean        | Returns if the chunk is in cooldown.                                           |
| "isChunkForced(): Boolean            | Returns if the chunk is force loaded.                                          |