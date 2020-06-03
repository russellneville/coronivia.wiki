## Overview
This documents the server side GameRoom sequence and the state machine that is maintained within. As one would expect, each GameRoom maintains its own state internal to its instance. All actions are relative to the context of a GameRoom and the Players, Rounds and Questions therein.

The chosen architecture assumes that the server side will be in charge of **everything**. This includes the real-time timers that are being broadcast to the clients each second. It has been observed that this is likely not the most scalable architecture. Some testing will be done to see how this server-driven timing architecture performs. This document's author hopes that socket.io will be performant and stable enough to provide a good game experience. If not, the game will be refactored to move the timer functionality to the client, with some reasonable leeway ( a few seconds) during the answer phase to account for possible lag and drift.

The general game state management proceeds as follows.  A timer is started and broadcast to the clients. At the end of the timer, a callback function is invoked, which kicks off the next step in the game.  This is rinsed and repeated until the end game is reached, the game is cancelled, or all players have disconnected. 

CAVEAT: As with all documentation, this will likely be out-of-date moments after it's saved.  Check the source of the [coronivia-server.js](https://github.com/coolcoastcat/coronivia/blob/master/coronivia-server.js) for the actual implementation.

## Details
The entire sequence is initiated by the Owner's Game client issuing a `start-game` event. 

