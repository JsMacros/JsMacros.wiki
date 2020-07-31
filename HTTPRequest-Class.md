the HTTPRequest methods are as follows:

## HTTPRequest(String) *1.1.8+*
*Example:* `new HTTPRequest(url)`

Initialize, to call this it is easiest to refer to [request](https://github.com/wagyourtail/JsMacros/wiki/Request-Functions)

## addHeader(String, String) *1.1.8+*
*Example:* `req.addHeader(key, val)`

add a header to the request.

## get() *1.1.8+*
*Example:* `req.get()`

returns an instance of the [HTTPRequest$response](#subclass-response-118) class.

## post(String) *1.1.8+*
*Example:* `req.post(data)`

returns an instance of the [HTTPRequest$response](#subclass-response-118) class.

## subclass response *1.1.8+*
```javascript
class response {
    this.headers //HashMap<String, List<String>>
    this.responseCode // int response code
    constructor(InputStream, responseCode, headers)
    text() // generate text value from the input stream
    json() // generates json "java" output (HashMap<String, Object>) you should probable handle this in js/python instead.
    byteArray() // 1.2.2+ array of raw bytes... for when strings don't cut it. (or to pass to `FileHandler.write`)
}
