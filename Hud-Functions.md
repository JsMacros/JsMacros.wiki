The hud functions are:

## createScreen(String, Bool) *1.0.5+*
*Example:* `hud.createScreen("title", dirtBackground)`

returns an instance of the [Screen](https://github.com/wagyourtail/JsMacros/wiki/Screen-Class) class

## openScreen(Screen) *1.0.5+*
*Example:* `hud.openScreen(screen)`

opens the screen you generated with `createScreen()` and the class's internal functions.

## getOpenScreen() *1.1.2+*
*Example:* `hud.getOpenScreen()`

returns a string representation of the open screen type.

## isContainer() *1.1.2+*
*Example:* `hud.isContainer()`

returns a boolean, true if the open screen is an inventory screen.

## createDraw2D() *1.0.5+*
`createOverlay()` in 1.0.5

*Example:* `hud.createDraw2D()`

creates an [Draw2D](https://github.com/wagyourtail/JsMacros/wiki/Draw2D-Class) class

## registerDraw2D(Draw2D) *1.0.5+*
`registerOverlay(Draw2D)` in 1.0.5

*Example:* `hud.registerDraw2D(overlay)`

registers an overlay to be rendered.

## unregisterDraw2D(Draw2D) *1.0.5+*
`unregisterOverlay(Draw2D)` in 1.0.5

*Example:* `hud.unregisterDraw2D(overlay)`

removes a registered overlay.

## listDraw2Ds() *1.0.5+*
`listOverlays()` in 1.0.5

*Example:* `hud.listDraw2Ds()`

returns an `ArrayList<Draw2D>` of the registered overlays.

## clearDraw2Ds() *1.0.5+*
`clearOverlays()` in 1.0.5

*Example:* `hud.clearDraw2Ds()`

removes all registered overlays.

## createDraw3D() *1.0.6+*
*Example:* `hud.createDraw3D()`

creates an [Draw3D](https://github.com/wagyourtail/JsMacros/wiki/Draw3D-Class) class

## registerDraw3D(Draw3D) *1.0.6+*
*Example:* `hud.registerDraw3D(overlay)`

registers an overlay to be rendered.

## unregisterDraw3D(Draw3D) *1.0.6+*
*Example:* `hud.unregisterOverlay(overlay)`

removes a registered overlay.

## listDraw3Ds() *1.0.6+*
*Example:* `hud.listDraw3Ds()`

returns an `ArrayList<Draw3D>` of the registered overlays.

## clearDraw3Ds() *1.0.6+*
*Example:* `hud.clearDraw3Ds()`

removes all registered overlays.

## getOpenScreen() *1.1.2+*
*Example:* `hud.getOpenScreen()`

returns the string name of the current screen, or null if null.

## isContainer() *1.1.2+*
*Example:* `hud.isContainer()`

returns true if the currently open screen is a container.

## getMouseX() *1.1.3+*
*Example:* `hud.getMouseX()`

returns the x coord of the mouse.

## getMouseY() *1.1.3+*
*Example:* `hud.getMouseY()`

returns the y coord of the mouse.
