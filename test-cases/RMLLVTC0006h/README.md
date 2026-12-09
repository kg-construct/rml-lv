## RMLLVTC0006h

**Title**: Join Fields of an Iterable Field

**Description**: Test that the join fields of one parent row stay together

**Error expected?** No

**Input**
```
{"parents": [{"name": "a", "items": [{"type": "x", "weight": "1"}, {"type": "y", "weight": "2"}]}], "children": [{"name": "a"}]}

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
  rml:field [ a rml:ExpressionField; rml:fieldName "name"; rml:reference "$.name" ];
  rml:field [ a rml:IterableField; rml:fieldName "item"; rml:referenceFormulation rml:JSONPath; rml:iterator "$.items[*]";
      rml:field [ a rml:ExpressionField; rml:fieldName "type"; rml:reference "$.type" ];
      rml:field [ a rml:ExpressionField; rml:fieldName "weight"; rml:reference "$.weight" ]
    ] .

<#childView> a rml:LogicalView;
  rml:viewOn <#children>;
  rml:field [ a rml:ExpressionField; rml:fieldName "name"; rml:reference "$.name" ];
  rml:innerJoin [
      rml:parentLogicalView <#parentView>;
      rml:joinCondition [ rml:child "name"; rml:parent "name" ];
      rml:field [ a rml:ExpressionField; rml:fieldName "t"; rml:reference "item.type" ];
      rml:field [ a rml:ExpressionField; rml:fieldName "w"; rml:reference "item.weight" ]
    ] .

<TriplesMap1> a rml:TriplesMap;
  rml:logicalSource <#childView>;
  rml:subjectMap [ rml:template "http://example.com/{name}/{t}" ];
  rml:predicateObjectMap [
      rml:predicate ex:w;
      rml:objectMap [ rml:reference "w" ]
    ] .

```

**Output**
```
<http://example.com/a/x> <http://example.com/w> "1" .
<http://example.com/a/y> <http://example.com/w> "2" .

```

