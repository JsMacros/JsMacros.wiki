The Screen Class, methods are as follows:

## Screen(String, Bool) *1.0.5+*
*Example:* `new Screen("Title", dirtBackground)`

Initialize, to call this it is easiest to refer to [Hud](https://github.com/wagyourtail/JsMacros/wiki/Hud-Functions#createscreenstring-bool-105).

## onInit *1.0.5+*
put a js function here for initializing elements.
*Example:* 
```javascript
scr.onInit = (screen_obj) => {
    screen_obj.addButton(Math.floor(screen_obj.getWidth() / 2 - 100), Math.floor(screen_obj.getHeight() / 2 - 10), 200, 10, "Hello, World!", () => {
        chat.log("Hello, World!");
    });
}
```

## onClose *1.1.9+*
when the screen closes, this should be triggered.
*Example:*
```javascript
scr.onClose = (scr_obj) => {
    chat.log("screen closed");
}
```

## getWidth() *1.0.5+*
*Example:* `scr.getWidth()`

returns the internal width of the window.

## getHeight() *1.0.5+*
*Example:* `scr.getHeight()`

returns the internal height of the window.

## getTitleText() *1.0.5+*
*Example:* `scr.getTitleText()`

returns the title of the window.

## getButtonWidgets() *1.0.5+*
*Example:* `scr.getButtonWidgets()`

returns an `ArrayList` of [ButtonWidgetHelpers](https://github.com/wagyourtail/JsMacros/wiki/Translation-Classes#buttonwidgethelper-105).

## getTextFields() *1.0.5+*
*Example:* `scr.getButtonWidgets()`

returns an `ArrayList` of [TextFieldWidgetHelpers](https://github.com/wagyourtail/JsMacros/wiki/Translation-Classes#textfieldwidgethelper-105).

## getTexts() *1.0.5+*
*Example:* `scr.getTexts()`

returns an `ArrayList` of [text](#subclass-text-105) elements.

## addButton(Int, Int, Int, Int, String, BiConsumer) *1.0.5+*
*Example:* `scr.addButton(x, y, width, height, "TextOnButton", (ButtonWidgetHelper, Screen) => {})`

returns the generated [ButtonWidgetHelper](https://github.com/wagyourtail/JsMacros/wiki/Translation-Classes#buttonwidgethelper-105).

## removeButton(ButtonWidgetHelper) *1.0.5+*
*Example:* `scr.removeButton(btn)`

removes a [ButtonWidgetHelper](https://github.com/wagyourtail/JsMacros/wiki/Translation-Classes#buttonwidgethelper-105) from the screen.

## addTextInput(Int, Int, Int, Int, String, BiConsumer) *1.0.5+*
*Example:* `scr.addTextInput(x, y, width, height, "Name", (ChangedValue, Screen) => {})`

returns the generated [TextFieldWidgetHelper](https://github.com/wagyourtail/JsMacros/wiki/Translation-Classes#textfieldwidgethelper-105).

## removeTextInput(TextFieldWidgetHelper) *1.0.5+*
*Example:* `scr.removeTextInput(inp)`

removes a [TextFieldWidgetHelper](https://github.com/wagyourtail/JsMacros/wiki/Translation-Classes#textfieldwidgethelper-105) from the screen.

## addText(String, Int, Int, Int, Bool) *1.0.5+*
*Example:* `scr.addText("Text", x, y, rgbHex, shadow)`

returns the [text](#subclass-text-105) object.

## removeText(Screen$text) *1.0.5+*
*Example:* `scr.removeText(t)`

removes a [text](#subclass-text-105) element from the screen.

## close() *1.1.9+*
*Example:* `scr.close()`

closes the screen.

## subclass text *1.0.5+*
```javascript
class text {
    this.color //int
    constructor(text, x, y, color, shadow); // text is a String. x,y,color are Ints. shadow is a boolean.
    setPos(x, y);
    setText(String text);
    getWidth() // text length.
}
```