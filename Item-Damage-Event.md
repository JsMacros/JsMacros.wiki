This event is fired whenever an item damage changes (and a few extra times but I can't figure out why).

This event passes some arguments to javascript which can be accessed by the `ArrayList<String, Object>` global called args. a list of these properties is:

* **stack:** [ItemStackHelper](https://github.com/wagyourtail/JsMacros/wiki/Translation-Classes#itemstackhelper) representing the item.
* **damage:** int of the damage value of the item.