The hud functions are:

## createScreen(String, Bool) *1.0.5+*
*Example:* `hud.createScreen("title", dirtBackground)`

returns an instance of the [Screen](https://github.com/wagyourtail/JsMacros/wiki/Screen-Class) class

## openScreen(Screen) *1.0.5+*
*Example:* `hud.openScreen(screen)`

opens the screen you generated with `createScreen()` and the class's internal functions.

## createDraw2D() *1.0.5+*
`createOverlay()` in 1.0.5

*Example:* `hud.createScreen()`

creates an [Draw2D](https://github.com/wagyourtail/JsMacros/wiki/Draw2D-Class) class

## registerDraw2D(Draw2D) *1.0.5+*
`registerOverlay(Draw2D)` in 1.0.5

*Example:* `hud.registerOverlay(overlay)`

registers an overlay to be rendered.

## unregisterDraw2D(Draw2D) *1.0.5+*
`unregisterOverlay(Draw2D)` in 1.0.5

*Example:* `hud.unregisterOverlay(overlay)`

removes a registered overlay.

## listDraw2Ds() *1.0.5+*
`listOverlays()` in 1.0.5

*Example:* `hud.listOverlays()`

returns an `ArrayList<OverlayHud>` of the registered overlays.

## clearDraw2Ds() *1.0.5+*
`clearOverlays()` in 1.0.5

*Example:* `hud.clearOverlays()`

removes all registered overlays.