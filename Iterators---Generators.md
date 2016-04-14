https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Iterators_and_Generators

## User-defined Iterables
It is possible to give Iterable behaviour to custom Objects.

     var workingDaysIterable = {}
     workingDaysIterable[Symbol.iterator] = function* () {
        yield "Monday";
        yield "Tuesday";
        yield "Wednesday";
        yield "Thursday";
        yield "Friday";
    };
    [...workingDaysIterable]//->["Monday", "Tuesday", "Wednesday", "Thursday", "Friday"]
    for(day of workingDaysIterable) {
        console.log(day)
    }
