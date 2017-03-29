# Installation
## Linux (Debian/Ubuntu)
*Tested on Ubuntu Server 16.04*

### Requirements
You will need Node.js version 6.x or above. You can find instructions for installing Node.js in Ubuntu or Debian at this link: https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions

Install git: 

    $ sudo apt-get install git-core -y
#### Presence Server
First, clone the source from the git repo:

    $ git clone https://github.com/janusvr/janus-server.git

Next, change to the directory and install the required node modules:

    $ cd janus-server

    $ npm install

make a copy of the example config, and call it "config.js"

    $ cp config-example.js config.js

Now you have to set up SSL certificates. 

*If you do not possess an SSL certificate for your server*, you can generate a self-signed key by running the "generate_key_ni" script included with the source code:

    $ ./generate_key_ni

*If you do possess an SSL certificate for your server*, you can make a `/cert` sub-directory inside of the `/janus-server` source and copy your certs into there, then find and edit the following values in config.js to match your files:

    ssl: {
        port: 5567,
        options: {
            ca: splitca('cert/cabundle.pem'),
            key: fs.readFileSync('cert/server-key.pem'),
            cert: fs.readFileSync('cert/server-cert.pem'),
        }
    },

Please note that running a self-signed certificate may cause some issues with the JanusWeb client (especially on mobile), but should not affect the native client.

You should now be able to run the server:
    node server.js

Make sure that the following ports are open: 5566, 5567

## Windows (WIP, not finished)
*Tested on Windows 10*

### Requirements
You will need Node.js version 6.x or above. You can the Node.js installer for Windows at this link: https://nodejs.org/en/#download

You will also need Git: https://git-scm.com/download/win

### Install Presence Server
    C:\> git clone https://github.com/janusvr/janus-server.git
    C:\> cd janus-server
    C:\janus-server> npm install
    C:\janus-server> copy config-example.js config.js



