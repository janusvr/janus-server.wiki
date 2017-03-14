# Installation
## Linux
### Requirements
#### Node.js
You will need Node.js version 6.x or above. You can find instructions for installing Node.js at this link: https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions
#### Git
To install git: 

`apt-get install git-core -y`
#### Presence Server
First, clone the source from the git repo:

    git clone https://github.com/janusvr/janus-server.git

Next, change to the directory and make a copy of the example config, and call it "config.js"

    cd janus-server
    cp config-example.js config.js
## Windows