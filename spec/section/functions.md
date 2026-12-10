## Functions & Built-in Set {#functions}

This section describes how functions are declared in [[[FnO]]] and outlines the candidate built-in functions.

### Function Declarations in FnO {#fno-declarations}

Functions in RML-FNML are declared independently of any programming language or execution runtime using the Function Ontology [[[FnO]]].

A complete [[FnO]] declaration defines the function identifier, its metadata, its expected input parameters, and its declared outputs:

<aside class="example" id="example-fno-declaration" title="FnO Function Declaration for rml-fn:toUpperCase">
<aside class="ex-mapping">

```turtle
# Function Declaration
rml-fn:toUpperCase
    a                   fno:Function ;
    fno:name            "to upper case" ;
    dcterms:description "Returns the input in upper case." ;
    fno:expects         ( rml-fn:input ) ;
    fno:returns         ( rml-fn:stringOutput ) .

# Parameter Declaration
rml-fn:input
    a             fno:Parameter ;
    fno:name      "input" ;
    rdfs:label    "input" ;
    fno:type      xsd:string ;
    fno:required  true .

# Output Declaration
rml-fn:stringOutput
    a             fno:Output ;
    fno:name      "string output" ;
    rdfs:label    "string output" ;
    fno:type      xsd:string .
```

</aside>
</aside>

* `fno:Function`: Declares the function entity. Its `fno:expects` property points to an RDF list of `fno:Parameter` entities; its `fno:returns` property points to an RDF list of `fno:Output` entities.
* `fno:Parameter`: Declares an input parameter entity. Conforming Parameter Maps reference this IRI.
* `fno:Output`: Declares a returned output entity. Conforming Return Maps reference this IRI.

### Built-in set of functions {#builtin-functions}

The functions of this section are in the namespace `rml-fn:` (`http://w3id.org/rml/fn/`), and [functions/rml-fn.ttl](https://kg-construct.github.io/rml-fnml/functions/rml-fn.ttl) describes them with [[FnO]].

To support conditional expressions (`rml:condition`), conforming RML processors MUST support the following functions:

<div class="ednote" title="Functions for condition">
<p>
We previously mentioned that these functions were mandatory for conditions:
</p>
<ul>
  <li><code>fns:isNull</code></li>
  <li><code>fns:isNotNull</code></li>
  <li><code>fns:equals</code></li>
  <li><code>fns:notEquals</code></li>
  <li><code>fns:IF</code></li>
</ul>

| Prefix | Namespace                 |
| ------ | ------------------------- |
| `fns:` | `http://example.com/fns#` |
</div>

<div data-include="section/builtin-functions.md" data-include-format="markdown"></div>
