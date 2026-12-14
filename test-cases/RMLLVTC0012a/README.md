## RMLLVTC0012a

**Title**: IRIs Generated in a Logical View

**Description**: Test that the IRIs generated within a logical view resolve against the base IRI of the triples map that refers to it

**Error expected?** No

**Input**
```
{
  "people": [
    {
      "name": "alice",
      "items": [
        {
          "type": "sword",
          "weight": 1500
        },
        {
          "type": "shield",
          "weight": 2500
        }
      ]
    },
    {
      "name": "bob",
      "items": [
        {
          "type": "flower",
          "weight": 15
        }
      ]
    }
  ]
}

```

**Mapping**
```
@prefix rml: <http://w3id.org/rml/> .
@prefix : <http://example.org/> .
@prefix grel: <http://users.ugent.be/~bjdmeest/function/grel.ttl#> .

:jsonSource a rml:LogicalSource ;
  rml:source [
    a rml:RelativePathSource , rml:Source ;
    rml:root rml:MappingDirectory ;
    rml:path "people.json" ;
  ] ;
  rml:referenceFormulation rml:JSONPath ;
  rml:iterator "$.people[*]" .

:jsonView a rml:LogicalView ;
  rml:viewOn :jsonSource ;
  rml:field [
    a rml:ExpressionField ;
    rml:fieldName "name" ;
    rml:reference "$.name" ;
  ] ;
  rml:field [
    a rml:ExpressionField ;
    rml:fieldName "upperIri" ;
    rml:functionExecution [
      rml:function grel:toUpperCase ;
      rml:input [
        rml:parameter grel:valueParam ;
        rml:inputValueMap [ rml:template "{$.name}" ; rml:termType rml:IRI ] ;
      ] ;
    ] ;
    rml:return grel:stringOut ;
  ] .

:triplesMapPerson a rml:TriplesMap ;
  rml:baseIRI <http://example.com/triplesmap/> ;
  rml:logicalSource :jsonView ;
  rml:subjectMap [
    rml:template "http://example.org/person/{name}" ;
  ] ;
  rml:predicateObjectMap [
    rml:predicate :hasName ;
    rml:objectMap [
      rml:reference "upperIri" ;
    ] ;
  ] .

```

**Output**
```
<http://example.org/person/alice> <http://example.org/hasName> "HTTP://EXAMPLE.COM/TRIPLESMAP/ALICE" .
<http://example.org/person/bob> <http://example.org/hasName> "HTTP://EXAMPLE.COM/TRIPLESMAP/BOB" .

```

