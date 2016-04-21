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