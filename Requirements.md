# Intro

The ru-game is a simple client-server programming exercise.  For installation information, see [[Deployment]].

The initial challenge is stated in the following sections.

# Challenge

Implement a guessing game over Amazon Simple Queuing Service (SQS). SQS is a web service from AWS, so an AWS account will be required to complete this task. This project should easlly fit into the SQS free tier.

The guessing game is played by a human, talking to a game server. There should be two components: a client and a server. The client and server communicate with one another entirely over SQS. The client has the following operations:

* Start Game
* Ask Question
* Guess Answer

When the client calls "Start Game", it will start a new game with the server. The server will pick a "solution" for the game. For example, a solution might be "dog". 

The client can then ask Yes/No questions of the server using the "Ask Question" operation. For example, the client might ask "is it bigger than a toaster", to which the server would respond "yes" (for the solution "dog").

Once the user thinks they know what the solution is, they can guess using the "Guess Answer" operation. The server will tell them if they have won or not, and end the game.

Supporting things like multiple concurrent games, multiple users, score-boards, unit tests, and other neat features are great!

## Assumptions and Constraints

The client will be used by a human. It can either be a command line utility, an interactive prompt, or anything else that lets a user submit questions and guesses.

You can have a static and shared set of allowable questions and guesses. For examples, there might be a documented list of questions that the server can understand. (NLP or fuzzy matching gets bonus points)

You can assume that there is a limited number of things/attributes that the server knows about (For example, the server knows 10 solutions, and knows 5 properties about each solution). 

Feel free to pick your own constraints, but they should be documented.

