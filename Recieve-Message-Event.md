This wiki page is for 1.0.7+

This event is fired when the client receives a message from the server.

This event passes some arguments to javascript which can be accessed by the `ArrayList<String, Object>` global called args. a list of these properties is:

* **message:** string of the sent message.

changing the contents of the message will change the displayed message to chat. you can also cancel the message by making it either `null` or an empty string.