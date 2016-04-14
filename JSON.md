https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON

The JSON object can be used to parse and format JSON:

```javascript 
var a = JSON.parse('{ "a": "b", "c": 42}');
JSON.stringify(a);
```

The parser only accepts "valid" JSON, which means for example:
* property names must be double-quoted strings
* no trailing commas

The formatter can indent, e.g., with two spaces:
```javascript 
JSON.stringify(a, null, 2);
```

The JSON object has been specified in ECMAScript 5.1.
