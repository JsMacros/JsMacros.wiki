The Draw2D Class, methods are as follows:

this is OverlayHud in 1.0.5

## Draw2D() *1.0.5+*
*Example:* `new Draw2D()`

Initialize, to call this it is easiest to refer to [Hud](https://github.com/wagyourtail/JsMacros/wiki/Hud-Functions#createdraw2d-105).

## onInit *1.0.5+*
put a js function here for initializing elements.
*Example:* 
```javascript
hud.onInit = (hud_obj) => {
    hud_obj.addText("hello, world!", 0, 0, 0xFFFFFFFF, true);
}
```

## getWidth() *1.0.5+*
*Example:* `overlay.getWidth()`

returns the internal width of the window.

## getHeight() *1.0.5+*
*Example:* `overlay.getHeight()`

returns the internal height of the window.

## getTexts() *1.0.5+*
*Example:* `overlay.getTexts()`

returns an `ArrayList` of [text](#subclass-text-105) elements.

## getRects() *1.0.5+*
*Example:* `overlay.getRects()`

returns an `ArrayList` of [rect](#subclass-rect-105) elements.

## getItems() *1.0.5+*
*Example:* `overlay.getItems()`

returns an `ArrayList` of [item](#subclass-item-105) elements.

## addText(String, Int, Int, Int, Bool) *1.0.5+*
*Example:* `overlay.addText("Text", x, y, argbHex, shadow)`

returns the [text](#subclass-text-105) object.

## removeText(Draw2D$text) *1.0.5+*
*Example:* `overlay.removeText(t)`

removes a [text](#subclass-text-105) element from the screen.

## addRect(Int, Int, Int, Int, Int, [int]) *1.0.5+*
*Example:* `overlay.addRect(x1, y1, x2, y2, argbHex, alpha)`

* alpha was added in version *1.1.8+*
  * alpha is optional and can just be in the `argbHex` field.

returns the [rect](#subclass-rect-105) object.

## removeRect(Draw2D$rect) *1.0.5+*
*Example:* `overlay.removeRect(r)`

removes a [rect](#subclass-rect-105) element from the screen.

## addItem(Int, Int, ItemStackHelper) *1.0.5+*
*Example:* `overlay.addItem(x, y, item)`

returns the [item](#subclass-item-105) object.

## addItem(Int, Int, String) *1.0.5+*
*Example:* `overlay.addItem(x, y, itemid)`

returns the [item](#subclass-item-105) object.

## removeItem(Draw2D$item) *1.0.5+*
*Example:* `overlay.removeItem(i)`

removes an [item](#subclass-item-105) element from the screen.