# The Game

The ru-game (named for mathematicians [Alfréd Rényi](https://en.wikipedia.org/wiki/Alfr%C3%A9d_R%C3%A9nyi) and [Stanislaw Ulam](https://en.wikipedia.org/wiki/Stanislaw_Ulam) is a very simplistic take on [Twenty Questions](https://en.wikipedia.org/wiki/Twenty_Questions). All of the solutions come from a certain category, which in this edition is *current Olympic sports*.  

The solutions are limited and the ways in which you can ask questions are (super) limited. You can ask about things related to the actions that take place or things that are used in Olympic sports.  If the server is not sure what you're asking, it will simply respond with "no". Lies are entirely possible (but never intentional).

The object is to guess the solution (chosen randomly by the server/player) by asking only questions that have a yes/no answer. To make up for the limited query parsing capabilities, this game doesn't care how many questions you ask.  The game ends when you guess the answer -- right or wrong.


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

The client employs a basic CLI to communicate with the user.  Run it from a shell prompt (MacOS or Linux) like this:

   cd ru-game
   ./ru-game

The client will create a new response queue and wait for further commands. Read the intro and enter `?` or `help` to see a list of commands.

# Playing the Game

## Starting a Game

The client is not in game mode until you enter the `start` command.  When you do, the client tells the server to pick a random solution. At this point, you are ready to ask questions.

## Asking Questions

To ask a question, enter the `ask` command. You will be prompted to ask a question.  Once you ask the first question, you can just type `Enter` to ask another.  

Questions do not have to be grammatically correct. The question evaluator is pretty stupid, so all you really have to do is enter a property that you think the answer might have.  For example, if you suspect the answer involves running, just enter "run".  Feel free to create lavish questions, but the only thing that matters is the grammatical stem of the word.

## Guessing

When you think you have the answer, enter the `guess` command. Your future will be decided in an instant.

The game ends when you make a guess.  You can start another right away.

# Stopping the Server

The server can be stopped by pressing `ctrl-c` in the console window that it's attached to.  This interrupt will be handled gracefully.  The AWS queue will be deleted and the process will shutdown.

Because of Amazon SQS policy, the server cannot be re-started for about one minute.  If you try, the process will inform you of this restriction and then exit.