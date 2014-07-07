# TQPortal  (TopicQuests Portal Prototype)
In various pages here, I will describe the architecture, installation, and use of this platform.

Overall, the platform is intended to be a framework which supports _plug-in applications_. Its layout is broken into core and apps.
## Core
Core includes a variety of features, the binding feature called **Environment** (environment.js). The environment boots all necessary databases, which include:
* MongoDB for managing user authentications
* TopicMap, an instance of [TQTopicMap](https://github.com/KnowledgeGarden/TQTopicMap), our node.js-based topic map.




