# Coronivia Project Docs
We'll try to be light on producing immediately-out-of-date artifacts. However, a few level-setting diagrams will foster a shared vision of the game model.

## Object Diagram
![](https://github.com/coolcoastcat/coronivia/blob/master/docs/coronivia.png)

## API

The client / server API is built on socket.io and consists of a persistent connection through which events are emitted by both client and server. Event listeners are registered using socket.on('event',data) and are emitted from the client using `socket.emit('event',data)` and most commonly from the server using `io.to(roomname).emit('event',data)`


### Client Emitted Events

    **JoinGame.jsx**
    Event: 'join' Data: player name, roomname, playerID

### Server Emitted Events
    



## Resources
[Learning Shout outs](Learning-Shout-Outs)
