# Socket Class
namespace: KyleDulce.SocketIo

This class represents a Socket Connect. For the socket to be functional, it must be created using the [SocketIo.establishSocketConnection]() method. 

## Constructors
**Note: Do not use constructors, see [SocketIo.establishSocketConnection](https://github.com/KyleDulce/Unity-Socketio/wiki/SocketIo-Class#methods)

Parameters  | Notes
--- | --- 
(int id) | Creates Socket Object with specified Id (Note: WebGl Projects only).
(int id, SocketIOClient.SocketIO client) | Creates Socket Object with specified Id and SocketIO client.

## Properties

Property | Type | Notes
--- | --- | ---
id | int | The unique identifier used by the library to identify sockets.
connectionId | string | An unique identifier for the socket session. See [SocketIo Documentation](https://socket.io/docs/v4/client-api).
connected | boolean | Whether or not the socket is connected. See [SocketIo Documentation](https://socket.io/docs/v4/client-api).
disconnected | boolean | Whether or not the socket is disconnected. See [SocketIo Documentation](https://socket.io/docs/v4/client-api).
disabled | boolean | **Note: Note currently used.** Used internally when removing the socket. Will disable the object. 

## Methods

Method name | Return Type | Parameters | Note
--- | --- | --- | ---
connect | Socket | () | Starts Connection to socket io server to ip that the socket has been assigned in [SocketIo.establishSocketConnection](https://github.com/KyleDulce/Unity-Socketio/wiki/SocketIo-Class#methods). Returns itself for chaining methods.
open | Socket | () | Alias to connect(). See connect()
disconnect | Socket | () | Disconnects Socket from the server. Returns itself for chaining methods.
close | Socket | () | Alias to disconnect(). See disconnect().
emit | Socket | (string ev, string data) | Emits an event (specified as ev) with a string as data.
on | Socket | (string ev, Action<string> callback) | Adds a listener for an event (specified as ev) from the server.
off | Socket | (string ev, Action<string> callback = null) | Removes a specified listening for an event (specified as ev). If no event is given, all listeners for the given event is removed. 
onAny | Socket | (Action<string> callback) | Adds a catch-all listener to the Socket for every event.
offAny | Socket | (Action<string> callback = null) | Removes the specified catch-all listener. If no listener is provided, all catch-all listeners will be removed.
disableSocket | void | () | Disconnects and Disables the Socket. This is not reversible. See disabled property.
InvokeEvent | void | (string ev, string data) | Invokes a certain event (specified as ev) with specified data as a string. 