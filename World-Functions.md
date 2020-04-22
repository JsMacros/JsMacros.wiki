these functions return values using helper classes as wrappers, this allows for more direct access to the underlying data. see [this](https://github.com/wagyourtail/JsMacros/wiki/Translation-Classes) for more info.
the world functions are:

## getLoadedPlayers()
*Example:* `world.getLoadedPlayers();`

Returns an ArrayList of the players within the player's render distance.

## getPlayers()
*Example:* `world.getPlayers();`

Returns an ArrayList of all the players on the server.

## getBlock(int, int, int)
*Example:* `world.getBlock(0, 50, 0);`

Returns information about the block.

## getEntities()
*Example:* `world.getEntities();`

Returns a list of every entity within the player's render distance.