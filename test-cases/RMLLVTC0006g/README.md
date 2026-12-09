## RMLLVTC0006g

**Title**: Left Join with absent keys

**Description**: Test that an absent child key does not match an absent parent key

**Error expected?** No

**Input**
```
{"parents": [{"v": "x"}], "children": [{"id": "1"}]}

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
  rml:field [ a rml:ExpressionField; rml:fieldName "k"; rml:reference "$.k" ];
  rml:leftJoin [
      rml:parentLogicalView <#parentView>;
      rml:joinCondition [ rml:child "k"; rml:parent "k" ];
      rml:field [ a rml:ExpressionField; rml:fieldName "pv"; rml:reference "v" ]
    ] .

<TriplesMap1> a rml:TriplesMap;
  rml:logicalSource <#childView>;
  rml:subjectMap [ rml:template "http://example.com/c/{id}" ];
  rml:predicateObjectMap [
      rml:predicate ex:id;
      rml:objectMap [ rml:reference "id" ]
    ], [
      rml:predicate ex:v;
      rml:objectMap [ rml:reference "pv" ]
    ] .

```

**Output**
```
<http://example.com/c/1> <http://example.com/id> "1" .

```

