The player functions are:

## openInventory()
*Example:* `player.openInventory()`

returns an instance of the [Inventory](https://github.com/wagyourtail/JsMacros/wiki/Inventory-Class) class

## getPlayer() *1.0.3+*
*Example:* `player.getPlayer()`

returns an instance of the [ClientPlayerEntityHelper](https://github.com/wagyourtail/JsMacros/wiki/Translation-Classes#clientplayerentityhelper-103) class

## getGameMode() *1.0.9+*
*Example:* `player.getGameMode()`

returns the player's game mode as a string.

## rayTraceBlock(Int, Bool) *1.0.5+*
*Example:* `player.rayTraceBlock(distance, see_fluid)`

returns an instance of the [BlockDataHelper](https://github.com/wagyourtail/JsMacros/wiki/Translation-Classes#blockdatahelper) class

## rayTraceEntity() *1.0.5+*
*Example:* `player.rayTraceEntity()`

returns an instance of the [EntityHelper](https://github.com/wagyourtail/JsMacros/wiki/Translation-Classes#entityhelper) class

## writeSign(String, String, String, String) *1.2.2+*
*Example:* `world.writeSign(line1, line2, line3, line4)`

returns a boolean of whether sign screen was open.

## takeScreenshot(String[, String], Consumer<TextHelper>) *1.2.6+*
*Example:* `player.takeScreenshot(folder, file, (chatmsg) => {chat.log(chatmsg)})`

`folder` is relative to the base macro directory, 
it will put the screenshot inside a folder created there called `screenshots`.
ie. if you have a folder name of `./test`, it will put the screenshot in `./test/screenshots`.

Takes a screenshot and callback's a [TextHelper](https://github.com/wagyourtail/JsMacros/wiki/Translation-Classes#texthelper-108) representing the chat message.