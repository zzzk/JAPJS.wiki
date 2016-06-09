- let and var ‘global’ or in a function block are the same
- let in a block is not visible outside of the block, but var yes

 ```javascript 
  {
    var a = 2
    let b = 3
  }
alert (a) //2
alert (b) //b is not defined(..)
```
[try it ](http://babeljs.io/repl/#?evaluate=true&lineWrap=false&presets=es2015%2Creact%2Cstage-2&code=%7B%0A%0Alet%20a%20%3D%205%3B%0Aconsole.log(a)%3B%0A%0A%7D%0A%0Aconsole.log(a)%3B)

