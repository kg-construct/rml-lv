## RMLLVTC0006j

**Title**: Join condition on a field of another join

**Description**: Test that a join condition whose child reads a field of another join of the view is an error, since the joins of a view have no order

**Error expected?** Yes

**Input**
```
{"parents": [{"k": "a", "v": "x"}], "children": [{"id": "1", "k": "a"}]}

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
  rml:innerJoin [
      rml:parentLogicalView <#parentView>;
      rml:joinCondition [ rml:child "k"; rml:parent "k" ];
      rml:field [ a rml:ExpressionField; rml:fieldName "pv"; rml:reference "v" ]
    ];
  rml:innerJoin [
      rml:parentLogicalView <#parentView>;
      rml:joinCondition [ rml:child "pv"; rml:parent "v" ];
      rml:field [ a rml:ExpressionField; rml:fieldName "pk"; rml:reference "k" ]
    ] .

<TriplesMap1> a rml:TriplesMap;
  rml:logicalSource <#childView>;
  rml:subjectMap [ rml:template "http://example.com/c/{id}" ];
  rml:predicateObjectMap [
      rml:predicate ex:v;
      rml:objectMap [ rml:reference "pv" ]
    ] .

```

