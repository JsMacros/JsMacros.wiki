# *1.1.9+*
the Websocket2 class extends [WebSocketAdapter](https://takahikokawasaki.github.io/nv-websocket-client/com/neovisionaries/ws/client/WebSocketAdapter.html)


## Websocket2(String) *1.1.9+*
*Example:* `new Websocket2(address)`

Initialize, to call this it is easiest to refer to [Request](https://github.com/wagyourtail/JsMacros/wiki/Request-Functions).

## onConnect *1.1.9+*
put a function here for callback.
*Example:*
```javascript
// headers is a map of String, List<String>

ws.onConnect = (webSocket, headers) => {
    chat.log(headers);
}
```

## onTextMessage *1.1.9+*
put a function here for callback.
*Example:*
```javascript
ws.onTextMessage = (webSocket, message) => {
    chat.log(message);
}
```

## onDisconnect *1.1.9+*
put a function here for callback.
*Example:*
```javascript
ws.onDisconnect = (webSocket, disconnect) => {
    chat.log(closeData.reason);
}
```

## onError *1.1.9+*
put a function here for callback.
*Example:*
```javascript
ws.onClose = (webSocket, err) => {
    chat.log(err);
}
```

## onFrame *1.1.9+*
put a function here for callback.

frame is of the [WebSocketFrame](https://takahikokawasaki.github.io/nv-websocket-client/com/neovisionaries/ws/client/WebSocketFrame.html) type

*Example:*
```javascript
ws.onFrame = (webSocket, frame) => {
    chat.log(frame);
}
```


## connect() *1.1.9+*
A function that tells the websocket to connect

returns `this` object
```javascript
ws.connect()
```

## close() *1.1.9+*
A function that tells the websocket to close

returns `this` object
```javascript
ws.close()
```

## close(closeCode) *1.1.9+*
A function that tells the websocket to close with a specified close code

returns `this` object
```javascript
ws.close(1) // closes the connection with close code 1
```

## sendText(text) *1.1.9+*
A function that sends a text message to the websocket

returns `this` object
```javascript
ws.sendText("text")
```

## getWs() *1.1.9+*
A function that returns the NeoVisionaries [WebSocket](https://takahikokawasaki.github.io/nv-websocket-client/com/neovisionaries/ws/client/WebSocket.html) object
```javascript
realWs = ws.getWs()
```


## Disconnect class *1.1.9+*
```js
class {
    this.serverFrame; //frame from server if it exists
    this.clientFrame; //frame from client always exists
    this.isServer; //boolean whether or not the remote server disconnected you

    constructor(serverFrame, clientFrame, isServer);
}
```