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

## removeText(OverlayHud$text) *1.0.5+*
*Example:* `overlay.removeText(t)`

removes a [text](#subclass-text) element from the screen.

## addRect(Int, Int, Int, Int, Int) *1.0.5+*
*Example:* `overlay.addRect(x1, y1, x2, y2, argbHex)`

returns the [rect](#subclass-rect-105) object.

## removeRect(OverlayHud$rect) *1.0.5+*
*Example:* `overlay.removeRect(r)`

removes a [rect](#subclass-rect-105) element from the screen.

## addItem(Int, Int, ItemStackHelper) *1.0.5+*
*Example:* `overlay.addItem(x, y, item)`

returns the [item](#subclass-item-105) object.

## addItem(Int, Int, String) *1.0.5+*
*Example:* `overlay.addItem(x, y, itemid)`

returns the [item](#subclass-item-105) object.

## removeItem(OverlayHud$item) *1.0.5+*
*Example:* `overlay.removeItem(i)`

removes an [item](#subclass-item-105) element from the screen.

## subclass text *1.0.5+*
```javascript
class text {
    constructor(text, x, y, color, shadow); // text is a String. x,y,color are Ints. shadow is a boolean.
    setPos(x, y);
    setText(String text);
    getWidth() // text length.
}
```

## subclass rect *1.0.5+*
```javascript
class rect {
    constructor(x1, y1, x2, y2, color); //  x1,y1,x2,y2,color are Ints.
    setPos(x, y);
    setColor(int color);
}
```

## subclass item *1.0.5+*
```javascript
class item {
    constructor(x, y, item); // x,y are Ints. item is a string or an ItemStackHelper
    setPos(x, y);
    setItem(item, count); // if item is a ItemStackHelper, don't include count.
}
```