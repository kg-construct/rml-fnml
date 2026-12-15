## RMLFNMLTC0010-JSON

**Title**: Function on object, two parameters with one multi-valued reference

**Description**: Tests that two parameters reading one multi-valued reference take every pair of its values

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
              rml:function idlab-fn:concat;
              rml:input [ rml:parameter idlab-fn:_str; rml:inputValueMap [ rml:reference "$.a[*]" ] ],
                  [ rml:parameter idlab-fn:_otherStr; rml:inputValueMap [ rml:reference "$.a[*]" ] ]
            ];
          rml:return idlab-fn:_stringOut
        ]
    ] .

```

**Output**
```
<http://example.com/s> <http://example.com/p> "xx" .
<http://example.com/s> <http://example.com/p> "xy" .
<http://example.com/s> <http://example.com/p> "yx" .
<http://example.com/s> <http://example.com/p> "yy" .

```

