## Coronivia Project Docs
We'll try to be light on producing immediately-out-of-date artifacts. However, a few level-setting diagrams will foster a shared vision of the game model.

### Object Diagram
![](https://github.com/coolcoastcat/coronivia/blob/master/docs/coronivia.png)

### API

While the following still exists as of v0.0.2, it has been deprecated by a socket.io event implementation.

    /api/create-game
    Initializes a new game.
    @param: req.params.amount  optional The number of questions to retrieve per round.  Defaults to 10 if not specified.
    @param: req.params.rounds optional The number of rounds for which to receive questions. Defaults to 1 if not specified.
    @return: res.send sends JSON as a resonse to the call. No explicit return.

    /api/add-player
    Takes a GameRoom name a player name and adds the player to the game.
    @param roomname The room to start playing.
    @param player  The player name to add to the room.
    @returns JSON game_status: If success, player is added to the room. If failed, error message.

    /api/remove-player
    Takes a GameRoom name a player name and removes player from the game.
    @param roomname The room to exit.
    @param player  The player name to remove from the room.
    @returns JSON game_status: If success, player is removed from the room. If failed, error message.

    /api/start-game
    Takes a GameRoom name and ownerID and moves it from the 'WAITING' state to 'PLAYING' state.
    @param roomName The room to start playing.
    @param ownerID  The ID to validate if this request comes from the room owner.
    @returns JSON game_status: If success, GameRoom is set to PLAYING. If failed, error message.

    /api/end-game
    Takes a GameRoom name and ownerID and removes the game from the server.
    @param roomName The room to be removed.
    @param ownerID  The ID to validate if this request comes from the room owner.
    @returns JSON game_status: removed or failed. If success, room name. If failed, error message

    /api/list-games
    List all games on the server. Returns the room name, the create date, players and status

In game mode, API calls to advance the game require two pieces of information to secure the calls from random access and to ensure only the Owner of the Game can advance the room:

* Room Name - This uniquely identifies the room on the server
* Owner ID - This is a randomly generated GUI that is returned to the Owner's client

Both of these items are created when the room is created.

## Resources
[Learning Shout outs](Learning-Shout-Outs)
