the WebSocket class extends [WebSocketClient](https://github.com/TooTallNate/Java-WebSocket/blob/master/src/main/java/org/java_websocket/client/WebSocketClient.java)


## WebSocket(String)
*Example:* `new WebSocket(uri)`

Initialize, to call this it is easiest to refer to [Request]().

## onOpen
put a function here for callback.
*Example:*
```javascript
ws.onOpen = (webSocket, handshake) => {
    chat.log(handshake.getHttpStatusMessage());
}
```

## onMessage
put a function here for callback.
*Example:*
```javascript
ws.onMessage = (webSocket, message) => {
    chat.log(message);
}
```

## onClose
put a function here for callback.
*Example:*
```javascript
ws.onClose = (webSocket, closeData) => {
    chat.log(closeData.reason);
}
```

## onError
put a function here for callback.
*Example:*
```javascript
ws.onClose = (webSocket, err) => {
    chat.log(err);
}
```

## closeData class
```js
class {
    this.code; //int status code
    this.reason; //string reason
    this.remote; //boolean

    constructor(code, reason, remote);
}
```