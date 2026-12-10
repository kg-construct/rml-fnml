<!-- Included in "Built-in set of functions" (functions.md). It describes the functions of functions/rml-fn.ttl: keep the two in step. -->

#### `rml-fn:isNull` {#fn-isnull}

Returns true if the input is null or empty; otherwise false.

Parameters: `rml-fn:param` (`xsd:anyAtomicType`)  
Return: `rml-fn:boolOut` (`xsd:boolean`)

#### `rml-fn:isNotNull` {#fn-isnotnull}

Returns true if the input is not null and not empty; otherwise false.

Parameters: `rml-fn:param` (`xsd:anyAtomicType`)  
Return: `rml-fn:boolOut` (`xsd:boolean`)

#### `rml-fn:equals` {#fn-equals}

Returns true if the two inputs are equal according to SPARQL operator semantics; otherwise false.

Parameters: 
- `rml-fn:param` (`xsd:anyAtomicType`)
- `rml-fn:compared` (`xsd:anyAtomicType`)
  
Return: `rml-fn:boolOut` (`xsd:boolean`)

#### `rml-fn:notEquals` {#fn-notequals}

Returns true if the two inputs are not equal; otherwise false.

Parameters: 
- `rml-fn:param` (`xsd:anyAtomicType`)
- `rml-fn:compared` (`xsd:anyAtomicType`)
  
Return: `rml-fn:boolOut` (`xsd:boolean`)

#### `rml-fn:IF` {#fn-if}

Returns `thenValue` if `boolParam` evaluates to true; otherwise returns `elseValue`.

Parameters: 
- `rml-fn:boolParam` (`xsd:boolean`)
- `rml-fn:thenValue`
- `rml-fn:elseValue`
  
Return: `rml-fn:resultOut`

#### Other functions {#other-functions}

The following functions are not needed for conditions: a conforming RML processor MAY support them.

##### `rml-fn:helloWorld` {#fn-helloworld}

Returns the string `"Hello World!"`.

Parameters: none  
Return: `rml-fn:stringOutput` (`xsd:string`)

##### `rml-fn:toUpperCase` {#fn-touppercase}

Returns the input in upper case.

Parameters: `rml-fn:input` (`xsd:string`)  
Return: `rml-fn:stringOutput` (`xsd:string`)

##### `rml-fn:toUpperCaseURL` {#fn-touppercaseurl}

Returns the input in upper case, preceded by `"HTTP://"` when it does not start with it: `"http://example.com/venus"` gives `"HTTP://EXAMPLE.COM/VENUS"`.

Parameters: `rml-fn:input` (`xsd:string`)  
Return: `rml-fn:stringOutput` (`xsd:string`)

##### `rml-fn:length` {#fn-length}

Returns the number of characters of the input.

Parameters: `rml-fn:input` (`xsd:string`)  
Return: `rml-fn:integerOutput` (`xsd:integer`)

##### `rml-fn:substring` {#fn-substring}

Returns the part of the input from the character at index `from` (starting from 0) to the end. `from` equal to the length of the input gives the empty string; a larger `from` gives no value.

Parameters: 
- `rml-fn:input` (`xsd:string`)
- `rml-fn:from` (`xsd:integer`)
  
Return: `rml-fn:stringOutput` (`xsd:string`)

##### `rml-fn:replace` {#fn-replace}

Returns the input with every occurrence of `find` replaced by `replacement`.

Parameters: 
- `rml-fn:input` (`xsd:string`)
- `rml-fn:find` (`xsd:string`)
- `rml-fn:replacement` (`xsd:string`)
  
Return: `rml-fn:stringOutput` (`xsd:string`)

##### `rml-fn:escape` {#fn-escape}

Returns the input escaped for the mode, one of `"html"`, `"xml"`, `"csv"`, `"url"`, and `"javascript"`: `"html"` gives `"Tom &amp; Jerry"` for `"Tom & Jerry"`.

Parameters: 
- `rml-fn:input` (`xsd:string`)
- `rml-fn:mode` (`xsd:string`)
  
Return: `rml-fn:stringOutput` (`xsd:string`)

##### `rml-fn:parseURL` {#fn-parseurl}

Returns the protocol, the domain, and the path of a URL of the form `"{protocol}://{domain}/{path}"`: `"https://alice.example.org/about"` gives `"https"`, `"alice.example.org"`, and `"about"`.

Parameters: `rml-fn:input` (`xsd:string`)  
Return: 
- `rml-fn:protocolOutput` (`xsd:string`)
- `rml-fn:domainOutput` (`xsd:string`)
- `rml-fn:pathOutput` (`xsd:string`)
