# Objects and Prototypes
## Objects and Functions

In JavaScript (at least I) think in Objects and Functions. Although Functions are Objects too, think them different. They have a different _prototype_ (~blueprint) and are **INDEPENDENT**. Independent means that the object context for the execution is assigned dynamically (in contrast to e.g. Java methods that are bound to a specific object). 

### Objects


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