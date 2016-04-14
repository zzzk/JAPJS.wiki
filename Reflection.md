https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Reflect

# Reflect.apply
    Reflect.apply(Math.abs, undefined, [-4])


# Reflect.construct
    var d = Reflect.construct(Date, [1776, 6, 4]);
    d instanceof Date; // true
    d.getFullYear(); // 1776


# Reflect.defineProperty()
    var obj = {};
    if (Reflect.defineProperty(obj, "x", {value: 7})) { // true
    obj.x; // 7
    }

    var obj['y'] = 8;


# Reflect.deleteProperty()
    var obj = { x: 1, y: 2 };
    Reflect.deleteProperty(obj, "x"); // true
    obj; // { y: 2 }

    delete obj.x;

# Reflect.get()
    // Object
    var obj = { x: 1, y: 2 };
    Reflect.get(obj, "x"); // 1
    
    // Array
    Reflect.get(["zero", "one"], 1); // "one"

    var prop = 'y';
    obj[prop]; // 2

# Reflect.ownKeys()
    Reflect.ownKeys({z: 3, y: 2, x: 1}); // [ "z", "y", "x" ]
    Reflect.ownKeys([]); // ["length"]