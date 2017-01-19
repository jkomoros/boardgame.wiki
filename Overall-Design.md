# Overall Architecture

boardgame is a framework that makes it easy to write boardgames on the web that can be played in realtime, or fall back on notifcations if the other user isn't there.

The server, written in Go, is canonical. It maintains the *game state*, which is modified by *moves* that are proposed by users or other events. The client receives updates when a move has been made and updates the UI.

# Game, States, and Moves

A game consists of a particular game among 1 or more real players, and possibly some AI players. A *game state* represents the entirety of the semantically relevant state of the game. (Different games will be modeled differently, but anything that _could_ be relevant information for other players will need to be captured in the state). A game state can be serialized as a JSON data object, which fully represents the state.

# Components

# Client-side architecture

_TODO: use React?_