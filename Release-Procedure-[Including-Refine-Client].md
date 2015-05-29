##Refine##

* Push changes to git release branch
* Increment the CLIENT_x tag number and push the tag ( git tag CLIENT_xxx / git push origin CLIENT_xxx)
* Run grails prod war
* Deploy the new war to test-kint
* Using the link: https://gokb.k-int.com/gokb/api/downloadUpdate  users will be able to get the latest version of the client
* Go to the above link and double check that the client downloaded is the expected version.