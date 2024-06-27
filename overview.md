Load my Chunks provides some integration with Computercraft Including:

* Attaching chunk loaders to turtles, allowing them to load the chunk they are currently in (while following the LMC rules)
* Controlling Chunk loaders using the provided [peripheral](https://github.com/Drathonix/LoadMyChunks/wiki/peripherals) and getting information from the lagometer block as a [peripheral](https://github.com/Drathonix/LoadMyChunks/wiki/peripherals).

### Supported Versions

Computercraft support is not fully implemented for all versions past 1.16.5.

✅= Full Support

⛔= LMC does not support CC:T

❌= CC:T not available for this version.

NA = Mod loader doesn't exist or LMC just doesn't support this version and this mod loader.

| MC_Version | Fabric | Forge | NeoForge |
|------------|--------|-------|----------|
| 1.21       | ✅      | NA    | ✅        |
| 1.20.6     | ✅      | NA    | ✅        |
| 1.20.4     |✅      | ❌      | ✅        |
| 1.20.1     | ✅| ✅        | NA       |
| 1.19.4     |✅|✅ | NA       |
| 1.19.2     | ⛔| ⛔     | NA       |
| 1.18.2     | ⛔|⛔     | NA       |
| 1.16.5     | ⛔| ⛔| NA       |

### Other Notes:

In versions older than 1.19.4, a turtle.move failure with cause: "Movement failed" can be caused by the destination being unloaded.