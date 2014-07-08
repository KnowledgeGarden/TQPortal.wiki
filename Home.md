# TQPortal  
## TopicQuests Portal Prototype Background
In various pages here, I will describe the architecture, installation, and use of this platform.

Overall, the platform is intended to be a framework which supports _plug-in applications_. Its layout is broken into server, core and apps.
## Server
server.js is the boot file. It brings up core, then it boots all applications in the _apps_ directory.

## Core
Core includes a variety of features, the binding feature called **Environment** (environment.js). The environment boots all necessary databases, which include:
* MongoDB for managing user authentications
* TopicMap, an instance of [TQTopicMap](https://github.com/KnowledgeGarden/TQTopicMap), our node.js-based topic map.

## APPS
The system is being crafted with a variety of applications, each an experiment, only a few implemented as this is being written. Of note is the blog.js Blog platform.

Each application is responsible for adding its routing function to the Express system application, and to tend its models and views. This system uses Handlebars for templates, and each app expects to have its _viewname_.handlebars in the /views directory.




