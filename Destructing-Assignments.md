https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment

#Syntax

```javascript
[a, b] = [1, 2]
[a, b, ...rest] = [1, 2, 3, 4, 5]
{a, b} = {a:1, b:2}
{a, b, ...rest} = {a:1, b:2, c:3, d:4}  //ES7
```

#Einfaches Beispiel

```javascript
var foo = ["one", "two", "three"];

// ohne Destrukturierung
var one   = foo[0];
var two   = foo[1];
var three = foo[2];

// mit Destrukturierung
var [one, two, three] = foo;
```

# Variablen tauschen
```javascript
[a, b] = [b, a];
```

#Object-Destrukturierung
```javascript
var o = {p: 42, q: true};
var {q,p} = o;

console.log(p); // 42
console.log(q); // true
```