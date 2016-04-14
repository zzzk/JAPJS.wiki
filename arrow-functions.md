Arrow function are equivalent to lambda functions (Java 1.8, etc)<br />
<br />
An arrow function expression is a shorter version of a function expression:<br />
<br />
For example:<br />
addFun = function(p1, p2){return p1+p2};<br />
console.log(addFun(1,2));<br />
<br />
becomes:<br />
addFun = (p1, p2) => p1 + p2;<br />
console.log(addFun(1,2));<br />
<br />
Also default values and rest parameters are possible<br />
advancedFun = (p1 = 1, p2) => p1 + p2;<br />
console.log(advancedFun(undefined, 2));<br />
<br />
https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Functions/Arrow_functions<br />