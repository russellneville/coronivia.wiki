## Coronivia Project Docs
We'll try to be light on producing immediately-out-of-date artifacts. However, a few level-setting diagrams will foster a shared vision of the game model.

### Object Diagram
![](https://github.com/coolcoastcat/coronivia/blob/master/docs/coronivia.png)

### API
`/api/create-game`


`/api/add-player`


`/api/remove-player`

`/api/start-game`

`/api/end-game`

`/api/list-games`

In game mode, API calls to advance the game require two pieces of information to secure the calls from random access and to ensure only the Owner of the Game can advance the room:

* Room Name - This uniquely identifies the room on the server
* Owner ID - This is a randomly generated GUI that is returned to the Owner's client

Both of these items are created when the room is created.

## Resources
[Learning Shout outs](Learning-Shout-Outs)
