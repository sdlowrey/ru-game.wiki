# The Game

The ru-game (named for mathematicians [Alfréd Rényi](https://en.wikipedia.org/wiki/Alfr%C3%A9d_R%C3%A9nyi) and [Stanislaw Ulam](https://en.wikipedia.org/wiki/Stanislaw_Ulam) is a very simplistic take on [Twenty Questions](https://en.wikipedia.org/wiki/Twenty_Questions).  The solutions are limited and the ways in which you can ask questions are extremely limited.

The object is to guess the solution (chosen randomly by the server/player) by asking only questions that have a yes/no answer.  To make up for the limited query parsing capabilities, this game doesn't care how many questions you ask.  The game ends when you guess the answer -- right or wrong.

# The Components

The game consists of one executable which runs in one of two modes: client or server.  The client interacts with the user-player and the server is autonomous. The server should be started before the client.

The components communicate via Amazon Web Services Simple Queue Service, so an AWS account is required to run the game.

# Prerequisites

Before starting the game, you have to carry out the instructions in the [[Deployment]] guide.  Most importantly, the `deploy` script should be run.  It's small, and there's no harm in running it multiple times.

# Starting the Server

Before starting the server, you should be in a Python2.7 environment ([issue 4](https://github.com/sdlowrey/ru-game/issues/4)).

Star the server with the following commands:

    cd ru-game
    ./ru-game --server

The server logs its output to the console.  If you see the `Ready` message, then the server is polling the input queue for messages.

# Starting the Client

# Playing a Game

# Stopping the Server
