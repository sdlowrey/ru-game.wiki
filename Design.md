The initial design is very basic. The idea is to make a "functional sketch" to get a better idea of how things will work. 

# Constraints

For a first iteration, some additional constraints/requirements can be applied.

* one server (game) process, multiple client (player) process
* one shared queue for server requests
* clients create and provide a response queue
* the client sends its queue name in the Start message
* the server queue name is well-known and exists in the same namespace as the client
* questions and guesses are only scanned for a known property words
* no comparatives are allowed (e.g., "is it more than 12 feet tall?")
* synchronous client UI
* no scoreboard

# Messages

Client and server communicate via messages.  A messages consists of a body and a few attributes.  The attributes are used mainly for game context.

    Message
      type
      game
      user
      body

The attributes vary depending on game context. The *type* attribute indicates the operational purpose of the message.  For example, _start game_, _ask_, and _guess_ are client message types.  The *game* attribute is a unique identifier that helps the server to associate the message with a game when multiple games are in progress.  The *user* attribute is a random integer chosen by the client when it starts.  (Possible ID conflict there.)

The *body* of the message contains whatever the message type requires.  It will contain the string "null" if unused. 

# Client

The client creates a "game" instance on start up.  The game is just a state machine that interacts with the server game.

The client UI is a command line interface.  The input loop reads user commands and executes the associated client game function.  If the command is not valid, the user is informed of the game state.   When user quits, the loop stops and the UI exits.

Each command is associated with a function.

    start()
      create client queue
      send start message (user name, user queue name)
      if response is ok: 
        set state to started
      else if timeout:
        print timeout message
      else: print response

    quit()
      if game not started:
        delete client queue
        exit
      send stop message
      wait for response
      delete user queue
      exit
    ask()
      get player input
      scan input for validity
      send question and wait for response
      print answer

    guess()
      get player input
      send guess
      wait for response
      if response is boolean: 
        print win/loss message
        set game state to done
      else: 
        print response

    stats()
      print player stats
      print all questions asked last game

# Server

The server creates a queue and then enters a polling loop.  The loop polls the input queue until a message is received. It validates the message, executes the associated function, and sends a response.  

When a quit message is received, the  and continue waiting.

