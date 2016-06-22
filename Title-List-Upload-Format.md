
|Column|Header|Mandatory?|Description|
|------|------|----------|-----------|
|1|list.name|Mandatory|Your name for this list e.g. Aspire Export, High Use Print, History of Art Wish List |
|2|title.identifier.NAMESPACE|Mandatory (At least 1 title.identifier.*type*)|example: title.identifier.isbn|
|3|title.title|Optional| If provided title will be used to create a record if we don't have one. No title + no matching identifier = row ignored|
|4|title.publisher|Optional|used to enhance record if we don't know the publisher already|
|5|title.primary_author|Optional| NOT title.author - which is confusing in multi author scenarios|
|6|title.publication_year|Optional| used if we don't already have a publication year|
