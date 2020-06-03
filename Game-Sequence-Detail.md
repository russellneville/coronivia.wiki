## Overview
This documents the server side GameRoom sequence and the state machine that is maintained within. As one would expect, each GameRoom maintains its own state internal to its instance. All actions are relative to the context of a GameRoom and the Players, Rounds and Questions therein.

The chosen architecture assumes that the server side will be in charge of **everything**. This includes the real-time timers that are being broadcast to the clients each second. It has been observed that this is likely not the most scalable architecture. Some testing will be done to see how this server-driven timing architecture performs. This document's author hopes that socket.io will be performant and stable enough to provide a good game experience. If not, the game will be refactored to move the timer functionality to the client, with some reasonable leeway ( a few seconds) during the answer phase to account for possible lag and drift.

The general game state management proceeds as follows.  A timer is started and broadcast to the clients. At the end of the timer, a callback function is invoked, which kicks off the next step in the game.  This is rinsed and repeated until the end game is reached, the game is cancelled, or all players have disconnected. 

**CAVEAT:** As with all documentation, this will likely be out-of-date moments after it's saved.  Check the source of the [coronivia-server.js](https://github.com/coolcoastcat/coronivia/blob/master/coronivia-server.js) for the actual implementation.

## Details
The following is the bare bones sequence. Validation steps are skipped for brevity. As stated above, check the  [source](https://github.com/coolcoastcat/coronivia/blob/master/coronivia-server.js) for every detail.  Each event below is issued to all Players in the room.

1. The entire sequence is initiated by the Owner's Game client issuing a `start-game` event. 
1. The server creates a timer with a 5 second countdown, emitting a `countdown` event and announcing the game is about to start
1. Each second, a `countdown` event is emitted, displaying the countdown to users
1. On timer expiration, the callback invokes the GameRoom.startRound() method.
1. startRound() calls getNextRound(), if hasMoreRounds(), to get the Round number and questions. 
1. startRound()  creates a timer to display the Round number, emitting a `timer` event. In this case, Round 1 for 3 seconds, and no countdown timer displayed.
1. On timer expiration, the callback invokes the Round.start()
1. Round.start() calls getNextQuestion() if Round hasMoreQuestions() on the GameRoom.currentRound() which returns a Question. 
1. Round.start() calls Round.sendRoundQuestion(Question) 
1. sendRoundQuestion() emits a `question` event to send the question
1. sendRoundQuestion() creates a timer for 15 seconds, emitting a `countdown` event with the current seconds
1. Each second, a `countdown` event is emitted, displaying the countdown to Players
1. Players answer questions, emitting, `answer` events.
1. The server scores the answers and increments the Player objects scores, if warranted. Players who failed to answer by countdown expiration receive 0 points.
1. On countdown expiration, Game.sendRoundQuestion() is called. 
1. If Round hasMoreQuestions() is false, Game.endRound() is called, otherwise, the previous 5 steps are repeated until no more questions remain and endRound() is called.
1. endRound() emits a `player-change` event, sending player and score updates.
1. endRound() emits a `show-scores` event, causing the scores to be displayed for the Round
1. endRound() calls startRound() and the round cycle begins again.
1. if GameRoom.hasMoreRounds() is false, startRound() invokes GameRoom.endGame()
1. endGame() emits a `game-ended` event. The Player with the highest score is highlighted as the winner



