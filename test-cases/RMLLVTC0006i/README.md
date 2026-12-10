## RMLLVTC0006i

**Title**: Inner Join without join condition

**Description**: Test that a join without join condition is an error

**Error expected?** Yes

**Input**
```
{"parents": [{"k": "a", "v": "x"}, {"k": "b", "v": "y"}], "children": [{"id": "1"}, {"id": "2"}]}

```

**Mapping**
```
@prefix rml: <http://w3id.org/rml/> .
@prefix ex: <http://example.com/> .
@base <http://example.com/base/> .

<#parents> a rml:LogicalSource;
  rml:source [ a rml:RelativePathSource; rml:root rml:MappingDirectory; rml:path "people.json" ];
  rml:referenceFormulation rml:JSONPath;
  rml:iterator "$.parents[*]" .

<#children> a rml:LogicalSource;
  rml:source [ a rml:RelativePathSource; rml:root rml:MappingDirectory; rml:path "people.json" ];
  rml:referenceFormulation rml:JSONPath;
  rml:iterator "$.children[*]" .

<#parentView> a rml:LogicalView;
  rml:viewOn <#parents>;
  rml:field [ a rml:ExpressionField; rml:fieldName "k"; rml:reference "$.k" ];
  rml:field [ a rml:ExpressionField; rml:fieldName "v"; rml:reference "$.v" ] .

<#childView> a rml:LogicalView;
  rml:viewOn <#children>;
  rml:field [ a rml:ExpressionField; rml:fieldName "id"; rml:reference "$.id" ];
  rml:innerJoin [
      rml:parentLogicalView <#parentView>;
      rml:field [ a rml:ExpressionField; rml:fieldName "pv"; rml:reference "v" ]
    ] .

<TriplesMap1> a rml:TriplesMap;
  rml:logicalSource <#childView>;
  rml:subjectMap [ rml:template "http://example.com/c/{id}" ];
  rml:predicateObjectMap [
      rml:predicate ex:v;
      rml:objectMap [ rml:reference "pv" ]
    ] .

```

