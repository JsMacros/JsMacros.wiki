the JsMacros functions are:

## getProfile()
*Example:* `jsmacros.getProfile()`

returns the currently used `xyz.wagyourtail.jsmacros.profile.Profile` class.

## getConfig()
*Example:* `jsmacros.getConfig()`

returns the currently used `xyz.wagyourtail.jsmacros.config.ConfigManager` class.

## getRunningThreads() *1.0.5+*
*Example:* `jsmacros.getRunningThreads()`

returns a `Map<RawMacro, ArrayList<RunScript$thread>>`.
  * pre-1.1.2 `Thread` instead of `RunScript$thread`

RunScript$thread looks like
```javascript
class thread {
    t, //Thread
    m, //RawMacro
    startTime, //Long
}
```

## mcVersion() *1.1.2+*
*Example:* `jsmacros.mcVersion()`

returns a string of the Minecraft Version.

