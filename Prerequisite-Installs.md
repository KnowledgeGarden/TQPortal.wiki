For TQPortal to run, the following three applications must be installed and running:
* Node.js
* MongoDB
* Elastic Search

This page describes how to install these three apps. Example code comes from an install on MacOS (Mavericks) - details will vary on other platforms.

# Node
The Node home page is [nodejs.org](http://nodejs.org).

Clicking the big green INSTALL button will download the Node installer package: `node-v0.10.33.pkg`.

Double-click this to run the installer. Select "Install for all users". You should end up with the following message:

    Node was installed at
    /usr/local/bin/node
    npm was installed at
    /usr/local/bin/npm

Make sure that /usr/local/bin is in your $PATH (echo $PATH). You may want to check and possibly edit ~/.bash_profile to add /usr/local/bin to your $PATH. In Terminal (or iTerm):

    $ which npm
    /usr/local/bin/npm
    $ npm -version
    1.4.28
    $ which node
    /usr/local/bin/node
    $ node --version
    v0.10.33

The node web page provides a simple startup script for node: example.js. In some directory (dev_play in my case), create an example.js file with the startup code. 

    $ cd dev_play
    $ ls
    node_example.js
    $ node example.js
    Server running at http://127.0.0.1:1337/ 

This starts Node running. Control-C will terminate the Node process.

# MongoDB

Two relevant web pages are:

[docs.mongodb.org/manual/tutorial/getting-started/](http://docs.mongodb.org/manual/tutorial/getting-started/)  

[docs.mongodb.org/manual/tutorial/install-mongodb-on-os-x/](http://docs.mongodb.org/manual/tutorial/install-mongodb-on-os-x/)

I chose to use `brew` to install MongoDB.

    $ brew update
    $ brew install mongodb
    $ which mongod
    /usr/local/bin/mongod

MongoDB needs a data directory, by default located at /data.

    $ cd /
    $ sudo mkdir data
    $ sudo chmod u=rwx,g=rwx data
    $ cd data
    $ mkdir db
    $ ls -l
    total 0
    drwxr-xr-x  2 szpak  wheel  68 11 Nov 15:33 db

To run MongoDB:

    $ mongod
    mongod --help for help and startup options
    ....
    2014-11-11T15:36:10.789-0400 [initandlisten] waiting for connections on port 27017

# Elastic Search

Go to [www.elasticsearch.org/overview/elkdownloads/](http://www.elasticsearch.org/overview/elkdownloads/).

Right-click [download.elasticsearch.org/elasticsearch/elasticsearch/elasticsearch-1.4.0.zip](https://download.elasticsearch.org/elasticsearch/elasticsearch/elasticsearch-1.4.0.zip) to Save As into some directory.

Double-click the zip file to expand it into a folder with Elastic Search.

In Terminal,

    $ cd elasticsearch-1.4.0
    $ bin/elasticsearch
    ....
    [2014-11-11 15:49:44,697][INFO ][gateway                  ] [Myron MacLain] recovered [0] indices into cluster_state

Elastic Search is now running.

# Tips

In iTerm, open one tab each for Node, MongoDB, and Elastic Search.

To start TQPortal:
* start MongoDB
* start Elastic Search
* cd to the top level of your TQPortal directory, and start Node

Start Node with the TQPortal initialization script:

    $ cd TQPortal
    $ node server.js

See [Installation](installation) for more details.
