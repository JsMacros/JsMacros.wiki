the chat functions are:

## log(String)
*Example:* `chat.log("Hello World!");`

This logs a string to the client chat in game.


## say(String)
*Example:* `chat.say("Hello World!");`

This sends a string to the server chat so everyone can see it, or so you can send a command.

## createTextHelperFromString(message)
*Example:* `chat.creatTextHelperFromString("Hello, World!")`

returns a text helper from a provided string.

## createTextHelperFromJSON(json)
*Example:* `chat.createTextHelperFromJSON(json_string)`

returns a text helper from provided json. look at an existing recv_message text helper for some reference.