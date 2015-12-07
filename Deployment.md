# Amazon Linux

_Current as of Amazon Linux AMI release 2015.09_

These instructions assume you are deploying on a fresh Amazon Linux 2015.03 (or later) t2.micro instance but should work fine on any Linux/Mac system with virtualenv installed.  (I tested with the server running on EC2 and the client on a Mac.)

The client and server both require AWS access, so you need a credentials file (~/.aws/credentials) with valid account info and a default region.

## Running the Server

1. Confirm that ~/.aws/credentials is installed and correct.
1. Unpack the ru-game git repo
1. Run the following commands

    cd ru-game
    ./deploy
    ./ru-game --server

## Running the Client

Same as the previous section, but omit the --server option.


