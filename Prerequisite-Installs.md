For TQPortal to run, the following three applications must be installed and running:
* Node.js
* MongoDB
* Elastic Search

This page describes how to install these three apps. Example code comes from an install on MacOS (Mavericks).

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
