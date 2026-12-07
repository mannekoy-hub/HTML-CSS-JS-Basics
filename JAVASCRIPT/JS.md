# JavaScript Basics: A Complete Step-by-Step Guide

A beginner-friendly walkthrough of core JavaScript (ES6+), with examples for every topic.

## Table of Contents

1. [What is JavaScript?](#1-what-is-javascript)
2. [Setup & Running JavaScript](#2-setup--running-javascript)
3. [Syntax, Comments & Output](#3-syntax-comments--output)
4. [Variables (`var`, `let`, `const`)](#4-variables)
5. [Data Types](#5-data-types)
6. [Operators](#6-operators)
7. [Type Conversion & Coercion](#7-type-conversion--coercion)
8. [Strings](#8-strings)
9. [Numbers & Math](#9-numbers--math)
10. [Conditionals](#10-conditionals)
11. [Loops](#11-loops)
12. [Functions](#12-functions)
13. [Arrays](#13-arrays)
14. [Objects](#14-objects)
15. [Destructuring, Spread & Rest](#15-destructuring-spread--rest)
16. [Scope, Hoisting & Closures](#16-scope-hoisting--closures)
17. [The `this` Keyword](#17-the-this-keyword)
18. [Classes & OOP](#18-classes--oop)
19. [Modules (import / export)](#19-modules-import--export)
20. [Error Handling](#20-error-handling)
21. [Asynchronous JavaScript](#21-asynchronous-javascript)
22. [Working with JSON](#22-working-with-json)
23. [Date, Map, Set & Other Built-ins](#23-date-map-set--other-built-ins)
24. [The DOM (Browser)](#24-the-dom-browser)
25. [Events](#25-events)
26. [Fetch API](#26-fetch-api)
27. [Web Storage](#27-web-storage)
28. [Regular Expressions](#28-regular-expressions)
29. [Iterators & Generators](#29-iterators--generators)
30. [Best Practices](#30-best-practices)
31. [Mini Project: To-Do List](#31-mini-project-to-do-list)
32. [What to Learn Next](#32-what-to-learn-next)

---

## 1. What is JavaScript?

JavaScript (JS) is a high-level, dynamically typed programming language. It runs:

- **In the browser** (to make web pages interactive)
- **On the server** with [Node.js](https://nodejs.org)
- In mobile apps, desktop apps, and more

It is the language of the web, alongside HTML (structure) and CSS (style).

---

## 2. Setup & Running JavaScript

### Option A: Browser console
Open any browser, press `F12`, go to **Console**, and type:

```js
console.log("Hello, World!");
```

### Option B: In an HTML file

```html
<!DOCTYPE html>
<html>
  <body>
    <h1>My Page</h1>
    <script src="app.js"></script>
  </body>
</html>
```

```js
// app.js
console.log("Hello from app.js");
```

### Option C: Node.js
1. Install Node.js from nodejs.org.
2. Create `app.js` and run:

```bash
node app.js
```

---

## 3. Syntax, Comments & Output

```js
// This is a single-line comment

/*
  This is a
  multi-line comment
*/

console.log("Hello");        // prints to the console
console.error("Oops");       // prints an error
console.table([{ a: 1 }, { a: 2 }]); // prints a table

alert("Hi");                 // browser only: popup
const name = prompt("Name?"); // browser only: input
```

Rules to remember:

- Statements usually end with `;` (optional but recommended).
- JavaScript is **case-sensitive** (`name` and `Name` are different).
- Use **camelCase** for variables and functions: `myVariableName`.

---

## 4. Variables

Variables store values.

```js
let age = 25;          // can be reassigned
const PI = 3.14159;    // cannot be reassigned
var old = "legacy";    // old style, avoid in new code
```

```js
let score = 10;
score = 20;            // OK

const city = "Manila";
// city = "Cebu";      // TypeError: Assignment to constant variable
```

> `const` does not make objects immutable; it only prevents reassigning the variable:

```js
const user = { name: "Ana" };
user.name = "Ben";     // OK (changing a property)
// user = {};          // Error (reassigning)
```

**Rule of thumb:** use `const` by default, `let` when you need to reassign, avoid `var`.

### Naming rules
- Can contain letters, digits, `_`, `$`
- Cannot start with a digit
- Cannot be a reserved word (`let`, `class`, `if`, ...)

---

## 5. Data Types

### Primitive types

```js
let str = "Hello";            // string
let num = 42;                 // number (integers & decimals)
let big = 123456789012345678901234567890n; // bigint
let isOn = true;              // boolean
let nothing = null;           // null (intentional empty)
let notSet;                   // undefined (no value assigned)
let id = Symbol("id");        // symbol (unique identifier)
```

### Reference types

```js
let arr = [1, 2, 3];                 // array
let obj = { name: "Ana", age: 20 };  // object
let fn = function () {};             // function
```

### Checking types with `typeof`

```js
typeof "hi";        // "string"
typeof 10;          // "number"
typeof true;        // "boolean"
typeof undefined;   // "undefined"
typeof null;        // "object"  (a famous historical quirk)
typeof [];          // "object"
typeof {};          // "object"
typeof (() => {});  // "function"

Array.isArray([]);  // true (the right way to check arrays)
```

---

## 6. Operators

### Arithmetic

```js
5 + 2;   // 7
5 - 2;   // 3
5 * 2;   // 10
5 / 2;   // 2.5
5 % 2;   // 1   (remainder)
5 ** 2;  // 25  (exponent)

let x = 5;
x++;     // 6
x--;     // 5
```

### Assignment

```js
let a = 10;
a += 5;  // 15
a -= 3;  // 12
a *= 2;  // 24
a /= 4;  // 6
a %= 4;  // 2
```

### Comparison

```js
5 == "5";    // true  (loose: converts types)
5 === "5";   // false (strict: no conversion) <- use this
5 != "5";    // false
5 !== "5";   // true
5 > 3;       // true
5 <= 5;      // true
```

### Logical

```js
true && false;   // false (AND)
true || false;   // true  (OR)
!true;           // false (NOT)
```

### Nullish coalescing & optional chaining

```js
const input = null;
const value = input ?? "default";   // "default" (only for null/undefined)

const user = { profile: { email: "a@b.com" } };
user.profile?.email;                // "a@b.com"
user.settings?.theme;               // undefined (no error)
user.getName?.();                   // undefined (no error)
```

### `||` vs `??`

```js
0 || 10;     // 10  (0 is falsy)
0 ?? 10;     // 0   (0 is not null/undefined)
```

### Ternary operator

```js
const age = 18;
const status = age >= 18 ? "adult" : "minor";
```

### Logical assignment

```js
let a = null;
a ??= 5;   // a = 5 if a is null/undefined
let b = 0;
b ||= 7;   // b = 7 if b is falsy
let c = 1;
c &&= 9;   // c = 9 if c is truthy
```

---

## 7. Type Conversion & Coercion

### Explicit conversion

```js
Number("42");        // 42
Number("abc");       // NaN
parseInt("42px");    // 42
parseFloat("3.14");  // 3.14
String(123);         // "123"
(123).toString();    // "123"
Boolean(0);          // false
Boolean("hello");    // true
```

### Implicit coercion (be careful!)

```js
"5" + 2;     // "52"  (number becomes string)
"5" - 2;     // 3     (string becomes number)
true + 1;    // 2
[] + {};     // "[object Object]"
```

### Truthy and falsy

**Falsy values** (everything else is truthy): `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, `NaN`.

```js
if ("") console.log("never runs");
if ("0") console.log("runs! non-empty string is truthy");
if ([]) console.log("runs! empty array is truthy");
```

---

## 8. Strings

```js
const s = "Hello, World";

s.length;                 // 12
s[0];                     // "H"
s.at(-1);                 // "d"
s.toUpperCase();          // "HELLO, WORLD"
s.toLowerCase();          // "hello, world"
s.indexOf("World");       // 7
s.includes("Hello");      // true
s.startsWith("He");       // true
s.endsWith("ld");         // true
s.slice(0, 5);            // "Hello"
s.substring(7);           // "World"
s.replace("World", "JS"); // "Hello, JS"
s.replaceAll("l", "L");   // "HeLLo, WorLd"
s.split(", ");            // ["Hello", "World"]
"  hi  ".trim();          // "hi"
"ab".repeat(3);           // "ababab"
"5".padStart(3, "0");     // "005"
```

### Template literals

```js
const name = "Ana";
const age = 20;
console.log(`My name is ${name} and I am ${age} years old.`);
console.log(`2 + 2 = ${2 + 2}`);

const multi = `Line 1
Line 2`;
```

### Escape characters

```js
"She said \"hi\"";   // double quotes inside
'It\'s fine';        // single quote inside
"Line1\nLine2";      // newline
"Tab\there";         // tab
```

---

## 9. Numbers & Math

```js
0.1 + 0.2;                  // 0.30000000000000004 (floating-point!)
(0.1 + 0.2).toFixed(2);     // "0.30"

Number.isInteger(5);        // true
Number.isNaN(NaN);          // true
Number.MAX_SAFE_INTEGER;    // 9007199254740991

Math.round(4.5);            // 5
Math.floor(4.9);            // 4
Math.ceil(4.1);             // 5
Math.trunc(-4.9);           // -4
Math.abs(-7);               // 7
Math.max(1, 5, 3);          // 5
Math.min(1, 5, 3);          // 1
Math.pow(2, 3);             // 8
Math.sqrt(16);              // 4
Math.random();              // 0 <= n < 1

// Random integer between 1 and 10
const roll = Math.floor(Math.random() * 10) + 1;
```

---

## 10. Conditionals

### if / else if / else

```js
const score = 85;

if (score >= 90) {
  console.log("A");
} else if (score >= 80) {
  console.log("B");
} else {
  console.log("C or below");
}
```

### switch

```js
const day = 3;

switch (day) {
  case 1:
    console.log("Monday");
    break;
  case 2:
    console.log("Tuesday");
    break;
  case 3:
    console.log("Wednesday");
    break;
  default:
    console.log("Another day");
}
```

> Don't forget `break`, or execution "falls through" to the next case.

---

## 11. Loops

### for

```js
for (let i = 0; i < 5; i++) {
  console.log(i);  // 0 1 2 3 4
}
```

### while / do...while

```js
let n = 0;
while (n < 3) {
  console.log(n);
  n++;
}

let m = 10;
do {
  console.log(m);  // runs at least once
} while (m < 5);
```

### for...of (values of arrays, strings, Sets, Maps)

```js
for (const fruit of ["apple", "banana"]) {
  console.log(fruit);
}

for (const ch of "hey") {
  console.log(ch);
}
```

### for...in (keys of an object)

```js
const person = { name: "Ana", age: 20 };
for (const key in person) {
  console.log(key, person[key]);
}
```

### break and continue

```js
for (let i = 0; i < 10; i++) {
  if (i === 3) continue;  // skip 3
  if (i === 6) break;     // stop at 6
  console.log(i);         // 0 1 2 4 5
}
```

### Labeled loops (rarely used)

```js
outer: for (let i = 0; i < 3; i++) {
  for (let j = 0; j < 3; j++) {
    if (j === 1) continue outer;
    console.log(i, j);
  }
}
```

---

## 12. Functions

### Function declaration

```js
function greet(name) {
  return `Hello, ${name}!`;
}
console.log(greet("Ana"));
```

### Function expression

```js
const add = function (a, b) {
  return a + b;
};
```

### Arrow functions

```js
const multiply = (a, b) => a * b;        // implicit return
const square = (x) => x * x;
const sayHi = () => console.log("Hi");
const withBody = (a, b) => {
  const sum = a + b;
  return sum;
};
```

### Default parameters

```js
function greet(name = "friend") {
  return `Hi, ${name}`;
}
greet();        // "Hi, friend"
greet("Ana");   // "Hi, Ana"
```

### Rest parameters

```js
function sum(...nums) {
  return nums.reduce((total, n) => total + n, 0);
}
sum(1, 2, 3, 4);  // 10
```

### Callbacks and higher-order functions

```js
function repeat(times, action) {
  for (let i = 0; i < times; i++) action(i);
}
repeat(3, (i) => console.log("Run", i));
```

### Returning functions

```js
function makeMultiplier(factor) {
  return (n) => n * factor;
}
const double = makeMultiplier(2);
double(5);  // 10
```

### IIFE (Immediately Invoked Function Expression)

```js
(function () {
  console.log("Runs right away");
})();
```

### Recursion

```js
function factorial(n) {
  if (n <= 1) return 1;
  return n * factorial(n - 1);
}
factorial(5);  // 120
```

---

## 13. Arrays

### Creating and accessing

```js
const fruits = ["apple", "banana", "cherry"];

fruits[0];          // "apple"
fruits.at(-1);      // "cherry"
fruits.length;      // 3
```

### Adding and removing

```js
fruits.push("date");        // add to end
fruits.pop();               // remove from end
fruits.unshift("fig");      // add to start
fruits.shift();             // remove from start
fruits.splice(1, 1);        // remove 1 item at index 1
fruits.splice(1, 0, "kiwi");// insert at index 1
```

### Searching

```js
const nums = [5, 12, 8, 130, 44];

nums.indexOf(8);              // 2
nums.includes(12);            // true
nums.find((n) => n > 10);     // 12
nums.findIndex((n) => n > 10);// 1
nums.findLast((n) => n < 50); // 44
```

### Transforming (the big three)

```js
const numbers = [1, 2, 3, 4, 5];

// map: transform each item
numbers.map((n) => n * 2);            // [2, 4, 6, 8, 10]

// filter: keep items that pass a test
numbers.filter((n) => n % 2 === 0);   // [2, 4]

// reduce: combine into a single value
numbers.reduce((sum, n) => sum + n, 0); // 15
```

### Other useful methods

```js
numbers.forEach((n) => console.log(n));
numbers.some((n) => n > 4);       // true  (at least one)
numbers.every((n) => n > 0);      // true  (all)
numbers.slice(1, 3);              // [2, 3] (doesn't modify)
numbers.concat([6, 7]);           // new combined array
numbers.reverse();                // reverses in place
[3, 1, 2].sort();                 // [1, 2, 3]
[10, 9, 1].sort((a, b) => a - b); // [1, 9, 10] (numeric sort!)
["a", "b"].join("-");             // "a-b"
[1, [2, [3]]].flat(Infinity);     // [1, 2, 3]
Array.from({ length: 3 }, (_, i) => i); // [0, 1, 2]
Array.of(1, 2, 3);                // [1, 2, 3]
[1, 2, 3].toSorted((a, b) => b - a); // [3, 2, 1] (non-mutating, modern)
```

### Chaining

```js
const result = [1, 2, 3, 4, 5, 6]
  .filter((n) => n % 2 === 0)
  .map((n) => n * 10)
  .reduce((sum, n) => sum + n, 0);
// 120
```

### Copying arrays

```js
const original = [1, 2, 3];
const copy = [...original];       // shallow copy
const deep = structuredClone([[1], [2]]); // deep copy
```

---

## 14. Objects

### Creating and accessing

```js
const person = {
  name: "Ana",
  age: 20,
  isStudent: true,
  address: { city: "Manila", zip: 1000 },
  greet() {
    return `Hi, I'm ${this.name}`;
  },
};

person.name;            // dot notation
person["age"];          // bracket notation
person.address.city;    // nested
person.greet();         // method call
```

### Adding, updating, deleting

```js
person.email = "ana@mail.com";  // add
person.age = 21;                // update
delete person.isStudent;        // remove
```

### Checking and iterating

```js
"name" in person;                     // true
person.hasOwnProperty("name");        // true
Object.hasOwn(person, "name");        // true (modern)

Object.keys(person);                  // ["name", "age", ...]
Object.values(person);                // values
Object.entries(person);               // [["name","Ana"], ...]

for (const [key, value] of Object.entries(person)) {
  console.log(key, value);
}
```

### Shorthand and computed properties

```js
const name = "Ana";
const age = 20;
const user = { name, age };           // { name: "Ana", age: 20 }

const field = "score";
const data = { [field]: 99 };         // { score: 99 }
```

### Copying and merging

```js
const a = { x: 1 };
const b = { y: 2 };
const merged = { ...a, ...b };            // { x: 1, y: 2 }
const copy = Object.assign({}, a);
const deepCopy = structuredClone(person);  // deep (functions not allowed)
```

### Freezing

```js
const config = Object.freeze({ debug: true });
config.debug = false;  // ignored (or error in strict mode)
```

---

## 15. Destructuring, Spread & Rest

### Array destructuring

```js
const [first, second, ...others] = [10, 20, 30, 40];
// first=10, second=20, others=[30, 40]

const [a, , c] = [1, 2, 3];  // skip an item
let x = 1, y = 2;
[x, y] = [y, x];             // swap
```

### Object destructuring

```js
const user = { name: "Ana", age: 20, city: "Manila" };

const { name, age } = user;
const { city: town } = user;             // rename
const { country = "PH" } = user;         // default
const { name: n, ...rest } = user;       // rest

// In function parameters
function show({ name, age }) {
  console.log(name, age);
}
show(user);
```

### Spread

```js
const nums = [1, 2, 3];
const more = [...nums, 4, 5];             // [1,2,3,4,5]
Math.max(...nums);                        // 3

const base = { a: 1 };
const extended = { ...base, b: 2 };       // { a: 1, b: 2 }
```

---

## 16. Scope, Hoisting & Closures

### Scope

```js
const globalVar = "I'm global";

function test() {
  const local = "I'm local to the function";
  if (true) {
    let blockScoped = "only inside this block";
    var functionScoped = "visible in whole function";
  }
  // console.log(blockScoped);  // ReferenceError
  console.log(functionScoped);   // works
}
```

### Hoisting

```js
console.log(a);  // undefined (var is hoisted, value is not)
var a = 5;

// console.log(b); // ReferenceError (let/const are in the "temporal dead zone")
let b = 5;

sayHi();           // works! function declarations are fully hoisted
function sayHi() { console.log("Hi"); }
```

### Closures

A closure is a function that remembers the variables from where it was created.

```js
function counter() {
  let count = 0;
  return function () {
    count++;
    return count;
  };
}

const next = counter();
next();  // 1
next();  // 2
next();  // 3
```

Common use: private data.

```js
function createWallet(initial) {
  let balance = initial;
  return {
    deposit: (n) => (balance += n),
    getBalance: () => balance,
  };
}
const wallet = createWallet(100);
wallet.deposit(50);
wallet.getBalance();  // 150  (balance can't be touched directly)
```

---

## 17. The `this` Keyword

`this` depends on **how a function is called**.

```js
const person = {
  name: "Ana",
  regular() { return this.name; },     // this = person
  arrow: () => typeof this,            // arrow: uses outer this (not person)
};

person.regular();   // "Ana"

const fn = person.regular;
// fn();            // this is lost (undefined in strict mode)
```

### Fixing `this`

```js
const bound = person.regular.bind(person);
bound();                                  // "Ana"

function intro(greeting) {
  return `${greeting}, ${this.name}`;
}
intro.call({ name: "Ben" }, "Hello");     // "Hello, Ben"
intro.apply({ name: "Cy" }, ["Hey"]);     // "Hey, Cy"
```

Arrow functions don't have their own `this`; they inherit it, which is perfect for callbacks:

```js
class Timer {
  seconds = 0;
  start() {
    setInterval(() => {
      this.seconds++;   // `this` is the Timer instance
    }, 1000);
  }
}
```

---

## 18. Classes & OOP

### Basic class

```js
class Animal {
  constructor(name) {
    this.name = name;
  }

  speak() {
    return `${this.name} makes a sound.`;
  }
}

const dog = new Animal("Rex");
dog.speak();  // "Rex makes a sound."
```

### Inheritance

```js
class Dog extends Animal {
  constructor(name, breed) {
    super(name);          // call parent constructor
    this.breed = breed;
  }

  speak() {
    return `${this.name} barks!`;
  }
}

new Dog("Rex", "Labrador").speak();  // "Rex barks!"
```

### Getters, setters, static, and private fields

```js
class BankAccount {
  #balance = 0;                 // private field
  static bankName = "JS Bank";  // static property

  constructor(owner) {
    this.owner = owner;
  }

  get balance() {
    return this.#balance;
  }

  set balance(value) {
    if (value < 0) throw new Error("Negative balance!");
    this.#balance = value;
  }

  deposit(amount) {
    this.#balance += amount;
  }

  static create(owner) {
    return new BankAccount(owner);
  }
}

const acc = BankAccount.create("Ana");
acc.deposit(100);
acc.balance;           // 100
// acc.#balance;       // SyntaxError (private)
```

### Prototypes (what classes are built on)

```js
function Person(name) {
  this.name = name;
}
Person.prototype.hello = function () {
  return `Hi ${this.name}`;
};
new Person("Ana").hello();
```

---

## 19. Modules (import / export)

### math.js

```js
export const PI = 3.14159;
export function add(a, b) { return a + b; }

export default function multiply(a, b) { return a * b; }
```

### main.js

```js
import multiply, { PI, add } from "./math.js";
import * as MathUtils from "./math.js";
import { add as sum } from "./math.js";   // rename

console.log(add(1, 2), multiply(2, 3), PI);
```

In the browser, load with:

```html
<script type="module" src="main.js"></script>
```

In Node.js, use `.mjs` files or set `"type": "module"` in `package.json`.

### Dynamic import

```js
const module = await import("./math.js");
```

---

## 20. Error Handling

```js
try {
  const data = JSON.parse("not json");
} catch (error) {
  console.error("Failed:", error.message);
} finally {
  console.log("Always runs");
}
```

### Throwing errors

```js
function divide(a, b) {
  if (b === 0) throw new Error("Cannot divide by zero");
  return a / b;
}

try {
  divide(1, 0);
} catch (e) {
  console.log(e.name, e.message);
}
```

### Custom errors

```js
class ValidationError extends Error {
  constructor(message, field) {
    super(message);
    this.name = "ValidationError";
    this.field = field;
  }
}

try {
  throw new ValidationError("Email is invalid", "email");
} catch (e) {
  if (e instanceof ValidationError) {
    console.log(`Problem in ${e.field}: ${e.message}`);
  }
}
```

Built-in error types: `Error`, `TypeError`, `ReferenceError`, `SyntaxError`, `RangeError`.

---

## 21. Asynchronous JavaScript

JavaScript is single-threaded. Async code lets long tasks (network, timers, files) run without freezing the program.

### Timers

```js
setTimeout(() => console.log("after 1 second"), 1000);

const id = setInterval(() => console.log("tick"), 1000);
clearInterval(id);
```

### Callbacks (old style)

```js
function fetchUser(callback) {
  setTimeout(() => callback({ name: "Ana" }), 500);
}
fetchUser((user) => console.log(user));
```

Deeply nested callbacks become "callback hell". Promises fix that.

### Promises

```js
const wait = (ms) =>
  new Promise((resolve, reject) => {
    if (ms < 0) reject(new Error("Negative time"));
    setTimeout(() => resolve(`Waited ${ms}ms`), ms);
  });

wait(500)
  .then((msg) => console.log(msg))
  .catch((err) => console.error(err))
  .finally(() => console.log("done"));
```

### Promise combinators

```js
Promise.all([wait(100), wait(200)]);        // waits for all; fails if any fails
Promise.allSettled([wait(100), wait(-1)]);  // waits for all; never rejects
Promise.race([wait(100), wait(200)]);       // first to settle
Promise.any([wait(-1), wait(200)]);         // first to succeed
```

### async / await (the modern way)

```js
async function loadData() {
  try {
    const msg = await wait(500);
    console.log(msg);
    return msg;
  } catch (err) {
    console.error(err);
  }
}

loadData();
```

### Running in parallel

```js
async function main() {
  const [a, b] = await Promise.all([wait(300), wait(300)]); // ~300ms total
}
```

### Event loop in short

1. Synchronous code runs first.
2. Then **microtasks** (Promises, `await`).
3. Then **macrotasks** (`setTimeout`, events).

```js
console.log(1);
setTimeout(() => console.log(2), 0);
Promise.resolve().then(() => console.log(3));
console.log(4);
// Output: 1 4 3 2
```

---

## 22. Working with JSON

```js
const obj = { name: "Ana", age: 20, hobbies: ["code", "music"] };

const json = JSON.stringify(obj);          // object -> string
const pretty = JSON.stringify(obj, null, 2); // formatted
const back = JSON.parse(json);             // string -> object
```

JSON limits: no functions, no `undefined`, no comments, keys must be double-quoted strings.

---

## 23. Date, Map, Set & Other Built-ins

### Date

```js
const now = new Date();
now.getFullYear();
now.getMonth();        // 0-11 (January = 0!)
now.getDate();
now.getDay();          // 0 = Sunday
now.toISOString();

const d = new Date("2026-12-25");
const diffDays = (d - now) / (1000 * 60 * 60 * 24);

now.toLocaleDateString("en-PH", { dateStyle: "long" });
```

### Map (key-value, any key type)

```js
const map = new Map();
map.set("a", 1);
map.set({ id: 1 }, "object key");
map.get("a");      // 1
map.has("a");      // true
map.delete("a");
map.size;

for (const [k, v] of map) console.log(k, v);
```

### Set (unique values)

```js
const set = new Set([1, 2, 2, 3]);   // {1, 2, 3}
set.add(4);
set.has(2);          // true
[...set];            // back to array

const unique = [...new Set([1, 1, 2, 3, 3])]; // [1, 2, 3]
```

### WeakMap / WeakSet

Hold object keys weakly (garbage-collectable); useful for private metadata.

### Intl (formatting)

```js
new Intl.NumberFormat("en-PH", { style: "currency", currency: "PHP" }).format(1234.5);
// "₱1,234.50"
```

---

## 24. The DOM (Browser)

The DOM (Document Object Model) represents the page as a tree of objects.

### Selecting elements

```js
document.getElementById("title");
document.querySelector(".card");          // first match
document.querySelectorAll("li");          // all matches (NodeList)
```

### Changing content and style

```js
const title = document.querySelector("h1");
title.textContent = "New title";
title.innerHTML = "<em>Styled</em>";      // careful with user input (XSS)
title.style.color = "tomato";
title.classList.add("active");
title.classList.remove("active");
title.classList.toggle("dark");
title.setAttribute("data-id", "5");
```

### Creating and removing elements

```js
const li = document.createElement("li");
li.textContent = "New item";
document.querySelector("ul").appendChild(li);

li.remove();
```

### Traversing

```js
el.parentElement;
el.children;
el.nextElementSibling;
el.closest(".container");
```

---

## 25. Events

```js
const button = document.querySelector("#btn");

button.addEventListener("click", (event) => {
  console.log("Clicked!", event.target);
});
```

Common events: `click`, `dblclick`, `input`, `change`, `submit`, `keydown`, `keyup`, `mouseover`, `scroll`, `load`, `DOMContentLoaded`.

### Forms

```js
form.addEventListener("submit", (e) => {
  e.preventDefault();                       // stop page reload
  const data = new FormData(form);
  console.log(Object.fromEntries(data));
});
```

### Event delegation

One listener for many children:

```js
document.querySelector("ul").addEventListener("click", (e) => {
  if (e.target.matches("li")) {
    e.target.classList.toggle("done");
  }
});
```

### Removing listeners

```js
function handler() { console.log("hi"); }
button.addEventListener("click", handler);
button.removeEventListener("click", handler);
```

---

## 26. Fetch API

```js
async function getPosts() {
  try {
    const response = await fetch("https://jsonplaceholder.typicode.com/posts");
    if (!response.ok) throw new Error(`HTTP ${response.status}`);
    const posts = await response.json();
    console.log(posts.slice(0, 3));
  } catch (err) {
    console.error("Request failed:", err);
  }
}
getPosts();
```

### POST request

```js
await fetch("https://jsonplaceholder.typicode.com/posts", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ title: "Hello", body: "World", userId: 1 }),
});
```

---

## 27. Web Storage

```js
// localStorage: persists after closing the browser
localStorage.setItem("theme", "dark");
localStorage.getItem("theme");        // "dark"
localStorage.removeItem("theme");
localStorage.clear();

// sessionStorage: cleared when the tab closes
sessionStorage.setItem("temp", "123");

// Store objects as JSON
localStorage.setItem("user", JSON.stringify({ name: "Ana" }));
const user = JSON.parse(localStorage.getItem("user"));
```

---

## 28. Regular Expressions

```js
const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
emailRegex.test("ana@mail.com");   // true

"2026-12-07".match(/(\d{4})-(\d{2})-(\d{2})/);
"a1b2c3".replace(/\d/g, "#");      // "a#b#c#"
"one two".split(/\s+/);            // ["one", "two"]

[..."a1b22".matchAll(/\d+/g)].map((m) => m[0]); // ["1", "22"]
```

Common pieces: `\d` digit, `\w` word char, `\s` whitespace, `.` any char, `*` 0+, `+` 1+, `?` optional, `^` start, `$` end, `[abc]` set, `(...)` group. Flags: `g` global, `i` case-insensitive, `m` multiline.

---

## 29. Iterators & Generators

```js
function* countTo(n) {
  for (let i = 1; i <= n; i++) {
    yield i;
  }
}

for (const num of countTo(3)) console.log(num); // 1 2 3
[...countTo(5)];                                // [1,2,3,4,5]
```

### Custom iterable

```js
const range = {
  from: 1,
  to: 3,
  [Symbol.iterator]() {
    let current = this.from;
    const last = this.to;
    return {
      next: () =>
        current <= last
          ? { value: current++, done: false }
          : { value: undefined, done: true },
    };
  },
};
console.log([...range]); // [1, 2, 3]
```

### Async iteration

```js
async function* ticker() {
  for (let i = 0; i < 3; i++) {
    await new Promise((r) => setTimeout(r, 500));
    yield i;
  }
}
for await (const t of ticker()) console.log(t);
```

---

## 30. Best Practices

- Use `const` by default, `let` when needed, never `var`.
- Always use `===` and `!==`.
- Use meaningful names: `userAge`, not `x`.
- Keep functions small and single-purpose.
- Handle errors in async code (`try/catch`).
- Avoid global variables.
- Use `"use strict";` (modules are strict by default).
- Prefer array methods (`map`, `filter`, `reduce`) over manual loops when it improves clarity.
- Don't mutate data you don't own; copy with spread or `structuredClone`.
- Use a linter (ESLint) and formatter (Prettier).
- Never insert untrusted user input with `innerHTML`.

---

## 31. Mini Project: To-Do List

**index.html**

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>To-Do</title>
  </head>
  <body>
    <h1>To-Do List</h1>
    <form id="form">
      <input id="input" placeholder="New task" required />
      <button>Add</button>
    </form>
    <ul id="list"></ul>
    <script src="app.js"></script>
  </body>
</html>
```

**app.js**

```js
const form = document.querySelector("#form");
const input = document.querySelector("#input");
const list = document.querySelector("#list");

let todos = JSON.parse(localStorage.getItem("todos")) ?? [];

function save() {
  localStorage.setItem("todos", JSON.stringify(todos));
}

function render() {
  list.innerHTML = "";
  todos.forEach((todo, index) => {
    const li = document.createElement("li");
    li.textContent = todo.text;
    li.style.textDecoration = todo.done ? "line-through" : "none";

    li.addEventListener("click", () => {
      todos[index].done = !todos[index].done;
      save();
      render();
    });

    const del = document.createElement("button");
    del.textContent = "x";
    del.addEventListener("click", (e) => {
      e.stopPropagation();
      todos.splice(index, 1);
      save();
      render();
    });

    li.append(" ", del);
    list.appendChild(li);
  });
}

form.addEventListener("submit", (e) => {
  e.preventDefault();
  todos.push({ text: input.value.trim(), done: false });
  input.value = "";
  save();
  render();
});

render();
```

---

## 32. What to Learn Next

1. **TypeScript** (see `TypeScript-Basics.md`)
2. A framework: React, Vue, Svelte, or Angular
3. Node.js, Express, and building APIs
4. Testing: Jest or Vitest
5. Build tools: Vite, npm, and bundlers
6. Data structures and algorithms in JS

### Handy resources

- [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
- [javascript.info](https://javascript.info)
- [ECMAScript spec](https://tc39.es/ecma262/)

Happy coding!