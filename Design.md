The initial design is very basic. The idea is to make a "functional sketch" to get a better idea of how things will work. 

# Constraints

For a first iteration, some additional constraints/requirements can be applied.

* one server (game) process, one client (player) process
* one game at a time (1 solution, 1 player, 1+ questions, 1 guess, 1 result)
* two queues: one for server requests and one for client responses
* the client sends its queue name in the Start message
* the server queue name is well-known and exists in the same namespace as the client
* a few solutions each with a few simple attributes
* basic question predicates: ==, <, >
* synchronous client UI
* scoreboard state maintained by client only for duration of execution

# Messages

Client and server communicate via messages.  A messages consists of a body and a few attributes.  The attributes are used mainly for game context.

    Message
      game
      type
      body

The attributes vary depending on game context. The *game* attribute is a unique identifier that helps the server to associate the message with a game when multiple games are in progress.  The *type* attribute indicates the operational purpose of the message.  For example, _start game_, _ask_, and _guess_ are client message types.

The body of the message contains user input and server responses.

# Client

- Get user name
- Initialize stats
- Run input loop

The  input loop reads a user command and executes the associated function.  If the command is not valid, the user is informed of the game state.   When user quits, the loop stops and a scoreboard is printed.  The process ends.

Each command is associated with a function.

    start()
      create client queue
      send start message (user name, user queue name)
      wait for response
      if response is ok: 
        init game stats
        set state to started
      else if timeout:
        print timeout message
      else: print response

    quit()
      if game not started:
        delete user queue
        print thanks
        exit input loop
      # else game in progress
      confirm quit
      send stop message
      wait for response
      if response ok: 
        print thanks
      else if timeout:
        print timeout message
      else: 
        print message
      print thanks
      delete user queue
      exit loop
    ask()
      get player input
      parse the input for validity
      save question
      send question and wait for response
      if response is boolean:
        print answer
        increment question count
      else if timeout: 
        print no response
      else: print response

    guess()
      get player input
      send guess
      wait for response
      if response is boolean: 
        print win/loss message
        set game state to done
      else if timeout: 
        print no response
      else: 
        print response

    stats()
      print player stats
      print all questions asked last game

# Server

The server creates a queue and then enters an input loop.  The loop polls the queue until a message is received, parses and validates the message, executes the associated function, and sends a response.  

When a quit message is received, the  and continue waiting.

Each message is associated with a function.

    start(user_name, user_queue)
      if game in progress: send error response and return
      create a new game instance for user+queue
      send game_id+user_id response
      set game state to started

    ask()
      validate game+user in progress
      parse question
      if invalid question: send error response and return
      increment question count
      determine answer
      send answer (with game+user)

    guess()
      validate game+user in progress
      parse guess
      determine correctness
      send win/loss response
      set game state to done