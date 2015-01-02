# Orgs, listing id and name

    select ?s ?name where {
      ?s a <http://xmlns.com/foaf/0.1/Organization> .
      ?s <http://www.w3.org/2004/02/skos/core#prefLabel> ?name
    }

  [Run Query (html)](http://localhost:8890/sparql?default-graph-uri=&query=select+%3Fs+%3Fname+where+%7B%0D%0A++%3Fs+a+%3Chttp%3A%2F%2Fxmlns.com%2Ffoaf%2F0.1%2FOrganization%3E+.%0D%0A++%3Fs+%3Chttp%3A%2F%2Fwww.w3.org%2F2004%2F02%2Fskos%2Fcore%23prefLabel%3E+%3Fname%0D%0A%7D&format=text%2Fhtml&timeout=0&debug=on)



