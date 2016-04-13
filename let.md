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


