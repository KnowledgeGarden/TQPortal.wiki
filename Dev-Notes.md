A kind of log of activities.

### 20140709<br/>
Dropped in a shell for Conversation App; this will be a structured conversation app, similar to the blog, except that each conversation can be a tree-structured collection of blog-like posts, each taking a different node type, such as Question, Answer, and so forth.

Added the **isPortalPrivate** boolean to each app's signature. This is defined in the **config.json** file. Now, it is possible to boot an entirely private instance of the portal.

Long day for development.  Bugs pulled off topic.handlebars in order to get pivots working. Pivots let a topic view pivot to that topics tags, related documents or related users.

Added tabs to the topic view.One tab is the topic itself. Another is the _source_ of the topic itself, and the third is a not-yet-developed Relations tab.

Source tag shows the JSON representation of the entire topic being viewed. This is most useful in system development to see what, precisely, the topic map returned.

### 20140708<br/>
Prior to today, an earlier version of this platform was uploaded to this repo. It was essentially a _textbook_ server system, based on the usual Express layouts. But, what is really desired is a _plug-in application framework_ such that there would be two sections to the system:
* a Core portion of the platform which takes care of user management, and provides common support features.
* an Applications portion, which is a directory with *.js files, each of which has a common signature for booting as an application.

The entire original codebase was replaced with this plugin framework. Today, for the first time, there are three applications which have just a bit of something to show, even if still buggy. They are:
* Blog, which allows to create blog posts, list them and view them. Each blog post can include tags.
* Tag, which allows to list and to view tags created during blogging
* User, which lists and displays members (users) who have signed up.  There be bugs in that view.
* Wiki, which simply displays an empty home page. Lots to do there.

