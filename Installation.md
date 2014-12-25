## Prerequisites
An instance of ElasticSearch (1.2+) and an instance of MongoDB running. They can either be localhost or installed elsewhere.  If they are installed elsewhere, then some configuration changes will be necessary as described below. See [Prerequisite Installs](prerequisite-installs).

## Installation

Installation of TQPortal entails extra steps since the TQTopicMap code is not in an npm repository. Thanks to a knowledgable friend, this sequence seems to work (I validated it on a Win7 box; also works on MacOS):

In some directory, perform these tasks.

    git clone https://github.com/KnowledgeGarden/TQPortal.git
    cd TQPortal/<br/>
    npm update<br/>
    cd node_modules<br/>
    npm i KnowledgeGarden/TQTopicMap<br/>

Now, the last line will fetch TQTopicMap from its GitHub repo and install it in TQPortal/node_modules.

We are not yet finished.

That's because the installation will now say <base>/node_modules/TQTopicMap -- that new directory must be renamed to **lower case**: <base>/node_modules/tqtopicmap<br/>.

We are almost done, though it might not be the case since we are updating the repo. Now, the file <base>/node_modules/tqtopicmap/config/logger.json must be modified as follows:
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

## Adding Content
TQPortal provides a _default administrator_. The purpose of _default administrator_ is purely that of _bootstrapping_ new users to also be administrators. _Default administrator_ **should not be used to create content**. That is because, while each user has a topic in the topic map, default user does not. An appropriate sequence for setting up a TQPortal installation is this:<br/><br/>
1. Boot the system<br/>
2. Sign Up as an owner of the system<br/>
3. Log In as default user<br/>
4. Use Admin function (list users) to add AdminCred to owner's user data<br/>
5. Log Out as default user<br/>
6. Log In as owner, now an Administrator of the site<br/>