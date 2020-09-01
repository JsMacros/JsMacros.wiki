these functions return values using helper classes as wrappers, this allows for more direct access to the underlying data. see [this](https://github.com/wagyourtail/JsMacros/wiki/Translation-Classes) for more info.
the world functions are:

## getLoadedPlayers()
*Example:* `world.getLoadedPlayers();`

Returns an ArrayList of [PlayerEntityHelpers](https://github.com/wagyourtail/JsMacros/wiki/Translation-Classes#playerentityhelper) representing the players within the player's render distance.

## getPlayers()
*Example:* `world.getPlayers();`

Returns an ArrayList of [PlayerListEntryHelpers](https://github.com/wagyourtail/JsMacros/wiki/Translation-Classes#playerlistentryhelper) representing all the players on the server.

## getBlock(int, int, int)
*Example:* `world.getBlock(0, 50, 0);`

Returns a [BlockDataHelper](https://github.com/wagyourtail/JsMacros/wiki/Translation-Classes#blockdatahelper) showing information about the block.

## getEntities()
*Example:* `world.getEntities();`

Returns an ArrayList of [EntityHelpers](https://github.com/wagyourtail/JsMacros/wiki/Translation-Classes#entityhelper) representing every entity within the player's render distance.

## getDimension() *1.1.2+*
*Example:* `world.getDimension();`

returns a string dimension id.

## getSkyLight(Int, Int, Int) *1.1.2+*
*Example:* `world.getSkyLight(x, y, z)`

returns sky light level of block

## getBlockLight(Int, Int, Int) *1.1.2+*
*Example:* `world.getBlockLight(x, y, z)`

returns block light level of block

## getBiome() *1.1.5+*
*Example:* `world.getBiome();`

returns the current biome.

## getTime() *1.1.5+*
*Example:* `world.getTime();`

returns the current time.

## getTimeOfDay() *1.1.5+*
*Example:* `world.getTimeOfDay();`

returns the current time of day.

## playSound(String, float, float, double, double, double) *1.1.7+*
*Example: `world.playSound("block.anvil.use", volume, pitch, x, y, z);`

`x,y,z` are an optional set of variables.
`volume` and `pitch` are also seperately optional

## playSoundFile(String, double) *1.1.7+*
*Example:* `world.playSound(path_from_macroFolder, volume)`

## getBossBars() *1.2.1+*
*Example:* `world.getBossBars()`

returns a `Map<String, BossBarHelper>` for the boss bars.

## isChunkLoaded(Int, Int) *1.2.2+*
*Example:* `world.isChunkLoaded(chunkX, chunkZ)`

for chunkX/chunkZ use the chunk coords (aka block coords `>> 4`)

## getCurrentServerAddress() *1.2.2+*
*Example:* `world.getCurrentServerAddress()`

returns a string representation of the current server's address.

## writeSign(String, String, String, String) *1.2.2+*
*Example:* `world.writeSign(line1, line2, line3, line4)`

returns a boolean of whether sign screen was open.

## getBiomeAt(int, int) *1.2.3+*
*Example:* `world.getBiomeAt(x,z)`

returns string of biome at a position.

## getRespawnPos() *1.2.6+*
*Example:* `world.getRespawnPos()`

returns a [BlockPosHelper](https://github.com/wagyourtail/JsMacros/wiki/Translation-Classes#blockposhelper-126).

## getDifficulty() *1.2.6+*
*Example:* `world.getDifficulty()`

returns the `int` representing difficulty.

## getMoonPhase() *1.2.6+*
*Example:* `world.getMoonPhase()`

returns the `int` representation of moon phase.