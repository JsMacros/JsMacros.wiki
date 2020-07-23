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

##  c̵r̵e̵a̵t̵e̵W̵S̵(̵S̵t̵r̵i̵n̵g̵)̵ *1.1.8+* 
*Example:* `request.createWS(uri)`

creates an instance of [WebSocket](https://github.com/wagyourtail/JsMacros/wiki/WebSocket-Class)

## createWS2(String) *1.1.9+*
*Example:* `request.createWS2(address)`

creates an instance of [Websocket2](https://github.com/wagyourtail/JsMacros/wiki/Websocket2-Class)