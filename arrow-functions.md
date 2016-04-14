Arrow function are equivalent to lambda functions (Java 1.8, etc)

An arrow function expression is a shorter version of a function expression:

For example:
addFun = function(p1, p2){return p1+p2};
console.log(addFun(1,2));

becomes:
addFun = (p1, p2) => p1 + p2;
console.log(addFun(1,2));


Also default values and rest parameters are possible
advancedFun = (p1 = 1, p2) => p1 + p2;
console.log(advancedFun(undefined, 2));

https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Functions/Arrow_functions