# Simple Case Constraints
* one server (game) process, one client (player) process
* one game at a time (1 solution, 1 player, 1+ questions, 1 guess, 1 result)
* two queues (server_in and server_out)
* client and server get the queue urls by name
* a few solutions each with a few simple attributes
* basic question predicates: ==, <, >
* synchronous client UI
* scoreboard state maintained by client only for duration of execution
