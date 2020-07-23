Welcome to JSMacros!

This is a guide for how to use this mod and some things you can do with it.

# Releases

## [Stable Builds:](https://github.com/wagyourtail/JsMacros/releases)
1.16.1/1.15.2/1.14.4: ![Build Release](https://github.com/wagyourtail/JsMacros/workflows/Build%20Release/badge.svg)

## [Beta Builds:](https://github.com/wagyourtail/JsMacros/actions?query=workflow%3A%22Build+Beta%22)
1.16.1: ![Build Beta](https://github.com/wagyourtail/JsMacros/workflows/Build%20Beta/badge.svg?branch=master)
1.15.2: ![Build Beta](https://github.com/wagyourtail/JsMacros/workflows/Build%20Beta/badge.svg?branch=backport-1.15.2)
1.14.4: ![Build Beta](https://github.com/wagyourtail/JsMacros/workflows/Build%20Beta/badge.svg?branch=backport-1.14.4)

# Javascript

Some restrictions of ScriptEngine/Graal or JavaScript:
I set it to be multi-threaded so that multiple scripts could run at once. This also prevents the game from crashing if you accidentally make a forever loop.
Functions can't be passed between scripts, some variables *can* but only if they're converted to java variables first... look at [the Graal JavaScript Compatibility Docs](https://github.com/graalvm/graaljs/blob/master/docs/user/JavaScriptCompatibility.md) for some raw java stuff you can do. 

In the JS Compatibility docs, you may have noticed `Java.type` to directly grab java classes... to easier facilitate this I have created a [Yarn Mapping Viewer](https://wagyourtail.xyz/Projects/Yarn%20Mappings%20Viewer/App) so you will be able to figure out the obfuscated names of the Minecraft classes/methods/functions you wish to use.

# Jython

### *1.0.9+* 
added jython support. end a file with `.py` for it to be interpreted with python, jython allows for extending java classes so you can do some more in-depth stuff with it. also consumers aren't automatically created from py functions so use:
```python 
from java.util.function import Consumer

class jc(Consumer):
    def __init__(self, fn):
        self.accept=fn
```