The file **config.json** (TQPortal/config/config.json) looks like this (at present):

`{`<br/>
	`"server":"localhost",`<br/>
	`"port":"3000",`<br/>
	`"defaultadminemail":"admin@topicquests.org",`<br/>
	`"defaultadminpwd":"testuser!",`<br/>
	`"portalIsPrivate": false,`<br/>
	`"invitationOnly": true`<br/>
`}`

The file defines these:
* The Server host
* The port
* A default administrator email and password (change any of those) ((not implemented yet))
* Privacy setting for the entire portal.
* Control signing up by invitation only (not wired yet)

### Portal privacy
If false, the entire portal is available for browsing. In general, some apps, e.g. Admin, require authentication and **admin** privileges. That's what the _defaultadmin_ is for, to bootstrap site administration.

If true, the entire portal, with the exception of About and Contact, is locked out and will present only the **login** view.

### Invitation Only
If false, anyone can sign up.

If true, a notice is posted on the signup view that the user's email must be on an invitation list. This code is not yet wired into admin, but will be soon. Administrators can add an email to a list, which is checked when someone attempts to signup. 
