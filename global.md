## *1.0.4+*
Globals has been changed to a class for easier interactions between js and java. *examples*: `global.putInt(a, b);`, `global.getInt(a);`

Here's a JS representation:
```javascript
class global {
    putInt(varname, int);
    putString(varname, string);
    putFloat(varname, float);

    getType(varname); // returns: "Int", "String", "Float" or null;

    // if the type is wrong these will return null;
    getInt(varname);
    getString(varname);
    getFloat(varname);
    
    getRaw(); // returns the raw HashMap<String, Object>;
}
```


## Older
Globals is a `HashArray<String, Object>` passed into the javascript space as `global`. To add a value to it use `global.set("name", value)`, if this throws an error you may need to convert the variable to a java variable first using [Java.to()](https://github.com/graalvm/graaljs/blob/master/docs/user/JavaScriptCompatibility.md#javatojsdata-totype). You can later retrieve the value with `global.get("name")`