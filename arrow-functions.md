Arrow function are equivalent to lambda functions (Java 1.8, etc)<br />
<br />
An arrow function expression is a shorter version of a function expression:<br />
<br />
**For example:**<br />
_addFun = function(p1, p2){return p1+p2};_<br />
_console.log(addFun(1,2));_<br />
<br />
**becomes:**<br />
_addFun = (p1, p2) => p1 + p2;_<br />
_console.log(addFun(1,2));_<br />
<br />
**Another sample:**<br />
_var a = [_<br />
  _"Hydrogen",_<br />
  _"Helium",_<br />
  _"Lithium",_<br />
  _"Beryl­lium"_<br />
_];_<br />
_var a3 = a.map( s => s.length );_<br />
_console.log(a3);_<br />
<br />
**Also default values and rest parameters are possible**<br />
_advancedFun = (p1 = 1, p2) => p1 + p2;_<br />
_console.log(advancedFun(undefined, 2));_<br />
<br />
_countFun = (...p) => p.length;_<br />
_console.log(countFun(1,2,3,4));_<br />
<br />
https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Functions/Arrow_functions<br />