## RMLFNMLTC0009-JSON

**Title**: Function on object, multi-valued reference parameter

**Description**: Tests that a multi-valued parameter gives one function call per value

**Error expected?** No

**Input**
```
[{"a": ["x", "y"]}]

```

**Mapping**
```
@prefix grel: <http://users.ugent.be/~bjdmeest/function/grel.ttl#> .
@prefix idlab-fn: <https://w3id.org/imec/idlab/function#> .
@prefix rml: <http://w3id.org/rml/> .
@prefix ex: <http://example.com/> .
@base <http://example.com/base/> .

<TriplesMap1> a rml:TriplesMap;
  rml:logicalSource [ a rml:LogicalSource;
      rml:source [ a rml:RelativePathSource; rml:root rml:MappingDirectory; rml:path "data.json" ];
      rml:referenceFormulation rml:JSONPath;
      rml:iterator "$[*]"
    ];
  rml:subjectMap [ rml:constant ex:s ];
  rml:predicateObjectMap [
      rml:predicate ex:p;
      rml:objectMap [
          rml:functionExecution [
              rml:function grel:toUpperCase;
              rml:input [ rml:parameter grel:valueParam; rml:inputValueMap [ rml:reference "$.a[*]" ] ]
            ];
          rml:return grel:stringOut
        ]
    ] .

```

**Output**
```
<http://example.com/s> <http://example.com/p> "X" .
<http://example.com/s> <http://example.com/p> "Y" .

```

