## RMLLVTC0012b

**Title**: Logical View with IRIs and Two Base IRIs

**Description**: Test that a logical view that generates IRIs is an error when triples maps with different base IRIs refer to it

**Error expected?** Yes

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

:triplesMapOther a rml:TriplesMap ;
  rml:baseIRI <http://example.com/other/> ;
  rml:logicalSource :jsonView ;
  rml:subjectMap [
    rml:template "http://example.org/other/{name}" ;
  ] ;
  rml:predicateObjectMap [
    rml:predicate :hasName ;
    rml:objectMap [
      rml:reference "upperIri" ;
    ] ;
  ] .

```

