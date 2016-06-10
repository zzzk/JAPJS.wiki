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
* Prototype can be chained.

* constructor functions

function Person(first, last) {
    this.firstName = first;
    this.lastName = last;
    return this.firstName + " " + this.lastName;
}

var myFather = new Person("John", "Doe");
var myMother = Person("Sally", "Silver");

console.log(myFather);
console.log(myMother);

=> what is the result, and why?