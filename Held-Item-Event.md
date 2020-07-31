**1.1.5+**

this event is fired when the item in the player's hand changes.

This event passes some arguments to javascript which can be accessed by the `ArrayList<String, Object>` called args. a list of these properties is:

* **item:** [ItemStackHelper](https://github.com/wagyourtail/JsMacros/wiki/Translation-Classes#itemstackhelper) of the item.
* **oldItem:** *1.2.2+* [ItemStackHelper](https://github.com/wagyourtail/JsMacros/wiki/Translation-Classes#itemstackhelper) of the previous item.
* **offhand:** `boolean` is offhand. *1.2.0+*
