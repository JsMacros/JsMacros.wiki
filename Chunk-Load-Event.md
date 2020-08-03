### 1.2.3+

this event is fired immediately after a chunk is loaded.

This event passes some arguments to javascript which can be accessed by the ArrayList<String, Object> called args. a list of these properties is:

* **x:** x chunk coord.
* **z:** z chunk coord.
* **fullChunk:** boolean representing full/partial chunk load state.