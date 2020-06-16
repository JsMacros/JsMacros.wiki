The Screen Class, methods are as follows:

## Screen(String, Bool) *1.0.5+*
*Example:* `new Screen("Title", dirtBackground)`

Initialize, to call this it is easiest to refer to [Hud](https://github.com/wagyourtail/JsMacros/wiki/Hud-Functions#createscreenstring-bool-105).

## onInit *1.0.5+*
put a js function here for initializing elements.
*Example:* 
```javascript
scr.onInit = (screen_obj) => {
    screen_obj.putButton(Math.floor(screen_obj.getWidthVal() / 2 - 100), Math.floor(screen_obj.getHeightVal() / 2 - 10), 200, 10, "Hello, World!", () => {
        chat.log("Hello, World!");
    });
}
```

## getWidthVal() *1.0.5+*
*Example:* `scr.getWidthVal()`

returns the internal width of the window.

## getHeightVal() *1.0.5+*
*Example:* `scr.getWidthVal()`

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

returns an `ArrayList` of [text](#subclass-text) elements.

## putButton(Int, Int, Int, Int, String, BiConsumer) *1.0.5+*
*Example:* `scr.putButton(x, y, width, height, "TextOnButton", (ButtonWidgetHelper, Screen) => console.log("Hello World"))`

returns the generated [ButtonWidgetHelper](https://github.com/wagyourtail/JsMacros/wiki/Translation-Classes#buttonwidgethelper-105).

## putTextInput(Int, Int, Int, Int, String, BiConsumer) *1.0.5+*
*Example:* `scr.putTextInput(x, y, width, height, "Name", (ChangedValue, Screen) => console.log('input changed to: "' + ChangedValue + '"'))`

returns the generated [TextFieldWidgetHelper](https://github.com/wagyourtail/JsMacros/wiki/Translation-Classes#textfieldwidgethelper-105).

## putText(String, Int, Int) *1.0.5+*
*Example:* `scr.putText("Text", x, y, HexColor)`

returns the [text](#subclass-text) object.

## subclass text *1.0.5+*
```javascript
class text {
    constructor(text, x, y, color); // text is a String. x,y,color are Ints.
    setPos(x, y);
    setText(String text);
    getWidth() // text length.
}
```