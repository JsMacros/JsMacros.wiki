The hud functions are:

## createScreen(String, Bool) *1.0.5+*
*Example:* `hud.createScreen("title", dirtBackground)`

returns an instance of the [Screen](https://github.com/wagyourtail/JsMacros/wiki/Screen-Class) class

## openScreen(Screen) *1.0.5+*
*Example:* `hud.openScreen(screen)`

opens the screen you generated with `createScreen()` and the class's internal functions.

## createOverlay() *1.0.5+*
*Example:* `hud.createScreen()`

creates an [OverlayHud](https://github.com/wagyourtail/JsMacros/wiki/OverlayHud-Class) class

## registerOverlay(OverlayHud) *1.0.5+*
*Example:* `hud.registerOverlay(overlay)`

registers an overlay to be rendered.

## unregisterOverlay(OverlayHud) *1.0.5+*
*Example:* `hud.unregisterOverlay(overlay)`

removes a registered overlay.

## listOverlays() *1.0.5+*
*Example:* `hud.listOverlays()`

returns an `ArrayList<OverlayHud>` of the registered overlays.

## clearOverlays() *1.0.5+*
*Example:* `hud.clearOverlays()`

removes all registered overlays.