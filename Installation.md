## Prerequisites
An instance of ElasticSearch (1.2+) and an instance of MongoDB running. They can either be localhost or installed elsewhere.  If they are installed elsewhere, then some configuration changes will be necessary as described below. See [Prerequisite Installs](prerequisite-installs).

## Installation

Installation of TQPortal entails extra steps since the TQTopicMap code is not in an npm repository. Thanks to a knowledgable friend, this sequence seems to work (I validated it on a Win7 box; also works on MacOS):

In some directory, perform these tasks.

    git clone https://github.com/KnowledgeGarden/TQPortal.git<br/>
    cd TQPortal/<br/>
    npm update<br/>
    npm i KnowledgeGarden/TQTopicMap<br/>

Now, the last line will fetch TQTopicMap from its GitHub repo and install it in TQPortal/node_modules.

We are not yet finished.

That's because the installation will now say <base>/node_modules/TQTopicMap -- that new directory must be renamed to **lower case**: <base>/node_modules/tqtopicmap<br/>.

We are almost done. Now, the file <base>/node_modules/tqtopicmap/config/logger.json must be modified as follows:
* from: "filename": "../logs/development.log",
* to: "filename": "./logs/development.log",

At that point, all configuration is complete based on these two assumptions:
* ElasticSearch is running on http://localhost:9200
* MongoDB is running on localhost

If either of those is different, then these files are important for modification:
* ElasticSearch: <base>/node_modules/tqtopicmap/config/config.json
* Mongo: <base>config/config.json has a mongo string to tweak.

### One more item!

<base>/node_modules/tqtopicmap/config/config.json <br/>
has a default admin and default admin password:<br/>
**Be sure to change those values to something to suit your needs**.

## Starting Up TQPortal
In a terminal window, go to the top level of your TQPortal repository, and tell Node to run TQPortal's server startup file:

    cd TQPortal
    node server.js

Then, in a browser, go to http://localhost:3000
