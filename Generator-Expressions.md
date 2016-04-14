https://developer.mozilla.org/en-US/docs/Web/JavaScript/New_in_JavaScript/1.8

http://www.ilker.de/javascript-trickshot-generator-expressions.html


```javascript
function* anotherGenerator(i) {
  console.log('step another gen 1');
  yield i + 1;
  console.log('step another gen 2');
  yield i + 2;
  yield i + 3;
  
}

function* generator(i){
  yield i;
  yield* anotherGenerator(i);
  yield i + 10;
}

var gen = generator(10);

console.log(gen.next().value); // 10
console.log(gen.next().value); // 11
console.log(gen.next().value); // 12
console.log(gen.next().value); // 13
console.log(gen.next().value); // 20
```