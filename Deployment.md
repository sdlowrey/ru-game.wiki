# Amazon Linux

_Current as of Amazon Linux AMI release 2015.09_

To deploy ru-game on an Amazon Linux EC2 instance, log in with SSH and execute the following commands:

    sudo yum install python34
    git clone https://github.com/sdlowrey/ru-game.git
    export PATH=$PATH:~/ru-game

Verify by running the game:

    ru-game