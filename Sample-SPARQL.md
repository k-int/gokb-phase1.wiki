# SPARQL Endpoints
## Live System
gokb.openlibraryfoundation.org/sparql

## Test system (May not be available 24/7)
test-gokb.openlibraryfoundation.org/sparql

# Resource types

- Organisations
    - http://xmlns.com/foaf/0.1/Organization
- Titles
    - http://www.w3.org/2002/07/owl#Work
- Platforms
    - http://purl.org/dc/dcmitype/Service
- Packages
    - http://purl.org/dc/dcmitype/Collection
- TIPPs
    - http://gokb.org/type/#tipp

# Orgs, listing id and name

    select ?s ?name where {
      ?s a <http://xmlns.com/foaf/0.1/Organization> .
      ?s <http://www.w3.org/2004/02/skos/core#prefLabel> ?name
    }

  [Run Query on test system (html)](http://gokb.openlibraryfoundation.org/sparql?default-graph-uri=&query=select+%3Fs+%3Fname+where+%7B%0D%0A++%3Fs+a+%3Chttp%3A%2F%2Fxmlns.com%2Ffoaf%2F0.1%2FOrganization%3E+.%0D%0A++%3Fs+%3Chttp%3A%2F%2Fwww.w3.org%2F2004%2F02%2Fskos%2Fcore%23prefLabel%3E+%3Fname%0D%0A%7D&format=text%2Fhtml&timeout=0&debug=on)

# All props for objects of type org

    select ?s ?p ?o where {
      ?s a <http://xmlns.com/foaf/0.1/Organization> .
      ?s ?p ?o .
    }
    order by desc(?s)

[Run Query (html)](http://gokb.openlibraryfoundation.org/sparql?default-graph-uri=&query=select+%3Fs+%3Fp+%3Fo+where+%7B%0D%0A++%3Fs+a+%3Chttp%3A%2F%2Fxmlns.com%2Ffoaf%2F0.1%2FOrganization%3E+.%0D%0A++%3Fs+%3Fp+%3Fo+.%0D%0A%7D%0D%0Aorder+by+desc%28%3Fs%29&format=text%2Fhtml&timeout=0&debug=on)

# All services (Platforms)

    select ?s ?p ?o where {
      ?s a <http://purl.org/dc/dcmitype/Service> .
      ?s ?p ?o .
    }
    order by desc(?s)

[Run Query on test system (html)](http://gokb.openlibraryfoundation.org/sparql?default-graph-uri=&query=select+%3Fs+%3Fp+%3Fo+where+%7B%0D%0A++%3Fs+a+%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fdcmitype%2FService%3E+.%0D%0A++%3Fs+%3Fp+%3Fo+.%0D%0A%7D%0D%0Aorder+by+desc%28%3Fs%29&format=text%2Fhtml&timeout=0&debug=on)

# All packages (DC Collections)

    select ?s ?p ?o where {
      ?s a <http://purl.org/dc/dcmitype/Collection> .
      ?s ?p ?o .
    }
    order by desc(?s)

[Run Query on test system (html)](http://gokb.openlibraryfoundation.org/sparql?default-graph-uri=&query=select+%3Fs+%3Fp+%3Fo+where+%7B%0D%0A++%3Fs+a+%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fdcmitype%2FCollection%3E+.%0D%0A++%3Fs+%3Fp+%3Fo+.%0D%0A%7D%0D%0Aorder+by+desc%28%3Fs%29&format=text%2Fhtml&timeout=0&debug=on)

# All works

    select ?s ?p ?o where {
      ?s a <http://www.w3.org/2002/07/owl#Work> .
      ?s ?p ?o .
    }
    order by desc(?s)


[Run Query on test system (html)](http://gokb.openlibraryfoundation.org/sparql?default-graph-uri=&query=select+%3Fs+%3Fp+%3Fo+where+%7B%0D%0A++%3Fs+a+%3Chttp%3A%2F%2Fwww.w3.org%2F2002%2F07%2Fowl%23Work%3E+.%0D%0A++%3Fs+%3Fp+%3Fo+.%0D%0A%7D%0D%0Aorder+by+desc%28%3Fs%29&format=text%2Fhtml&timeout=0&debug=on)


# TIPPs

    select ?s ?name where {
      ?s a <http://gokb.org/type/#tipp> .
      ?s <http://www.w3.org/2004/02/skos/core#prefLabel> ?name
    }

[Run Query on test system (html)](http://gokb.openlibraryfoundation.org/sparql?default-graph-uri=&query=select+%3Fs+%3Fname+where+%7B%0D%0A++%3Fs+a+%3Chttp%3A%2F%2Fgokb.org%2Ftype%2F%23tipp%3E+.%0D%0A++%3Fs+%3Chttp%3A%2F%2Fwww.w3.org%2F2004%2F02%2Fskos%2Fcore%23prefLabel%3E+%3Fname%0D%0A%7D&format=text%2Fhtml&timeout=0&debug=on)



# Testing remote query capability

    SELECT ?p ?o
    WHERE
    {
     SERVICE <http://DBpedia.org/sparql>
    { SELECT ?p ?o
         WHERE { <http://dbpedia.org/resource/Saquarema> ?p ?o . }
     }
    }

[Run Query on test system (html)](http://gokb.openlibraryfoundation.org/sparql?default-graph-uri=&query=SELECT+%3Fp+%3Fo%0D%0AWHERE%0D%0A%7B%0D%0A+SERVICE+%3Chttp%3A%2F%2FDBpedia.org%2Fsparql%3E%0D%0A%7B+SELECT+%3Fp+%3Fo%0D%0A+++++WHERE+%7B+%3Chttp%3A%2F%2Fdbpedia.org%2Fresource%2FSaquarema%3E+%3Fp+%3Fo+.+%7D%0D%0A+%7D%0D%0A%7D&format=text%2Fhtml&timeout=0&debug=on)

# prefLables like a string

    select ?o ?v
    where {
      ?o <http://www.w3.org/2004/02/skos/core#prefLabel> ?v .
      FILTER regex( ?o, ".*ourna.*", "i" ) .
    }
