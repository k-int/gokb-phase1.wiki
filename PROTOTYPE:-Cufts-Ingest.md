The new file deposit functionality has been developed primarily with CUFTS in mind. In order to ingest cufts::

* Download the latest complete package from http://cufts2.lib.sfu.ca/knowledgebase/
* Extract the tgz file
* For each file you wish to upload, script a curl command as follows (Or something similar of your choosing) 

    curl -X PUT -d arg=val -d arg2=val2 http://localhost:8080/gokb/packages/my_package_shortcode

