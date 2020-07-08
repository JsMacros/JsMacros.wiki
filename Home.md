Welcome to JSMacros!

This is a guide for how to use this mod and some things you can do with it.

Some restrictions of ScriptEngine/Graal or JavaScript:
I set it to be multi-threaded so that multiple scripts could run at once. This also prevents the game from crashing if you accidentally make a forever loop.
Functions can't be passed between scripts, some variables *can* but only if they're converted to java variables first... look at [the Graal JavaScript Compatibility Docs](https://github.com/graalvm/graaljs/blob/master/docs/user/JavaScriptCompatibility.md) for some raw java stuff you can do. 

In the JS Compatibility docs, you may have noticed `Java.type` to directly grab java classes... to easier facilitate this I have created a [Yarn Mapping Viewer](https://wagyourtail.xyz/Projects/Yarn%20Mappings%20Viewer/App) so you will be able to figure out the obfuscated names of the Minecraft classes/methods/functions you wish to use.

### *1.0.9+* 
added jython support. end a file with `.py` for it to be interpreted with python, jython allows for extending java classes so you can do some more in-depth stuff with it. also consumers aren't automatically created from py functions so use:
```python 
from java.util.function import Consumer

class jc(Consumer):
    def __init__(self, fn):
        self.accept=fn
```

### *1.1.4+*
in version 1.1.4 we will be switching from `Jython` to `JEP` for more modern and complete python support. how `JEP` works is it calls out to the python install on your computer (so you'll need to install python). you'll need to `pip install jep` in order to make this work, and `JEP` requires you to set the `JAVA_HOME` environment variable to the JDK as well as making sure you've got you operating systems c++ build tools (for windows, install [visual c++ build tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/) and ensure the latest versions of `MSVCv142 - VS 2019 C++ x64/x86 build tools` and `Windows 10 SDK` are checked). On windows you will need to use `pip install -U jep` in the `x64 Native Tool Command Prompt` from the build tools.

this may seem like a lot of work, but while `Jython` only supports python 2.7, `JEP` is compatible with the latest version of python.
see [the git page](https://github.com/ninia/jep) or [the PIP page](https://pypi.org/project/jep/) for more info.

also `JEP` works the same way as `Jython` for interactions with java objects so your scripts should migrate.