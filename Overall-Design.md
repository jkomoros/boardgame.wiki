# Overall Architecture

boardgame is a framework that makes it easy to write boardgames on the web that can be played in realtime, or fall back on notifcations if the other user isn't there.

The server, written in Go, is canonical. It maintains the *game state*, which is modified by *moves* that are proposed by users or other events. The client receives updates when a move has been made and updates the UI.

# Games and States

A game consists of a particular game among 1 or more real players, and possibly some AI players. A *game state* represents the entirety of the semantically relevant state of the game. (Different games will be modeled differently, but anything that _could_ be relevant information for other players will need to be captured in the state). A game state can be serialized as a JSON data object, which fully represents the state.

The game state is comprised entirely of 1 or more *UserStates*. Each UserState represents the semantically complete information representing that user's state. The first user (#0) is a special user called GameMaster, whose state represents key information that does not make sense to encode in any single user's game state. For example, the state of the card draw and discard decks make sense to encode here. Which player ID is the current player is also often encoded here.

The other UserStates are all the same type of object, with the same properties and fields as one another. They are in slots 1 and above.

#Hidden information

#Moves

# Components

# Client-side architecture

_TODO: use React?_

#Go implementation patterns