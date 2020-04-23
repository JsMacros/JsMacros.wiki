Welcome to JSMacros!

This is a guide for how to use this mod and some things you can do with it.

Some restrictions of ScriptEngine/Graal or JavaScript:
I set it to be multi-threaded so that multiple scripts could run at once. This also prevents the game from crashing if you accidentally make a forever loop.
Functions can't be passed between scripts, variables *can* but only if they're converted to java variables first... look at [the Graal JavaScript Compatibility Docs](https://github.com/graalvm/graaljs/blob/master/docs/user/JavaScriptCompatibility.md) for some raw java stuff you can do.