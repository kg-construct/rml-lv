## RMLLVTC0003d

**Title**: Index Key: Template Expression Field

**Description**: Test that a multi-valued template expression field unnests with its own index

**Error expected?** No

**Input**
```
[{"a": ["x", "y"]}]

```

**Mapping**
```
@prefix rml: <http://w3id.org/rml/> .
@prefix ex: <http://example.com/> .
@base <http://example.com/base/> .

<#source> a rml:LogicalSource;
  rml:source [ a rml:RelativePathSource; rml:root rml:MappingDirectory; rml:path "people.json" ];
  rml:referenceFormulation rml:JSONPath;
  rml:iterator "$[*]" .

<#view> a rml:LogicalView;
  rml:viewOn <#source>;
  rml:field [ a rml:ExpressionField; rml:fieldName "t"; rml:template "v-{$.a[*]}" ] .

<TriplesMap1> a rml:TriplesMap;
  rml:logicalSource <#view>;
  rml:subjectMap [ rml:template "http://example.com/{#}/{t.#}" ];
  rml:predicateObjectMap [
      rml:predicate ex:t;
      rml:objectMap [ rml:reference "t" ]
    ] .

```

**Output**
```
<http://example.com/0/0> <http://example.com/t> "v-x" .
<http://example.com/0/1> <http://example.com/t> "v-y" .

```

