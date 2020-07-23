# *1.1.8+* (broken until first 1.1.9 beta)
the WebSocket class extends [WebSocketClient](https://www.javadoc.io/static/org.java-websocket/Java-WebSocket/1.5.1/org/java_websocket/client/WebSocketClient.html)


## WebSocket(String) *1.1.8+*
*Example:* `new WebSocket(uri)`

Initialize, to call this it is easiest to refer to [Request](https://github.com/wagyourtail/JsMacros/wiki/Request-Functions#c%CC%B5r%CC%B5e%CC%B5a%CC%B5t%CC%B5e%CC%B5w%CC%B5s%CC%B5%CC%B5s%CC%B5t%CC%B5r%CC%B5i%CC%B5n%CC%B5g%CC%B5%CC%B5-118).

## onOpen *1.1.8+*
put a function here for callback.
*Example:*
```javascript
ws.onOpen = (webSocket, handshake) => {
    chat.log(handshake.getHttpStatusMessage());
}
```

## onMessage *1.1.8+*
put a function here for callback.
*Example:*
```javascript
ws.onMessage = (webSocket, message) => {
    chat.log(message);
}
```

## onClose *1.1.8+*
put a function here for callback.
*Example:*
```javascript
ws.onClose = (webSocket, closeData) => {
    chat.log(closeData.reason);
}
```

## onError *1.1.8+*
put a function here for callback.
*Example:*
```javascript
ws.onClose = (webSocket, err) => {
    chat.log(err);
}
```

## closeData class *1.1.8+*
```js
class {
    this.code; //int status code
    this.reason; //string reason
    this.remote; //boolean

    constructor(code, reason, remote);
}
```