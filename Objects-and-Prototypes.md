# Objects and Prototypes
## Objects and Functions

In JavaScript (at least I) think in Objects and Functions. Although Functions are Objects too, think them different. They have a different _prototype_ (~blueprint) and are **INDEPENDENT**. Independent means that the object context for the execution is assigned dynamically (in contrast to e.g. Java methods that are bound to a specific object). 

### Objects

* Objects have properties
* Properties can be Objects or Functions

### Functions

* Functions can be executed at run-time

## Prototypes

* Prototypes are objects. They are referenced by other Objects.
* Properties of Prototypes are 'transparent' accessible by the Objects that refer to the Prototype. 
* Prototypes can be chained.
* created with
* => Object.create()
* => the new operator


## Examples
* constructor functions (new operatoer)

```js
function Person(first, last) {
    this.firstName = first;
}

var myFather = new Person("John");
var myMother = new Person("Sally");

Person.prototype.lastName = "Doe";

console.log(myFather.firstName, myFather.lastName);
console.log(myMother.firstName, myMother.lastName);

```
[try it](http://babeljs.io/repl/#?evaluate=true&lineWrap=false&presets=es2015%2Creact%2Cstage-2&code=function%20Person(first%2C%20last)%20%7B%0A%20%20%20%20this.firstName%20%3D%20first%3B%0A%7D%0A%0Avar%20myFather%20%3D%20new%20Person(%22John%22)%3B%0Avar%20myMother%20%3D%20new%20Person(%22Sally%22)%3B%0A%0APerson.prototype.lastName%20%3D%20%22Doe%22%3B%0A%0Aconsole.log(myFather.firstName%2C%20myFather.lastName)%3B%0Aconsole.log(myMother.firstName%2C%20myMother.lastName)%3B%0A)

**What happens:**

1. A new object is created; the Person Function's prototype object is bound as __ proto__ to this object.
1. The Person function (=constructor function) is called with the given arguments and this bount to the newly created object.

If a property is not found in the given object, the property of its __ proto__ object is taken

***

* you can also add functions to the prototype

```js
console.log(myFather.name());

Person.prototype.name = function() { 
  return this.lastName + " - " + this.firstName;
};

console.log(myFather.name());
console.log(myMother.name());
```


[try it](http://babeljs.io/repl/#?evaluate=true&lineWrap=false&presets=es2015%2Creact%2Cstage-2&code=function%20Person(first%2C%20last)%20%7B%0A%20%20%20%20this.firstName%20%3D%20first%3B%0A%7D%0A%0Avar%20myFather%20%3D%20new%20Person(%22John%22)%3B%0Avar%20myMother%20%3D%20new%20Person(%22Sally%22)%3B%0A%0APerson.prototype.lastName%20%3D%20%22Doe%22%3B%0A%0Aconsole.log(myFather.firstName%2C%20myFather.lastName)%3B%0Aconsole.log(myMother.firstName%2C%20myMother.lastName)%3B%0A%0A%2F%2Fconsole.log(myFather.name())%3B%0A%0APerson.prototype.name%20%3D%20function()%20%7B%20%0A%20%20return%20this.lastName%20%2B%20%22%20-%20%22%20%2B%20this.firstName%3B%0A%7D%3B%0A%0Aconsole.log(myFather.name())%3B%0Aconsole.log(myMother.name())%3B%0A%0A)

***

