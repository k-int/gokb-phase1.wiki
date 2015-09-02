We will ingest the following test KBart Ebooks file : https://github.com/k-int/gokb-phase1/blob/labs/server/gokb/test/unit/ingram.tsv into a clean GOKb Instance


Firstly, download the file - GoKB can only ingest files from your local hard disk at the moment. 


* Log into gokb with a user holding sufficient privileges to ingest files. For a vanilla GoKB installation, the admin user is a good choice.

Before we can ingest a file for the first time, we must create a source to track the file.

* Click on "Create" -> "Source"
* Click and fill out the GoKB shortcode and source name with an appropriate value - EG "Test Source"
* Click "Create and Edit"

You have created a new record source for GoKB. Next we will create an Ingest Profile for the Source - this explains to GoKB the format of the data from the source, and the latest attempt to download the data.

* Click on "eBook TSV Upload"
* Click on "Add New" under Ingestion Profiles
* Enter "KBart2Test" into the Profile Name and Package Name fields. In the data format dropdown, select Kbart2, fill out any Url you wish as a Url and in the source drop-down select the Source you created above.
* Once you are happy with that, select the "Browse" button and navigate to the file you downloaded
* Click "Upload"
* Your package will now be processed in the background - wait a moment and then navigate to "Search" -> "Packages". If this is a clean GoKB system you should see your new package. If the system already contains packages, search for the name you allocated in the step above, eg "KBart2Test"
* If all has worked correctly, click on the Titles tab for your package - You should see 9 new titles.
