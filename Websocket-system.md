<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [Registering websocket listeners in an Iris module](#registering-websocket-listeners-in-an-iris-module)
- [Sending socket messages to users](#sending-socket-messages-to-users)
- [Hooks that fire after sockets are connected/disconnected](#hooks-that-fire-after-sockets-are-connecteddisconnected)
- [Authenticating websockets when on an external site](#authenticating-websockets-when-on-an-external-site)
- [Reading the authPass from a socket](#reading-the-authpass-from-a-socket)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

Iris uses socket.io to send and receive websocket messages. Socket connections are managed by the Iris auth and sessions system allowing specific messages to be sent to specific users.

## Registering websocket listeners in an Iris module

An iris module's registerSocketListener function can be used to listen to an incoming socket event. It takes the name of the socket event to listen for and a callback function which contains both the socket calling it and the data in the original socket event.

```javascript

iris.modules.mymodule.registerSocketListener("myMessage", function(socket,data){

  socket.emit("received", data); //Sends the data back to the socket that sent it with a received message

})

```

## Sending socket messages to users

The iris.sendSocketMessage function can be used to send a message to a list of user ids or all connected users.

This takes three parameters.

* An array of userids. The string "*" is a wildcard that sends to all users. "anon" sends to all anonymous users.
* The name of the socket message to send.
* Data to send with the message.

```
iris.sendSocketMessage(["*"], "entityCreate", data[0]);

```

## Hooks that fire after sockets are connected/disconnected

* hook_socket_connect
* hook_socket_disconnected

## Authenticating websockets when on an external site

When on an Iris site itself, authentication cookies manage socket authentication. On an external site using the Iris API you will need to pair manually.

If you wish to authenticate a web socket connection to use a particular Iris userid you will need to use the API to make an access token and then send a `pair` event with a credentials object containing this data.

For example:

```javascript

iris.credentials = {
  "userid": YOURUSERID
  "token": YOURUSERTOKEN,
};

var socket = io(iris.server);

socket.on("connect", function () {

  if (iris.credentials.userid) {

    socket.emit('pair', {
      credentials: iris.credentials
    });

  } else {
    
    console.log("Anonymous connected with Iris")
    
  }

});

```

## Reading the authPass from a socket

You can read a user's authPass for a connected socket by looking at the socket object of the connection. It should have a `socket.authPass` property.

```javascript

iris.modules.mymodule.registerSocketListener("myMessage", function(socket,data){

    if(socket.authPass && iris.modules.auth.globals.checkPermissions(["my permission"], socket.authPass)) {

    socket.emit("message", data);

    } else {

      socket.emit("access denied", data);        

    }

})

```