https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Iterators_and_Generators

## User-defined Iterables
It is possible to give Iterable behaviour to custom Objects.
`var myIterable2 = {}
myIterable2[Symbol.iterator] = function* () {
yield "Monday";
yield "Tuesday";
yield "Thursday";
yield "Friday";
};`
