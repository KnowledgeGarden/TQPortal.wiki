A kind of log of activities.

### 20140708<br/>
Prior to today, an earlier version of this platform was uploaded to this repo. It was essentially a _textbook_ server system, based on the usual Express layouts. But, what is really desired is a _plug-in application framework_ such that there would be two sections to the system:
* a Core portion of the platform which takes care of user management, and provides common support features.
* an Applications portion, which is a directory with *.js files, each of which has a common signature for booting as an application.

The entire original codebase was replaced with this plugin framework. Today, for the first time, there are three applications which have just a bit of something to show, even if still buggy. They are:
* Blog, which allows to create blog posts, list them and view them. Each blog post can include tags.
* Tag, which allows to list and to view tags created during blogging
* User, which lists and displays members (users) who have signed up.  There be bugs in that view.
* Wiki, which simply displays an empty home page. Lots to do there.

