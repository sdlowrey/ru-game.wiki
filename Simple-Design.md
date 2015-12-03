# Basic Synchronous Client

## Constraints
* one server (game) process, one client (player) process
* one game at a time (1 solution, 1 player, 1+ questions, 1 guess, 1 result)
* two queues (server_in and server_out)
* client and server get the queue urls by name
* a few solutions each with a few simple attributes
* basic question predicates: ==, <, >
* synchronous client UI
* scoreboard state maintained by client only for duration of execution

## Client

- Get user name
- Initialize stats
- Run input loop

The  input loop reads a user command and executes the associated function.  If the command is not valid, the user is informed of the game state.   When user quits, the loop stops and a scoreboard is printed.  The process ends.

Each command is associated with a function.

    start() 
      send start message
      wait for response
      if response is ok: 
        init game stats
        set state to started
      else if timeout:
        print timeout message
      else: print response

    quit()
      if game not started:
        print thanks and exit input loop
      # else game in progress
      confirm quit
      send stop message
      wait for response
      if response ok: 
        print thanks
        exit input loop
      if timeout: 
        print something and exit loop
      else: 
        print message and thanks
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

## Server

The server runs in an input loop that reads an incoming message, executes the associated function, and sends a response.  When a quit message is received, delete the game instance and continue waiting.

Each message is associated with a function.

    start()
      if game in progress, respond and return
      create user id if new name
      send game+user response
      set game state to started

    ask()
      validate game+user in progress
      if invalid: send error response and return
      parse question
      if invalid: send error response and return
      increment question count
      determine answer
      send answer (with game+user)

    guess()
      validate game+user in progress
      parse guess
      determine correctness
      send win/loss response
      set game state to done