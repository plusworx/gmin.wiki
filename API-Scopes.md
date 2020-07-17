gmin requires the service account that it uses to have the appropriate API scopes configured to perform actions. gmin actions have the lowest scope needed to perform the action associated with them. Therefore, get and list functions must be performed with read-only scopes, but create, update and delete functions need more permissive scopes. Here is a table of scopes that tells you what they allow gmin to do:

|Scope|Object|Create|Delete|Get|List|Update|
|:--- |:---|:---|:---|:---|:---|:---|
|https://www.googleapis.com/auth/admin.directory.group|group|Yes|Yes|No|No|Yes|
|https://www.googleapis.com/auth/admin.directory.group|group alias|Yes|Yes|No|No|No|
|https://www.googleapis.com/auth/admin.directory.group.member|group member|Yes|Yes|No|No|Yes|
|https://www.googleapis.com/auth/admin.directory.group.member.readonly|group member|No|No|Yes|Yes|No|
|https://www.googleapis.com/auth/admin.directory.group.readonly|group|No|No|Yes|Yes|No|
|https://www.googleapis.com/auth/admin.directory.group.readonly|group alias|No|No|No|Yes|No|
|https://www.googleapis.com/auth/admin.directory.orgunit|orgunit|Yes|Yes|No|No|Yes|
|https://www.googleapis.com/auth/admin.directory.orgunit.readonly|orgunit|No|No|Yes|Yes|No|
|https://www.googleapis.com/auth/admin.directory.user|user|Yes|Yes|No|No|Yes|
|https://www.googleapis.com/auth/admin.directory.user.alias|user alias|Yes|Yes|No|No|No|
|https://www.googleapis.com/auth/admin.directory.user.alias.readonly|user alias|No|No|No|Yes|No|
|https://www.googleapis.com/auth/admin.directory.user.readonly|user|No|No|Yes|Yes|No|