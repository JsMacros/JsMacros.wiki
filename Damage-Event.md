This wiki page is for 1.0.7+

This event is fired when the player takes damage.

This event passes some arguments to javascript which can be accessed by the `ArrayList<String, Object>` global called args. a list of these properties is:

* **source:** string representing the source of damage.
* **health:** int representing player health.
* **change:** int representing how the health changed.