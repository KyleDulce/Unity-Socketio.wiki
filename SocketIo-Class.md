# SocketIo Class
namespace: KyleDulce.SocketIo

This class acts as a general Socket and [SocketIo Client](https://socket.io/docs/v4/client-api) manager. 
**Note all properties and methods are static**

## Properties

Properties | Type | Notes 
--- | --- | ---
protocol | byte | The protocol revision number. Note that when using webgl, the protocol number is what `io.protocol` returns, see [here](https://socket.io/docs/v4/client-api) for more information. When not in webgl, the protocol number is currently 5 (the protocol used by the [socket.io-client-csharp by doghappy](https://github.com/doghappy/socket.io-client-csharp) library). See [here](https://github.com/socketio/socket.io-protocol) for more information on the SocketIo Protocol.

## Methods

Method Name | Return Type | Parameters | Notes
--- | --- | --- | ---
establishSocketConnection | [Socket](https://github.com/KyleDulce/Unity-Socketio/wiki/Socket-Class) | (string Url, string options) | Establishes a Socket connection with specified Url and SocketIo options. **Note: Options only works on webgl builds.**
establishSocketConnection | [Socket](https://github.com/KyleDulce/Unity-Socketio/wiki/Socket-Class) | (string Url, string options) | Establishes a Socket connection with specified Url without options. 
removeSocket | void | (int id) | Disables, disconnects, and removes a Socket from memory. 
TryGetSocketById | bool | (int id, out Socket soc) | Finds Socket using specified id and puts it on soc. Returns whether or not Socket was found. 
findSocketWithConnId | [Socket](https://github.com/KyleDulce/Unity-Socketio/wiki/Socket-Class) | (string id) | Finds and returns Socket using specified connection id. Returns null if Socket was not found. 