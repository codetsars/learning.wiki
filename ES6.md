# ES6
#programming/es6

* `let` is similar to `var` but `let` has scope
```javascript
if (true) {
 let a = 40;
 console.log(a); //40
}
console.log(a); // undefined
```

## Const

Const is used to assign a constant value to the variable

```javascript
const LANGUAGES = ['Js', 'Ruby', 'Python', 'Go'];
LANGUAGES = "Javascript"; // shows error.
LANGUAGES.push('Java'); // Works fine.
console.log(LANGUAGES); // ['Js', 'Ruby', 'Python', 'Go', 'Java']
```

## Arrow Function

```javascript
// Old Syntax
function oldOne() {
 console.log("Hello World..!");
}
// New Syntax
var newOne = () => {
 console.log("Hello World..!");
}
```

## Default Parameters

## For of loop

for..of iterates through list of elements (i.e) like Array and returns the elements (not their index) one by one.

```javascript
let arr = [2,3,4,1];
for (let value of arr) {
 console.log(value);
}
Output:
2
3
4
1
```

## Spread attributes

Spread attributes help to spread the expression as the name suggests. In simple words, it converts a list of elements to an array and vice versa.

```javascript
let SumElements = (...arr) => {
 console.log(arr); // [10, 20, 40, 60, 90]
let sum = 0;
 for (let element of arr) {
 sum += element;
 }
 console.log(sum); // 220. 
}
SumElements(10, 20, 40, 60, 90); // Note we are not passing array here. Instead we are passing the elements as arguments.
```

## Maps

Map holds key-value pairs. It’s similar to an array but we can define our own index. And indexes are unique in maps.

```javascript
var map = new Map();
for (let element of map) {
 console.log(element);
}
Output:
['name', 'John']
['id', 10]
```

## Sets

Sets are used to store the unique values of any type.

```javascript
var sets = new Set();
sets.add('a');
sets.add('b');
sets.add('a'); // We are adding duplicate value.
for (let element of sets) {
 console.log(element);
}
Output:
a
b
```

## Static methods
## Getters and Setters
