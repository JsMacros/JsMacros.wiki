the keybind functions are:

## key(String, Bool)
*Example:* `keybind.key("key.keyboard.w", True);`

Presses/Depresses a key.

## getKeyCode(String)
*Example:* `keybind.getKeyCode("key.keyboard.w");`

Returns a `net.minecraft.client.util.InputUtil.KeyCode`.

## key(net.minecraft.client.util.InputUtil.KeyCode, Bool)
*Example:* `keybind.key(keybind.getKeyCode("key.keyboard.w"), True);`

Presses/Depresses a key.