##Refine##

If a new refine client is desired, you must first tag and push your changes to Git. The tag must be sequentially higher (using semantic versioning) for an update to take place:
* Push changes to git release branch
* Increment the CLIENT_x.x.x tag number and push the tag ( git tag CLIENT_x.x.x / git push origin CLIENT_x.x.x)

The new client will be automatically deployed when building a war:
* Run grails prod war

Or if no server changes have been made and all that is desired is a refine update then "/admin/buildExtension" can be invoked. Currently this URL provides no feedback to the browser, but does output to the log. 
"/api/downloadUpdate" can be used to check whether the new client has been built or not.

**NOTE**
Clients update from any service configured regardless if they are currently connected to the service or not. If a client has the option to connect to gokb.k-int.com then the client will update, even if they are currently working on the live service.