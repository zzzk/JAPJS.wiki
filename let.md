- let and var ‘global’ or in a function block are the same
- let in a block is not visible outside of the block, but var yes

 ```javascript 
  {
    var a = 2
    let b = 3
  }
console.log (a) //2
console.log (b) //b is not defined(..)
```
[try it ](http://babeljs.io/repl/?foo(55);#?evaluate=true&lineWrap=false&presets=es2015%2Creact%2Cstage-2&code=%7B%0A%20%20var%20a%20%3D%202%0A%20%20let%20b%20%3D%203%0A%7D%0Aconsole.log(a)%3B%20%2F%2F2%0Aconsole.log(b)%3B%20%2F%2Fb%20is%20not%20defined(..))

