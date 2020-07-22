The request functions are as follows:

## create(String) *1.1.8+*
*Example:* `request.create(url)`

returns an instance of [HTTPRequest](https://github.com/wagyourtail/JsMacros/wiki/HTTPRequest-Class)

## get(String, [Map<String, String>]) *1.1.8+*
*Example:* `request.get(url, headers)`

headers are optional.
returns an instance of [HTTPRequest$response](https://github.com/wagyourtail/JsMacros/wiki/HTTPRequest-Class#subclass-response-118)

## post(String, String, [Map<String, String>]) *1.1.8+*
*Example:* `request.get(url, data, headers)`

headers are optional.
returns an instance of [HTTPRequest$response](https://github.com/wagyourtail/JsMacros/wiki/HTTPRequest-Class#subclass-response-118)

## createWS(String) *1.1.8+*
*Example:* `request.createWS(uri)`

creates an instance of [WebSocket](https://github.com/wagyourtail/JsMacros/wiki/WebSocket-Class)