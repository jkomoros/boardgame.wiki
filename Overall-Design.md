# Overall Architecture

boardgame is a framework that makes it easy to write boardgames on the web that can be played in realtime, or fall back on notifcations if the other user isn't there.

The server, written in Go, is canonical. It maintains the *game state*, which is modified by *moves* that are proposed by users or other events. The client receives updates when a move has been made and updates the UI.

# Game, States, and Moves

# Components

# Client-side architecture

_TODO: use React?_