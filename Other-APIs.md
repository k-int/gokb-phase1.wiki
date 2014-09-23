* GOKb search supports content type negotiation. So for example, the following 

http://gokb.kuali.org/gokb/search/index?qbe=g%3Atitles&format=json

can be used to get a list of titles via JSON. Each search template defines particular access points (See the HTML source at this stage - an explain page for each template could be developed if time/demand allows). Pagination is via the same parameters controlling the HTML page - basically add format=json to the end of the URL.

* Elasticsearch indexes are also available..