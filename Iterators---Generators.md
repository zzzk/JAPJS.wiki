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

The problem with Iterables is that the state needs to be maintained internally.

## Generators
Generators allow you to define an iterative algorithm by writing a single function which can maintain its own state.

A generator is a special type of function that works as a factory for iterators. A function becomes a generator if it contains one or more yield expressions and if it uses the function* syntax.

    function* idMaker(){
      var index = 0;
      while(true)
        yield index++;
    }
    
    var gen = idMaker();
    
    console.log(gen.next().value); // 0
    console.log(gen.next().value); // 1