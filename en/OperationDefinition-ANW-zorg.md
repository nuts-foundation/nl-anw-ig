# ANW-zorg-v1.0.0 - Netherlands - ANW implementation guide v0.1.0

## OperationDefinition: ANW-zorg-v1.0.0 



## Resource Content

```json
{
  "resourceType" : "OperationDefinition",
  "id" : "ANW-zorg",
  "url" : "http://nuts-foundation.github.io/nl-generic-anw-ig/OperationDefinition/ANW-zorg",
  "version" : "0.1.0",
  "name" : "ANW-zorg",
  "status" : "active",
  "kind" : "query",
  "date" : "2026-12-01T07:10:44+00:00",
  "publisher" : "Stichting Nuts",
  "contact" : [{
    "name" : "Stichting Nuts",
    "telecom" : [{
      "system" : "url",
      "value" : "https://www.nuts.nl"
    }]
  }],
  "description" : "Custom named query on Practitioner or Patient, invoked with _query=ANW-zorg",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "NL",
      "display" : "Netherlands"
    }]
  }],
  "code" : "ANW-zorg",
  "resource" : ["Practitioner", "Patient"],
  "system" : false,
  "type" : true,
  "instance" : false
}

```
