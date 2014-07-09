The file **config.json** looks like this (at present):

`{`
	`"server":"localhost",`
	`"port":"3000",`
	`"defaultadminemail":"admin@topicquests.org",`
	`"defaultadminpwd":"testuser!",`
	`"portalIsPrivate": false`
`}`

The file defines these:
* The Server host
* The port
* A default aministrator email and password (change any of those) ((not implemented yet))
* Privacy setting for the entire portal.

### Portal privacy
If false, the entire portal is available for browsing. In general, some apps, e.g. Admin, require authentication and **admin** privileges. That's what the _defaultadmin_ is for, to bootstrap site administration.

If true, the entire portal, with the exception of About and Contact, is locked out and will present only the **login** view.
