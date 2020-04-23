these functions return values using helper classes as wrappers, this allows for more direct access to the underlying data. see [this](https://github.com/wagyourtail/JsMacros/wiki/Translation-Classes) for more info.
the world functions are:

## getLoadedPlayers()
*Example:* `world.getLoadedPlayers();`

Returns an ArrayList of [PlayerEntityHelpers](https://github.com/wagyourtail/JsMacros/wiki/Translation-Classes#playerentityhelper) representing the players within the player's render distance.

## getPlayers()
*Example:* `world.getPlayers();`

Returns an ArrayList of [PlayerListHelpers](https://github.com/wagyourtail/JsMacros/wiki/Translation-Classes#playerlisthelper) representing all the players on the server.

## getBlock(int, int, int)
*Example:* `world.getBlock(0, 50, 0);`

Returns a [BlockDataHelper](https://github.com/wagyourtail/JsMacros/wiki/Translation-Classes#blockdatahelper) showing information about the block.

## getEntities()
*Example:* `world.getEntities();`

Returns an ArrayList of [EntityHelpers](https://github.com/wagyourtail/JsMacros/wiki/Translation-Classes#entityhelper) representing every entity within the player's render distance.