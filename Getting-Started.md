gmin is intended to be used by G Suite admins who are authorised to perform administration tasks. The gmin code lives here on GitHub and prebuilt executable files are available for Linux, Mac and Windows. Download the executable suitable for your operating system from the [releases](https://github.com/plusworx/gmin/releases) page.

In order to use gmin, a bit of set up needs to happen. gmin needs four things before it can be put to work:

Steps 1 and 2 are completed in the [Google Developer Console](https://console.developers.google.com/).

1. A Google Cloud Platform (GCP) Project with the required API(s) enabled. At present gmin only uses the Admin SDK APIs.
2. A service account created in the project, that has a JSON key credential file generated for it and has G Suite domain-wide delegation enabled.
3. The service account needs to be added to the list of API clients authorised for domain-wide delegation in G Suite, along with the required scopes to perform the requested actions. Set up is as follows:

* Go to your G Suite admin console
* Click the "Security" icon (or use the search bar)
* Click "App access control"
* Click "MANAGE DOMAIN-WIDE DELEGATION"
* Click "Add new"
* In the "Client ID" field enter the service account's "Client ID" - this can be found in the Developer Console under "IAM & Admin" -> "Service Accounts", then "View Client ID" for the newly created service account. It is a ~21 character numerical string.
* In the next field, "OAuth Scopes (comma-delimited)", enter as many of the scopes below as you need and then click "Authorise".

Currently, the scopes used are:
```
https://www.googleapis.com/auth/admin.directory.group
https://www.googleapis.com/auth/admin.directory.group.member.readonly
https://www.googleapis.com/auth/admin.directory.orgunit
https://www.googleapis.com/auth/admin.directory.orgunit.readonly
https://www.googleapis.com/auth/admin.directory.user
https://www.googleapis.com/auth/admin.directory.user.alias
https://www.googleapis.com/auth/admin.directory.user.alias.readonly
https://www.googleapis.com/auth/admin.directory.user.readonly
https://www.googleapis.com/auth/admin.directory.group.readonly
https://www.googleapis.com/auth/admin.directory.group.member
```

N.B. Enter all scopes for full functionality.

4. A G Suite administrator email address for an admin that has sufficient privileges to perform requested actions. A G Suite super admin has rights to perform any action that gmin can do.

Once the set up steps above have been completed gmin can be initialised and used. Place the gmin executable in a suitable folder/directory and run the command `gmin init`. Whenever this command is run successfully, the previous gmin configuration file will be overwritten. This command will ask for information and create a gmin configuration file (.gmin.yaml) for you. You will be asked for the following information:

1. Email address of the admin that gmin will use to perform tasks. This is mandatory.
2. Path where the config file should be created. By default this is the current user's home folder/directory. If a path other than the default is specified, then every gmin command will need to have the path to the config file added with the --config flag.
3. Path where service account JSON key credential file is stored. By default this is the current user's home folder/directory.
4. G Suite Customer ID. By default this is set to 'my_customer'.

To test that gmin is working correctly try a simple command such as `gmin list users` or `gmin get user a.user@mydomain.org`. If you see output representing the information requested then you are all set.

To get help from gmin itself, you can use the help flag (--help or -h). To get basic help you could run the command `gmin -h or --help`. To get help about a particular command you would enter `gmin <command> -h` where command might be something like `create` or `create user`.