# Preparing for JavaScript interview topics
_Exported on 9/10/2025 at 14:05:14 GMT+5:30 from Cursor (1.5.9)_

---

**User**

im preparing for javascript interview please tell me what topic i need to focus and its expanantion too.

---

**Cursor**

I'll help you prepare for your JavaScript interview by outlining the key topics you should focus on and providing detailed explanations for each. Let me create a comprehensive study guide for you.


# JavaScript Interview Preparation Guide

Here's a comprehensive breakdown of the essential JavaScript topics you should focus on for your interview:

## 1. **Core JavaScript Fundamentals**

### **Variables and Data Types**
- **var, let, const** - Hoisting, scope differences, temporal dead zone
- **Primitive vs Reference types** - String, Number, Boolean, null, undefined, Symbol, BigInt
- **Type coercion and type checking** - `typeof`, `instanceof`, `===` vs `==`

### **Functions**
- **Function declarations vs expressions**
- **Arrow functions** - `this` binding, lexical scoping
- **Higher-order functions** - map, filter, reduce, forEach
- **Closures** - Lexical scoping, practical applications
- **IIFE (Immediately Invoked Function Expressions)**

## 2. **Scope and Hoisting**

### **Scope Chain**
- Global, function, and block scope
- Lexical scoping vs dynamic scoping
- How JavaScript engine looks up variables

### **Hoisting**
- Variable hoisting (var vs let/const)
- Function hoisting
- Temporal Dead Zone for let/const

## 3. **`this` Keyword and Context**

### **`this` Binding Rules**
- Default binding
- Implicit binding
- Explicit binding (call, apply, bind)
- New binding
- Arrow functions and `this`

### **Examples:**
```javascript
// Implicit binding
const obj = {
  name: 'John',
  greet() {
    console.log(this.name); // 'John'
  }
};

// Explicit binding
function greet() {
  console.log(this.name);
}
greet.call(obj); // 'John'

// Arrow functions
const obj2 = {
  name: 'Jane',
  greet: () => {
    console.log(this.name); // undefined (lexical this)
  }
};
```

## 4. **Prototypes and Inheritance**

### **Prototype Chain**
- How JavaScript implements inheritance
- `__proto__` vs `prototype`
- `Object.create()`, `Object.setPrototypeOf()`

### **Constructor Functions and Classes**
- ES5 constructor functions
- ES6 classes
- `super` keyword
- Static methods

## 5. **Asynchronous JavaScript**

### **Callbacks**
- Callback hell problem
- Error handling patterns

### **Promises**
- Promise states (pending, fulfilled, rejected)
- `.then()`, `.catch()`, `.finally()`
- Promise chaining
- `Promise.all()`, `Promise.race()`, `Promise.allSettled()`

### **Async/Await**
- Syntactic sugar over promises
- Error handling with try/catch
- Sequential vs parallel execution

### **Event Loop**
- Call stack, web APIs, task queue, microtask queue
- `setTimeout` vs `setImmediate`
- `process.nextTick()` (Node.js)

## 6. **ES6+ Features**

### **Destructuring**
- Array and object destructuring
- Default values and rest parameters

### **Template Literals**
- String interpolation
- Tagged templates

### **Modules**
- `import`/`export` syntax
- Default vs named exports
- Dynamic imports

### **Spread and Rest Operators**
- Array spreading
- Object spreading
- Rest parameters

## 7. **Array Methods and Functional Programming**

### **Essential Array Methods**
- `map()`, `filter()`, `reduce()`, `forEach()`
- `find()`, `findIndex()`, `some()`, `every()`
- `slice()`, `splice()`, `concat()`
- `sort()`, `reverse()`

### **Functional Programming Concepts**
- Pure functions
- Immutability
- Higher-order functions
- Currying and partial application

## 8. **Error Handling**

### **Try-Catch-Finally**
- Error types and custom errors
- Error propagation
- Finally block behavior

### **Promise Error Handling**
- `.catch()` vs try/catch with async/await
- Unhandled promise rejections

## 9. **DOM Manipulation**

### **Element Selection and Manipulation**
- `querySelector()`, `getElementById()`, `getElementsByClassName()`
- Creating, modifying, and removing elements
- Event handling and event delegation

### **Event System**
- Event bubbling and capturing
- `preventDefault()` and `stopPropagation()`
- Custom events

## 10. **Memory Management**

### **Garbage Collection**
- Reference counting
- Mark and sweep algorithm
- Memory leaks and how to avoid them

### **Closures and Memory**
- How closures can cause memory leaks
- Best practices for cleanup

## 11. **Common Interview Questions**

### **Coding Challenges**
1. **Implement debounce/throttle functions**
2. **Deep clone an object**
3. **Implement a simple Promise**
4. **Flatten a nested array**
5. **Find the most frequent element in an array**
6. **Implement bind, call, or apply**
7. **Create a memoization function**

### **Conceptual Questions**
1. "Explain the difference between `==` and `===`"
2. "What is the event loop and how does it work?"
3. "Explain closures with examples"
4. "What's the difference between `let` and `var`?"
5. "How does `this` work in JavaScript?"

## 12. **Advanced Topics (Senior Level)**

### **Design Patterns**
- Module pattern
- Observer pattern
- Singleton pattern
- Factory pattern

### **Performance Optimization**
- Debouncing and throttling
- Lazy loading
- Code splitting
- Bundle optimization

### **Testing**
- Unit testing concepts
- Mocking and stubbing
- Test-driven development

## Study Strategy

1. **Start with fundamentals** - Make sure you understand the basics thoroughly
2. **Practice coding** - Implement common algorithms and data structures
3. **Build projects** - Apply concepts in real-world scenarios
4. **Mock interviews** - Practice explaining concepts out loud
5. **Review common patterns** - Understand when and why to use specific patterns

## Resources for Practice

- **LeetCode** - Algorithm problems
- **HackerRank** - JavaScript challenges
- **MDN Web Docs** - Official JavaScript documentation
- **JavaScript.info** - Comprehensive tutorial
- **You Don't Know JS** - Deep dive series

Would you like me to elaborate on any specific topic or provide more detailed examples for any particular area?


```javascript
// Implicit binding
const obj = {
  name: 'John',
  greet() {
    console.log(this.name); // 'John'
  }
};

// Explicit binding
function greet() {
  console.log(this.name);
}
greet.call(obj); // 'John'

// Arrow functions
const obj2 = {
  name: 'Jane',
  greet: () => {
    console.log(this.name); // undefined (lexical this)
  }
};
```

---

**User**

Please go one by one like point 1 to 12 

anf give me detailed explanation of each topic with its detailed code and its better approch, 2-3 example in detailed explanation, no matter how long it is just give it to me i need in depth so that i don't failed in interview please give me follow up question withdetailed answer, please do thjis

---

**Cursor**

I'll provide you with an in-depth, detailed explanation of each topic with comprehensive code examples, best practices, and follow-up questions. Let me start with the first topic and work through all 12 systematically.


# **TOPIC 1: CORE JAVASCRIPT FUNDAMENTALS**

## **1.1 Variables and Data Types**

### **var, let, const - Deep Dive**

#### **var (Function-Scoped)**
```javascript
// Example 1: var hoisting and function scope
console.log(x); // undefined (not ReferenceError!)
var x = 5;
console.log(x); // 5

function example() {
    console.log(y); // undefined
    var y = 10;
    console.log(y); // 10
}

// What actually happens (hoisting):
var x; // Declaration is hoisted
console.log(x); // undefined
x = 5;
console.log(x); // 5
```

#### **let (Block-Scoped)**
```javascript
// Example 2: let block scope and temporal dead zone
console.log(a); // ReferenceError: Cannot access 'a' before initialization
let a = 5;

if (true) {
    let b = 10;
    console.log(b); // 10
}
console.log(b); // ReferenceError: b is not defined

// Temporal Dead Zone example
let c = 1;
if (true) {
    console.log(c); // ReferenceError: Cannot access 'c' before initialization
    let c = 2; // This creates a new binding in this block
}
```

#### **const (Block-Scoped, Immutable Reference)**
```javascript
// Example 3: const behavior
const obj = { name: 'John' };
obj.name = 'Jane'; // ✅ Allowed - modifying property
obj.age = 25; // ✅ Allowed - adding property
// obj = { name: 'Bob' }; // ❌ TypeError: Assignment to constant variable

const arr = [1, 2, 3];
arr.push(4); // ✅ Allowed - modifying array
arr[0] = 10; // ✅ Allowed - modifying element
// arr = [5, 6, 7]; // ❌ TypeError: Assignment to constant variable

// Best practice: Use const by default, let when reassignment needed
const PI = 3.14159;
let counter = 0;
counter++; // Reassignment needed
```

### **Primitive vs Reference Types**

#### **Primitive Types (Immutable)**
```javascript
// Example 1: Primitive types behavior
let a = 5;
let b = a; // b gets a copy of the value
a = 10;
console.log(a); // 10
console.log(b); // 5 (unchanged)

let str1 = "Hello";
let str2 = str1; // str2 gets a copy
str1 = "World";
console.log(str1); // "World"
console.log(str2); // "Hello" (unchanged)

// String immutability
let name = "John";
name[0] = "J"; // This doesn't work!
console.log(name); // "John" (unchanged)
```

#### **Reference Types (Mutable)**
```javascript
// Example 2: Reference types behavior
let obj1 = { name: 'John', age: 25 };
let obj2 = obj1; // obj2 gets a reference to the same object
obj1.name = 'Jane';
console.log(obj1.name); // "Jane"
console.log(obj2.name); // "Jane" (both point to same object!)

let arr1 = [1, 2, 3];
let arr2 = arr1; // arr2 gets a reference to the same array
arr1.push(4);
console.log(arr1); // [1, 2, 3, 4]
console.log(arr2); // [1, 2, 3, 4] (both point to same array!)
```

### **Type Coercion and Type Checking**

#### **Type Coercion Examples**
```javascript
// Example 1: Loose equality (==) vs Strict equality (===)
console.log(5 == "5"); // true (type coercion)
console.log(5 === "5"); // false (no type coercion)

console.log(0 == false); // true (both coerced to 0)
console.log(0 === false); // false (different types)

console.log(null == undefined); // true (special case)
console.log(null === undefined); // false

// Example 2: Truthy and Falsy values
console.log(Boolean(0)); // false
console.log(Boolean("")); // false
console.log(Boolean(null)); // false
console.log(Boolean(undefined)); // false
console.log(Boolean(NaN)); // false
console.log(Boolean(false)); // false

console.log(Boolean(1)); // true
console.log(Boolean("hello")); // true
console.log(Boolean([])); // true (empty array is truthy!)
console.log(Boolean({})); // true (empty object is truthy!)
```

#### **Type Checking Methods**
```javascript
// Example 3: Different ways to check types
let value = "Hello";

// typeof operator
console.log(typeof value); // "string"
console.log(typeof 42); // "number"
console.log(typeof true); // "boolean"
console.log(typeof undefined); // "undefined"
console.log(typeof null); // "object" (bug in JavaScript!)
console.log(typeof []); // "object"
console.log(typeof {}); // "object"
console.log(typeof function() {}); // "function"

// instanceof operator
console.log([] instanceof Array); // true
console.log({} instanceof Object); // true
console.log([] instanceof Object); // true (arrays are objects)

// Object.prototype.toString.call() - most reliable
console.log(Object.prototype.toString.call([])); // "[object Array]"
console.log(Object.prototype.toString.call({})); // "[object Object]"
console.log(Object.prototype.toString.call(null)); // "[object Null]"
console.log(Object.prototype.toString.call(undefined)); // "[object Undefined]"

// Best practice: Create utility functions
function getType(value) {
    return Object.prototype.toString.call(value).slice(8, -1).toLowerCase();
}

console.log(getType([])); // "array"
console.log(getType({})); // "object"
console.log(getType(null)); // "null"
console.log(getType(undefined)); // "undefined"
```

## **1.2 Functions - Comprehensive Guide**

### **Function Declarations vs Expressions**

#### **Function Declarations (Hoisted)**
```javascript
// Example 1: Function declarations are hoisted
console.log(sayHello("John")); // "Hello, John!" (works!)

function sayHello(name) {
    return `Hello, ${name}!`;
}

// What actually happens:
// function sayHello(name) { ... } // Hoisted to top
// console.log(sayHello("John")); // Executes
```

#### **Function Expressions (Not Hoisted)**
```javascript
// Example 2: Function expressions are not hoisted
console.log(sayGoodbye("John")); // TypeError: sayGoodbye is not a function

var sayGoodbye = function(name) {
    return `Goodbye, ${name}!`;
};

// What actually happens:
// var sayGoodbye; // Declaration hoisted, but undefined
// console.log(sayGoodbye("John")); // TypeError: sayGoodbye is not a function
// sayGoodbye = function(name) { ... }; // Assignment happens here
```

### **Arrow Functions - Deep Dive**

#### **Syntax and Behavior**
```javascript
// Example 1: Arrow function syntax variations
// Traditional function
function multiply(a, b) {
    return a * b;
}

// Arrow function - single expression
const multiplyArrow = (a, b) => a * b;

// Arrow function - multiple statements
const multiplyArrowBlock = (a, b) => {
    const result = a * b;
    return result;
};

// Arrow function - single parameter (parentheses optional)
const square = x => x * x;
const squareWithParens = (x) => x * x;

// Arrow function - no parameters
const getCurrentTime = () => new Date();

// Arrow function - returning object literal
const createPerson = (name, age) => ({ name, age });
```

#### **`this` Binding in Arrow Functions**
```javascript
// Example 2: this binding differences
const person = {
    name: 'John',
    
    // Traditional function - has its own 'this'
    greetTraditional: function() {
        console.log(`Hello, I'm ${this.name}`);
        
        // Nested function loses 'this' context
        function innerFunction() {
            console.log(`Inner: ${this.name}`); // undefined (or global object)
        }
        innerFunction();
    },
    
    // Arrow function - inherits 'this' from lexical scope
    greetArrow: function() {
        console.log(`Hello, I'm ${this.name}`);
        
        // Arrow function preserves 'this' from outer scope
        const innerArrow = () => {
            console.log(`Inner: ${this.name}`); // "John"
        };
        innerArrow();
    }
};

person.greetTraditional(); // "Hello, I'm John" then "Inner: undefined"
person.greetArrow(); // "Hello, I'm John" then "Inner: John"
```

#### **When NOT to Use Arrow Functions**
```javascript
// Example 3: Cases where arrow functions are not suitable

// 1. Object methods (lose 'this' context)
const calculator = {
    value: 0,
    
    // ❌ Bad - arrow function doesn't have its own 'this'
    add: (num) => {
        this.value += num; // 'this' refers to global object
    },
    
    // ✅ Good - traditional function has proper 'this'
    addTraditional: function(num) {
        this.value += num; // 'this' refers to calculator object
    }
};

// 2. Constructor functions
// ❌ Bad - arrow functions can't be used as constructors
const Person = (name) => {
    this.name = name; // TypeError: Person is not a constructor
};

// ✅ Good - traditional function for constructors
function Person(name) {
    this.name = name;
}

// 3. Event handlers where you need 'this' to refer to the element
// ❌ Bad - 'this' won't refer to the button element
button.addEventListener('click', () => {
    this.classList.add('clicked'); // 'this' is not the button
});

// ✅ Good - traditional function for event handlers
button.addEventListener('click', function() {
    this.classList.add('clicked'); // 'this' is the button element
});
```

### **Higher-Order Functions**

#### **map() - Transform Arrays**
```javascript
// Example 1: map() - creates new array with transformed elements
const numbers = [1, 2, 3, 4, 5];

// Double each number
const doubled = numbers.map(num => num * 2);
console.log(doubled); // [2, 4, 6, 8, 10]

// Convert to objects
const objects = numbers.map(num => ({ value: num, squared: num * num }));
console.log(objects);
// [{ value: 1, squared: 1 }, { value: 2, squared: 4 }, ...]

// Extract specific properties
const users = [
    { id: 1, name: 'John', age: 25 },
    { id: 2, name: 'Jane', age: 30 },
    { id: 3, name: 'Bob', age: 35 }
];

const names = users.map(user => user.name);
console.log(names); // ['John', 'Jane', 'Bob']

// Advanced: map with index
const indexed = numbers.map((num, index) => `${index}: ${num}`);
console.log(indexed); // ['0: 1', '1: 2', '2: 3', '3: 4', '4: 5']
```

#### **filter() - Select Elements**
```javascript
// Example 2: filter() - creates new array with elements that pass test
const numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

// Get even numbers
const evens = numbers.filter(num => num % 2 === 0);
console.log(evens); // [2, 4, 6, 8, 10]

// Get numbers greater than 5
const greaterThanFive = numbers.filter(num => num > 5);
console.log(greaterThanFive); // [6, 7, 8, 9, 10]

// Filter users by age
const users = [
    { name: 'John', age: 25, active: true },
    { name: 'Jane', age: 30, active: false },
    { name: 'Bob', age: 35, active: true },
    { name: 'Alice', age: 20, active: true }
];

const activeUsers = users.filter(user => user.active);
console.log(activeUsers); // [{ name: 'John', age: 25, active: true }, ...]

const adults = users.filter(user => user.age >= 25);
console.log(adults); // [{ name: 'John', age: 25, active: true }, ...]

// Complex filtering
const activeAdults = users.filter(user => user.active && user.age >= 25);
console.log(activeAdults); // [{ name: 'John', age: 25, active: true }, { name: 'Bob', age: 35, active: true }]
```

#### **reduce() - Accumulate Values**
```javascript
// Example 3: reduce() - reduces array to single value
const numbers = [1, 2, 3, 4, 5];

// Sum all numbers
const sum = numbers.reduce((accumulator, current) => accumulator + current, 0);
console.log(sum); // 15

// Find maximum number
const max = numbers.reduce((acc, current) => Math.max(acc, current));
console.log(max); // 5

// Count occurrences
const words = ['apple', 'banana', 'apple', 'orange', 'banana', 'apple'];
const wordCount = words.reduce((acc, word) => {
    acc[word] = (acc[word] || 0) + 1;
    return acc;
}, {});
console.log(wordCount); // { apple: 3, banana: 2, orange: 1 }

// Flatten array
const nested = [[1, 2], [3, 4], [5, 6]];
const flattened = nested.reduce((acc, current) => acc.concat(current), []);
console.log(flattened); // [1, 2, 3, 4, 5, 6]

// Group by property
const users = [
    { name: 'John', department: 'IT' },
    { name: 'Jane', department: 'HR' },
    { name: 'Bob', department: 'IT' },
    { name: 'Alice', department: 'Finance' }
];

const groupedByDept = users.reduce((acc, user) => {
    const dept = user.department;
    if (!acc[dept]) {
        acc[dept] = [];
    }
    acc[dept].push(user);
    return acc;
}, {});
console.log(groupedByDept);
// {
//   IT: [{ name: 'John', department: 'IT' }, { name: 'Bob', department: 'IT' }],
//   HR: [{ name: 'Jane', department: 'HR' }],
//   Finance: [{ name: 'Alice', department: 'Finance' }]
// }
```

### **Closures - Advanced Concepts**

#### **Basic Closure Example**
```javascript
// Example 1: Basic closure
function outerFunction(x) {
    // This variable is in the outer function's scope
    const outerVariable = x;
    
    // Inner function has access to outer function's variables
    function innerFunction(y) {
        return outerVariable + y; // Can access outerVariable
    }
    
    return innerFunction;
}

const addFive = outerFunction(5);
console.log(addFive(3)); // 8
console.log(addFive(10)); // 15

// The outerVariable (5) is "closed over" by the inner function
```

#### **Practical Closure Applications**
```javascript
// Example 2: Module pattern with closures
const counterModule = (function() {
    let count = 0; // Private variable
    
    return {
        increment: function() {
            count++;
            return count;
        },
        decrement: function() {
            count--;
            return count;
        },
        getCount: function() {
            return count;
        },
        reset: function() {
            count = 0;
            return count;
        }
    };
})();

console.log(counterModule.getCount()); // 0
console.log(counterModule.increment()); // 1
console.log(counterModule.increment()); // 2
console.log(counterModule.decrement()); // 1
console.log(counterModule.getCount()); // 1
// count is not accessible from outside the module
```

#### **Closure with Event Handlers**
```javascript
// Example 3: Closure in event handlers
function createButtonHandlers() {
    const buttons = document.querySelectorAll('.button');
    
    buttons.forEach((button, index) => {
        // Each button gets its own closure with its own index
        button.addEventListener('click', function() {
            console.log(`Button ${index} was clicked!`);
            // The index is "closed over" by this function
        });
    });
}

// Without closure (common mistake):
function createButtonHandlersWrong() {
    const buttons = document.querySelectorAll('.button');
    
    for (var i = 0; i < buttons.length; i++) {
        buttons[i].addEventListener('click', function() {
            console.log(`Button ${i} was clicked!`); // Always logs the last value of i
        });
    }
}
```

### **IIFE (Immediately Invoked Function Expressions)**

#### **Basic IIFE Syntax**
```javascript
// Example 1: Basic IIFE patterns
// Pattern 1: (function() { ... })()
(function() {
    console.log('IIFE executed immediately!');
})();

// Pattern 2: (function() { ... }())
(function() {
    console.log('Alternative IIFE syntax');
}());

// Pattern 3: Arrow function IIFE
(() => {
    console.log('Arrow function IIFE');
})();

// Pattern 4: IIFE with parameters
(function(name) {
    console.log(`Hello, ${name}!`);
})('John'); // "Hello, John!"
```

#### **IIFE for Module Pattern**
```javascript
// Example 2: IIFE for creating modules
const myModule = (function() {
    // Private variables and functions
    let privateVariable = 0;
    
    function privateFunction() {
        console.log('This is private');
    }
    
    // Public API
    return {
        publicMethod: function() {
            privateVariable++;
            privateFunction();
            return privateVariable;
        },
        getPrivateVariable: function() {
            return privateVariable;
        }
    };
})();

console.log(myModule.publicMethod()); // "This is private" then 1
console.log(myModule.getPrivateVariable()); // 1
// myModule.privateFunction(); // TypeError: myModule.privateFunction is not a function
```

## **Follow-up Questions for Topic 1:**

### **Question 1:** "What's the difference between `var`, `let`, and `const`? When would you use each?"

**Answer:** 
- `var`: Function-scoped, hoisted, can be redeclared, can be reassigned. Use when you need function-scoped variables (rarely in modern JavaScript).
- `let`: Block-scoped, hoisted but in temporal dead zone, cannot be redeclared, can be reassigned. Use when you need to reassign a variable.
- `const`: Block-scoped, hoisted but in temporal dead zone, cannot be redeclared, cannot be reassigned. Use by default for all variables that won't be reassigned.

**Best Practice:** Use `const` by default, `let` when reassignment is needed, avoid `var` in modern JavaScript.

### **Question 2:** "Explain the difference between primitive and reference types in JavaScript."

**Answer:** 
- **Primitive types** (string, number, boolean, null, undefined, symbol, bigint) are immutable and passed by value. When you assign a primitive to a variable, you get a copy of the value.
- **Reference types** (objects, arrays, functions) are mutable and passed by reference. When you assign a reference type to a variable, you get a reference to the same object in memory.

### **Question 3:** "What are closures and why are they useful?"

**Answer:** 
A closure is a function that has access to variables in its outer (enclosing) scope even after the outer function has returned. They're useful for:
- Creating private variables and methods (module pattern)
- Maintaining state in event handlers
- Implementing currying and partial application
- Creating factory functions

### **Question 4:** "When should you use arrow functions vs regular functions?"

**Answer:** 
**Use arrow functions when:**
- You need lexical `this` binding
- Writing short, simple functions
- Using array methods (map, filter, etc.)
- You don't need `arguments` object

**Use regular functions when:**
- Creating object methods (need `this` to refer to the object)
- Creating constructor functions
- You need the `arguments` object
- Creating event handlers where `this` should refer to the element

---

This completes **Topic 1: Core JavaScript Fundamentals**. The explanations include detailed code examples, best practices, common pitfalls, and practical applications. Each concept is explained with multiple examples to ensure you understand both the theory and practical usage.

Would you like me to continue with **Topic 2: Scope and Hoisting** next?


```javascript
// Example 1: var hoisting and function scope
console.log(x); // undefined (not ReferenceError!)
var x = 5;
console.log(x); // 5

function example() {
    console.log(y); // undefined
    var y = 10;
    console.log(y); // 10
}

// What actually happens (hoisting):
var x; // Declaration is hoisted
console.log(x); // undefined
x = 5;
console.log(x); // 5
```

```javascript
// Example 2: let block scope and temporal dead zone
console.log(a); // ReferenceError: Cannot access 'a' before initialization
let a = 5;

if (true) {
    let b = 10;
    console.log(b); // 10
}
console.log(b); // ReferenceError: b is not defined

// Temporal Dead Zone example
let c = 1;
if (true) {
    console.log(c); // ReferenceError: Cannot access 'c' before initialization
    let c = 2; // This creates a new binding in this block
}
```

```javascript
// Example 3: const behavior
const obj = { name: 'John' };
obj.name = 'Jane'; // ✅ Allowed - modifying property
obj.age = 25; // ✅ Allowed - adding property
// obj = { name: 'Bob' }; // ❌ TypeError: Assignment to constant variable

const arr = [1, 2, 3];
arr.push(4); // ✅ Allowed - modifying array
arr[0] = 10; // ✅ Allowed - modifying element
// arr = [5, 6, 7]; // ❌ TypeError: Assignment to constant variable

// Best practice: Use const by default, let when reassignment needed
const PI = 3.14159;
let counter = 0;
counter++; // Reassignment needed
```

```javascript
// Example 1: Primitive types behavior
let a = 5;
let b = a; // b gets a copy of the value
a = 10;
console.log(a); // 10
console.log(b); // 5 (unchanged)

let str1 = "Hello";
let str2 = str1; // str2 gets a copy
str1 = "World";
console.log(str1); // "World"
console.log(str2); // "Hello" (unchanged)

// String immutability
let name = "John";
name[0] = "J"; // This doesn't work!
console.log(name); // "John" (unchanged)
```

```javascript
// Example 2: Reference types behavior
let obj1 = { name: 'John', age: 25 };
let obj2 = obj1; // obj2 gets a reference to the same object
obj1.name = 'Jane';
console.log(obj1.name); // "Jane"
console.log(obj2.name); // "Jane" (both point to same object!)

let arr1 = [1, 2, 3];
let arr2 = arr1; // arr2 gets a reference to the same array
arr1.push(4);
console.log(arr1); // [1, 2, 3, 4]
console.log(arr2); // [1, 2, 3, 4] (both point to same array!)
```

```javascript
// Example 1: Loose equality (==) vs Strict equality (===)
console.log(5 == "5"); // true (type coercion)
console.log(5 === "5"); // false (no type coercion)

console.log(0 == false); // true (both coerced to 0)
console.log(0 === false); // false (different types)

console.log(null == undefined); // true (special case)
console.log(null === undefined); // false

// Example 2: Truthy and Falsy values
console.log(Boolean(0)); // false
console.log(Boolean("")); // false
console.log(Boolean(null)); // false
console.log(Boolean(undefined)); // false
console.log(Boolean(NaN)); // false
console.log(Boolean(false)); // false

console.log(Boolean(1)); // true
console.log(Boolean("hello")); // true
console.log(Boolean([])); // true (empty array is truthy!)
console.log(Boolean({})); // true (empty object is truthy!)
```

```javascript
// Example 3: Different ways to check types
let value = "Hello";

// typeof operator
console.log(typeof value); // "string"
console.log(typeof 42); // "number"
console.log(typeof true); // "boolean"
console.log(typeof undefined); // "undefined"
console.log(typeof null); // "object" (bug in JavaScript!)
console.log(typeof []); // "object"
console.log(typeof {}); // "object"
console.log(typeof function() {}); // "function"

// instanceof operator
console.log([] instanceof Array); // true
console.log({} instanceof Object); // true
console.log([] instanceof Object); // true (arrays are objects)

// Object.prototype.toString.call() - most reliable
console.log(Object.prototype.toString.call([])); // "[object Array]"
console.log(Object.prototype.toString.call({})); // "[object Object]"
console.log(Object.prototype.toString.call(null)); // "[object Null]"
console.log(Object.prototype.toString.call(undefined)); // "[object Undefined]"

// Best practice: Create utility functions
function getType(value) {
    return Object.prototype.toString.call(value).slice(8, -1).toLowerCase();
}

console.log(getType([])); // "array"
console.log(getType({})); // "object"
console.log(getType(null)); // "null"
console.log(getType(undefined)); // "undefined"
```

```javascript
// Example 1: Function declarations are hoisted
console.log(sayHello("John")); // "Hello, John!" (works!)

function sayHello(name) {
    return `Hello, ${name}!`;
}

// What actually happens:
// function sayHello(name) { ... } // Hoisted to top
// console.log(sayHello("John")); // Executes
```

```javascript
// Example 2: Function expressions are not hoisted
console.log(sayGoodbye("John")); // TypeError: sayGoodbye is not a function

var sayGoodbye = function(name) {
    return `Goodbye, ${name}!`;
};

// What actually happens:
// var sayGoodbye; // Declaration hoisted, but undefined
// console.log(sayGoodbye("John")); // TypeError: sayGoodbye is not a function
// sayGoodbye = function(name) { ... }; // Assignment happens here
```

```javascript
// Example 1: Arrow function syntax variations
// Traditional function
function multiply(a, b) {
    return a * b;
}

// Arrow function - single expression
const multiplyArrow = (a, b) => a * b;

// Arrow function - multiple statements
const multiplyArrowBlock = (a, b) => {
    const result = a * b;
    return result;
};

// Arrow function - single parameter (parentheses optional)
const square = x => x * x;
const squareWithParens = (x) => x * x;

// Arrow function - no parameters
const getCurrentTime = () => new Date();

// Arrow function - returning object literal
const createPerson = (name, age) => ({ name, age });
```

```javascript
// Example 2: this binding differences
const person = {
    name: 'John',
    
    // Traditional function - has its own 'this'
    greetTraditional: function() {
        console.log(`Hello, I'm ${this.name}`);
        
        // Nested function loses 'this' context
        function innerFunction() {
            console.log(`Inner: ${this.name}`); // undefined (or global object)
        }
        innerFunction();
    },
    
    // Arrow function - inherits 'this' from lexical scope
    greetArrow: function() {
        console.log(`Hello, I'm ${this.name}`);
        
        // Arrow function preserves 'this' from outer scope
        const innerArrow = () => {
            console.log(`Inner: ${this.name}`); // "John"
        };
        innerArrow();
    }
};

person.greetTraditional(); // "Hello, I'm John" then "Inner: undefined"
person.greetArrow(); // "Hello, I'm John" then "Inner: John"
```

```javascript
// Example 3: Cases where arrow functions are not suitable

// 1. Object methods (lose 'this' context)
const calculator = {
    value: 0,
    
    // ❌ Bad - arrow function doesn't have its own 'this'
    add: (num) => {
        this.value += num; // 'this' refers to global object
    },
    
    // ✅ Good - traditional function has proper 'this'
    addTraditional: function(num) {
        this.value += num; // 'this' refers to calculator object
    }
};

// 2. Constructor functions
// ❌ Bad - arrow functions can't be used as constructors
const Person = (name) => {
    this.name = name; // TypeError: Person is not a constructor
};

// ✅ Good - traditional function for constructors
function Person(name) {
    this.name = name;
}

// 3. Event handlers where you need 'this' to refer to the element
// ❌ Bad - 'this' won't refer to the button element
button.addEventListener('click', () => {
    this.classList.add('clicked'); // 'this' is not the button
});

// ✅ Good - traditional function for event handlers
button.addEventListener('click', function() {
    this.classList.add('clicked'); // 'this' is the button element
});
```

```javascript
// Example 1: map() - creates new array with transformed elements
const numbers = [1, 2, 3, 4, 5];

// Double each number
const doubled = numbers.map(num => num * 2);
console.log(doubled); // [2, 4, 6, 8, 10]

// Convert to objects
const objects = numbers.map(num => ({ value: num, squared: num * num }));
console.log(objects);
// [{ value: 1, squared: 1 }, { value: 2, squared: 4 }, ...]

// Extract specific properties
const users = [
    { id: 1, name: 'John', age: 25 },
    { id: 2, name: 'Jane', age: 30 },
    { id: 3, name: 'Bob', age: 35 }
];

const names = users.map(user => user.name);
console.log(names); // ['John', 'Jane', 'Bob']

// Advanced: map with index
const indexed = numbers.map((num, index) => `${index}: ${num}`);
console.log(indexed); // ['0: 1', '1: 2', '2: 3', '3: 4', '4: 5']
```

```javascript
// Example 2: filter() - creates new array with elements that pass test
const numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

// Get even numbers
const evens = numbers.filter(num => num % 2 === 0);
console.log(evens); // [2, 4, 6, 8, 10]

// Get numbers greater than 5
const greaterThanFive = numbers.filter(num => num > 5);
console.log(greaterThanFive); // [6, 7, 8, 9, 10]

// Filter users by age
const users = [
    { name: 'John', age: 25, active: true },
    { name: 'Jane', age: 30, active: false },
    { name: 'Bob', age: 35, active: true },
    { name: 'Alice', age: 20, active: true }
];

const activeUsers = users.filter(user => user.active);
console.log(activeUsers); // [{ name: 'John', age: 25, active: true }, ...]

const adults = users.filter(user => user.age >= 25);
console.log(adults); // [{ name: 'John', age: 25, active: true }, ...]

// Complex filtering
const activeAdults = users.filter(user => user.active && user.age >= 25);
console.log(activeAdults); // [{ name: 'John', age: 25, active: true }, { name: 'Bob', age: 35, active: true }]
```

```javascript
// Example 3: reduce() - reduces array to single value
const numbers = [1, 2, 3, 4, 5];

// Sum all numbers
const sum = numbers.reduce((accumulator, current) => accumulator + current, 0);
console.log(sum); // 15

// Find maximum number
const max = numbers.reduce((acc, current) => Math.max(acc, current));
console.log(max); // 5

// Count occurrences
const words = ['apple', 'banana', 'apple', 'orange', 'banana', 'apple'];
const wordCount = words.reduce((acc, word) => {
    acc[word] = (acc[word] || 0) + 1;
    return acc;
}, {});
console.log(wordCount); // { apple: 3, banana: 2, orange: 1 }

// Flatten array
const nested = [[1, 2], [3, 4], [5, 6]];
const flattened = nested.reduce((acc, current) => acc.concat(current), []);
console.log(flattened); // [1, 2, 3, 4, 5, 6]

// Group by property
const users = [
    { name: 'John', department: 'IT' },
    { name: 'Jane', department: 'HR' },
    { name: 'Bob', department: 'IT' },
    { name: 'Alice', department: 'Finance' }
];

const groupedByDept = users.reduce((acc, user) => {
    const dept = user.department;
    if (!acc[dept]) {
        acc[dept] = [];
    }
    acc[dept].push(user);
    return acc;
}, {});
console.log(groupedByDept);
// {
//   IT: [{ name: 'John', department: 'IT' }, { name: 'Bob', department: 'IT' }],
//   HR: [{ name: 'Jane', department: 'HR' }],
//   Finance: [{ name: 'Alice', department: 'Finance' }]
// }
```

```javascript
// Example 1: Basic closure
function outerFunction(x) {
    // This variable is in the outer function's scope
    const outerVariable = x;
    
    // Inner function has access to outer function's variables
    function innerFunction(y) {
        return outerVariable + y; // Can access outerVariable
    }
    
    return innerFunction;
}

const addFive = outerFunction(5);
console.log(addFive(3)); // 8
console.log(addFive(10)); // 15

// The outerVariable (5) is "closed over" by the inner function
```

```javascript
// Example 2: Module pattern with closures
const counterModule = (function() {
    let count = 0; // Private variable
    
    return {
        increment: function() {
            count++;
            return count;
        },
        decrement: function() {
            count--;
            return count;
        },
        getCount: function() {
            return count;
        },
        reset: function() {
            count = 0;
            return count;
        }
    };
})();

console.log(counterModule.getCount()); // 0
console.log(counterModule.increment()); // 1
console.log(counterModule.increment()); // 2
console.log(counterModule.decrement()); // 1
console.log(counterModule.getCount()); // 1
// count is not accessible from outside the module
```

```javascript
// Example 3: Closure in event handlers
function createButtonHandlers() {
    const buttons = document.querySelectorAll('.button');
    
    buttons.forEach((button, index) => {
        // Each button gets its own closure with its own index
        button.addEventListener('click', function() {
            console.log(`Button ${index} was clicked!`);
            // The index is "closed over" by this function
        });
    });
}

// Without closure (common mistake):
function createButtonHandlersWrong() {
    const buttons = document.querySelectorAll('.button');
    
    for (var i = 0; i < buttons.length; i++) {
        buttons[i].addEventListener('click', function() {
            console.log(`Button ${i} was clicked!`); // Always logs the last value of i
        });
    }
}
```

```javascript
// Example 1: Basic IIFE patterns
// Pattern 1: (function() { ... })()
(function() {
    console.log('IIFE executed immediately!');
})();

// Pattern 2: (function() { ... }())
(function() {
    console.log('Alternative IIFE syntax');
}());

// Pattern 3: Arrow function IIFE
(() => {
    console.log('Arrow function IIFE');
})();

// Pattern 4: IIFE with parameters
(function(name) {
    console.log(`Hello, ${name}!`);
})('John'); // "Hello, John!"
```

```javascript
// Example 2: IIFE for creating modules
const myModule = (function() {
    // Private variables and functions
    let privateVariable = 0;
    
    function privateFunction() {
        console.log('This is private');
    }
    
    // Public API
    return {
        publicMethod: function() {
            privateVariable++;
            privateFunction();
            return privateVariable;
        },
        getPrivateVariable: function() {
            return privateVariable;
        }
    };
})();

console.log(myModule.publicMethod()); // "This is private" then 1
console.log(myModule.getPrivateVariable()); // 1
// myModule.privateFunction(); // TypeError: myModule.privateFunction is not a function
```

---

**User**

yes 

---

**Cursor**

# **TOPIC 2: SCOPE AND HOISTING**

## **2.1 Scope Chain - Deep Understanding**

### **What is Scope?**
Scope determines the accessibility of variables, functions, and objects in your code during runtime. JavaScript uses **lexical scoping** (static scoping), meaning the scope is determined by where the code is written, not where it's called.

### **Types of Scope**

#### **Global Scope**
```javascript
// Example 1: Global scope variables
var globalVar = "I'm global";
let globalLet = "I'm also global";
const globalConst = "I'm global too";

function checkGlobalScope() {
    console.log(globalVar); // "I'm global"
    console.log(globalLet); // "I'm also global"
    console.log(globalConst); // "I'm global too"
}

checkGlobalScope();

// Global variables are accessible everywhere
console.log(globalVar); // "I'm global"

// Global variables become properties of the global object
console.log(window.globalVar); // "I'm global" (in browser)
console.log(global.globalVar); // "I'm global" (in Node.js)
```

#### **Function Scope**
```javascript
// Example 2: Function scope with var
function outerFunction() {
    var functionScopedVar = "I'm in function scope";
    
    function innerFunction() {
        console.log(functionScopedVar); // "I'm in function scope"
        var innerVar = "I'm in inner function";
    }
    
    innerFunction();
    console.log(functionScopedVar); // "I'm in function scope"
    // console.log(innerVar); // ReferenceError: innerVar is not defined
}

outerFunction();

// Example 3: Function scope with let/const
function modernFunction() {
    let blockScopedLet = "I'm function scoped";
    const blockScopedConst = "I'm also function scoped";
    
    function innerFunction() {
        console.log(blockScopedLet); // "I'm function scoped"
        console.log(blockScopedConst); // "I'm also function scoped"
        
        let innerLet = "I'm in inner function";
        const innerConst = "I'm also in inner function";
    }
    
    innerFunction();
    console.log(blockScopedLet); // "I'm function scoped"
    // console.log(innerLet); // ReferenceError: innerLet is not defined
}

modernFunction();
```

#### **Block Scope (ES6+)**
```javascript
// Example 4: Block scope with let and const
if (true) {
    let blockScopedLet = "I'm block scoped";
    const blockScopedConst = "I'm also block scoped";
    var functionScopedVar = "I'm function scoped";
    
    console.log(blockScopedLet); // "I'm block scoped"
    console.log(blockScopedConst); // "I'm also block scoped"
    console.log(functionScopedVar); // "I'm function scoped"
}

// Outside the block
// console.log(blockScopedLet); // ReferenceError: blockScopedLet is not defined
// console.log(blockScopedConst); // ReferenceError: blockScopedConst is not defined
console.log(functionScopedVar); // "I'm function scoped" (var is function scoped)

// Example 5: Block scope in loops
for (let i = 0; i < 3; i++) {
    // Each iteration gets its own 'i'
    setTimeout(() => {
        console.log(i); // 0, 1, 2 (correct!)
    }, 100);
}

for (var j = 0; j < 3; j++) {
    // All iterations share the same 'j'
    setTimeout(() => {
        console.log(j); // 3, 3, 3 (incorrect!)
    }, 100);
}
```

### **Scope Chain Resolution**

#### **How JavaScript Resolves Variables**
```javascript
// Example 6: Scope chain resolution
var globalVar = "global";

function outerFunction() {
    var outerVar = "outer";
    
    function innerFunction() {
        var innerVar = "inner";
        
        // JavaScript looks for variables in this order:
        // 1. innerFunction scope (innerVar)
        // 2. outerFunction scope (outerVar)
        // 3. Global scope (globalVar)
        console.log(innerVar); // "inner" (found in current scope)
        console.log(outerVar); // "outer" (found in outer scope)
        console.log(globalVar); // "global" (found in global scope)
        // console.log(undeclaredVar); // ReferenceError: undeclaredVar is not defined
    }
    
    innerFunction();
}

outerFunction();

// Example 7: Shadowing variables
var name = "global name";

function shadowingExample() {
    var name = "function name"; // This shadows the global 'name'
    
    function innerFunction() {
        var name = "inner name"; // This shadows the function 'name'
        console.log(name); // "inner name" (closest in scope chain)
    }
    
    innerFunction();
    console.log(name); // "function name"
}

shadowingExample();
console.log(name); // "global name"
```

### **Lexical Scoping vs Dynamic Scoping**

#### **Lexical Scoping (JavaScript's Approach)**
```javascript
// Example 8: Lexical scoping - scope determined by where code is written
var x = "global";

function outerFunction() {
    var x = "outer";
    
    function innerFunction() {
        console.log(x); // "outer" - determined by where function is defined
    }
    
    return innerFunction;
}

const myFunction = outerFunction();
myFunction(); // "outer" - still refers to outer scope, not where it's called

// Example 9: Lexical scoping with closures
function createCounter() {
    let count = 0; // This variable is "closed over"
    
    return function() {
        count++; // Can access 'count' even after createCounter returns
        return count;
    };
}

const counter1 = createCounter();
const counter2 = createCounter();

console.log(counter1()); // 1
console.log(counter1()); // 2
console.log(counter2()); // 1 (separate closure)
console.log(counter1()); // 3
```

## **2.2 Hoisting - Comprehensive Guide**

### **Variable Hoisting**

#### **var Hoisting**
```javascript
// Example 1: var hoisting behavior
console.log(a); // undefined (not ReferenceError!)
var a = 5;
console.log(a); // 5

// What actually happens during compilation:
// var a; // Declaration is hoisted to the top
// console.log(a); // undefined
// a = 5; // Assignment happens here
// console.log(a); // 5

// Example 2: var hoisting in function scope
function hoistingExample() {
    console.log(x); // undefined
    var x = 10;
    console.log(x); // 10
}

hoistingExample();

// Example 3: var hoisting in blocks
if (true) {
    console.log(blockVar); // undefined (not ReferenceError!)
    var blockVar = "I'm hoisted";
    console.log(blockVar); // "I'm hoisted"
}

console.log(blockVar); // "I'm hoisted" (var is function scoped, not block scoped)
```

#### **let and const Hoisting (Temporal Dead Zone)**
```javascript
// Example 4: let hoisting with temporal dead zone
console.log(letVar); // ReferenceError: Cannot access 'letVar' before initialization
let letVar = 5;

// What happens:
// let letVar; // Declaration is hoisted but not initialized
// console.log(letVar); // ReferenceError (temporal dead zone)
// letVar = 5; // Initialization happens here

// Example 5: const hoisting with temporal dead zone
console.log(constVar); // ReferenceError: Cannot access 'constVar' before initialization
const constVar = 10;

// Example 6: Temporal dead zone in blocks
if (true) {
    console.log(tdzVar); // ReferenceError: Cannot access 'tdzVar' before initialization
    let tdzVar = "I'm in TDZ";
}

// Example 7: TDZ with function calls
function tdzExample() {
    console.log(tdzLet); // ReferenceError: Cannot access 'tdzLet' before initialization
    let tdzLet = "TDZ example";
}

// tdzExample(); // This would throw the error
```

### **Function Hoisting**

#### **Function Declarations (Fully Hoisted)**
```javascript
// Example 8: Function declaration hoisting
console.log(hoistedFunction()); // "I'm hoisted!" (works!)

function hoistedFunction() {
    return "I'm hoisted!";
}

// What actually happens:
// function hoistedFunction() { return "I'm hoisted!"; } // Entire function is hoisted
// console.log(hoistedFunction()); // "I'm hoisted!"

// Example 9: Function hoisting with var
console.log(hoistedVarFunction); // undefined
console.log(hoistedVarFunction()); // TypeError: hoistedVarFunction is not a function

var hoistedVarFunction = function() {
    return "I'm not fully hoisted";
};

// What happens:
// var hoistedVarFunction; // Declaration hoisted
// console.log(hoistedVarFunction); // undefined
// console.log(hoistedVarFunction()); // TypeError
// hoistedVarFunction = function() { ... }; // Assignment happens here
```

#### **Function Expressions (Not Hoisted)**
```javascript
// Example 10: Function expression hoisting
console.log(functionExpression); // undefined
// console.log(functionExpression()); // TypeError: functionExpression is not a function

var functionExpression = function() {
    return "I'm a function expression";
};

// Example 11: Arrow function hoisting
console.log(arrowFunction); // undefined
// console.log(arrowFunction()); // TypeError: arrowFunction is not a function

var arrowFunction = () => {
    return "I'm an arrow function";
};

// Example 12: let/const function expressions
console.log(letFunction); // ReferenceError: Cannot access 'letFunction' before initialization
let letFunction = function() {
    return "I'm a let function";
};
```

### **Class Hoisting**

#### **Class Declarations and Expressions**
```javascript
// Example 13: Class hoisting
console.log(MyClass); // ReferenceError: Cannot access 'MyClass' before initialization

class MyClass {
    constructor(name) {
        this.name = name;
    }
    
    greet() {
        return `Hello, ${this.name}!`;
    }
}

// Classes are hoisted but not initialized (like let/const)
// You cannot use them before declaration

// Example 14: Class expression hoisting
console.log(ClassExpression); // undefined
// console.log(ClassExpression); // TypeError: ClassExpression is not a constructor

var ClassExpression = class {
    constructor(name) {
        this.name = name;
    }
};
```

### **Hoisting Order and Precedence**

#### **Hoisting Order**
```javascript
// Example 15: Hoisting order and precedence
console.log(typeof hoistedVar); // "undefined"
console.log(typeof hoistedFunction); // "function"
console.log(typeof hoistedClass); // "undefined"

var hoistedVar = "I'm a variable";
function hoistedFunction() {
    return "I'm a function";
}
class hoistedClass {
    constructor() {
        this.name = "I'm a class";
    }
}

// Hoisting order (from highest to lowest precedence):
// 1. Function declarations (fully hoisted)
// 2. Variable declarations (var - hoisted but undefined)
// 3. let/const declarations (hoisted but in TDZ)
// 4. Class declarations (hoisted but in TDZ)

// Example 16: Conflicting declarations
console.log(typeof conflicting); // "function" (function wins)

var conflicting = "I'm a variable";
function conflicting() {
    return "I'm a function";
}

// Function declarations take precedence over variable declarations
```

### **Practical Hoisting Examples**

#### **Common Hoisting Pitfalls**
```javascript
// Example 17: Common hoisting mistakes
function hoistingMistakes() {
    // Mistake 1: Using variable before declaration
    console.log(undeclaredVar); // ReferenceError: undeclaredVar is not defined
    let undeclaredVar = "I'm declared later";
    
    // Mistake 2: Assuming var is block scoped
    if (true) {
        var notBlockScoped = "I'm function scoped";
    }
    console.log(notBlockScoped); // "I'm function scoped" (not block scoped!)
    
    // Mistake 3: Redeclaring let variables
    let redeclared = "first";
    // let redeclared = "second"; // SyntaxError: Identifier 'redeclared' has already been declared
}

// Example 18: Best practices to avoid hoisting issues
function bestPractices() {
    // ✅ Good: Declare variables at the top
    let name = "John";
    const age = 25;
    var city = "New York";
    
    // ✅ Good: Use const/let instead of var
    const config = { apiUrl: "https://api.example.com" };
    let isLoaded = false;
    
    // ✅ Good: Declare functions before using them
    function processData(data) {
        return data.map(item => item.toUpperCase());
    }
    
    const result = processData(["hello", "world"]);
    return result;
}
```

## **2.3 Advanced Scope Concepts**

### **Closure and Scope**
```javascript
// Example 19: Closure preserving scope
function createMultiplier(multiplier) {
    // This function returns a function that "closes over" the multiplier variable
    return function(number) {
        return number * multiplier;
    };
}

const double = createMultiplier(2);
const triple = createMultiplier(3);

console.log(double(5)); // 10
console.log(triple(5)); // 15

// The multiplier variable is preserved in each closure

// Example 20: Module pattern with closures
const calculator = (function() {
    // Private variables (not accessible from outside)
    let result = 0;
    
    // Private functions
    function validateNumber(num) {
        return typeof num === 'number' && !isNaN(num);
    }
    
    // Public API
    return {
        add: function(num) {
            if (validateNumber(num)) {
                result += num;
            }
            return this;
        },
        subtract: function(num) {
            if (validateNumber(num)) {
                result -= num;
            }
            return this;
        },
        multiply: function(num) {
            if (validateNumber(num)) {
                result *= num;
            }
            return this;
        },
        getResult: function() {
            return result;
        },
        reset: function() {
            result = 0;
            return this;
        }
    };
})();

console.log(calculator.add(5).multiply(2).getResult()); // 10
console.log(calculator.subtract(3).getResult()); // 7
```

### **Scope in Different Contexts**

#### **Scope in Event Handlers**
```javascript
// Example 21: Scope in event handlers
function createEventHandlers() {
    const buttons = document.querySelectorAll('.button');
    
    // Problem: All buttons log the same index
    for (var i = 0; i < buttons.length; i++) {
        buttons[i].addEventListener('click', function() {
            console.log(`Button ${i} clicked`); // Always logs the last value of i
        });
    }
    
    // Solution 1: Use let instead of var
    for (let j = 0; j < buttons.length; j++) {
        buttons[j].addEventListener('click', function() {
            console.log(`Button ${j} clicked`); // Each button logs its own index
        });
    }
    
    // Solution 2: Use closure with IIFE
    for (var k = 0; k < buttons.length; k++) {
        (function(index) {
            buttons[k].addEventListener('click', function() {
                console.log(`Button ${index} clicked`); // Each button logs its own index
            });
        })(k);
    }
    
    // Solution 3: Use bind
    for (var l = 0; l < buttons.length; l++) {
        buttons[l].addEventListener('click', function(index) {
            console.log(`Button ${index} clicked`); // Each button logs its own index
        }.bind(null, l));
    }
}
```

#### **Scope in Async Operations**
```javascript
// Example 22: Scope in async operations
function asyncScopeExample() {
    let counter = 0;
    
    // Problem: All timeouts log the same value
    for (var i = 0; i < 3; i++) {
        setTimeout(function() {
            console.log(`var: ${i}`); // 3, 3, 3
        }, 100);
    }
    
    // Solution 1: Use let
    for (let j = 0; j < 3; j++) {
        setTimeout(function() {
            console.log(`let: ${j}`); // 0, 1, 2
        }, 200);
    }
    
    // Solution 2: Use closure
    for (var k = 0; k < 3; k++) {
        (function(index) {
            setTimeout(function() {
                console.log(`closure: ${index}`); // 0, 1, 2
            }, 300);
        })(k);
    }
    
    // Solution 3: Use bind
    for (var l = 0; l < 3; l++) {
        setTimeout(function(index) {
            console.log(`bind: ${index}`); // 0, 1, 2
        }.bind(null, l), 400);
    }
}
```

## **Follow-up Questions for Topic 2:**

### **Question 1:** "What is the difference between lexical scoping and dynamic scoping?"

**Answer:** 
- **Lexical scoping** (JavaScript's approach): The scope of a variable is determined by where it's declared in the source code. The scope is "static" and doesn't change based on how the function is called.
- **Dynamic scoping**: The scope of a variable is determined by the call stack at runtime. The scope can change based on how the function is called.

**Example:**
```javascript
var x = "global";

function outer() {
    var x = "outer";
    inner();
}

function inner() {
    console.log(x); // "global" in lexical scoping, "outer" in dynamic scoping
}

outer();
```

### **Question 2:** "Explain the temporal dead zone with examples."

**Answer:** 
The temporal dead zone (TDZ) is the period between entering a scope and the variable declaration being initialized. During this time, accessing the variable throws a ReferenceError.

**Example:**
```javascript
console.log(x); // ReferenceError: Cannot access 'x' before initialization
let x = 5;
```

### **Question 3:** "What's the difference between function declarations and function expressions in terms of hoisting?"

**Answer:** 
- **Function declarations** are fully hoisted - both the declaration and the function body are available throughout the entire scope.
- **Function expressions** (including arrow functions) are not hoisted - only the variable declaration is hoisted, but the function assignment happens at runtime.

### **Question 4:** "How does the scope chain work in JavaScript?"

**Answer:** 
When JavaScript looks for a variable, it follows the scope chain:
1. First, it looks in the current scope
2. If not found, it looks in the outer scope
3. This continues until it reaches the global scope
4. If still not found, it throws a ReferenceError

The scope chain is determined by the lexical structure of the code, not by the call stack.

---

This completes **Topic 2: Scope and Hoisting**. The explanations cover all aspects of scope in JavaScript, including lexical scoping, hoisting behavior for different declarations, temporal dead zone, and practical examples of common pitfalls and solutions.

Would you like me to continue with **Topic 3: `this` Keyword and Context** next?


```javascript
// Example 1: Global scope variables
var globalVar = "I'm global";
let globalLet = "I'm also global";
const globalConst = "I'm global too";

function checkGlobalScope() {
    console.log(globalVar); // "I'm global"
    console.log(globalLet); // "I'm also global"
    console.log(globalConst); // "I'm global too"
}

checkGlobalScope();

// Global variables are accessible everywhere
console.log(globalVar); // "I'm global"

// Global variables become properties of the global object
console.log(window.globalVar); // "I'm global" (in browser)
console.log(global.globalVar); // "I'm global" (in Node.js)
```

```javascript
// Example 2: Function scope with var
function outerFunction() {
    var functionScopedVar = "I'm in function scope";
    
    function innerFunction() {
        console.log(functionScopedVar); // "I'm in function scope"
        var innerVar = "I'm in inner function";
    }
    
    innerFunction();
    console.log(functionScopedVar); // "I'm in function scope"
    // console.log(innerVar); // ReferenceError: innerVar is not defined
}

outerFunction();

// Example 3: Function scope with let/const
function modernFunction() {
    let blockScopedLet = "I'm function scoped";
    const blockScopedConst = "I'm also function scoped";
    
    function innerFunction() {
        console.log(blockScopedLet); // "I'm function scoped"
        console.log(blockScopedConst); // "I'm also function scoped"
        
        let innerLet = "I'm in inner function";
        const innerConst = "I'm also in inner function";
    }
    
    innerFunction();
    console.log(blockScopedLet); // "I'm function scoped"
    // console.log(innerLet); // ReferenceError: innerLet is not defined
}

modernFunction();
```

```javascript
// Example 4: Block scope with let and const
if (true) {
    let blockScopedLet = "I'm block scoped";
    const blockScopedConst = "I'm also block scoped";
    var functionScopedVar = "I'm function scoped";
    
    console.log(blockScopedLet); // "I'm block scoped"
    console.log(blockScopedConst); // "I'm also block scoped"
    console.log(functionScopedVar); // "I'm function scoped"
}

// Outside the block
// console.log(blockScopedLet); // ReferenceError: blockScopedLet is not defined
// console.log(blockScopedConst); // ReferenceError: blockScopedConst is not defined
console.log(functionScopedVar); // "I'm function scoped" (var is function scoped)

// Example 5: Block scope in loops
for (let i = 0; i < 3; i++) {
    // Each iteration gets its own 'i'
    setTimeout(() => {
        console.log(i); // 0, 1, 2 (correct!)
    }, 100);
}

for (var j = 0; j < 3; j++) {
    // All iterations share the same 'j'
    setTimeout(() => {
        console.log(j); // 3, 3, 3 (incorrect!)
    }, 100);
}
```

```javascript
// Example 6: Scope chain resolution
var globalVar = "global";

function outerFunction() {
    var outerVar = "outer";
    
    function innerFunction() {
        var innerVar = "inner";
        
        // JavaScript looks for variables in this order:
        // 1. innerFunction scope (innerVar)
        // 2. outerFunction scope (outerVar)
        // 3. Global scope (globalVar)
        console.log(innerVar); // "inner" (found in current scope)
        console.log(outerVar); // "outer" (found in outer scope)
        console.log(globalVar); // "global" (found in global scope)
        // console.log(undeclaredVar); // ReferenceError: undeclaredVar is not defined
    }
    
    innerFunction();
}

outerFunction();

// Example 7: Shadowing variables
var name = "global name";

function shadowingExample() {
    var name = "function name"; // This shadows the global 'name'
    
    function innerFunction() {
        var name = "inner name"; // This shadows the function 'name'
        console.log(name); // "inner name" (closest in scope chain)
    }
    
    innerFunction();
    console.log(name); // "function name"
}

shadowingExample();
console.log(name); // "global name"
```

```javascript
// Example 8: Lexical scoping - scope determined by where code is written
var x = "global";

function outerFunction() {
    var x = "outer";
    
    function innerFunction() {
        console.log(x); // "outer" - determined by where function is defined
    }
    
    return innerFunction;
}

const myFunction = outerFunction();
myFunction(); // "outer" - still refers to outer scope, not where it's called

// Example 9: Lexical scoping with closures
function createCounter() {
    let count = 0; // This variable is "closed over"
    
    return function() {
        count++; // Can access 'count' even after createCounter returns
        return count;
    };
}

const counter1 = createCounter();
const counter2 = createCounter();

console.log(counter1()); // 1
console.log(counter1()); // 2
console.log(counter2()); // 1 (separate closure)
console.log(counter1()); // 3
```

```javascript
// Example 1: var hoisting behavior
console.log(a); // undefined (not ReferenceError!)
var a = 5;
console.log(a); // 5

// What actually happens during compilation:
// var a; // Declaration is hoisted to the top
// console.log(a); // undefined
// a = 5; // Assignment happens here
// console.log(a); // 5

// Example 2: var hoisting in function scope
function hoistingExample() {
    console.log(x); // undefined
    var x = 10;
    console.log(x); // 10
}

hoistingExample();

// Example 3: var hoisting in blocks
if (true) {
    console.log(blockVar); // undefined (not ReferenceError!)
    var blockVar = "I'm hoisted";
    console.log(blockVar); // "I'm hoisted"
}

console.log(blockVar); // "I'm hoisted" (var is function scoped, not block scoped)
```

```javascript
// Example 4: let hoisting with temporal dead zone
console.log(letVar); // ReferenceError: Cannot access 'letVar' before initialization
let letVar = 5;

// What happens:
// let letVar; // Declaration is hoisted but not initialized
// console.log(letVar); // ReferenceError (temporal dead zone)
// letVar = 5; // Initialization happens here

// Example 5: const hoisting with temporal dead zone
console.log(constVar); // ReferenceError: Cannot access 'constVar' before initialization
const constVar = 10;

// Example 6: Temporal dead zone in blocks
if (true) {
    console.log(tdzVar); // ReferenceError: Cannot access 'tdzVar' before initialization
    let tdzVar = "I'm in TDZ";
}

// Example 7: TDZ with function calls
function tdzExample() {
    console.log(tdzLet); // ReferenceError: Cannot access 'tdzLet' before initialization
    let tdzLet = "TDZ example";
}

// tdzExample(); // This would throw the error
```

```javascript
// Example 8: Function declaration hoisting
console.log(hoistedFunction()); // "I'm hoisted!" (works!)

function hoistedFunction() {
    return "I'm hoisted!";
}

// What actually happens:
// function hoistedFunction() { return "I'm hoisted!"; } // Entire function is hoisted
// console.log(hoistedFunction()); // "I'm hoisted!"

// Example 9: Function hoisting with var
console.log(hoistedVarFunction); // undefined
console.log(hoistedVarFunction()); // TypeError: hoistedVarFunction is not a function

var hoistedVarFunction = function() {
    return "I'm not fully hoisted";
};

// What happens:
// var hoistedVarFunction; // Declaration hoisted
// console.log(hoistedVarFunction); // undefined
// console.log(hoistedVarFunction()); // TypeError
// hoistedVarFunction = function() { ... }; // Assignment happens here
```

```javascript
// Example 10: Function expression hoisting
console.log(functionExpression); // undefined
// console.log(functionExpression()); // TypeError: functionExpression is not a function

var functionExpression = function() {
    return "I'm a function expression";
};

// Example 11: Arrow function hoisting
console.log(arrowFunction); // undefined
// console.log(arrowFunction()); // TypeError: arrowFunction is not a function

var arrowFunction = () => {
    return "I'm an arrow function";
};

// Example 12: let/const function expressions
console.log(letFunction); // ReferenceError: Cannot access 'letFunction' before initialization
let letFunction = function() {
    return "I'm a let function";
};
```

```javascript
// Example 13: Class hoisting
console.log(MyClass); // ReferenceError: Cannot access 'MyClass' before initialization

class MyClass {
    constructor(name) {
        this.name = name;
    }
    
    greet() {
        return `Hello, ${this.name}!`;
    }
}

// Classes are hoisted but not initialized (like let/const)
// You cannot use them before declaration

// Example 14: Class expression hoisting
console.log(ClassExpression); // undefined
// console.log(ClassExpression); // TypeError: ClassExpression is not a constructor

var ClassExpression = class {
    constructor(name) {
        this.name = name;
    }
};
```

```javascript
// Example 15: Hoisting order and precedence
console.log(typeof hoistedVar); // "undefined"
console.log(typeof hoistedFunction); // "function"
console.log(typeof hoistedClass); // "undefined"

var hoistedVar = "I'm a variable";
function hoistedFunction() {
    return "I'm a function";
}
class hoistedClass {
    constructor() {
        this.name = "I'm a class";
    }
}

// Hoisting order (from highest to lowest precedence):
// 1. Function declarations (fully hoisted)
// 2. Variable declarations (var - hoisted but undefined)
// 3. let/const declarations (hoisted but in TDZ)
// 4. Class declarations (hoisted but in TDZ)

// Example 16: Conflicting declarations
console.log(typeof conflicting); // "function" (function wins)

var conflicting = "I'm a variable";
function conflicting() {
    return "I'm a function";
}

// Function declarations take precedence over variable declarations
```

```javascript
// Example 17: Common hoisting mistakes
function hoistingMistakes() {
    // Mistake 1: Using variable before declaration
    console.log(undeclaredVar); // ReferenceError: undeclaredVar is not defined
    let undeclaredVar = "I'm declared later";
    
    // Mistake 2: Assuming var is block scoped
    if (true) {
        var notBlockScoped = "I'm function scoped";
    }
    console.log(notBlockScoped); // "I'm function scoped" (not block scoped!)
    
    // Mistake 3: Redeclaring let variables
    let redeclared = "first";
    // let redeclared = "second"; // SyntaxError: Identifier 'redeclared' has already been declared
}

// Example 18: Best practices to avoid hoisting issues
function bestPractices() {
    // ✅ Good: Declare variables at the top
    let name = "John";
    const age = 25;
    var city = "New York";
    
    // ✅ Good: Use const/let instead of var
    const config = { apiUrl: "https://api.example.com" };
    let isLoaded = false;
    
    // ✅ Good: Declare functions before using them
    function processData(data) {
        return data.map(item => item.toUpperCase());
    }
    
    const result = processData(["hello", "world"]);
    return result;
}
```

```javascript
// Example 19: Closure preserving scope
function createMultiplier(multiplier) {
    // This function returns a function that "closes over" the multiplier variable
    return function(number) {
        return number * multiplier;
    };
}

const double = createMultiplier(2);
const triple = createMultiplier(3);

console.log(double(5)); // 10
console.log(triple(5)); // 15

// The multiplier variable is preserved in each closure

// Example 20: Module pattern with closures
const calculator = (function() {
    // Private variables (not accessible from outside)
    let result = 0;
    
    // Private functions
    function validateNumber(num) {
        return typeof num === 'number' && !isNaN(num);
    }
    
    // Public API
    return {
        add: function(num) {
            if (validateNumber(num)) {
                result += num;
            }
            return this;
        },
        subtract: function(num) {
            if (validateNumber(num)) {
                result -= num;
            }
            return this;
        },
        multiply: function(num) {
            if (validateNumber(num)) {
                result *= num;
            }
            return this;
        },
        getResult: function() {
            return result;
        },
        reset: function() {
            result = 0;
            return this;
        }
    };
})();

console.log(calculator.add(5).multiply(2).getResult()); // 10
console.log(calculator.subtract(3).getResult()); // 7
```

```javascript
// Example 21: Scope in event handlers
function createEventHandlers() {
    const buttons = document.querySelectorAll('.button');
    
    // Problem: All buttons log the same index
    for (var i = 0; i < buttons.length; i++) {
        buttons[i].addEventListener('click', function() {
            console.log(`Button ${i} clicked`); // Always logs the last value of i
        });
    }
    
    // Solution 1: Use let instead of var
    for (let j = 0; j < buttons.length; j++) {
        buttons[j].addEventListener('click', function() {
            console.log(`Button ${j} clicked`); // Each button logs its own index
        });
    }
    
    // Solution 2: Use closure with IIFE
    for (var k = 0; k < buttons.length; k++) {
        (function(index) {
            buttons[k].addEventListener('click', function() {
                console.log(`Button ${index} clicked`); // Each button logs its own index
            });
        })(k);
    }
    
    // Solution 3: Use bind
    for (var l = 0; l < buttons.length; l++) {
        buttons[l].addEventListener('click', function(index) {
            console.log(`Button ${index} clicked`); // Each button logs its own index
        }.bind(null, l));
    }
}
```

```javascript
// Example 22: Scope in async operations
function asyncScopeExample() {
    let counter = 0;
    
    // Problem: All timeouts log the same value
    for (var i = 0; i < 3; i++) {
        setTimeout(function() {
            console.log(`var: ${i}`); // 3, 3, 3
        }, 100);
    }
    
    // Solution 1: Use let
    for (let j = 0; j < 3; j++) {
        setTimeout(function() {
            console.log(`let: ${j}`); // 0, 1, 2
        }, 200);
    }
    
    // Solution 2: Use closure
    for (var k = 0; k < 3; k++) {
        (function(index) {
            setTimeout(function() {
                console.log(`closure: ${index}`); // 0, 1, 2
            }, 300);
        })(k);
    }
    
    // Solution 3: Use bind
    for (var l = 0; l < 3; l++) {
        setTimeout(function(index) {
            console.log(`bind: ${index}`); // 0, 1, 2
        }.bind(null, l), 400);
    }
}
```

```javascript
var x = "global";

function outer() {
    var x = "outer";
    inner();
}

function inner() {
    console.log(x); // "global" in lexical scoping, "outer" in dynamic scoping
}

outer();
```

```javascript
console.log(x); // ReferenceError: Cannot access 'x' before initialization
let x = 5;
```

# **TOPIC 3: `this` KEYWORD AND CONTEXT**

## **3.1 Understanding `this` - The Complete Guide**

### **What is `this`?**
The `this` keyword in JavaScript refers to the object that is currently executing the function. The value of `this` is determined by **how** a function is called, not where it's defined. This is called **dynamic binding**.

### **The Four Rules of `this` Binding**

#### **Rule 1: Default Binding**
When a function is called in the global scope or without any context, `this` refers to the global object (or `undefined` in strict mode).

```javascript
// Example 1: Default binding in non-strict mode
function sayHello() {
    console.log(this); // Window object (in browser) or global object (in Node.js)
    console.log(this.name); // undefined (if no global 'name' property)
}

sayHello(); // Called without any context

// Example 2: Default binding in strict mode
function sayHelloStrict() {
    'use strict';
    console.log(this); // undefined
    console.log(this.name); // TypeError: Cannot read property 'name' of undefined
}

sayHelloStrict();

// Example 3: Default binding with global variables
var name = "Global Name";

function globalThis() {
    console.log(this.name); // "Global Name" (in non-strict mode)
}

globalThis();

// Example 4: Default binding in nested functions
function outerFunction() {
    console.log(this); // Window object (default binding)
    
    function innerFunction() {
        console.log(this); // Window object (default binding)
    }
    
    innerFunction();
}

outerFunction();
```

#### **Rule 2: Implicit Binding**
When a function is called as a method of an object, `this` refers to that object.

```javascript
// Example 5: Basic implicit binding
const person = {
    name: "John",
    age: 30,
    greet: function() {
        console.log(`Hello, I'm ${this.name} and I'm ${this.age} years old`);
    }
};

person.greet(); // "Hello, I'm John and I'm 30 years old"
// 'this' refers to the 'person' object

// Example 6: Implicit binding with method chaining
const calculator = {
    value: 0,
    add: function(num) {
        this.value += num;
        return this; // Return 'this' for chaining
    },
    multiply: function(num) {
        this.value *= num;
        return this;
    },
    getValue: function() {
        return this.value;
    }
};

const result = calculator.add(5).multiply(2).add(3).getValue();
console.log(result); // 13

// Example 7: Implicit binding with nested objects
const company = {
    name: "Tech Corp",
    department: {
        name: "Engineering",
        getDepartmentInfo: function() {
            console.log(`Department: ${this.name}`);
            console.log(`Company: ${this.company}`); // undefined (this refers to department, not company)
        }
    }
};

company.department.getDepartmentInfo(); // "Department: Engineering", "Company: undefined"

// Example 8: Losing implicit binding
const person = {
    name: "John",
    greet: function() {
        console.log(`Hello, I'm ${this.name}`);
    }
};

const greetFunction = person.greet; // Assigning method to variable
greetFunction(); // "Hello, I'm undefined" (default binding, not implicit)

// Example 9: Implicit binding with callbacks
const user = {
    name: "Alice",
    hobbies: ["reading", "coding", "gaming"],
    showHobbies: function() {
        this.hobbies.forEach(function(hobby) {
            console.log(`${this.name} likes ${hobby}`); // 'this' is undefined (default binding)
        });
    }
};

user.showHobbies(); // "undefined likes reading", "undefined likes coding", "undefined likes gaming"
```

#### **Rule 3: Explicit Binding**
You can explicitly set the value of `this` using `call()`, `apply()`, or `bind()`.

```javascript
// Example 10: Using call() for explicit binding
function introduce(greeting, punctuation) {
    console.log(`${greeting}, I'm ${this.name}${punctuation}`);
}

const person1 = { name: "John" };
const person2 = { name: "Jane" };

introduce.call(person1, "Hello", "!"); // "Hello, I'm John!"
introduce.call(person2, "Hi", "."); // "Hi, I'm Jane."

// Example 11: Using apply() for explicit binding
function calculate(a, b, c) {
    return this.multiplier * (a + b + c);
}

const calculator = { multiplier: 2 };
const numbers = [1, 2, 3];

const result = calculate.apply(calculator, numbers);
console.log(result); // 12 (2 * (1 + 2 + 3))

// Example 12: Using bind() for explicit binding
const boundFunction = calculate.bind(calculator);
console.log(boundFunction(1, 2, 3)); // 12

// Example 13: Partial application with bind()
const multiplyByTwo = calculate.bind(calculator, 1, 2);
console.log(multiplyByTwo(3)); // 12 (2 * (1 + 2 + 3))

// Example 14: Fixing the callback problem with bind()
const user = {
    name: "Alice",
    hobbies: ["reading", "coding", "gaming"],
    showHobbies: function() {
        this.hobbies.forEach(function(hobby) {
            console.log(`${this.name} likes ${hobby}`);
        }.bind(this)); // Bind 'this' to the user object
    }
};

user.showHobbies(); // "Alice likes reading", "Alice likes coding", "Alice likes gaming"
```

#### **Rule 4: New Binding**
When a function is called with the `new` keyword, `this` refers to the newly created object.

```javascript
// Example 15: New binding with constructor functions
function Person(name, age) {
    this.name = name;
    this.age = age;
    this.greet = function() {
        console.log(`Hello, I'm ${this.name} and I'm ${this.age} years old`);
    };
}

const person1 = new Person("John", 30);
const person2 = new Person("Jane", 25);

person1.greet(); // "Hello, I'm John and I'm 30 years old"
person2.greet(); // "Hello, I'm Jane and I'm 25 years old"

// Example 16: What happens with 'new' keyword
function Car(make, model) {
    console.log(this); // Empty object {}
    this.make = make;
    this.model = model;
    console.log(this); // { make: "Toyota", model: "Camry" }
    
    // If we don't return anything, 'this' is returned automatically
    // return this; // This happens implicitly
}

const myCar = new Car("Toyota", "Camry");
console.log(myCar); // { make: "Toyota", model: "Camry" }

// Example 17: Constructor with return statement
function PersonWithReturn(name) {
    this.name = name;
    
    // If you return a primitive, it's ignored and 'this' is returned
    return "This is ignored";
    
    // If you return an object, that object is returned instead of 'this'
    // return { name: "Overridden" };
}

const person = new PersonWithReturn("John");
console.log(person); // { name: "John" } (not "This is ignored")
```

### **Priority of `this` Binding Rules**

The rules have a specific priority order (from highest to lowest):
1. **New binding** (highest priority)
2. **Explicit binding** (call, apply, bind)
3. **Implicit binding** (method call)
4. **Default binding** (lowest priority)

```javascript
// Example 18: Priority demonstration
function testThis() {
    console.log(this.name);
}

const obj1 = { name: "Object 1" };
const obj2 = { name: "Object 2" };

// 1. New binding (highest priority)
const newObj = new testThis(); // undefined (no name property on new object)

// 2. Explicit binding
testThis.call(obj1); // "Object 1"

// 3. Implicit binding
obj2.testThis = testThis;
obj2.testThis(); // "Object 2"

// 4. Default binding
testThis(); // undefined (in strict mode) or global object
```

## **3.2 Arrow Functions and `this`**

### **Lexical `this` in Arrow Functions**

Arrow functions don't have their own `this`. Instead, they inherit `this` from their lexical (enclosing) scope.

```javascript
// Example 19: Arrow functions and lexical 'this'
const person = {
    name: "John",
    greet: function() {
        console.log(`Regular function: ${this.name}`); // "John"
        
        const arrowGreet = () => {
            console.log(`Arrow function: ${this.name}`); // "John" (inherits from outer scope)
        };
        
        arrowGreet();
    }
};

person.greet();

// Example 20: Arrow functions in object methods
const obj = {
    name: "Object",
    regularMethod: function() {
        console.log(this.name); // "Object"
    },
    arrowMethod: () => {
        console.log(this.name); // undefined (lexical this from global scope)
    }
};

obj.regularMethod(); // "Object"
obj.arrowMethod(); // undefined

// Example 21: Arrow functions with callbacks
const user = {
    name: "Alice",
    hobbies: ["reading", "coding"],
    showHobbies: function() {
        // Regular function - loses 'this' context
        this.hobbies.forEach(function(hobby) {
            console.log(`${this.name} likes ${hobby}`); // undefined
        });
        
        // Arrow function - preserves 'this' context
        this.hobbies.forEach((hobby) => {
            console.log(`${this.name} likes ${hobby}`); // "Alice"
        });
    }
};

user.showHobbies();

// Example 22: Arrow functions cannot be used as constructors
const Person = (name) => {
    this.name = name; // TypeError: Person is not a constructor
};

// const person = new Person("John"); // This would throw an error

// Example 23: Arrow functions don't have arguments object
function regularFunction() {
    console.log(arguments); // Arguments object
}

const arrowFunction = () => {
    console.log(arguments); // ReferenceError: arguments is not defined
};

regularFunction(1, 2, 3); // [1, 2, 3]
// arrowFunction(1, 2, 3); // Error
```

### **When to Use Arrow Functions vs Regular Functions**

```javascript
// Example 24: When to use arrow functions
const calculator = {
    value: 0,
    
    // ❌ Don't use arrow functions for object methods
    add: (num) => {
        this.value += num; // 'this' doesn't refer to calculator
    },
    
    // ✅ Use regular functions for object methods
    addRegular: function(num) {
        this.value += num;
        return this;
    },
    
    // ✅ Use arrow functions for callbacks
    processNumbers: function(numbers) {
        return numbers.map(num => num * 2); // Arrow function preserves 'this'
    },
    
    // ✅ Use arrow functions for short, simple functions
    double: x => x * 2,
    
    // ❌ Don't use arrow functions when you need 'this' to be dynamic
    createHandler: function() {
        return () => {
            console.log(this.value); // Always refers to calculator
        };
    }
};

// Example 25: Event handlers and 'this'
const button = document.querySelector('button');

// ❌ Arrow function - 'this' doesn't refer to the button
button.addEventListener('click', () => {
    console.log(this); // Window object
    this.classList.add('clicked'); // Error
});

// ✅ Regular function - 'this' refers to the button
button.addEventListener('click', function() {
    console.log(this); // Button element
    this.classList.add('clicked'); // Works
});
```

## **3.3 Advanced `this` Concepts**

### **Hard Binding with `bind()`**

```javascript
// Example 26: Hard binding with bind()
function greet() {
    console.log(`Hello, ${this.name}`);
}

const person = { name: "John" };
const boundGreet = greet.bind(person);

boundGreet(); // "Hello, John"

// Even if called with different context, 'this' remains bound
boundGreet.call({ name: "Jane" }); // "Hello, John" (still bound to person)

// Example 27: Partial application with bind()
function multiply(a, b, c) {
    return this.multiplier * a * b * c;
}

const calculator = { multiplier: 2 };
const multiplyByTwo = multiply.bind(calculator, 2); // Pre-fill first argument

console.log(multiplyByTwo(3, 4)); // 48 (2 * 2 * 3 * 4)

// Example 28: Creating utility functions with bind()
const slice = Array.prototype.slice;
const args = slice.call(arguments); // Convert arguments to array

// Or using bind for cleaner syntax
const sliceBound = slice.bind(arguments);
const args2 = sliceBound();

// Example 29: Soft binding (custom implementation)
if (!Function.prototype.softBind) {
    Function.prototype.softBind = function(obj) {
        const fn = this;
        const curried = [].slice.call(arguments, 1);
        const bound = function() {
            return fn.apply(
                (!this || this === (window || global)) ? obj : this,
                curried.concat.apply(curried, arguments)
            );
        };
        bound.prototype = Object.create(fn.prototype);
        return bound;
    };
}
```

### **`this` in Different Execution Contexts**

```javascript
// Example 30: 'this' in class methods
class Person {
    constructor(name) {
        this.name = name;
    }
    
    greet() {
        console.log(`Hello, I'm ${this.name}`);
    }
    
    greetArrow = () => {
        console.log(`Arrow: Hello, I'm ${this.name}`);
    }
}

const person = new Person("John");
person.greet(); // "Hello, I'm John"
person.greetArrow(); // "Arrow: Hello, I'm John"

// Example 31: 'this' in modules
// In a module, 'this' is undefined in strict mode
console.log(this); // undefined (in module context)

// Example 32: 'this' in eval
function testEval() {
    'use strict';
    console.log(this); // undefined
    eval('console.log(this)'); // undefined
}

testEval();

// Example 33: 'this' in setTimeout/setInterval
const obj = {
    name: "Object",
    delayedGreet: function() {
        setTimeout(function() {
            console.log(this.name); // undefined (default binding)
        }, 100);
        
        setTimeout(() => {
            console.log(this.name); // "Object" (lexical this)
        }, 200);
    }
};

obj.delayedGreet();
```

### **Common `this` Pitfalls and Solutions**

```javascript
// Example 34: Common 'this' pitfalls
const user = {
    name: "Alice",
    hobbies: ["reading", "coding"],
    
    // Problem 1: Losing 'this' in callbacks
    showHobbiesWrong: function() {
        this.hobbies.forEach(function(hobby) {
            console.log(`${this.name} likes ${hobby}`); // undefined
        });
    },
    
    // Solution 1: Use arrow function
    showHobbiesArrow: function() {
        this.hobbies.forEach((hobby) => {
            console.log(`${this.name} likes ${hobby}`); // "Alice"
        });
    },
    
    // Solution 2: Use bind()
    showHobbiesBind: function() {
        this.hobbies.forEach(function(hobby) {
            console.log(`${this.name} likes ${hobby}`); // "Alice"
        }.bind(this));
    },
    
    // Solution 3: Store 'this' in a variable
    showHobbiesVar: function() {
        const self = this;
        this.hobbies.forEach(function(hobby) {
            console.log(`${self.name} likes ${hobby}`); // "Alice"
        });
    },
    
    // Problem 2: Method assignment
    greet: function() {
        console.log(`Hello, I'm ${this.name}`);
    }
};

const greetFunction = user.greet;
greetFunction(); // undefined (loses context)

// Solution: Use bind()
const boundGreet = user.greet.bind(user);
boundGreet(); // "Hello, I'm Alice"

// Example 35: 'this' in event handlers
const button = document.querySelector('button');

// Problem: Arrow function in event handler
button.addEventListener('click', () => {
    console.log(this); // Window object
    this.classList.add('clicked'); // Error
});

// Solution: Regular function
button.addEventListener('click', function() {
    console.log(this); // Button element
    this.classList.add('clicked'); // Works
});

// Example 36: 'this' in class methods
class Component {
    constructor() {
        this.name = "Component";
    }
    
    // Problem: Arrow function in class method
    handleClick = () => {
        console.log(this.name); // "Component" (lexical this)
    }
    
    // Regular method
    handleClickRegular() {
        console.log(this.name); // Depends on how it's called
    }
}

const component = new Component();
const handler = component.handleClickRegular;
handler(); // undefined (loses context)
```

## **Follow-up Questions for Topic 3:**

### **Question 1:** "Explain the four rules of `this` binding in JavaScript."

**Answer:** 
1. **Default binding**: When a function is called without any context, `this` refers to the global object (or `undefined` in strict mode).
2. **Implicit binding**: When a function is called as a method of an object, `this` refers to that object.
3. **Explicit binding**: You can explicitly set `this` using `call()`, `apply()`, or `bind()`.
4. **New binding**: When a function is called with the `new` keyword, `this` refers to the newly created object.

### **Question 2:** "What's the difference between `call()`, `apply()`, and `bind()`?"

**Answer:** 
- **`call()`**: Calls a function with a specified `this` value and arguments provided individually.
- **`apply()`**: Calls a function with a specified `this` value and arguments provided as an array.
- **`bind()`**: Returns a new function with a specified `this` value and pre-filled arguments.

### **Question 3:** "How does `this` work in arrow functions?"

**Answer:** 
Arrow functions don't have their own `this`. They inherit `this` from their lexical (enclosing) scope. This is called "lexical `this`" and it's determined by where the arrow function is defined, not how it's called.

### **Question 4:** "What are some common pitfalls with `this` and how do you avoid them?"

**Answer:** 
Common pitfalls include:
- Losing `this` context in callbacks (use arrow functions or `bind()`)
- Using arrow functions for object methods (use regular functions)
- Method assignment losing context (use `bind()`)
- Event handlers with wrong `this` context (use regular functions for event handlers)

---

This completes **Topic 3: `this` Keyword and Context**. The explanations cover all aspects of `this` in JavaScript, including the four binding rules, arrow functions, common pitfalls, and practical solutions.

Would you like me to continue with **Topic 4: Prototypes and Inheritance** next?


```javascript
// Example 1: Default binding in non-strict mode
function sayHello() {
    console.log(this); // Window object (in browser) or global object (in Node.js)
    console.log(this.name); // undefined (if no global 'name' property)
}

sayHello(); // Called without any context

// Example 2: Default binding in strict mode
function sayHelloStrict() {
    'use strict';
    console.log(this); // undefined
    console.log(this.name); // TypeError: Cannot read property 'name' of undefined
}

sayHelloStrict();

// Example 3: Default binding with global variables
var name = "Global Name";

function globalThis() {
    console.log(this.name); // "Global Name" (in non-strict mode)
}

globalThis();

// Example 4: Default binding in nested functions
function outerFunction() {
    console.log(this); // Window object (default binding)
    
    function innerFunction() {
        console.log(this); // Window object (default binding)
    }
    
    innerFunction();
}

outerFunction();
```

```javascript
// Example 5: Basic implicit binding
const person = {
    name: "John",
    age: 30,
    greet: function() {
        console.log(`Hello, I'm ${this.name} and I'm ${this.age} years old`);
    }
};

person.greet(); // "Hello, I'm John and I'm 30 years old"
// 'this' refers to the 'person' object

// Example 6: Implicit binding with method chaining
const calculator = {
    value: 0,
    add: function(num) {
        this.value += num;
        return this; // Return 'this' for chaining
    },
    multiply: function(num) {
        this.value *= num;
        return this;
    },
    getValue: function() {
        return this.value;
    }
};

const result = calculator.add(5).multiply(2).add(3).getValue();
console.log(result); // 13

// Example 7: Implicit binding with nested objects
const company = {
    name: "Tech Corp",
    department: {
        name: "Engineering",
        getDepartmentInfo: function() {
            console.log(`Department: ${this.name}`);
            console.log(`Company: ${this.company}`); // undefined (this refers to department, not company)
        }
    }
};

company.department.getDepartmentInfo(); // "Department: Engineering", "Company: undefined"

// Example 8: Losing implicit binding
const person = {
    name: "John",
    greet: function() {
        console.log(`Hello, I'm ${this.name}`);
    }
};

const greetFunction = person.greet; // Assigning method to variable
greetFunction(); // "Hello, I'm undefined" (default binding, not implicit)

// Example 9: Implicit binding with callbacks
const user = {
    name: "Alice",
    hobbies: ["reading", "coding", "gaming"],
    showHobbies: function() {
        this.hobbies.forEach(function(hobby) {
            console.log(`${this.name} likes ${hobby}`); // 'this' is undefined (default binding)
        });
    }
};

user.showHobbies(); // "undefined likes reading", "undefined likes coding", "undefined likes gaming"
```

```javascript
// Example 10: Using call() for explicit binding
function introduce(greeting, punctuation) {
    console.log(`${greeting}, I'm ${this.name}${punctuation}`);
}

const person1 = { name: "John" };
const person2 = { name: "Jane" };

introduce.call(person1, "Hello", "!"); // "Hello, I'm John!"
introduce.call(person2, "Hi", "."); // "Hi, I'm Jane."

// Example 11: Using apply() for explicit binding
function calculate(a, b, c) {
    return this.multiplier * (a + b + c);
}

const calculator = { multiplier: 2 };
const numbers = [1, 2, 3];

const result = calculate.apply(calculator, numbers);
console.log(result); // 12 (2 * (1 + 2 + 3))

// Example 12: Using bind() for explicit binding
const boundFunction = calculate.bind(calculator);
console.log(boundFunction(1, 2, 3)); // 12

// Example 13: Partial application with bind()
const multiplyByTwo = calculate.bind(calculator, 1, 2);
console.log(multiplyByTwo(3)); // 12 (2 * (1 + 2 + 3))

// Example 14: Fixing the callback problem with bind()
const user = {
    name: "Alice",
    hobbies: ["reading", "coding", "gaming"],
    showHobbies: function() {
        this.hobbies.forEach(function(hobby) {
            console.log(`${this.name} likes ${hobby}`);
        }.bind(this)); // Bind 'this' to the user object
    }
};

user.showHobbies(); // "Alice likes reading", "Alice likes coding", "Alice likes gaming"
```

```javascript
// Example 15: New binding with constructor functions
function Person(name, age) {
    this.name = name;
    this.age = age;
    this.greet = function() {
        console.log(`Hello, I'm ${this.name} and I'm ${this.age} years old`);
    };
}

const person1 = new Person("John", 30);
const person2 = new Person("Jane", 25);

person1.greet(); // "Hello, I'm John and I'm 30 years old"
person2.greet(); // "Hello, I'm Jane and I'm 25 years old"

// Example 16: What happens with 'new' keyword
function Car(make, model) {
    console.log(this); // Empty object {}
    this.make = make;
    this.model = model;
    console.log(this); // { make: "Toyota", model: "Camry" }
    
    // If we don't return anything, 'this' is returned automatically
    // return this; // This happens implicitly
}

const myCar = new Car("Toyota", "Camry");
console.log(myCar); // { make: "Toyota", model: "Camry" }

// Example 17: Constructor with return statement
function PersonWithReturn(name) {
    this.name = name;
    
    // If you return a primitive, it's ignored and 'this' is returned
    return "This is ignored";
    
    // If you return an object, that object is returned instead of 'this'
    // return { name: "Overridden" };
}

const person = new PersonWithReturn("John");
console.log(person); // { name: "John" } (not "This is ignored")
```

```javascript
// Example 18: Priority demonstration
function testThis() {
    console.log(this.name);
}

const obj1 = { name: "Object 1" };
const obj2 = { name: "Object 2" };

// 1. New binding (highest priority)
const newObj = new testThis(); // undefined (no name property on new object)

// 2. Explicit binding
testThis.call(obj1); // "Object 1"

// 3. Implicit binding
obj2.testThis = testThis;
obj2.testThis(); // "Object 2"

// 4. Default binding
testThis(); // undefined (in strict mode) or global object
```

```javascript
// Example 19: Arrow functions and lexical 'this'
const person = {
    name: "John",
    greet: function() {
        console.log(`Regular function: ${this.name}`); // "John"
        
        const arrowGreet = () => {
            console.log(`Arrow function: ${this.name}`); // "John" (inherits from outer scope)
        };
        
        arrowGreet();
    }
};

person.greet();

// Example 20: Arrow functions in object methods
const obj = {
    name: "Object",
    regularMethod: function() {
        console.log(this.name); // "Object"
    },
    arrowMethod: () => {
        console.log(this.name); // undefined (lexical this from global scope)
    }
};

obj.regularMethod(); // "Object"
obj.arrowMethod(); // undefined

// Example 21: Arrow functions with callbacks
const user = {
    name: "Alice",
    hobbies: ["reading", "coding"],
    showHobbies: function() {
        // Regular function - loses 'this' context
        this.hobbies.forEach(function(hobby) {
            console.log(`${this.name} likes ${hobby}`); // undefined
        });
        
        // Arrow function - preserves 'this' context
        this.hobbies.forEach((hobby) => {
            console.log(`${this.name} likes ${hobby}`); // "Alice"
        });
    }
};

user.showHobbies();

// Example 22: Arrow functions cannot be used as constructors
const Person = (name) => {
    this.name = name; // TypeError: Person is not a constructor
};

// const person = new Person("John"); // This would throw an error

// Example 23: Arrow functions don't have arguments object
function regularFunction() {
    console.log(arguments); // Arguments object
}

const arrowFunction = () => {
    console.log(arguments); // ReferenceError: arguments is not defined
};

regularFunction(1, 2, 3); // [1, 2, 3]
// arrowFunction(1, 2, 3); // Error
```

```javascript
// Example 24: When to use arrow functions
const calculator = {
    value: 0,
    
    // ❌ Don't use arrow functions for object methods
    add: (num) => {
        this.value += num; // 'this' doesn't refer to calculator
    },
    
    // ✅ Use regular functions for object methods
    addRegular: function(num) {
        this.value += num;
        return this;
    },
    
    // ✅ Use arrow functions for callbacks
    processNumbers: function(numbers) {
        return numbers.map(num => num * 2); // Arrow function preserves 'this'
    },
    
    // ✅ Use arrow functions for short, simple functions
    double: x => x * 2,
    
    // ❌ Don't use arrow functions when you need 'this' to be dynamic
    createHandler: function() {
        return () => {
            console.log(this.value); // Always refers to calculator
        };
    }
};

// Example 25: Event handlers and 'this'
const button = document.querySelector('button');

// ❌ Arrow function - 'this' doesn't refer to the button
button.addEventListener('click', () => {
    console.log(this); // Window object
    this.classList.add('clicked'); // Error
});

// ✅ Regular function - 'this' refers to the button
button.addEventListener('click', function() {
    console.log(this); // Button element
    this.classList.add('clicked'); // Works
});
```

```javascript
// Example 26: Hard binding with bind()
function greet() {
    console.log(`Hello, ${this.name}`);
}

const person = { name: "John" };
const boundGreet = greet.bind(person);

boundGreet(); // "Hello, John"

// Even if called with different context, 'this' remains bound
boundGreet.call({ name: "Jane" }); // "Hello, John" (still bound to person)

// Example 27: Partial application with bind()
function multiply(a, b, c) {
    return this.multiplier * a * b * c;
}

const calculator = { multiplier: 2 };
const multiplyByTwo = multiply.bind(calculator, 2); // Pre-fill first argument

console.log(multiplyByTwo(3, 4)); // 48 (2 * 2 * 3 * 4)

// Example 28: Creating utility functions with bind()
const slice = Array.prototype.slice;
const args = slice.call(arguments); // Convert arguments to array

// Or using bind for cleaner syntax
const sliceBound = slice.bind(arguments);
const args2 = sliceBound();

// Example 29: Soft binding (custom implementation)
if (!Function.prototype.softBind) {
    Function.prototype.softBind = function(obj) {
        const fn = this;
        const curried = [].slice.call(arguments, 1);
        const bound = function() {
            return fn.apply(
                (!this || this === (window || global)) ? obj : this,
                curried.concat.apply(curried, arguments)
            );
        };
        bound.prototype = Object.create(fn.prototype);
        return bound;
    };
}
```

```javascript
// Example 30: 'this' in class methods
class Person {
    constructor(name) {
        this.name = name;
    }
    
    greet() {
        console.log(`Hello, I'm ${this.name}`);
    }
    
    greetArrow = () => {
        console.log(`Arrow: Hello, I'm ${this.name}`);
    }
}

const person = new Person("John");
person.greet(); // "Hello, I'm John"
person.greetArrow(); // "Arrow: Hello, I'm John"

// Example 31: 'this' in modules
// In a module, 'this' is undefined in strict mode
console.log(this); // undefined (in module context)

// Example 32: 'this' in eval
function testEval() {
    'use strict';
    console.log(this); // undefined
    eval('console.log(this)'); // undefined
}

testEval();

// Example 33: 'this' in setTimeout/setInterval
const obj = {
    name: "Object",
    delayedGreet: function() {
        setTimeout(function() {
            console.log(this.name); // undefined (default binding)
        }, 100);
        
        setTimeout(() => {
            console.log(this.name); // "Object" (lexical this)
        }, 200);
    }
};

obj.delayedGreet();
```

```javascript
// Example 34: Common 'this' pitfalls
const user = {
    name: "Alice",
    hobbies: ["reading", "coding"],
    
    // Problem 1: Losing 'this' in callbacks
    showHobbiesWrong: function() {
        this.hobbies.forEach(function(hobby) {
            console.log(`${this.name} likes ${hobby}`); // undefined
        });
    },
    
    // Solution 1: Use arrow function
    showHobbiesArrow: function() {
        this.hobbies.forEach((hobby) => {
            console.log(`${this.name} likes ${hobby}`); // "Alice"
        });
    },
    
    // Solution 2: Use bind()
    showHobbiesBind: function() {
        this.hobbies.forEach(function(hobby) {
            console.log(`${this.name} likes ${hobby}`); // "Alice"
        }.bind(this));
    },
    
    // Solution 3: Store 'this' in a variable
    showHobbiesVar: function() {
        const self = this;
        this.hobbies.forEach(function(hobby) {
            console.log(`${self.name} likes ${hobby}`); // "Alice"
        });
    },
    
    // Problem 2: Method assignment
    greet: function() {
        console.log(`Hello, I'm ${this.name}`);
    }
};

const greetFunction = user.greet;
greetFunction(); // undefined (loses context)

// Solution: Use bind()
const boundGreet = user.greet.bind(user);
boundGreet(); // "Hello, I'm Alice"

// Example 35: 'this' in event handlers
const button = document.querySelector('button');

// Problem: Arrow function in event handler
button.addEventListener('click', () => {
    console.log(this); // Window object
    this.classList.add('clicked'); // Error
});

// Solution: Regular function
button.addEventListener('click', function() {
    console.log(this); // Button element
    this.classList.add('clicked'); // Works
});

// Example 36: 'this' in class methods
class Component {
    constructor() {
        this.name = "Component";
    }
    
    // Problem: Arrow function in class method
    handleClick = () => {
        console.log(this.name); // "Component" (lexical this)
    }
    
    // Regular method
    handleClickRegular() {
        console.log(this.name); // Depends on how it's called
    }
}

const component = new Component();
const handler = component.handleClickRegular;
handler(); // undefined (loses context)
```

```javascript
// Example 1: Default binding in non-strict mode
function sayHello() {
    console.log(this); // Window object (in browser) or global object (in Node.js)
    console.log(this.name); // undefined (if no global 'name' property)
}

sayHello(); // Called without any context

// Example 2: Default binding in strict mode
function sayHelloStrict() {
    'use strict';
    console.log(this); // undefined
    console.log(this.name); // TypeError: Cannot read property 'name' of undefined
}

sayHelloStrict();

// Example 3: Default binding with global variables
var name = "Global Name";

function globalThis() {
    console.log(this.name); // "Global Name" (in non-strict mode)
}

globalThis();

// Example 4: Default binding in nested functions
function outerFunction() {
    console.log(this); // Window object (default binding)
    
    function innerFunction() {
        console.log(this); // Window object (default binding)
    }
    
    innerFunction();
}

outerFunction();
```

```javascript
// Example 5: Basic implicit binding
const person = {
    name: "John",
    age: 30,
    greet: function() {
        console.log(`Hello, I'm ${this.name} and I'm ${this.age} years old`);
    }
};

person.greet(); // "Hello, I'm John and I'm 30 years old"
// 'this' refers to the 'person' object

// Example 6: Implicit binding with method chaining
const calculator = {
    value: 0,
    add: function(num) {
        this.value += num;
        return this; // Return 'this' for chaining
    },
    multiply: function(num) {
        this.value *= num;
        return this;
    },
    getValue: function() {
        return this.value;
    }
};

const result = calculator.add(5).multiply(2).add(3).getValue();
console.log(result); // 13

// Example 7: Implicit binding with nested objects
const company = {
    name: "Tech Corp",
    department: {
        name: "Engineering",
        getDepartmentInfo: function() {
            console.log(`Department: ${this.name}`);
            console.log(`Company: ${this.company}`); // undefined (this refers to department, not company)
        }
    }
};

company.department.getDepartmentInfo(); // "Department: Engineering", "Company: undefined"

// Example 8: Losing implicit binding
const person = {
    name: "John",
    greet: function() {
        console.log(`Hello, I'm ${this.name}`);
    }
};

const greetFunction = person.greet; // Assigning method to variable
greetFunction(); // "Hello, I'm undefined" (default binding, not implicit)

// Example 9: Implicit binding with callbacks
const user = {
    name: "Alice",
    hobbies: ["reading", "coding", "gaming"],
    showHobbies: function() {
        this.hobbies.forEach(function(hobby) {
            console.log(`${this.name} likes ${hobby}`); // 'this' is undefined (default binding)
        });
    }
};

user.showHobbies(); // "undefined likes reading", "undefined likes coding", "undefined likes gaming"
```

```javascript
// Example 10: Using call() for explicit binding
function introduce(greeting, punctuation) {
    console.log(`${greeting}, I'm ${this.name}${punctuation}`);
}

const person1 = { name: "John" };
const person2 = { name: "Jane" };

introduce.call(person1, "Hello", "!"); // "Hello, I'm John!"
introduce.call(person2, "Hi", "."); // "Hi, I'm Jane."

// Example 11: Using apply() for explicit binding
function calculate(a, b, c) {
    return this.multiplier * (a + b + c);
}

const calculator = { multiplier: 2 };
const numbers = [1, 2, 3];

const result = calculate.apply(calculator, numbers);
console.log(result); // 12 (2 * (1 + 2 + 3))

// Example 12: Using bind() for explicit binding
const boundFunction = calculate.bind(calculator);
console.log(boundFunction(1, 2, 3)); // 12

// Example 13: Partial application with bind()
const multiplyByTwo = calculate.bind(calculator, 1, 2);
console.log(multiplyByTwo(3)); // 12 (2 * (1 + 2 + 3))

// Example 14: Fixing the callback problem with bind()
const user = {
    name: "Alice",
    hobbies: ["reading", "coding", "gaming"],
    showHobbies: function() {
        this.hobbies.forEach(function(hobby) {
            console.log(`${this.name} likes ${hobby}`);
        }.bind(this)); // Bind 'this' to the user object
    }
};

user.showHobbies(); // "Alice likes reading", "Alice likes coding", "Alice likes gaming"
```

```javascript
// Example 15: New binding with constructor functions
function Person(name, age) {
    this.name = name;
    this.age = age;
    this.greet = function() {
        console.log(`Hello, I'm ${this.name} and I'm ${this.age} years old`);
    };
}

const person1 = new Person("John", 30);
const person2 = new Person("Jane", 25);

person1.greet(); // "Hello, I'm John and I'm 30 years old"
person2.greet(); // "Hello, I'm Jane and I'm 25 years old"

// Example 16: What happens with 'new' keyword
function Car(make, model) {
    console.log(this); // Empty object {}
    this.make = make;
    this.model = model;
    console.log(this); // { make: "Toyota", model: "Camry" }
    
    // If we don't return anything, 'this' is returned automatically
    // return this; // This happens implicitly
}

const myCar = new Car("Toyota", "Camry");
console.log(myCar); // { make: "Toyota", model: "Camry" }

// Example 17: Constructor with return statement
function PersonWithReturn(name) {
    this.name = name;
    
    // If you return a primitive, it's ignored and 'this' is returned
    return "This is ignored";
    
    // If you return an object, that object is returned instead of 'this'
    // return { name: "Overridden" };
}

const person = new PersonWithReturn("John");
console.log(person); // { name: "John" } (not "This is ignored")
```

```javascript
// Example 18: Priority demonstration
function testThis() {
    console.log(this.name);
}

const obj1 = { name: "Object 1" };
const obj2 = { name: "Object 2" };

// 1. New binding (highest priority)
const newObj = new testThis(); // undefined (no name property on new object)

// 2. Explicit binding
testThis.call(obj1); // "Object 1"

// 3. Implicit binding
obj2.testThis = testThis;
obj2.testThis(); // "Object 2"

// 4. Default binding
testThis(); // undefined (in strict mode) or global object
```

```javascript
// Example 19: Arrow functions and lexical 'this'
const person = {
    name: "John",
    greet: function() {
        console.log(`Regular function: ${this.name}`); // "John"
        
        const arrowGreet = () => {
            console.log(`Arrow function: ${this.name}`); // "John" (inherits from outer scope)
        };
        
        arrowGreet();
    }
};

person.greet();

// Example 20: Arrow functions in object methods
const obj = {
    name: "Object",
    regularMethod: function() {
        console.log(this.name); // "Object"
    },
    arrowMethod: () => {
        console.log(this.name); // undefined (lexical this from global scope)
    }
};

obj.regularMethod(); // "Object"
obj.arrowMethod(); // undefined

// Example 21: Arrow functions with callbacks
const user = {
    name: "Alice",
    hobbies: ["reading", "coding"],
    showHobbies: function() {
        // Regular function - loses 'this' context
        this.hobbies.forEach(function(hobby) {
            console.log(`${this.name} likes ${hobby}`); // undefined
        });
        
        // Arrow function - preserves 'this' context
        this.hobbies.forEach((hobby) => {
            console.log(`${this.name} likes ${hobby}`); // "Alice"
        });
    }
};

user.showHobbies();

// Example 22: Arrow functions cannot be used as constructors
const Person = (name) => {
    this.name = name; // TypeError: Person is not a constructor
};

// const person = new Person("John"); // This would throw an error

// Example 23: Arrow functions don't have arguments object
function regularFunction() {
    console.log(arguments); // Arguments object
}

const arrowFunction = () => {
    console.log(arguments); // ReferenceError: arguments is not defined
};

regularFunction(1, 2, 3); // [1, 2, 3]
// arrowFunction(1, 2, 3); // Error
```

```javascript
// Example 24: When to use arrow functions
const calculator = {
    value: 0,
    
    // ❌ Don't use arrow functions for object methods
    add: (num) => {
        this.value += num; // 'this' doesn't refer to calculator
    },
    
    // ✅ Use regular functions for object methods
    addRegular: function(num) {
        this.value += num;
        return this;
    },
    
    // ✅ Use arrow functions for callbacks
    processNumbers: function(numbers) {
        return numbers.map(num => num * 2); // Arrow function preserves 'this'
    },
    
    // ✅ Use arrow functions for short, simple functions
    double: x => x * 2,
    
    // ❌ Don't use arrow functions when you need 'this' to be dynamic
    createHandler: function() {
        return () => {
            console.log(this.value); // Always refers to calculator
        };
    }
};

// Example 25: Event handlers and 'this'
const button = document.querySelector('button');

// ❌ Arrow function - 'this' doesn't refer to the button
button.addEventListener('click', () => {
    console.log(this); // Window object
    this.classList.add('clicked'); // Error
});

// ✅ Regular function - 'this' refers to the button
button.addEventListener('click', function() {
    console.log(this); // Button element
    this.classList.add('clicked'); // Works
});
```

```javascript
// Example 26: Hard binding with bind()
function greet() {
    console.log(`Hello, ${this.name}`);
}

const person = { name: "John" };
const boundGreet = greet.bind(person);

boundGreet(); // "Hello, John"

// Even if called with different context, 'this' remains bound
boundGreet.call({ name: "Jane" }); // "Hello, John" (still bound to person)

// Example 27: Partial application with bind()
function multiply(a, b, c) {
    return this.multiplier * a * b * c;
}

const calculator = { multiplier: 2 };
const multiplyByTwo = multiply.bind(calculator, 2); // Pre-fill first argument

console.log(multiplyByTwo(3, 4)); // 48 (2 * 2 * 3 * 4)

// Example 28: Creating utility functions with bind()
const slice = Array.prototype.slice;
const args = slice.call(arguments); // Convert arguments to array

// Or using bind for cleaner syntax
const sliceBound = slice.bind(arguments);
const args2 = sliceBound();

// Example 29: Soft binding (custom implementation)
if (!Function.prototype.softBind) {
    Function.prototype.softBind = function(obj) {
        const fn = this;
        const curried = [].slice.call(arguments, 1);
        const bound = function() {
            return fn.apply(
                (!this || this === (window || global)) ? obj : this,
                curried.concat.apply(curried, arguments)
            );
        };
        bound.prototype = Object.create(fn.prototype);
        return bound;
    };
}
```

```javascript
// Example 30: 'this' in class methods
class Person {
    constructor(name) {
        this.name = name;
    }
    
    greet() {
        console.log(`Hello, I'm ${this.name}`);
    }
    
    greetArrow = () => {
        console.log(`Arrow: Hello, I'm ${this.name}`);
    }
}

const person = new Person("John");
person.greet(); // "Hello, I'm John"
person.greetArrow(); // "Arrow: Hello, I'm John"

// Example 31: 'this' in modules
// In a module, 'this' is undefined in strict mode
console.log(this); // undefined (in module context)

// Example 32: 'this' in eval
function testEval() {
    'use strict';
    console.log(this); // undefined
    eval('console.log(this)'); // undefined
}

testEval();

// Example 33: 'this' in setTimeout/setInterval
const obj = {
    name: "Object",
    delayedGreet: function() {
        setTimeout(function() {
            console.log(this.name); // undefined (default binding)
        }, 100);
        
        setTimeout(() => {
            console.log(this.name); // "Object" (lexical this)
        }, 200);
    }
};

obj.delayedGreet();
```

```javascript
// Example 34: Common 'this' pitfalls
const user = {
    name: "Alice",
    hobbies: ["reading", "coding"],
    
    // Problem 1: Losing 'this' in callbacks
    showHobbiesWrong: function() {
        this.hobbies.forEach(function(hobby) {
            console.log(`${this.name} likes ${hobby}`); // undefined
        });
    },
    
    // Solution 1: Use arrow function
    showHobbiesArrow: function() {
        this.hobbies.forEach((hobby) => {
            console.log(`${this.name} likes ${hobby}`); // "Alice"
        });
    },
    
    // Solution 2: Use bind()
    showHobbiesBind: function() {
        this.hobbies.forEach(function(hobby) {
            console.log(`${this.name} likes ${hobby}`); // "Alice"
        }.bind(this));
    },
    
    // Solution 3: Store 'this' in a variable
    showHobbiesVar: function() {
        const self = this;
        this.hobbies.forEach(function(hobby) {
            console.log(`${self.name} likes ${hobby}`); // "Alice"
        });
    },
    
    // Problem 2: Method assignment
    greet: function() {
        console.log(`Hello, I'm ${this.name}`);
    }
};

const greetFunction = user.greet;
greetFunction(); // undefined (loses context)

// Solution: Use bind()
const boundGreet = user.greet.bind(user);
boundGreet(); // "Hello, I'm Alice"

// Example 35: 'this' in event handlers
const button = document.querySelector('button');

// Problem: Arrow function in event handler
button.addEventListener('click', () => {
    console.log(this); // Window object
    this.classList.add('clicked'); // Error
});

// Solution: Regular function
button.addEventListener('click', function() {
    console.log(this); // Button element
    this.classList.add('clicked'); // Works
});

// Example 36: 'this' in class methods
class Component {
    constructor() {
        this.name = "Component";
    }
    
    // Problem: Arrow function in class method
    handleClick = () => {
        console.log(this.name); // "Component" (lexical this)
    }
    
    // Regular method
    handleClickRegular() {
        console.log(this.name); // Depends on how it's called
    }
}

const component = new Component();
const handler = component.handleClickRegular;
handler(); // undefined (loses context)
```

# **TOPIC 4: PROTOTYPES AND INHERITANCE**

## **4.1 Understanding Prototypes - The Foundation**

### **What is a Prototype?**
A prototype is an object that serves as a template for other objects. In JavaScript, every object has a prototype (except `null`), and objects inherit properties and methods from their prototype.

### **The Prototype Chain**

```javascript
// Example 1: Basic prototype chain
const person = {
    name: "John",
    age: 30
};

console.log(person.toString()); // "[object Object]" - inherited from Object.prototype
console.log(person.hasOwnProperty('name')); // true - inherited from Object.prototype

// Example 2: Understanding __proto__ vs prototype
function Person(name, age) {
    this.name = name;
    this.age = age;
}

const john = new Person("John", 30);

console.log(john.__proto__ === Person.prototype); // true
console.log(Person.prototype.constructor === Person); // true
console.log(john.__proto__.__proto__ === Object.prototype); // true
console.log(Object.prototype.__proto__); // null (end of prototype chain)

// Example 3: Adding methods to prototype
Person.prototype.greet = function() {
    return `Hello, I'm ${this.name}`;
};

Person.prototype.getAge = function() {
    return this.age;
};

const jane = new Person("Jane", 25);
console.log(jane.greet()); // "Hello, I'm Jane"
console.log(jane.getAge()); // 25

// Example 4: Prototype chain visualization
function Animal(name) {
    this.name = name;
}

Animal.prototype.eat = function() {
    return `${this.name} is eating`;
};

function Dog(name, breed) {
    Animal.call(this, name); // Call parent constructor
    this.breed = breed;
}

// Set up inheritance
Dog.prototype = Object.create(Animal.prototype);
Dog.prototype.constructor = Dog;

Dog.prototype.bark = function() {
    return `${this.name} is barking`;
};

const myDog = new Dog("Buddy", "Golden Retriever");
console.log(myDog.bark()); // "Buddy is barking"
console.log(myDog.eat()); // "Buddy is eating" (inherited from Animal)
console.log(myDog.name); // "Buddy"
console.log(myDog.breed); // "Golden Retriever"
```

### **Object.create() and Prototype Inheritance**

```javascript
// Example 5: Using Object.create() for inheritance
const animal = {
    name: "Animal",
    eat: function() {
        return `${this.name} is eating`;
    },
    sleep: function() {
        return `${this.name} is sleeping`;
    }
};

const dog = Object.create(animal);
dog.name = "Dog";
dog.bark = function() {
    return `${this.name} is barking`;
};

const myDog = Object.create(dog);
myDog.name = "Buddy";

console.log(myDog.bark()); // "Buddy is barking"
console.log(myDog.eat()); // "Buddy is eating"
console.log(myDog.sleep()); // "Buddy is sleeping"

// Example 6: Object.create() with properties
const personPrototype = {
    greet: function() {
        return `Hello, I'm ${this.name}`;
    },
    getAge: function() {
        return this.age;
    }
};

const john = Object.create(personPrototype, {
    name: {
        value: "John",
        writable: true,
        enumerable: true,
        configurable: true
    },
    age: {
        value: 30,
        writable: true,
        enumerable: true,
        configurable: true
    }
});

console.log(john.greet()); // "Hello, I'm John"
console.log(john.getAge()); // 30

// Example 7: Multiple inheritance levels with Object.create()
const livingThing = {
    isAlive: true,
    breathe: function() {
        return `${this.name} is breathing`;
    }
};

const animal = Object.create(livingThing);
animal.eat = function() {
    return `${this.name} is eating`;
};

const mammal = Object.create(animal);
mammal.giveBirth = function() {
    return `${this.name} is giving birth`;
};

const dog = Object.create(mammal);
dog.bark = function() {
    return `${this.name} is barking`;
};

const myDog = Object.create(dog);
myDog.name = "Buddy";

console.log(myDog.bark()); // "Buddy is barking"
console.log(myDog.giveBirth()); // "Buddy is giving birth"
console.log(myDog.eat()); // "Buddy is eating"
console.log(myDog.breathe()); // "Buddy is breathing"
console.log(myDog.isAlive); // true
```

## **4.2 Constructor Functions and Inheritance**

### **Classical Inheritance Pattern**

```javascript
// Example 8: Classical inheritance with constructor functions
function Vehicle(make, model, year) {
    this.make = make;
    this.model = model;
    this.year = year;
}

Vehicle.prototype.start = function() {
    return `${this.year} ${this.make} ${this.model} is starting`;
};

Vehicle.prototype.stop = function() {
    return `${this.year} ${this.make} ${this.model} is stopping`;
};

function Car(make, model, year, doors) {
    Vehicle.call(this, make, model, year); // Call parent constructor
    this.doors = doors;
}

// Set up inheritance
Car.prototype = Object.create(Vehicle.prototype);
Car.prototype.constructor = Car;

Car.prototype.honk = function() {
    return `${this.make} ${this.model} is honking`;
};

const myCar = new Car("Toyota", "Camry", 2023, 4);
console.log(myCar.start()); // "2023 Toyota Camry is starting"
console.log(myCar.honk()); // "Toyota Camry is honking"
console.log(myCar.doors); // 4

// Example 9: Multiple inheritance simulation
function Flyable() {
    this.canFly = true;
}

Flyable.prototype.fly = function() {
    return `${this.name} is flying`;
};

function Swimmable() {
    this.canSwim = true;
}

Swimmable.prototype.swim = function() {
    return `${this.name} is swimming`;
};

function Duck(name) {
    this.name = name;
    Flyable.call(this);
    Swimmable.call(this);
}

// Mix in methods from multiple prototypes
Object.assign(Duck.prototype, Flyable.prototype, Swimmable.prototype);

const donald = new Duck("Donald");
console.log(donald.fly()); // "Donald is flying"
console.log(donald.swim()); // "Donald is swimming"
console.log(donald.canFly); // true
console.log(donald.canSwim); // true
```

### **ES6 Classes and Inheritance**

```javascript
// Example 10: ES6 class syntax
class Animal {
    constructor(name, species) {
        this.name = name;
        this.species = species;
    }
    
    eat() {
        return `${this.name} is eating`;
    }
    
    sleep() {
        return `${this.name} is sleeping`;
    }
    
    // Static method
    static getKingdom() {
        return "Animalia";
    }
}

const cat = new Animal("Fluffy", "Cat");
console.log(cat.eat()); // "Fluffy is eating"
console.log(Animal.getKingdom()); // "Animalia"

// Example 11: ES6 class inheritance
class Dog extends Animal {
    constructor(name, breed) {
        super(name, "Dog"); // Call parent constructor
        this.breed = breed;
    }
    
    bark() {
        return `${this.name} is barking`;
    }
    
    // Override parent method
    eat() {
        return `${this.name} the ${this.breed} is eating dog food`;
    }
    
    // Call parent method
    sleep() {
        return super.sleep() + " in the dog bed";
    }
}

const buddy = new Dog("Buddy", "Golden Retriever");
console.log(buddy.bark()); // "Buddy is barking"
console.log(buddy.eat()); // "Buddy the Golden Retriever is eating dog food"
console.log(buddy.sleep()); // "Buddy is sleeping in the dog bed"
console.log(buddy.species); // "Dog"

// Example 12: Abstract classes and methods
class Shape {
    constructor(color) {
        if (this.constructor === Shape) {
            throw new Error("Shape is an abstract class");
        }
        this.color = color;
    }
    
    getArea() {
        throw new Error("getArea() must be implemented by subclass");
    }
    
    getPerimeter() {
        throw new Error("getPerimeter() must be implemented by subclass");
    }
}

class Circle extends Shape {
    constructor(color, radius) {
        super(color);
        this.radius = radius;
    }
    
    getArea() {
        return Math.PI * this.radius * this.radius;
    }
    
    getPerimeter() {
        return 2 * Math.PI * this.radius;
    }
}

const redCircle = new Circle("red", 5);
console.log(redCircle.getArea()); // 78.54
console.log(redCircle.getPerimeter()); // 31.42
```

### **Advanced Inheritance Patterns**

```javascript
// Example 13: Mixins pattern
const CanFly = {
    fly() {
        return `${this.name} is flying`;
    },
    land() {
        return `${this.name} is landing`;
    }
};

const CanSwim = {
    swim() {
        return `${this.name} is swimming`;
    },
    dive() {
        return `${this.name} is diving`;
    }
};

const CanWalk = {
    walk() {
        return `${this.name} is walking`;
    },
    run() {
        return `${this.name} is running`;
    }
};

// Mixin function
function mixin(target, ...sources) {
    sources.forEach(source => {
        Object.getOwnPropertyNames(source).forEach(name => {
            if (name !== 'constructor') {
                target.prototype[name] = source[name];
            }
        });
    });
    return target;
}

function Duck(name) {
    this.name = name;
}

mixin(Duck, CanFly, CanSwim, CanWalk);

const donald = new Duck("Donald");
console.log(donald.fly()); // "Donald is flying"
console.log(donald.swim()); // "Donald is swimming"
console.log(donald.walk()); // "Donald is walking"

// Example 14: Composition over inheritance
class Engine {
    constructor(type) {
        this.type = type;
        this.isRunning = false;
    }
    
    start() {
        this.isRunning = true;
        return `Engine started`;
    }
    
    stop() {
        this.isRunning = false;
        return `Engine stopped`;
    }
}

class Wheels {
    constructor(count) {
        this.count = count;
    }
    
    rotate() {
        return `${this.count} wheels are rotating`;
    }
}

class Car {
    constructor(make, model, engineType, wheelCount) {
        this.make = make;
        this.model = model;
        this.engine = new Engine(engineType);
        this.wheels = new Wheels(wheelCount);
    }
    
    start() {
        return `${this.make} ${this.model}: ${this.engine.start()}`;
    }
    
    drive() {
        if (this.engine.isRunning) {
            return `${this.make} ${this.model}: ${this.wheels.rotate()}`;
        }
        return `${this.make} ${this.model}: Start the engine first`;
    }
}

const myCar = new Car("Toyota", "Camry", "V6", 4);
console.log(myCar.start()); // "Toyota Camry: Engine started"
console.log(myCar.drive()); // "Toyota Camry: 4 wheels are rotating"
```

## **4.3 Prototype Methods and Properties**

### **Built-in Prototype Methods**

```javascript
// Example 15: Object.prototype methods
const person = {
    name: "John",
    age: 30,
    city: "New York"
};

// hasOwnProperty() - checks if property exists on object itself
console.log(person.hasOwnProperty('name')); // true
console.log(person.hasOwnProperty('toString')); // false (inherited)

// propertyIsEnumerable() - checks if property is enumerable
console.log(person.propertyIsEnumerable('name')); // true
console.log(person.propertyIsEnumerable('toString')); // false

// isPrototypeOf() - checks if object is in prototype chain
console.log(Object.prototype.isPrototypeOf(person)); // true
console.log(Array.prototype.isPrototypeOf(person)); // false

// Example 16: Array.prototype methods
const numbers = [1, 2, 3, 4, 5];

// Array methods are inherited from Array.prototype
console.log(numbers.map(x => x * 2)); // [2, 4, 6, 8, 10]
console.log(numbers.filter(x => x > 3)); // [4, 5]
console.log(numbers.reduce((acc, x) => acc + x, 0)); // 15

// Example 17: String.prototype methods
const text = "Hello World";

console.log(text.toUpperCase()); // "HELLO WORLD"
console.log(text.toLowerCase()); // "hello world"
console.log(text.split(' ')); // ["Hello", "World"]
console.log(text.includes('World')); // true
console.log(text.startsWith('Hello')); // true
console.log(text.endsWith('World')); // true
```

### **Adding Methods to Built-in Prototypes**

```javascript
// Example 18: Adding methods to built-in prototypes (use with caution!)
Array.prototype.last = function() {
    return this[this.length - 1];
};

Array.prototype.first = function() {
    return this[0];
};

Array.prototype.isEmpty = function() {
    return this.length === 0;
};

const numbers = [1, 2, 3, 4, 5];
console.log(numbers.last()); // 5
console.log(numbers.first()); // 1
console.log(numbers.isEmpty()); // false

// Example 19: Adding methods to String prototype
String.prototype.capitalize = function() {
    return this.charAt(0).toUpperCase() + this.slice(1).toLowerCase();
};

String.prototype.reverse = function() {
    return this.split('').reverse().join('');
};

const name = "john doe";
console.log(name.capitalize()); // "John doe"
console.log(name.reverse()); // "eod nhoj"

// Example 20: Safe way to add prototype methods
if (!Array.prototype.last) {
    Array.prototype.last = function() {
        return this[this.length - 1];
    };
}

if (!String.prototype.capitalize) {
    String.prototype.capitalize = function() {
        return this.charAt(0).toUpperCase() + this.slice(1).toLowerCase();
    };
}
```

### **Prototype Chain Traversal**

```javascript
// Example 21: Traversing the prototype chain
function Person(name) {
    this.name = name;
}

Person.prototype.greet = function() {
    return `Hello, I'm ${this.name}`;
};

const john = new Person("John");

// Get all properties in prototype chain
function getAllProperties(obj) {
    const properties = [];
    let current = obj;
    
    while (current) {
        properties.push(...Object.getOwnPropertyNames(current));
        current = Object.getPrototypeOf(current);
    }
    
    return [...new Set(properties)]; // Remove duplicates
}

console.log(getAllProperties(john));
// ["name", "constructor", "greet", "hasOwnProperty", "toString", ...]

// Example 22: Checking if property is inherited
function isInherited(obj, prop) {
    return obj.hasOwnProperty(prop) === false && prop in obj;
}

console.log(isInherited(john, 'name')); // false (own property)
console.log(isInherited(john, 'greet')); // true (inherited)
console.log(isInherited(john, 'toString')); // true (inherited)

// Example 23: Getting all inherited properties
function getInheritedProperties(obj) {
    const inherited = [];
    let current = Object.getPrototypeOf(obj);
    
    while (current) {
        inherited.push(...Object.getOwnPropertyNames(current));
        current = Object.getPrototypeOf(current);
    }
    
    return [...new Set(inherited)];
}

console.log(getInheritedProperties(john));
// ["constructor", "greet", "hasOwnProperty", "toString", ...]
```

## **4.4 Modern Inheritance Patterns**

### **Object.setPrototypeOf() and Object.getPrototypeOf()**

```javascript
// Example 24: Using Object.setPrototypeOf()
const animal = {
    name: "Animal",
    eat: function() {
        return `${this.name} is eating`;
    }
};

const dog = {
    name: "Dog",
    bark: function() {
        return `${this.name} is barking`;
    }
};

// Set dog's prototype to animal
Object.setPrototypeOf(dog, animal);

const myDog = Object.create(dog);
myDog.name = "Buddy";

console.log(myDog.bark()); // "Buddy is barking"
console.log(myDog.eat()); // "Buddy is eating" (inherited from animal)

// Example 25: Using Object.getPrototypeOf()
console.log(Object.getPrototypeOf(myDog) === dog); // true
console.log(Object.getPrototypeOf(dog) === animal); // true
console.log(Object.getPrototypeOf(animal) === Object.prototype); // true

// Example 26: Prototype chain inspection
function inspectPrototypeChain(obj) {
    const chain = [];
    let current = obj;
    
    while (current) {
        chain.push({
            object: current,
            constructor: current.constructor.name,
            properties: Object.getOwnPropertyNames(current)
        });
        current = Object.getPrototypeOf(current);
    }
    
    return chain;
}

const chain = inspectPrototypeChain(myDog);
console.log(chain);
// [
//   { object: { name: "Buddy" }, constructor: "Object", properties: ["name"] },
//   { object: { name: "Dog", bark: [Function] }, constructor: "Object", properties: ["name", "bark"] },
//   { object: { name: "Animal", eat: [Function] }, constructor: "Object", properties: ["name", "eat"] },
//   { object: Object.prototype, constructor: "Object", properties: [...] }
// ]
```

### **Symbols and Prototypes**

```javascript
// Example 27: Using Symbols for private-like properties
const _name = Symbol('name');
const _age = Symbol('age');

class Person {
    constructor(name, age) {
        this[_name] = name;
        this[_age] = age;
    }
    
    getName() {
        return this[_name];
    }
    
    getAge() {
        return this[_age];
    }
    
    setName(name) {
        this[_name] = name;
    }
}

const person = new Person("John", 30);
console.log(person.getName()); // "John"
console.log(person.getAge()); // 30
console.log(person[_name]); // "John" (still accessible, but not enumerable)
console.log(Object.keys(person)); // [] (symbols are not enumerable)

// Example 28: Well-known symbols
class MyArray extends Array {
    // Override Symbol.iterator
    [Symbol.iterator]() {
        let index = 0;
        const items = this;
        return {
            next() {
                if (index < items.length) {
                    return { value: items[index++], done: false };
                }
                return { done: true };
            }
        };
    }
    
    // Override Symbol.toStringTag
    get [Symbol.toStringTag]() {
        return 'MyArray';
    }
}

const myArray = new MyArray(1, 2, 3);
console.log(Object.prototype.toString.call(myArray)); // "[object MyArray]"

for (const item of myArray) {
    console.log(item); // 1, 2, 3
}
```

## **Follow-up Questions for Topic 4:**

### **Question 1:** "What's the difference between `__proto__` and `prototype`?"

**Answer:** 
- **`__proto__`**: A property that points to the prototype of an object instance. It's the actual prototype chain link.
- **`prototype`**: A property that exists only on constructor functions. It's the object that will be used as the prototype for instances created with that constructor.

**Example:**
```javascript
function Person() {}
const john = new Person();
console.log(john.__proto__ === Person.prototype); // true
console.log(Person.prototype.constructor === Person); // true
```

### **Question 2:** "How does inheritance work in JavaScript?"

**Answer:** 
JavaScript uses **prototypal inheritance**. Objects inherit properties and methods from their prototype through the prototype chain. When a property is accessed, JavaScript looks up the chain until it finds the property or reaches `null`.

### **Question 3:** "What's the difference between classical inheritance and prototypal inheritance?"

**Answer:** 
- **Classical inheritance**: Classes are blueprints, and instances are created from classes. Inheritance is based on classes.
- **Prototypal inheritance**: Objects inherit directly from other objects. There are no classes, just objects and their prototypes.

### **Question 4:** "When would you use `Object.create()` vs constructor functions vs ES6 classes?"

**Answer:** 
- **`Object.create()`**: For simple object inheritance, functional programming style, or when you need fine control over the prototype chain.
- **Constructor functions**: For traditional OOP patterns, when you need to support older browsers, or for complex inheritance hierarchies.
- **ES6 classes**: For modern JavaScript, cleaner syntax, better tooling support, and when you want to use features like `super`, `static`, and `extends`.

---

This completes **Topic 4: Prototypes and Inheritance**. The explanations cover all aspects of JavaScript's inheritance system, from basic prototypes to advanced patterns, with practical examples and modern approaches.

Would you like me to continue with **Topic 5: Asynchronous JavaScript** next?


```javascript
// Example 1: Basic prototype chain
const person = {
    name: "John",
    age: 30
};

console.log(person.toString()); // "[object Object]" - inherited from Object.prototype
console.log(person.hasOwnProperty('name')); // true - inherited from Object.prototype

// Example 2: Understanding __proto__ vs prototype
function Person(name, age) {
    this.name = name;
    this.age = age;
}

const john = new Person("John", 30);

console.log(john.__proto__ === Person.prototype); // true
console.log(Person.prototype.constructor === Person); // true
console.log(john.__proto__.__proto__ === Object.prototype); // true
console.log(Object.prototype.__proto__); // null (end of prototype chain)

// Example 3: Adding methods to prototype
Person.prototype.greet = function() {
    return `Hello, I'm ${this.name}`;
};

Person.prototype.getAge = function() {
    return this.age;
};

const jane = new Person("Jane", 25);
console.log(jane.greet()); // "Hello, I'm Jane"
console.log(jane.getAge()); // 25

// Example 4: Prototype chain visualization
function Animal(name) {
    this.name = name;
}

Animal.prototype.eat = function() {
    return `${this.name} is eating`;
};

function Dog(name, breed) {
    Animal.call(this, name); // Call parent constructor
    this.breed = breed;
}

// Set up inheritance
Dog.prototype = Object.create(Animal.prototype);
Dog.prototype.constructor = Dog;

Dog.prototype.bark = function() {
    return `${this.name} is barking`;
};

const myDog = new Dog("Buddy", "Golden Retriever");
console.log(myDog.bark()); // "Buddy is barking"
console.log(myDog.eat()); // "Buddy is eating" (inherited from Animal)
console.log(myDog.name); // "Buddy"
console.log(myDog.breed); // "Golden Retriever"
```

```javascript
// Example 5: Using Object.create() for inheritance
const animal = {
    name: "Animal",
    eat: function() {
        return `${this.name} is eating`;
    },
    sleep: function() {
        return `${this.name} is sleeping`;
    }
};

const dog = Object.create(animal);
dog.name = "Dog";
dog.bark = function() {
    return `${this.name} is barking`;
};

const myDog = Object.create(dog);
myDog.name = "Buddy";

console.log(myDog.bark()); // "Buddy is barking"
console.log(myDog.eat()); // "Buddy is eating"
console.log(myDog.sleep()); // "Buddy is sleeping"

// Example 6: Object.create() with properties
const personPrototype = {
    greet: function() {
        return `Hello, I'm ${this.name}`;
    },
    getAge: function() {
        return this.age;
    }
};

const john = Object.create(personPrototype, {
    name: {
        value: "John",
        writable: true,
        enumerable: true,
        configurable: true
    },
    age: {
        value: 30,
        writable: true,
        enumerable: true,
        configurable: true
    }
});

console.log(john.greet()); // "Hello, I'm John"
console.log(john.getAge()); // 30

// Example 7: Multiple inheritance levels with Object.create()
const livingThing = {
    isAlive: true,
    breathe: function() {
        return `${this.name} is breathing`;
    }
};

const animal = Object.create(livingThing);
animal.eat = function() {
    return `${this.name} is eating`;
};

const mammal = Object.create(animal);
mammal.giveBirth = function() {
    return `${this.name} is giving birth`;
};

const dog = Object.create(mammal);
dog.bark = function() {
    return `${this.name} is barking`;
};

const myDog = Object.create(dog);
myDog.name = "Buddy";

console.log(myDog.bark()); // "Buddy is barking"
console.log(myDog.giveBirth()); // "Buddy is giving birth"
console.log(myDog.eat()); // "Buddy is eating"
console.log(myDog.breathe()); // "Buddy is breathing"
console.log(myDog.isAlive); // true
```

```javascript
// Example 8: Classical inheritance with constructor functions
function Vehicle(make, model, year) {
    this.make = make;
    this.model = model;
    this.year = year;
}

Vehicle.prototype.start = function() {
    return `${this.year} ${this.make} ${this.model} is starting`;
};

Vehicle.prototype.stop = function() {
    return `${this.year} ${this.make} ${this.model} is stopping`;
};

function Car(make, model, year, doors) {
    Vehicle.call(this, make, model, year); // Call parent constructor
    this.doors = doors;
}

// Set up inheritance
Car.prototype = Object.create(Vehicle.prototype);
Car.prototype.constructor = Car;

Car.prototype.honk = function() {
    return `${this.make} ${this.model} is honking`;
};

const myCar = new Car("Toyota", "Camry", 2023, 4);
console.log(myCar.start()); // "2023 Toyota Camry is starting"
console.log(myCar.honk()); // "Toyota Camry is honking"
console.log(myCar.doors); // 4

// Example 9: Multiple inheritance simulation
function Flyable() {
    this.canFly = true;
}

Flyable.prototype.fly = function() {
    return `${this.name} is flying`;
};

function Swimmable() {
    this.canSwim = true;
}

Swimmable.prototype.swim = function() {
    return `${this.name} is swimming`;
};

function Duck(name) {
    this.name = name;
    Flyable.call(this);
    Swimmable.call(this);
}

// Mix in methods from multiple prototypes
Object.assign(Duck.prototype, Flyable.prototype, Swimmable.prototype);

const donald = new Duck("Donald");
console.log(donald.fly()); // "Donald is flying"
console.log(donald.swim()); // "Donald is swimming"
console.log(donald.canFly); // true
console.log(donald.canSwim); // true
```

```javascript
// Example 10: ES6 class syntax
class Animal {
    constructor(name, species) {
        this.name = name;
        this.species = species;
    }
    
    eat() {
        return `${this.name} is eating`;
    }
    
    sleep() {
        return `${this.name} is sleeping`;
    }
    
    // Static method
    static getKingdom() {
        return "Animalia";
    }
}

const cat = new Animal("Fluffy", "Cat");
console.log(cat.eat()); // "Fluffy is eating"
console.log(Animal.getKingdom()); // "Animalia"

// Example 11: ES6 class inheritance
class Dog extends Animal {
    constructor(name, breed) {
        super(name, "Dog"); // Call parent constructor
        this.breed = breed;
    }
    
    bark() {
        return `${this.name} is barking`;
    }
    
    // Override parent method
    eat() {
        return `${this.name} the ${this.breed} is eating dog food`;
    }
    
    // Call parent method
    sleep() {
        return super.sleep() + " in the dog bed";
    }
}

const buddy = new Dog("Buddy", "Golden Retriever");
console.log(buddy.bark()); // "Buddy is barking"
console.log(buddy.eat()); // "Buddy the Golden Retriever is eating dog food"
console.log(buddy.sleep()); // "Buddy is sleeping in the dog bed"
console.log(buddy.species); // "Dog"

// Example 12: Abstract classes and methods
class Shape {
    constructor(color) {
        if (this.constructor === Shape) {
            throw new Error("Shape is an abstract class");
        }
        this.color = color;
    }
    
    getArea() {
        throw new Error("getArea() must be implemented by subclass");
    }
    
    getPerimeter() {
        throw new Error("getPerimeter() must be implemented by subclass");
    }
}

class Circle extends Shape {
    constructor(color, radius) {
        super(color);
        this.radius = radius;
    }
    
    getArea() {
        return Math.PI * this.radius * this.radius;
    }
    
    getPerimeter() {
        return 2 * Math.PI * this.radius;
    }
}

const redCircle = new Circle("red", 5);
console.log(redCircle.getArea()); // 78.54
console.log(redCircle.getPerimeter()); // 31.42
```

```javascript
// Example 13: Mixins pattern
const CanFly = {
    fly() {
        return `${this.name} is flying`;
    },
    land() {
        return `${this.name} is landing`;
    }
};

const CanSwim = {
    swim() {
        return `${this.name} is swimming`;
    },
    dive() {
        return `${this.name} is diving`;
    }
};

const CanWalk = {
    walk() {
        return `${this.name} is walking`;
    },
    run() {
        return `${this.name} is running`;
    }
};

// Mixin function
function mixin(target, ...sources) {
    sources.forEach(source => {
        Object.getOwnPropertyNames(source).forEach(name => {
            if (name !== 'constructor') {
                target.prototype[name] = source[name];
            }
        });
    });
    return target;
}

function Duck(name) {
    this.name = name;
}

mixin(Duck, CanFly, CanSwim, CanWalk);

const donald = new Duck("Donald");
console.log(donald.fly()); // "Donald is flying"
console.log(donald.swim()); // "Donald is swimming"
console.log(donald.walk()); // "Donald is walking"

// Example 14: Composition over inheritance
class Engine {
    constructor(type) {
        this.type = type;
        this.isRunning = false;
    }
    
    start() {
        this.isRunning = true;
        return `Engine started`;
    }
    
    stop() {
        this.isRunning = false;
        return `Engine stopped`;
    }
}

class Wheels {
    constructor(count) {
        this.count = count;
    }
    
    rotate() {
        return `${this.count} wheels are rotating`;
    }
}

class Car {
    constructor(make, model, engineType, wheelCount) {
        this.make = make;
        this.model = model;
        this.engine = new Engine(engineType);
        this.wheels = new Wheels(wheelCount);
    }
    
    start() {
        return `${this.make} ${this.model}: ${this.engine.start()}`;
    }
    
    drive() {
        if (this.engine.isRunning) {
            return `${this.make} ${this.model}: ${this.wheels.rotate()}`;
        }
        return `${this.make} ${this.model}: Start the engine first`;
    }
}

const myCar = new Car("Toyota", "Camry", "V6", 4);
console.log(myCar.start()); // "Toyota Camry: Engine started"
console.log(myCar.drive()); // "Toyota Camry: 4 wheels are rotating"
```

```javascript
// Example 15: Object.prototype methods
const person = {
    name: "John",
    age: 30,
    city: "New York"
};

// hasOwnProperty() - checks if property exists on object itself
console.log(person.hasOwnProperty('name')); // true
console.log(person.hasOwnProperty('toString')); // false (inherited)

// propertyIsEnumerable() - checks if property is enumerable
console.log(person.propertyIsEnumerable('name')); // true
console.log(person.propertyIsEnumerable('toString')); // false

// isPrototypeOf() - checks if object is in prototype chain
console.log(Object.prototype.isPrototypeOf(person)); // true
console.log(Array.prototype.isPrototypeOf(person)); // false

// Example 16: Array.prototype methods
const numbers = [1, 2, 3, 4, 5];

// Array methods are inherited from Array.prototype
console.log(numbers.map(x => x * 2)); // [2, 4, 6, 8, 10]
console.log(numbers.filter(x => x > 3)); // [4, 5]
console.log(numbers.reduce((acc, x) => acc + x, 0)); // 15

// Example 17: String.prototype methods
const text = "Hello World";

console.log(text.toUpperCase()); // "HELLO WORLD"
console.log(text.toLowerCase()); // "hello world"
console.log(text.split(' ')); // ["Hello", "World"]
console.log(text.includes('World')); // true
console.log(text.startsWith('Hello')); // true
console.log(text.endsWith('World')); // true
```

```javascript
// Example 18: Adding methods to built-in prototypes (use with caution!)
Array.prototype.last = function() {
    return this[this.length - 1];
};

Array.prototype.first = function() {
    return this[0];
};

Array.prototype.isEmpty = function() {
    return this.length === 0;
};

const numbers = [1, 2, 3, 4, 5];
console.log(numbers.last()); // 5
console.log(numbers.first()); // 1
console.log(numbers.isEmpty()); // false

// Example 19: Adding methods to String prototype
String.prototype.capitalize = function() {
    return this.charAt(0).toUpperCase() + this.slice(1).toLowerCase();
};

String.prototype.reverse = function() {
    return this.split('').reverse().join('');
};

const name = "john doe";
console.log(name.capitalize()); // "John doe"
console.log(name.reverse()); // "eod nhoj"

// Example 20: Safe way to add prototype methods
if (!Array.prototype.last) {
    Array.prototype.last = function() {
        return this[this.length - 1];
    };
}

if (!String.prototype.capitalize) {
    String.prototype.capitalize = function() {
        return this.charAt(0).toUpperCase() + this.slice(1).toLowerCase();
    };
}
```

```javascript
// Example 21: Traversing the prototype chain
function Person(name) {
    this.name = name;
}

Person.prototype.greet = function() {
    return `Hello, I'm ${this.name}`;
};

const john = new Person("John");

// Get all properties in prototype chain
function getAllProperties(obj) {
    const properties = [];
    let current = obj;
    
    while (current) {
        properties.push(...Object.getOwnPropertyNames(current));
        current = Object.getPrototypeOf(current);
    }
    
    return [...new Set(properties)]; // Remove duplicates
}

console.log(getAllProperties(john));
// ["name", "constructor", "greet", "hasOwnProperty", "toString", ...]

// Example 22: Checking if property is inherited
function isInherited(obj, prop) {
    return obj.hasOwnProperty(prop) === false && prop in obj;
}

console.log(isInherited(john, 'name')); // false (own property)
console.log(isInherited(john, 'greet')); // true (inherited)
console.log(isInherited(john, 'toString')); // true (inherited)

// Example 23: Getting all inherited properties
function getInheritedProperties(obj) {
    const inherited = [];
    let current = Object.getPrototypeOf(obj);
    
    while (current) {
        inherited.push(...Object.getOwnPropertyNames(current));
        current = Object.getPrototypeOf(current);
    }
    
    return [...new Set(inherited)];
}

console.log(getInheritedProperties(john));
// ["constructor", "greet", "hasOwnProperty", "toString", ...]
```

```javascript
// Example 24: Using Object.setPrototypeOf()
const animal = {
    name: "Animal",
    eat: function() {
        return `${this.name} is eating`;
    }
};

const dog = {
    name: "Dog",
    bark: function() {
        return `${this.name} is barking`;
    }
};

// Set dog's prototype to animal
Object.setPrototypeOf(dog, animal);

const myDog = Object.create(dog);
myDog.name = "Buddy";

console.log(myDog.bark()); // "Buddy is barking"
console.log(myDog.eat()); // "Buddy is eating" (inherited from animal)

// Example 25: Using Object.getPrototypeOf()
console.log(Object.getPrototypeOf(myDog) === dog); // true
console.log(Object.getPrototypeOf(dog) === animal); // true
console.log(Object.getPrototypeOf(animal) === Object.prototype); // true

// Example 26: Prototype chain inspection
function inspectPrototypeChain(obj) {
    const chain = [];
    let current = obj;
    
    while (current) {
        chain.push({
            object: current,
            constructor: current.constructor.name,
            properties: Object.getOwnPropertyNames(current)
        });
        current = Object.getPrototypeOf(current);
    }
    
    return chain;
}

const chain = inspectPrototypeChain(myDog);
console.log(chain);
// [
//   { object: { name: "Buddy" }, constructor: "Object", properties: ["name"] },
//   { object: { name: "Dog", bark: [Function] }, constructor: "Object", properties: ["name", "bark"] },
//   { object: { name: "Animal", eat: [Function] }, constructor: "Object", properties: ["name", "eat"] },
//   { object: Object.prototype, constructor: "Object", properties: [...] }
// ]
```

```javascript
// Example 27: Using Symbols for private-like properties
const _name = Symbol('name');
const _age = Symbol('age');

class Person {
    constructor(name, age) {
        this[_name] = name;
        this[_age] = age;
    }
    
    getName() {
        return this[_name];
    }
    
    getAge() {
        return this[_age];
    }
    
    setName(name) {
        this[_name] = name;
    }
}

const person = new Person("John", 30);
console.log(person.getName()); // "John"
console.log(person.getAge()); // 30
console.log(person[_name]); // "John" (still accessible, but not enumerable)
console.log(Object.keys(person)); // [] (symbols are not enumerable)

// Example 28: Well-known symbols
class MyArray extends Array {
    // Override Symbol.iterator
    [Symbol.iterator]() {
        let index = 0;
        const items = this;
        return {
            next() {
                if (index < items.length) {
                    return { value: items[index++], done: false };
                }
                return { done: true };
            }
        };
    }
    
    // Override Symbol.toStringTag
    get [Symbol.toStringTag]() {
        return 'MyArray';
    }
}

const myArray = new MyArray(1, 2, 3);
console.log(Object.prototype.toString.call(myArray)); // "[object MyArray]"

for (const item of myArray) {
    console.log(item); // 1, 2, 3
}
```

```javascript
function Person() {}
const john = new Person();
console.log(john.__proto__ === Person.prototype); // true
console.log(Person.prototype.constructor === Person); // true
```

```javascript
// Example 1: Basic prototype chain
const person = {
    name: "John",
    age: 30
};

console.log(person.toString()); // "[object Object]" - inherited from Object.prototype
console.log(person.hasOwnProperty('name')); // true - inherited from Object.prototype

// Example 2: Understanding __proto__ vs prototype
function Person(name, age) {
    this.name = name;
    this.age = age;
}

const john = new Person("John", 30);

console.log(john.__proto__ === Person.prototype); // true
console.log(Person.prototype.constructor === Person); // true
console.log(john.__proto__.__proto__ === Object.prototype); // true
console.log(Object.prototype.__proto__); // null (end of prototype chain)

// Example 3: Adding methods to prototype
Person.prototype.greet = function() {
    return `Hello, I'm ${this.name}`;
};

Person.prototype.getAge = function() {
    return this.age;
};

const jane = new Person("Jane", 25);
console.log(jane.greet()); // "Hello, I'm Jane"
console.log(jane.getAge()); // 25

// Example 4: Prototype chain visualization
function Animal(name) {
    this.name = name;
}

Animal.prototype.eat = function() {
    return `${this.name} is eating`;
};

function Dog(name, breed) {
    Animal.call(this, name); // Call parent constructor
    this.breed = breed;
}

// Set up inheritance
Dog.prototype = Object.create(Animal.prototype);
Dog.prototype.constructor = Dog;

Dog.prototype.bark = function() {
    return `${this.name} is barking`;
};

const myDog = new Dog("Buddy", "Golden Retriever");
console.log(myDog.bark()); // "Buddy is barking"
console.log(myDog.eat()); // "Buddy is eating" (inherited from Animal)
console.log(myDog.name); // "Buddy"
console.log(myDog.breed); // "Golden Retriever"
```

```javascript
// Example 5: Using Object.create() for inheritance
const animal = {
    name: "Animal",
    eat: function() {
        return `${this.name} is eating`;
    },
    sleep: function() {
        return `${this.name} is sleeping`;
    }
};

const dog = Object.create(animal);
dog.name = "Dog";
dog.bark = function() {
    return `${this.name} is barking`;
};

const myDog = Object.create(dog);
myDog.name = "Buddy";

console.log(myDog.bark()); // "Buddy is barking"
console.log(myDog.eat()); // "Buddy is eating"
console.log(myDog.sleep()); // "Buddy is sleeping"

// Example 6: Object.create() with properties
const personPrototype = {
    greet: function() {
        return `Hello, I'm ${this.name}`;
    },
    getAge: function() {
        return this.age;
    }
};

const john = Object.create(personPrototype, {
    name: {
        value: "John",
        writable: true,
        enumerable: true,
        configurable: true
    },
    age: {
        value: 30,
        writable: true,
        enumerable: true,
        configurable: true
    }
});

console.log(john.greet()); // "Hello, I'm John"
console.log(john.getAge()); // 30

// Example 7: Multiple inheritance levels with Object.create()
const livingThing = {
    isAlive: true,
    breathe: function() {
        return `${this.name} is breathing`;
    }
};

const animal = Object.create(livingThing);
animal.eat = function() {
    return `${this.name} is eating`;
};

const mammal = Object.create(animal);
mammal.giveBirth = function() {
    return `${this.name} is giving birth`;
};

const dog = Object.create(mammal);
dog.bark = function() {
    return `${this.name} is barking`;
};

const myDog = Object.create(dog);
myDog.name = "Buddy";

console.log(myDog.bark()); // "Buddy is barking"
console.log(myDog.giveBirth()); // "Buddy is giving birth"
console.log(myDog.eat()); // "Buddy is eating"
console.log(myDog.breathe()); // "Buddy is breathing"
console.log(myDog.isAlive); // true
```

```javascript
// Example 8: Classical inheritance with constructor functions
function Vehicle(make, model, year) {
    this.make = make;
    this.model = model;
    this.year = year;
}

Vehicle.prototype.start = function() {
    return `${this.year} ${this.make} ${this.model} is starting`;
};

Vehicle.prototype.stop = function() {
    return `${this.year} ${this.make} ${this.model} is stopping`;
};

function Car(make, model, year, doors) {
    Vehicle.call(this, make, model, year); // Call parent constructor
    this.doors = doors;
}

// Set up inheritance
Car.prototype = Object.create(Vehicle.prototype);
Car.prototype.constructor = Car;

Car.prototype.honk = function() {
    return `${this.make} ${this.model} is honking`;
};

const myCar = new Car("Toyota", "Camry", 2023, 4);
console.log(myCar.start()); // "2023 Toyota Camry is starting"
console.log(myCar.honk()); // "Toyota Camry is honking"
console.log(myCar.doors); // 4

// Example 9: Multiple inheritance simulation
function Flyable() {
    this.canFly = true;
}

Flyable.prototype.fly = function() {
    return `${this.name} is flying`;
};

function Swimmable() {
    this.canSwim = true;
}

Swimmable.prototype.swim = function() {
    return `${this.name} is swimming`;
};

function Duck(name) {
    this.name = name;
    Flyable.call(this);
    Swimmable.call(this);
}

// Mix in methods from multiple prototypes
Object.assign(Duck.prototype, Flyable.prototype, Swimmable.prototype);

const donald = new Duck("Donald");
console.log(donald.fly()); // "Donald is flying"
console.log(donald.swim()); // "Donald is swimming"
console.log(donald.canFly); // true
console.log(donald.canSwim); // true
```

```javascript
// Example 10: ES6 class syntax
class Animal {
    constructor(name, species) {
        this.name = name;
        this.species = species;
    }
    
    eat() {
        return `${this.name} is eating`;
    }
    
    sleep() {
        return `${this.name} is sleeping`;
    }
    
    // Static method
    static getKingdom() {
        return "Animalia";
    }
}

const cat = new Animal("Fluffy", "Cat");
console.log(cat.eat()); // "Fluffy is eating"
console.log(Animal.getKingdom()); // "Animalia"

// Example 11: ES6 class inheritance
class Dog extends Animal {
    constructor(name, breed) {
        super(name, "Dog"); // Call parent constructor
        this.breed = breed;
    }
    
    bark() {
        return `${this.name} is barking`;
    }
    
    // Override parent method
    eat() {
        return `${this.name} the ${this.breed} is eating dog food`;
    }
    
    // Call parent method
    sleep() {
        return super.sleep() + " in the dog bed";
    }
}

const buddy = new Dog("Buddy", "Golden Retriever");
console.log(buddy.bark()); // "Buddy is barking"
console.log(buddy.eat()); // "Buddy the Golden Retriever is eating dog food"
console.log(buddy.sleep()); // "Buddy is sleeping in the dog bed"
console.log(buddy.species); // "Dog"

// Example 12: Abstract classes and methods
class Shape {
    constructor(color) {
        if (this.constructor === Shape) {
            throw new Error("Shape is an abstract class");
        }
        this.color = color;
    }
    
    getArea() {
        throw new Error("getArea() must be implemented by subclass");
    }
    
    getPerimeter() {
        throw new Error("getPerimeter() must be implemented by subclass");
    }
}

class Circle extends Shape {
    constructor(color, radius) {
        super(color);
        this.radius = radius;
    }
    
    getArea() {
        return Math.PI * this.radius * this.radius;
    }
    
    getPerimeter() {
        return 2 * Math.PI * this.radius;
    }
}

const redCircle = new Circle("red", 5);
console.log(redCircle.getArea()); // 78.54
console.log(redCircle.getPerimeter()); // 31.42
```

```javascript
// Example 13: Mixins pattern
const CanFly = {
    fly() {
        return `${this.name} is flying`;
    },
    land() {
        return `${this.name} is landing`;
    }
};

const CanSwim = {
    swim() {
        return `${this.name} is swimming`;
    },
    dive() {
        return `${this.name} is diving`;
    }
};

const CanWalk = {
    walk() {
        return `${this.name} is walking`;
    },
    run() {
        return `${this.name} is running`;
    }
};

// Mixin function
function mixin(target, ...sources) {
    sources.forEach(source => {
        Object.getOwnPropertyNames(source).forEach(name => {
            if (name !== 'constructor') {
                target.prototype[name] = source[name];
            }
        });
    });
    return target;
}

function Duck(name) {
    this.name = name;
}

mixin(Duck, CanFly, CanSwim, CanWalk);

const donald = new Duck("Donald");
console.log(donald.fly()); // "Donald is flying"
console.log(donald.swim()); // "Donald is swimming"
console.log(donald.walk()); // "Donald is walking"

// Example 14: Composition over inheritance
class Engine {
    constructor(type) {
        this.type = type;
        this.isRunning = false;
    }
    
    start() {
        this.isRunning = true;
        return `Engine started`;
    }
    
    stop() {
        this.isRunning = false;
        return `Engine stopped`;
    }
}

class Wheels {
    constructor(count) {
        this.count = count;
    }
    
    rotate() {
        return `${this.count} wheels are rotating`;
    }
}

class Car {
    constructor(make, model, engineType, wheelCount) {
        this.make = make;
        this.model = model;
        this.engine = new Engine(engineType);
        this.wheels = new Wheels(wheelCount);
    }
    
    start() {
        return `${this.make} ${this.model}: ${this.engine.start()}`;
    }
    
    drive() {
        if (this.engine.isRunning) {
            return `${this.make} ${this.model}: ${this.wheels.rotate()}`;
        }
        return `${this.make} ${this.model}: Start the engine first`;
    }
}

const myCar = new Car("Toyota", "Camry", "V6", 4);
console.log(myCar.start()); // "Toyota Camry: Engine started"
console.log(myCar.drive()); // "Toyota Camry: 4 wheels are rotating"
```

```javascript
// Example 15: Object.prototype methods
const person = {
    name: "John",
    age: 30,
    city: "New York"
};

// hasOwnProperty() - checks if property exists on object itself
console.log(person.hasOwnProperty('name')); // true
console.log(person.hasOwnProperty('toString')); // false (inherited)

// propertyIsEnumerable() - checks if property is enumerable
console.log(person.propertyIsEnumerable('name')); // true
console.log(person.propertyIsEnumerable('toString')); // false

// isPrototypeOf() - checks if object is in prototype chain
console.log(Object.prototype.isPrototypeOf(person)); // true
console.log(Array.prototype.isPrototypeOf(person)); // false

// Example 16: Array.prototype methods
const numbers = [1, 2, 3, 4, 5];

// Array methods are inherited from Array.prototype
console.log(numbers.map(x => x * 2)); // [2, 4, 6, 8, 10]
console.log(numbers.filter(x => x > 3)); // [4, 5]
console.log(numbers.reduce((acc, x) => acc + x, 0)); // 15

// Example 17: String.prototype methods
const text = "Hello World";

console.log(text.toUpperCase()); // "HELLO WORLD"
console.log(text.toLowerCase()); // "hello world"
console.log(text.split(' ')); // ["Hello", "World"]
console.log(text.includes('World')); // true
console.log(text.startsWith('Hello')); // true
console.log(text.endsWith('World')); // true
```

```javascript
// Example 18: Adding methods to built-in prototypes (use with caution!)
Array.prototype.last = function() {
    return this[this.length - 1];
};

Array.prototype.first = function() {
    return this[0];
};

Array.prototype.isEmpty = function() {
    return this.length === 0;
};

const numbers = [1, 2, 3, 4, 5];
console.log(numbers.last()); // 5
console.log(numbers.first()); // 1
console.log(numbers.isEmpty()); // false

// Example 19: Adding methods to String prototype
String.prototype.capitalize = function() {
    return this.charAt(0).toUpperCase() + this.slice(1).toLowerCase();
};

String.prototype.reverse = function() {
    return this.split('').reverse().join('');
};

const name = "john doe";
console.log(name.capitalize()); // "John doe"
console.log(name.reverse()); // "eod nhoj"

// Example 20: Safe way to add prototype methods
if (!Array.prototype.last) {
    Array.prototype.last = function() {
        return this[this.length - 1];
    };
}

if (!String.prototype.capitalize) {
    String.prototype.capitalize = function() {
        return this.charAt(0).toUpperCase() + this.slice(1).toLowerCase();
    };
}
```

```javascript
// Example 21: Traversing the prototype chain
function Person(name) {
    this.name = name;
}

Person.prototype.greet = function() {
    return `Hello, I'm ${this.name}`;
};

const john = new Person("John");

// Get all properties in prototype chain
function getAllProperties(obj) {
    const properties = [];
    let current = obj;
    
    while (current) {
        properties.push(...Object.getOwnPropertyNames(current));
        current = Object.getPrototypeOf(current);
    }
    
    return [...new Set(properties)]; // Remove duplicates
}

console.log(getAllProperties(john));
// ["name", "constructor", "greet", "hasOwnProperty", "toString", ...]

// Example 22: Checking if property is inherited
function isInherited(obj, prop) {
    return obj.hasOwnProperty(prop) === false && prop in obj;
}

console.log(isInherited(john, 'name')); // false (own property)
console.log(isInherited(john, 'greet')); // true (inherited)
console.log(isInherited(john, 'toString')); // true (inherited)

// Example 23: Getting all inherited properties
function getInheritedProperties(obj) {
    const inherited = [];
    let current = Object.getPrototypeOf(obj);
    
    while (current) {
        inherited.push(...Object.getOwnPropertyNames(current));
        current = Object.getPrototypeOf(current);
    }
    
    return [...new Set(inherited)];
}

console.log(getInheritedProperties(john));
// ["constructor", "greet", "hasOwnProperty", "toString", ...]
```

```javascript
// Example 24: Using Object.setPrototypeOf()
const animal = {
    name: "Animal",
    eat: function() {
        return `${this.name} is eating`;
    }
};

const dog = {
    name: "Dog",
    bark: function() {
        return `${this.name} is barking`;
    }
};

// Set dog's prototype to animal
Object.setPrototypeOf(dog, animal);

const myDog = Object.create(dog);
myDog.name = "Buddy";

console.log(myDog.bark()); // "Buddy is barking"
console.log(myDog.eat()); // "Buddy is eating" (inherited from animal)

// Example 25: Using Object.getPrototypeOf()
console.log(Object.getPrototypeOf(myDog) === dog); // true
console.log(Object.getPrototypeOf(dog) === animal); // true
console.log(Object.getPrototypeOf(animal) === Object.prototype); // true

// Example 26: Prototype chain inspection
function inspectPrototypeChain(obj) {
    const chain = [];
    let current = obj;
    
    while (current) {
        chain.push({
            object: current,
            constructor: current.constructor.name,
            properties: Object.getOwnPropertyNames(current)
        });
        current = Object.getPrototypeOf(current);
    }
    
    return chain;
}

const chain = inspectPrototypeChain(myDog);
console.log(chain);
// [
//   { object: { name: "Buddy" }, constructor: "Object", properties: ["name"] },
//   { object: { name: "Dog", bark: [Function] }, constructor: "Object", properties: ["name", "bark"] },
//   { object: { name: "Animal", eat: [Function] }, constructor: "Object", properties: ["name", "eat"] },
//   { object: Object.prototype, constructor: "Object", properties: [...] }
// ]
```

```javascript
// Example 27: Using Symbols for private-like properties
const _name = Symbol('name');
const _age = Symbol('age');

class Person {
    constructor(name, age) {
        this[_name] = name;
        this[_age] = age;
    }
    
    getName() {
        return this[_name];
    }
    
    getAge() {
        return this[_age];
    }
    
    setName(name) {
        this[_name] = name;
    }
}

const person = new Person("John", 30);
console.log(person.getName()); // "John"
console.log(person.getAge()); // 30
console.log(person[_name]); // "John" (still accessible, but not enumerable)
console.log(Object.keys(person)); // [] (symbols are not enumerable)

// Example 28: Well-known symbols
class MyArray extends Array {
    // Override Symbol.iterator
    [Symbol.iterator]() {
        let index = 0;
        const items = this;
        return {
            next() {
                if (index < items.length) {
                    return { value: items[index++], done: false };
                }
                return { done: true };
            }
        };
    }
    
    // Override Symbol.toStringTag
    get [Symbol.toStringTag]() {
        return 'MyArray';
    }
}

const myArray = new MyArray(1, 2, 3);
console.log(Object.prototype.toString.call(myArray)); // "[object MyArray]"

for (const item of myArray) {
    console.log(item); // 1, 2, 3
}
```

```javascript
function Person() {}
const john = new Person();
console.log(john.__proto__ === Person.prototype); // true
console.log(Person.prototype.constructor === Person); // true
```

# **TOPIC 5: ASYNCHRONOUS JAVASCRIPT**

## **5.1 Understanding Asynchronous Programming**

### **What is Asynchronous Programming?**
Asynchronous programming allows JavaScript to perform non-blocking operations. Instead of waiting for a task to complete, the program can continue executing other code while the task runs in the background.

### **Synchronous vs Asynchronous**

```javascript
// Example 1: Synchronous code (blocking)
console.log("Start");
console.log("Middle");
console.log("End");
// Output: Start, Middle, End (in order)

// Example 2: Asynchronous code (non-blocking)
console.log("Start");
setTimeout(() => console.log("Middle"), 0);
console.log("End");
// Output: Start, End, Middle (Middle comes last despite 0ms delay)

// Example 3: Why asynchronous is important
console.log("Start");

// Simulate a long-running synchronous operation
function longRunningSync() {
    const start = Date.now();
    while (Date.now() - start < 3000) {
        // Block for 3 seconds
    }
    console.log("Long operation completed");
}

longRunningSync(); // This blocks the entire thread
console.log("End"); // This won't execute until longRunningSync completes

// Example 4: Asynchronous version
console.log("Start");
setTimeout(() => {
    console.log("Long operation completed");
}, 3000);
console.log("End"); // This executes immediately
```

## **5.2 Callbacks - The Foundation**

### **Basic Callback Pattern**

```javascript
// Example 5: Basic callback function
function fetchData(callback) {
    setTimeout(() => {
        const data = { name: "John", age: 30 };
        callback(data);
    }, 1000);
}

function processData(data) {
    console.log("Processing:", data);
}

fetchData(processData); // "Processing: { name: 'John', age: 30 }" (after 1 second)

// Example 6: Inline callback
fetchData(function(data) {
    console.log("Inline processing:", data);
});

// Example 7: Arrow function callback
fetchData(data => {
    console.log("Arrow function processing:", data);
});

// Example 8: Callback with error handling
function fetchDataWithError(callback) {
    setTimeout(() => {
        const success = Math.random() > 0.5;
        if (success) {
            callback(null, { name: "John", age: 30 });
        } else {
            callback(new Error("Failed to fetch data"), null);
        }
    }, 1000);
}

fetchDataWithError((error, data) => {
    if (error) {
        console.error("Error:", error.message);
    } else {
        console.log("Data:", data);
    }
});
```

### **Callback Hell Problem**

```javascript
// Example 9: Callback hell - nested callbacks
function getUserData(userId, callback) {
    setTimeout(() => {
        callback(null, { id: userId, name: "John" });
    }, 1000);
}

function getUserPosts(userId, callback) {
    setTimeout(() => {
        callback(null, [{ id: 1, title: "Post 1" }, { id: 2, title: "Post 2" }]);
    }, 1000);
}

function getPostComments(postId, callback) {
    setTimeout(() => {
        callback(null, [{ id: 1, text: "Great post!" }]);
    }, 1000);
}

// Callback hell - deeply nested callbacks
getUserData(1, (err, user) => {
    if (err) {
        console.error("Error getting user:", err);
        return;
    }
    
    console.log("User:", user);
    
    getUserPosts(user.id, (err, posts) => {
        if (err) {
            console.error("Error getting posts:", err);
            return;
        }
        
        console.log("Posts:", posts);
        
        getPostComments(posts[0].id, (err, comments) => {
            if (err) {
                console.error("Error getting comments:", err);
                return;
            }
            
            console.log("Comments:", comments);
        });
    });
});

// Example 10: Flattening callback hell with named functions
function handleUserData(err, user) {
    if (err) {
        console.error("Error getting user:", err);
        return;
    }
    
    console.log("User:", user);
    getUserPosts(user.id, handleUserPosts);
}

function handleUserPosts(err, posts) {
    if (err) {
        console.error("Error getting posts:", err);
        return;
    }
    
    console.log("Posts:", posts);
    getPostComments(posts[0].id, handlePostComments);
}

function handlePostComments(err, comments) {
    if (err) {
        console.error("Error getting comments:", err);
        return;
    }
    
    console.log("Comments:", comments);
}

getUserData(1, handleUserData);
```

## **5.3 Promises - The Modern Solution**

### **Creating Promises**

```javascript
// Example 11: Creating a promise
function fetchData() {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            const success = Math.random() > 0.5;
            if (success) {
                resolve({ name: "John", age: 30 });
            } else {
                reject(new Error("Failed to fetch data"));
            }
        }, 1000);
    });
}

// Using the promise
fetchData()
    .then(data => {
        console.log("Success:", data);
    })
    .catch(error => {
        console.error("Error:", error.message);
    });

// Example 12: Promise states
const pendingPromise = new Promise((resolve, reject) => {
    // Promise is in pending state
    console.log("Promise is pending");
});

const fulfilledPromise = Promise.resolve("I'm fulfilled");
const rejectedPromise = Promise.reject(new Error("I'm rejected"));

console.log(fulfilledPromise); // Promise { "I'm fulfilled" }
console.log(rejectedPromise); // Promise { <rejected> Error: I'm rejected }

// Example 13: Promise with different data types
const stringPromise = Promise.resolve("Hello");
const numberPromise = Promise.resolve(42);
const objectPromise = Promise.resolve({ name: "John" });
const arrayPromise = Promise.resolve([1, 2, 3]);

stringPromise.then(value => console.log(value)); // "Hello"
numberPromise.then(value => console.log(value)); // 42
objectPromise.then(value => console.log(value)); // { name: "John" }
arrayPromise.then(value => console.log(value)); // [1, 2, 3]
```

### **Promise Chaining**

```javascript
// Example 14: Basic promise chaining
function fetchUser(id) {
    return new Promise((resolve) => {
        setTimeout(() => {
            resolve({ id, name: "John", email: "john@example.com" });
        }, 1000);
    });
}

function fetchUserPosts(userId) {
    return new Promise((resolve) => {
        setTimeout(() => {
            resolve([{ id: 1, title: "Post 1" }, { id: 2, title: "Post 2" }]);
        }, 1000);
    });
}

function fetchPostComments(postId) {
    return new Promise((resolve) => {
        setTimeout(() => {
            resolve([{ id: 1, text: "Great post!" }]);
        }, 1000);
    });
}

// Chaining promises
fetchUser(1)
    .then(user => {
        console.log("User:", user);
        return fetchUserPosts(user.id);
    })
    .then(posts => {
        console.log("Posts:", posts);
        return fetchPostComments(posts[0].id);
    })
    .then(comments => {
        console.log("Comments:", comments);
    })
    .catch(error => {
        console.error("Error:", error);
    });

// Example 15: Promise chaining with transformations
fetchUser(1)
    .then(user => {
        console.log("Original user:", user);
        return user.name.toUpperCase();
    })
    .then(upperName => {
        console.log("Upper case name:", upperName);
        return upperName.length;
    })
    .then(nameLength => {
        console.log("Name length:", nameLength);
        return nameLength * 2;
    })
    .then(doubledLength => {
        console.log("Doubled length:", doubledLength);
    });

// Example 16: Returning promises in then()
fetchUser(1)
    .then(user => {
        console.log("User:", user);
        return fetchUserPosts(user.id); // Return a promise
    })
    .then(posts => {
        console.log("Posts:", posts);
        // The next .then() receives the resolved value of fetchUserPosts
    });
```

### **Promise Methods**

```javascript
// Example 17: Promise.all() - wait for all promises to resolve
const promise1 = fetchUser(1);
const promise2 = fetchUser(2);
const promise3 = fetchUser(3);

Promise.all([promise1, promise2, promise3])
    .then(users => {
        console.log("All users:", users);
        // users is an array of resolved values in the same order
    })
    .catch(error => {
        console.error("One or more promises failed:", error);
        // If any promise rejects, the entire Promise.all rejects
    });

// Example 18: Promise.allSettled() - wait for all promises to settle
Promise.allSettled([promise1, promise2, promise3])
    .then(results => {
        console.log("All settled:", results);
        // results is an array of objects with status and value/reason
        results.forEach((result, index) => {
            if (result.status === 'fulfilled') {
                console.log(`Promise ${index + 1} fulfilled:`, result.value);
            } else {
                console.log(`Promise ${index + 1} rejected:`, result.reason);
            }
        });
    });

// Example 19: Promise.race() - first promise to settle wins
const fastPromise = new Promise(resolve => setTimeout(() => resolve("Fast"), 500));
const slowPromise = new Promise(resolve => setTimeout(() => resolve("Slow"), 2000));

Promise.race([fastPromise, slowPromise])
    .then(result => {
        console.log("Winner:", result); // "Fast"
    });

// Example 20: Promise.any() - first promise to fulfill wins
const rejectPromise = Promise.reject(new Error("Rejected"));
const fulfillPromise = Promise.resolve("Fulfilled");

Promise.any([rejectPromise, fulfillPromise])
    .then(result => {
        console.log("First fulfilled:", result); // "Fulfilled"
    })
    .catch(error => {
        console.error("All promises rejected:", error);
    });
```

## **5.4 Async/Await - The Modern Syntax**

### **Basic Async/Await**

```javascript
// Example 21: Basic async/await
async function fetchUserData() {
    try {
        const user = await fetchUser(1);
        console.log("User:", user);
        
        const posts = await fetchUserPosts(user.id);
        console.log("Posts:", posts);
        
        const comments = await fetchPostComments(posts[0].id);
        console.log("Comments:", comments);
        
        return { user, posts, comments };
    } catch (error) {
        console.error("Error:", error);
        throw error;
    }
}

// Using the async function
fetchUserData()
    .then(result => {
        console.log("Final result:", result);
    })
    .catch(error => {
        console.error("Final error:", error);
    });

// Example 22: Async/await with error handling
async function fetchDataWithRetry(maxRetries = 3) {
    for (let i = 0; i < maxRetries; i++) {
        try {
            const data = await fetchUser(1);
            return data;
        } catch (error) {
            console.log(`Attempt ${i + 1} failed:`, error.message);
            if (i === maxRetries - 1) {
                throw new Error(`Failed after ${maxRetries} attempts`);
            }
            // Wait before retrying
            await new Promise(resolve => setTimeout(resolve, 1000));
        }
    }
}

fetchDataWithRetry()
    .then(data => console.log("Success:", data))
    .catch(error => console.error("Failed:", error.message));
```

### **Parallel Execution with Async/Await**

```javascript
// Example 23: Sequential vs Parallel execution
async function sequentialExecution() {
    console.time("Sequential");
    
    const user1 = await fetchUser(1);
    const user2 = await fetchUser(2);
    const user3 = await fetchUser(3);
    
    console.log("Users:", [user1, user2, user3]);
    console.timeEnd("Sequential"); // ~3000ms
}

async function parallelExecution() {
    console.time("Parallel");
    
    const [user1, user2, user3] = await Promise.all([
        fetchUser(1),
        fetchUser(2),
        fetchUser(3)
    ]);
    
    console.log("Users:", [user1, user2, user3]);
    console.timeEnd("Parallel"); // ~1000ms
}

// Example 24: Mixed sequential and parallel execution
async function mixedExecution() {
    console.time("Mixed");
    
    // First, get user data
    const user = await fetchUser(1);
    console.log("User:", user);
    
    // Then, get user's posts and comments in parallel
    const [posts, comments] = await Promise.all([
        fetchUserPosts(user.id),
        fetchPostComments(1) // Assuming we know post ID
    ]);
    
    console.log("Posts:", posts);
    console.log("Comments:", comments);
    console.timeEnd("Mixed");
}

// Example 25: Async/await with Promise.allSettled()
async function fetchAllUsersSafely() {
    const promises = [1, 2, 3, 4, 5].map(id => fetchUser(id));
    
    const results = await Promise.allSettled(promises);
    
    const successful = results
        .filter(result => result.status === 'fulfilled')
        .map(result => result.value);
    
    const failed = results
        .filter(result => result.status === 'rejected')
        .map(result => result.reason);
    
    console.log("Successful:", successful);
    console.log("Failed:", failed);
    
    return { successful, failed };
}
```

### **Advanced Async/Await Patterns**

```javascript
// Example 26: Async generator functions
async function* fetchUsersInBatches(batchSize = 3) {
    const userIds = [1, 2, 3, 4, 5, 6, 7, 8, 9];
    
    for (let i = 0; i < userIds.length; i += batchSize) {
        const batch = userIds.slice(i, i + batchSize);
        const promises = batch.map(id => fetchUser(id));
        const users = await Promise.all(promises);
        yield users;
    }
}

// Using the async generator
async function processUsersInBatches() {
    for await (const batch of fetchUsersInBatches(3)) {
        console.log("Batch:", batch);
        // Process each batch
    }
}

// Example 27: Async/await with timeout
function withTimeout(promise, timeoutMs) {
    const timeoutPromise = new Promise((_, reject) => {
        setTimeout(() => reject(new Error('Operation timed out')), timeoutMs);
    });
    
    return Promise.race([promise, timeoutPromise]);
}

async function fetchUserWithTimeout() {
    try {
        const user = await withTimeout(fetchUser(1), 2000);
        console.log("User:", user);
    } catch (error) {
        if (error.message === 'Operation timed out') {
            console.error("Request timed out");
        } else {
            console.error("Other error:", error);
        }
    }
}

// Example 28: Async/await with cancellation
function createCancellablePromise(executor) {
    let cancelled = false;
    
    const promise = new Promise((resolve, reject) => {
        executor(
            value => !cancelled && resolve(value),
            reason => !cancelled && reject(reason)
        );
    });
    
    promise.cancel = () => {
        cancelled = true;
    };
    
    return promise;
}

async function fetchUserWithCancellation() {
    const cancellablePromise = createCancellablePromise((resolve, reject) => {
        setTimeout(() => {
            resolve({ id: 1, name: "John" });
        }, 2000);
    });
    
    // Cancel after 1 second
    setTimeout(() => {
        cancellablePromise.cancel();
        console.log("Request cancelled");
    }, 1000);
    
    try {
        const user = await cancellablePromise;
        console.log("User:", user);
    } catch (error) {
        console.error("Error:", error);
    }
}
```

## **5.5 Event Loop - The Heart of Asynchronous JavaScript**

### **Understanding the Event Loop**

```javascript
// Example 29: Event loop demonstration
console.log("1. Start");

setTimeout(() => {
    console.log("2. setTimeout 0ms");
}, 0);

setTimeout(() => {
    console.log("3. setTimeout 100ms");
}, 100);

Promise.resolve().then(() => {
    console.log("4. Promise resolved");
});

console.log("5. End");

// Output order:
// 1. Start
// 5. End
// 4. Promise resolved
// 2. setTimeout 0ms
// 3. setTimeout 100ms

// Example 30: Microtasks vs Macrotasks
console.log("Start");

// Macrotask
setTimeout(() => console.log("setTimeout"), 0);

// Microtask
Promise.resolve().then(() => console.log("Promise 1"));

// Microtask
Promise.resolve().then(() => console.log("Promise 2"));

// Macrotask
setImmediate(() => console.log("setImmediate"));

console.log("End");

// Output order:
// Start
// End
// Promise 1
// Promise 2
// setTimeout
// setImmediate

// Example 31: Event loop phases
function demonstrateEventLoop() {
    console.log("1. Synchronous code");
    
    // Timer phase
    setTimeout(() => console.log("2. Timer phase"), 0);
    
    // I/O phase
    setImmediate(() => console.log("3. I/O phase"));
    
    // Microtask queue
    Promise.resolve().then(() => {
        console.log("4. Microtask 1");
        
        // Another microtask
        Promise.resolve().then(() => console.log("5. Microtask 2"));
    });
    
    // Another timer
    setTimeout(() => console.log("6. Timer phase 2"), 0);
    
    console.log("7. Synchronous code end");
}

demonstrateEventLoop();
```

### **Common Asynchronous Patterns**

```javascript
// Example 32: Debouncing with async/await
function debounce(func, delay) {
    let timeoutId;
    return function(...args) {
        clearTimeout(timeoutId);
        timeoutId = setTimeout(() => func.apply(this, args), delay);
    };
}

const debouncedSearch = debounce(async (query) => {
    if (query.length < 3) return;
    
    try {
        const results = await fetch(`/api/search?q=${query}`);
        const data = await results.json();
        console.log("Search results:", data);
    } catch (error) {
        console.error("Search error:", error);
    }
}, 300);

// Example 33: Throttling with async/await
function throttle(func, limit) {
    let inThrottle;
    return function(...args) {
        if (!inThrottle) {
            func.apply(this, args);
            inThrottle = true;
            setTimeout(() => inThrottle = false, limit);
        }
    };
}

const throttledScroll = throttle(async () => {
    console.log("Scroll event processed");
    // Process scroll event
}, 100);

// Example 34: Retry mechanism with exponential backoff
async function retryWithBackoff(fn, maxRetries = 3, baseDelay = 1000) {
    for (let i = 0; i < maxRetries; i++) {
        try {
            return await fn();
        } catch (error) {
            if (i === maxRetries - 1) {
                throw error;
            }
            
            const delay = baseDelay * Math.pow(2, i);
            console.log(`Attempt ${i + 1} failed, retrying in ${delay}ms`);
            await new Promise(resolve => setTimeout(resolve, delay));
        }
    }
}

// Usage
async function fetchDataWithRetry() {
    return await retryWithBackoff(async () => {
        const response = await fetch('/api/data');
        if (!response.ok) {
            throw new Error(`HTTP ${response.status}`);
        }
        return response.json();
    });
}
```

## **Follow-up Questions for Topic 5:**

### **Question 1:** "What's the difference between callbacks, promises, and async/await?"

**Answer:** 
- **Callbacks**: Functions passed as arguments to other functions, called when an operation completes. Can lead to callback hell.
- **Promises**: Objects representing eventual completion/failure of an async operation. Provide better error handling and chaining.
- **Async/await**: Syntactic sugar over promises, making async code look synchronous. Easier to read and debug.

### **Question 2:** "Explain the event loop in JavaScript."

**Answer:** 
The event loop is JavaScript's mechanism for handling asynchronous operations. It has several phases:
1. **Call Stack**: Executes synchronous code
2. **Microtask Queue**: Processes promises and other microtasks
3. **Macrotask Queue**: Processes setTimeout, setInterval, and other macrotasks
4. **I/O Phase**: Handles I/O operations

### **Question 3:** "What's the difference between Promise.all() and Promise.allSettled()?"

**Answer:** 
- **Promise.all()**: Waits for all promises to resolve, rejects if any promise rejects.
- **Promise.allSettled()**: Waits for all promises to settle (resolve or reject), returns results for all promises.

### **Question 4:** "How do you handle errors in async/await?"

**Answer:** 
Use try/catch blocks around async operations:
```javascript
async function fetchData() {
    try {
        const data = await fetch('/api/data');
        return data.json();
    } catch (error) {
        console.error('Error:', error);
        throw error;
    }
}
```

---

This completes **Topic 5: Asynchronous JavaScript**. The explanations cover all aspects of async programming in JavaScript, from basic callbacks to advanced async/await patterns, with practical examples and the event loop.

Would you like me to continue with **Topic 6: ES6+ Features** next?


```javascript
// Example 1: Synchronous code (blocking)
console.log("Start");
console.log("Middle");
console.log("End");
// Output: Start, Middle, End (in order)

// Example 2: Asynchronous code (non-blocking)
console.log("Start");
setTimeout(() => console.log("Middle"), 0);
console.log("End");
// Output: Start, End, Middle (Middle comes last despite 0ms delay)

// Example 3: Why asynchronous is important
console.log("Start");

// Simulate a long-running synchronous operation
function longRunningSync() {
    const start = Date.now();
    while (Date.now() - start < 3000) {
        // Block for 3 seconds
    }
    console.log("Long operation completed");
}

longRunningSync(); // This blocks the entire thread
console.log("End"); // This won't execute until longRunningSync completes

// Example 4: Asynchronous version
console.log("Start");
setTimeout(() => {
    console.log("Long operation completed");
}, 3000);
console.log("End"); // This executes immediately
```

```javascript
// Example 5: Basic callback function
function fetchData(callback) {
    setTimeout(() => {
        const data = { name: "John", age: 30 };
        callback(data);
    }, 1000);
}

function processData(data) {
    console.log("Processing:", data);
}

fetchData(processData); // "Processing: { name: 'John', age: 30 }" (after 1 second)

// Example 6: Inline callback
fetchData(function(data) {
    console.log("Inline processing:", data);
});

// Example 7: Arrow function callback
fetchData(data => {
    console.log("Arrow function processing:", data);
});

// Example 8: Callback with error handling
function fetchDataWithError(callback) {
    setTimeout(() => {
        const success = Math.random() > 0.5;
        if (success) {
            callback(null, { name: "John", age: 30 });
        } else {
            callback(new Error("Failed to fetch data"), null);
        }
    }, 1000);
}

fetchDataWithError((error, data) => {
    if (error) {
        console.error("Error:", error.message);
    } else {
        console.log("Data:", data);
    }
});
```

```javascript
// Example 9: Callback hell - nested callbacks
function getUserData(userId, callback) {
    setTimeout(() => {
        callback(null, { id: userId, name: "John" });
    }, 1000);
}

function getUserPosts(userId, callback) {
    setTimeout(() => {
        callback(null, [{ id: 1, title: "Post 1" }, { id: 2, title: "Post 2" }]);
    }, 1000);
}

function getPostComments(postId, callback) {
    setTimeout(() => {
        callback(null, [{ id: 1, text: "Great post!" }]);
    }, 1000);
}

// Callback hell - deeply nested callbacks
getUserData(1, (err, user) => {
    if (err) {
        console.error("Error getting user:", err);
        return;
    }
    
    console.log("User:", user);
    
    getUserPosts(user.id, (err, posts) => {
        if (err) {
            console.error("Error getting posts:", err);
            return;
        }
        
        console.log("Posts:", posts);
        
        getPostComments(posts[0].id, (err, comments) => {
            if (err) {
                console.error("Error getting comments:", err);
                return;
            }
            
            console.log("Comments:", comments);
        });
    });
});

// Example 10: Flattening callback hell with named functions
function handleUserData(err, user) {
    if (err) {
        console.error("Error getting user:", err);
        return;
    }
    
    console.log("User:", user);
    getUserPosts(user.id, handleUserPosts);
}

function handleUserPosts(err, posts) {
    if (err) {
        console.error("Error getting posts:", err);
        return;
    }
    
    console.log("Posts:", posts);
    getPostComments(posts[0].id, handlePostComments);
}

function handlePostComments(err, comments) {
    if (err) {
        console.error("Error getting comments:", err);
        return;
    }
    
    console.log("Comments:", comments);
}

getUserData(1, handleUserData);
```

```javascript
// Example 11: Creating a promise
function fetchData() {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            const success = Math.random() > 0.5;
            if (success) {
                resolve({ name: "John", age: 30 });
            } else {
                reject(new Error("Failed to fetch data"));
            }
        }, 1000);
    });
}

// Using the promise
fetchData()
    .then(data => {
        console.log("Success:", data);
    })
    .catch(error => {
        console.error("Error:", error.message);
    });

// Example 12: Promise states
const pendingPromise = new Promise((resolve, reject) => {
    // Promise is in pending state
    console.log("Promise is pending");
});

const fulfilledPromise = Promise.resolve("I'm fulfilled");
const rejectedPromise = Promise.reject(new Error("I'm rejected"));

console.log(fulfilledPromise); // Promise { "I'm fulfilled" }
console.log(rejectedPromise); // Promise { <rejected> Error: I'm rejected }

// Example 13: Promise with different data types
const stringPromise = Promise.resolve("Hello");
const numberPromise = Promise.resolve(42);
const objectPromise = Promise.resolve({ name: "John" });
const arrayPromise = Promise.resolve([1, 2, 3]);

stringPromise.then(value => console.log(value)); // "Hello"
numberPromise.then(value => console.log(value)); // 42
objectPromise.then(value => console.log(value)); // { name: "John" }
arrayPromise.then(value => console.log(value)); // [1, 2, 3]
```

```javascript
// Example 14: Basic promise chaining
function fetchUser(id) {
    return new Promise((resolve) => {
        setTimeout(() => {
            resolve({ id, name: "John", email: "john@example.com" });
        }, 1000);
    });
}

function fetchUserPosts(userId) {
    return new Promise((resolve) => {
        setTimeout(() => {
            resolve([{ id: 1, title: "Post 1" }, { id: 2, title: "Post 2" }]);
        }, 1000);
    });
}

function fetchPostComments(postId) {
    return new Promise((resolve) => {
        setTimeout(() => {
            resolve([{ id: 1, text: "Great post!" }]);
        }, 1000);
    });
}

// Chaining promises
fetchUser(1)
    .then(user => {
        console.log("User:", user);
        return fetchUserPosts(user.id);
    })
    .then(posts => {
        console.log("Posts:", posts);
        return fetchPostComments(posts[0].id);
    })
    .then(comments => {
        console.log("Comments:", comments);
    })
    .catch(error => {
        console.error("Error:", error);
    });

// Example 15: Promise chaining with transformations
fetchUser(1)
    .then(user => {
        console.log("Original user:", user);
        return user.name.toUpperCase();
    })
    .then(upperName => {
        console.log("Upper case name:", upperName);
        return upperName.length;
    })
    .then(nameLength => {
        console.log("Name length:", nameLength);
        return nameLength * 2;
    })
    .then(doubledLength => {
        console.log("Doubled length:", doubledLength);
    });

// Example 16: Returning promises in then()
fetchUser(1)
    .then(user => {
        console.log("User:", user);
        return fetchUserPosts(user.id); // Return a promise
    })
    .then(posts => {
        console.log("Posts:", posts);
        // The next .then() receives the resolved value of fetchUserPosts
    });
```

```javascript
// Example 17: Promise.all() - wait for all promises to resolve
const promise1 = fetchUser(1);
const promise2 = fetchUser(2);
const promise3 = fetchUser(3);

Promise.all([promise1, promise2, promise3])
    .then(users => {
        console.log("All users:", users);
        // users is an array of resolved values in the same order
    })
    .catch(error => {
        console.error("One or more promises failed:", error);
        // If any promise rejects, the entire Promise.all rejects
    });

// Example 18: Promise.allSettled() - wait for all promises to settle
Promise.allSettled([promise1, promise2, promise3])
    .then(results => {
        console.log("All settled:", results);
        // results is an array of objects with status and value/reason
        results.forEach((result, index) => {
            if (result.status === 'fulfilled') {
                console.log(`Promise ${index + 1} fulfilled:`, result.value);
            } else {
                console.log(`Promise ${index + 1} rejected:`, result.reason);
            }
        });
    });

// Example 19: Promise.race() - first promise to settle wins
const fastPromise = new Promise(resolve => setTimeout(() => resolve("Fast"), 500));
const slowPromise = new Promise(resolve => setTimeout(() => resolve("Slow"), 2000));

Promise.race([fastPromise, slowPromise])
    .then(result => {
        console.log("Winner:", result); // "Fast"
    });

// Example 20: Promise.any() - first promise to fulfill wins
const rejectPromise = Promise.reject(new Error("Rejected"));
const fulfillPromise = Promise.resolve("Fulfilled");

Promise.any([rejectPromise, fulfillPromise])
    .then(result => {
        console.log("First fulfilled:", result); // "Fulfilled"
    })
    .catch(error => {
        console.error("All promises rejected:", error);
    });
```

```javascript
// Example 21: Basic async/await
async function fetchUserData() {
    try {
        const user = await fetchUser(1);
        console.log("User:", user);
        
        const posts = await fetchUserPosts(user.id);
        console.log("Posts:", posts);
        
        const comments = await fetchPostComments(posts[0].id);
        console.log("Comments:", comments);
        
        return { user, posts, comments };
    } catch (error) {
        console.error("Error:", error);
        throw error;
    }
}

// Using the async function
fetchUserData()
    .then(result => {
        console.log("Final result:", result);
    })
    .catch(error => {
        console.error("Final error:", error);
    });

// Example 22: Async/await with error handling
async function fetchDataWithRetry(maxRetries = 3) {
    for (let i = 0; i < maxRetries; i++) {
        try {
            const data = await fetchUser(1);
            return data;
        } catch (error) {
            console.log(`Attempt ${i + 1} failed:`, error.message);
            if (i === maxRetries - 1) {
                throw new Error(`Failed after ${maxRetries} attempts`);
            }
            // Wait before retrying
            await new Promise(resolve => setTimeout(resolve, 1000));
        }
    }
}

fetchDataWithRetry()
    .then(data => console.log("Success:", data))
    .catch(error => console.error("Failed:", error.message));
```

```javascript
// Example 23: Sequential vs Parallel execution
async function sequentialExecution() {
    console.time("Sequential");
    
    const user1 = await fetchUser(1);
    const user2 = await fetchUser(2);
    const user3 = await fetchUser(3);
    
    console.log("Users:", [user1, user2, user3]);
    console.timeEnd("Sequential"); // ~3000ms
}

async function parallelExecution() {
    console.time("Parallel");
    
    const [user1, user2, user3] = await Promise.all([
        fetchUser(1),
        fetchUser(2),
        fetchUser(3)
    ]);
    
    console.log("Users:", [user1, user2, user3]);
    console.timeEnd("Parallel"); // ~1000ms
}

// Example 24: Mixed sequential and parallel execution
async function mixedExecution() {
    console.time("Mixed");
    
    // First, get user data
    const user = await fetchUser(1);
    console.log("User:", user);
    
    // Then, get user's posts and comments in parallel
    const [posts, comments] = await Promise.all([
        fetchUserPosts(user.id),
        fetchPostComments(1) // Assuming we know post ID
    ]);
    
    console.log("Posts:", posts);
    console.log("Comments:", comments);
    console.timeEnd("Mixed");
}

// Example 25: Async/await with Promise.allSettled()
async function fetchAllUsersSafely() {
    const promises = [1, 2, 3, 4, 5].map(id => fetchUser(id));
    
    const results = await Promise.allSettled(promises);
    
    const successful = results
        .filter(result => result.status === 'fulfilled')
        .map(result => result.value);
    
    const failed = results
        .filter(result => result.status === 'rejected')
        .map(result => result.reason);
    
    console.log("Successful:", successful);
    console.log("Failed:", failed);
    
    return { successful, failed };
}
```

```javascript
// Example 26: Async generator functions
async function* fetchUsersInBatches(batchSize = 3) {
    const userIds = [1, 2, 3, 4, 5, 6, 7, 8, 9];
    
    for (let i = 0; i < userIds.length; i += batchSize) {
        const batch = userIds.slice(i, i + batchSize);
        const promises = batch.map(id => fetchUser(id));
        const users = await Promise.all(promises);
        yield users;
    }
}

// Using the async generator
async function processUsersInBatches() {
    for await (const batch of fetchUsersInBatches(3)) {
        console.log("Batch:", batch);
        // Process each batch
    }
}

// Example 27: Async/await with timeout
function withTimeout(promise, timeoutMs) {
    const timeoutPromise = new Promise((_, reject) => {
        setTimeout(() => reject(new Error('Operation timed out')), timeoutMs);
    });
    
    return Promise.race([promise, timeoutPromise]);
}

async function fetchUserWithTimeout() {
    try {
        const user = await withTimeout(fetchUser(1), 2000);
        console.log("User:", user);
    } catch (error) {
        if (error.message === 'Operation timed out') {
            console.error("Request timed out");
        } else {
            console.error("Other error:", error);
        }
    }
}

// Example 28: Async/await with cancellation
function createCancellablePromise(executor) {
    let cancelled = false;
    
    const promise = new Promise((resolve, reject) => {
        executor(
            value => !cancelled && resolve(value),
            reason => !cancelled && reject(reason)
        );
    });
    
    promise.cancel = () => {
        cancelled = true;
    };
    
    return promise;
}

async function fetchUserWithCancellation() {
    const cancellablePromise = createCancellablePromise((resolve, reject) => {
        setTimeout(() => {
            resolve({ id: 1, name: "John" });
        }, 2000);
    });
    
    // Cancel after 1 second
    setTimeout(() => {
        cancellablePromise.cancel();
        console.log("Request cancelled");
    }, 1000);
    
    try {
        const user = await cancellablePromise;
        console.log("User:", user);
    } catch (error) {
        console.error("Error:", error);
    }
}
```

```javascript
// Example 29: Event loop demonstration
console.log("1. Start");

setTimeout(() => {
    console.log("2. setTimeout 0ms");
}, 0);

setTimeout(() => {
    console.log("3. setTimeout 100ms");
}, 100);

Promise.resolve().then(() => {
    console.log("4. Promise resolved");
});

console.log("5. End");

// Output order:
// 1. Start
// 5. End
// 4. Promise resolved
// 2. setTimeout 0ms
// 3. setTimeout 100ms

// Example 30: Microtasks vs Macrotasks
console.log("Start");

// Macrotask
setTimeout(() => console.log("setTimeout"), 0);

// Microtask
Promise.resolve().then(() => console.log("Promise 1"));

// Microtask
Promise.resolve().then(() => console.log("Promise 2"));

// Macrotask
setImmediate(() => console.log("setImmediate"));

console.log("End");

// Output order:
// Start
// End
// Promise 1
// Promise 2
// setTimeout
// setImmediate

// Example 31: Event loop phases
function demonstrateEventLoop() {
    console.log("1. Synchronous code");
    
    // Timer phase
    setTimeout(() => console.log("2. Timer phase"), 0);
    
    // I/O phase
    setImmediate(() => console.log("3. I/O phase"));
    
    // Microtask queue
    Promise.resolve().then(() => {
        console.log("4. Microtask 1");
        
        // Another microtask
        Promise.resolve().then(() => console.log("5. Microtask 2"));
    });
    
    // Another timer
    setTimeout(() => console.log("6. Timer phase 2"), 0);
    
    console.log("7. Synchronous code end");
}

demonstrateEventLoop();
```

```javascript
// Example 32: Debouncing with async/await
function debounce(func, delay) {
    let timeoutId;
    return function(...args) {
        clearTimeout(timeoutId);
        timeoutId = setTimeout(() => func.apply(this, args), delay);
    };
}

const debouncedSearch = debounce(async (query) => {
    if (query.length < 3) return;
    
    try {
        const results = await fetch(`/api/search?q=${query}`);
        const data = await results.json();
        console.log("Search results:", data);
    } catch (error) {
        console.error("Search error:", error);
    }
}, 300);

// Example 33: Throttling with async/await
function throttle(func, limit) {
    let inThrottle;
    return function(...args) {
        if (!inThrottle) {
            func.apply(this, args);
            inThrottle = true;
            setTimeout(() => inThrottle = false, limit);
        }
    };
}

const throttledScroll = throttle(async () => {
    console.log("Scroll event processed");
    // Process scroll event
}, 100);

// Example 34: Retry mechanism with exponential backoff
async function retryWithBackoff(fn, maxRetries = 3, baseDelay = 1000) {
    for (let i = 0; i < maxRetries; i++) {
        try {
            return await fn();
        } catch (error) {
            if (i === maxRetries - 1) {
                throw error;
            }
            
            const delay = baseDelay * Math.pow(2, i);
            console.log(`Attempt ${i + 1} failed, retrying in ${delay}ms`);
            await new Promise(resolve => setTimeout(resolve, delay));
        }
    }
}

// Usage
async function fetchDataWithRetry() {
    return await retryWithBackoff(async () => {
        const response = await fetch('/api/data');
        if (!response.ok) {
            throw new Error(`HTTP ${response.status}`);
        }
        return response.json();
    });
}
```

```javascript
async function fetchData() {
    try {
        const data = await fetch('/api/data');
        return data.json();
    } catch (error) {
        console.error('Error:', error);
        throw error;
    }
}
```

```javascript
// Example 1: Synchronous code (blocking)
console.log("Start");
console.log("Middle");
console.log("End");
// Output: Start, Middle, End (in order)

// Example 2: Asynchronous code (non-blocking)
console.log("Start");
setTimeout(() => console.log("Middle"), 0);
console.log("End");
// Output: Start, End, Middle (Middle comes last despite 0ms delay)

// Example 3: Why asynchronous is important
console.log("Start");

// Simulate a long-running synchronous operation
function longRunningSync() {
    const start = Date.now();
    while (Date.now() - start < 3000) {
        // Block for 3 seconds
    }
    console.log("Long operation completed");
}

longRunningSync(); // This blocks the entire thread
console.log("End"); // This won't execute until longRunningSync completes

// Example 4: Asynchronous version
console.log("Start");
setTimeout(() => {
    console.log("Long operation completed");
}, 3000);
console.log("End"); // This executes immediately
```

```javascript
// Example 5: Basic callback function
function fetchData(callback) {
    setTimeout(() => {
        const data = { name: "John", age: 30 };
        callback(data);
    }, 1000);
}

function processData(data) {
    console.log("Processing:", data);
}

fetchData(processData); // "Processing: { name: 'John', age: 30 }" (after 1 second)

// Example 6: Inline callback
fetchData(function(data) {
    console.log("Inline processing:", data);
});

// Example 7: Arrow function callback
fetchData(data => {
    console.log("Arrow function processing:", data);
});

// Example 8: Callback with error handling
function fetchDataWithError(callback) {
    setTimeout(() => {
        const success = Math.random() > 0.5;
        if (success) {
            callback(null, { name: "John", age: 30 });
        } else {
            callback(new Error("Failed to fetch data"), null);
        }
    }, 1000);
}

fetchDataWithError((error, data) => {
    if (error) {
        console.error("Error:", error.message);
    } else {
        console.log("Data:", data);
    }
});
```

```javascript
// Example 9: Callback hell - nested callbacks
function getUserData(userId, callback) {
    setTimeout(() => {
        callback(null, { id: userId, name: "John" });
    }, 1000);
}

function getUserPosts(userId, callback) {
    setTimeout(() => {
        callback(null, [{ id: 1, title: "Post 1" }, { id: 2, title: "Post 2" }]);
    }, 1000);
}

function getPostComments(postId, callback) {
    setTimeout(() => {
        callback(null, [{ id: 1, text: "Great post!" }]);
    }, 1000);
}

// Callback hell - deeply nested callbacks
getUserData(1, (err, user) => {
    if (err) {
        console.error("Error getting user:", err);
        return;
    }
    
    console.log("User:", user);
    
    getUserPosts(user.id, (err, posts) => {
        if (err) {
            console.error("Error getting posts:", err);
            return;
        }
        
        console.log("Posts:", posts);
        
        getPostComments(posts[0].id, (err, comments) => {
            if (err) {
                console.error("Error getting comments:", err);
                return;
            }
            
            console.log("Comments:", comments);
        });
    });
});

// Example 10: Flattening callback hell with named functions
function handleUserData(err, user) {
    if (err) {
        console.error("Error getting user:", err);
        return;
    }
    
    console.log("User:", user);
    getUserPosts(user.id, handleUserPosts);
}

function handleUserPosts(err, posts) {
    if (err) {
        console.error("Error getting posts:", err);
        return;
    }
    
    console.log("Posts:", posts);
    getPostComments(posts[0].id, handlePostComments);
}

function handlePostComments(err, comments) {
    if (err) {
        console.error("Error getting comments:", err);
        return;
    }
    
    console.log("Comments:", comments);
}

getUserData(1, handleUserData);
```

```javascript
// Example 11: Creating a promise
function fetchData() {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            const success = Math.random() > 0.5;
            if (success) {
                resolve({ name: "John", age: 30 });
            } else {
                reject(new Error("Failed to fetch data"));
            }
        }, 1000);
    });
}

// Using the promise
fetchData()
    .then(data => {
        console.log("Success:", data);
    })
    .catch(error => {
        console.error("Error:", error.message);
    });

// Example 12: Promise states
const pendingPromise = new Promise((resolve, reject) => {
    // Promise is in pending state
    console.log("Promise is pending");
});

const fulfilledPromise = Promise.resolve("I'm fulfilled");
const rejectedPromise = Promise.reject(new Error("I'm rejected"));

console.log(fulfilledPromise); // Promise { "I'm fulfilled" }
console.log(rejectedPromise); // Promise { <rejected> Error: I'm rejected }

// Example 13: Promise with different data types
const stringPromise = Promise.resolve("Hello");
const numberPromise = Promise.resolve(42);
const objectPromise = Promise.resolve({ name: "John" });
const arrayPromise = Promise.resolve([1, 2, 3]);

stringPromise.then(value => console.log(value)); // "Hello"
numberPromise.then(value => console.log(value)); // 42
objectPromise.then(value => console.log(value)); // { name: "John" }
arrayPromise.then(value => console.log(value)); // [1, 2, 3]
```

```javascript
// Example 14: Basic promise chaining
function fetchUser(id) {
    return new Promise((resolve) => {
        setTimeout(() => {
            resolve({ id, name: "John", email: "john@example.com" });
        }, 1000);
    });
}

function fetchUserPosts(userId) {
    return new Promise((resolve) => {
        setTimeout(() => {
            resolve([{ id: 1, title: "Post 1" }, { id: 2, title: "Post 2" }]);
        }, 1000);
    });
}

function fetchPostComments(postId) {
    return new Promise((resolve) => {
        setTimeout(() => {
            resolve([{ id: 1, text: "Great post!" }]);
        }, 1000);
    });
}

// Chaining promises
fetchUser(1)
    .then(user => {
        console.log("User:", user);
        return fetchUserPosts(user.id);
    })
    .then(posts => {
        console.log("Posts:", posts);
        return fetchPostComments(posts[0].id);
    })
    .then(comments => {
        console.log("Comments:", comments);
    })
    .catch(error => {
        console.error("Error:", error);
    });

// Example 15: Promise chaining with transformations
fetchUser(1)
    .then(user => {
        console.log("Original user:", user);
        return user.name.toUpperCase();
    })
    .then(upperName => {
        console.log("Upper case name:", upperName);
        return upperName.length;
    })
    .then(nameLength => {
        console.log("Name length:", nameLength);
        return nameLength * 2;
    })
    .then(doubledLength => {
        console.log("Doubled length:", doubledLength);
    });

// Example 16: Returning promises in then()
fetchUser(1)
    .then(user => {
        console.log("User:", user);
        return fetchUserPosts(user.id); // Return a promise
    })
    .then(posts => {
        console.log("Posts:", posts);
        // The next .then() receives the resolved value of fetchUserPosts
    });
```

```javascript
// Example 17: Promise.all() - wait for all promises to resolve
const promise1 = fetchUser(1);
const promise2 = fetchUser(2);
const promise3 = fetchUser(3);

Promise.all([promise1, promise2, promise3])
    .then(users => {
        console.log("All users:", users);
        // users is an array of resolved values in the same order
    })
    .catch(error => {
        console.error("One or more promises failed:", error);
        // If any promise rejects, the entire Promise.all rejects
    });

// Example 18: Promise.allSettled() - wait for all promises to settle
Promise.allSettled([promise1, promise2, promise3])
    .then(results => {
        console.log("All settled:", results);
        // results is an array of objects with status and value/reason
        results.forEach((result, index) => {
            if (result.status === 'fulfilled') {
                console.log(`Promise ${index + 1} fulfilled:`, result.value);
            } else {
                console.log(`Promise ${index + 1} rejected:`, result.reason);
            }
        });
    });

// Example 19: Promise.race() - first promise to settle wins
const fastPromise = new Promise(resolve => setTimeout(() => resolve("Fast"), 500));
const slowPromise = new Promise(resolve => setTimeout(() => resolve("Slow"), 2000));

Promise.race([fastPromise, slowPromise])
    .then(result => {
        console.log("Winner:", result); // "Fast"
    });

// Example 20: Promise.any() - first promise to fulfill wins
const rejectPromise = Promise.reject(new Error("Rejected"));
const fulfillPromise = Promise.resolve("Fulfilled");

Promise.any([rejectPromise, fulfillPromise])
    .then(result => {
        console.log("First fulfilled:", result); // "Fulfilled"
    })
    .catch(error => {
        console.error("All promises rejected:", error);
    });
```

```javascript
// Example 21: Basic async/await
async function fetchUserData() {
    try {
        const user = await fetchUser(1);
        console.log("User:", user);
        
        const posts = await fetchUserPosts(user.id);
        console.log("Posts:", posts);
        
        const comments = await fetchPostComments(posts[0].id);
        console.log("Comments:", comments);
        
        return { user, posts, comments };
    } catch (error) {
        console.error("Error:", error);
        throw error;
    }
}

// Using the async function
fetchUserData()
    .then(result => {
        console.log("Final result:", result);
    })
    .catch(error => {
        console.error("Final error:", error);
    });

// Example 22: Async/await with error handling
async function fetchDataWithRetry(maxRetries = 3) {
    for (let i = 0; i < maxRetries; i++) {
        try {
            const data = await fetchUser(1);
            return data;
        } catch (error) {
            console.log(`Attempt ${i + 1} failed:`, error.message);
            if (i === maxRetries - 1) {
                throw new Error(`Failed after ${maxRetries} attempts`);
            }
            // Wait before retrying
            await new Promise(resolve => setTimeout(resolve, 1000));
        }
    }
}

fetchDataWithRetry()
    .then(data => console.log("Success:", data))
    .catch(error => console.error("Failed:", error.message));
```

```javascript
// Example 23: Sequential vs Parallel execution
async function sequentialExecution() {
    console.time("Sequential");
    
    const user1 = await fetchUser(1);
    const user2 = await fetchUser(2);
    const user3 = await fetchUser(3);
    
    console.log("Users:", [user1, user2, user3]);
    console.timeEnd("Sequential"); // ~3000ms
}

async function parallelExecution() {
    console.time("Parallel");
    
    const [user1, user2, user3] = await Promise.all([
        fetchUser(1),
        fetchUser(2),
        fetchUser(3)
    ]);
    
    console.log("Users:", [user1, user2, user3]);
    console.timeEnd("Parallel"); // ~1000ms
}

// Example 24: Mixed sequential and parallel execution
async function mixedExecution() {
    console.time("Mixed");
    
    // First, get user data
    const user = await fetchUser(1);
    console.log("User:", user);
    
    // Then, get user's posts and comments in parallel
    const [posts, comments] = await Promise.all([
        fetchUserPosts(user.id),
        fetchPostComments(1) // Assuming we know post ID
    ]);
    
    console.log("Posts:", posts);
    console.log("Comments:", comments);
    console.timeEnd("Mixed");
}

// Example 25: Async/await with Promise.allSettled()
async function fetchAllUsersSafely() {
    const promises = [1, 2, 3, 4, 5].map(id => fetchUser(id));
    
    const results = await Promise.allSettled(promises);
    
    const successful = results
        .filter(result => result.status === 'fulfilled')
        .map(result => result.value);
    
    const failed = results
        .filter(result => result.status === 'rejected')
        .map(result => result.reason);
    
    console.log("Successful:", successful);
    console.log("Failed:", failed);
    
    return { successful, failed };
}
```

```javascript
// Example 26: Async generator functions
async function* fetchUsersInBatches(batchSize = 3) {
    const userIds = [1, 2, 3, 4, 5, 6, 7, 8, 9];
    
    for (let i = 0; i < userIds.length; i += batchSize) {
        const batch = userIds.slice(i, i + batchSize);
        const promises = batch.map(id => fetchUser(id));
        const users = await Promise.all(promises);
        yield users;
    }
}

// Using the async generator
async function processUsersInBatches() {
    for await (const batch of fetchUsersInBatches(3)) {
        console.log("Batch:", batch);
        // Process each batch
    }
}

// Example 27: Async/await with timeout
function withTimeout(promise, timeoutMs) {
    const timeoutPromise = new Promise((_, reject) => {
        setTimeout(() => reject(new Error('Operation timed out')), timeoutMs);
    });
    
    return Promise.race([promise, timeoutPromise]);
}

async function fetchUserWithTimeout() {
    try {
        const user = await withTimeout(fetchUser(1), 2000);
        console.log("User:", user);
    } catch (error) {
        if (error.message === 'Operation timed out') {
            console.error("Request timed out");
        } else {
            console.error("Other error:", error);
        }
    }
}

// Example 28: Async/await with cancellation
function createCancellablePromise(executor) {
    let cancelled = false;
    
    const promise = new Promise((resolve, reject) => {
        executor(
            value => !cancelled && resolve(value),
            reason => !cancelled && reject(reason)
        );
    });
    
    promise.cancel = () => {
        cancelled = true;
    };
    
    return promise;
}

async function fetchUserWithCancellation() {
    const cancellablePromise = createCancellablePromise((resolve, reject) => {
        setTimeout(() => {
            resolve({ id: 1, name: "John" });
        }, 2000);
    });
    
    // Cancel after 1 second
    setTimeout(() => {
        cancellablePromise.cancel();
        console.log("Request cancelled");
    }, 1000);
    
    try {
        const user = await cancellablePromise;
        console.log("User:", user);
    } catch (error) {
        console.error("Error:", error);
    }
}
```

```javascript
// Example 29: Event loop demonstration
console.log("1. Start");

setTimeout(() => {
    console.log("2. setTimeout 0ms");
}, 0);

setTimeout(() => {
    console.log("3. setTimeout 100ms");
}, 100);

Promise.resolve().then(() => {
    console.log("4. Promise resolved");
});

console.log("5. End");

// Output order:
// 1. Start
// 5. End
// 4. Promise resolved
// 2. setTimeout 0ms
// 3. setTimeout 100ms

// Example 30: Microtasks vs Macrotasks
console.log("Start");

// Macrotask
setTimeout(() => console.log("setTimeout"), 0);

// Microtask
Promise.resolve().then(() => console.log("Promise 1"));

// Microtask
Promise.resolve().then(() => console.log("Promise 2"));

// Macrotask
setImmediate(() => console.log("setImmediate"));

console.log("End");

// Output order:
// Start
// End
// Promise 1
// Promise 2
// setTimeout
// setImmediate

// Example 31: Event loop phases
function demonstrateEventLoop() {
    console.log("1. Synchronous code");
    
    // Timer phase
    setTimeout(() => console.log("2. Timer phase"), 0);
    
    // I/O phase
    setImmediate(() => console.log("3. I/O phase"));
    
    // Microtask queue
    Promise.resolve().then(() => {
        console.log("4. Microtask 1");
        
        // Another microtask
        Promise.resolve().then(() => console.log("5. Microtask 2"));
    });
    
    // Another timer
    setTimeout(() => console.log("6. Timer phase 2"), 0);
    
    console.log("7. Synchronous code end");
}

demonstrateEventLoop();
```

```javascript
// Example 32: Debouncing with async/await
function debounce(func, delay) {
    let timeoutId;
    return function(...args) {
        clearTimeout(timeoutId);
        timeoutId = setTimeout(() => func.apply(this, args), delay);
    };
}

const debouncedSearch = debounce(async (query) => {
    if (query.length < 3) return;
    
    try {
        const results = await fetch(`/api/search?q=${query}`);
        const data = await results.json();
        console.log("Search results:", data);
    } catch (error) {
        console.error("Search error:", error);
    }
}, 300);

// Example 33: Throttling with async/await
function throttle(func, limit) {
    let inThrottle;
    return function(...args) {
        if (!inThrottle) {
            func.apply(this, args);
            inThrottle = true;
            setTimeout(() => inThrottle = false, limit);
        }
    };
}

const throttledScroll = throttle(async () => {
    console.log("Scroll event processed");
    // Process scroll event
}, 100);

// Example 34: Retry mechanism with exponential backoff
async function retryWithBackoff(fn, maxRetries = 3, baseDelay = 1000) {
    for (let i = 0; i < maxRetries; i++) {
        try {
            return await fn();
        } catch (error) {
            if (i === maxRetries - 1) {
                throw error;
            }
            
            const delay = baseDelay * Math.pow(2, i);
            console.log(`Attempt ${i + 1} failed, retrying in ${delay}ms`);
            await new Promise(resolve => setTimeout(resolve, delay));
        }
    }
}

// Usage
async function fetchDataWithRetry() {
    return await retryWithBackoff(async () => {
        const response = await fetch('/api/data');
        if (!response.ok) {
            throw new Error(`HTTP ${response.status}`);
        }
        return response.json();
    });
}
```

```javascript
async function fetchData() {
    try {
        const data = await fetch('/api/data');
        return data.json();
    } catch (error) {
        console.error('Error:', error);
        throw error;
    }
}
```

# **TOPIC 6: ES6+ FEATURES**

## **6.1 Destructuring - Unpacking Values**

### **Array Destructuring**

```javascript
// Example 1: Basic array destructuring
const colors = ['red', 'green', 'blue'];
const [first, second, third] = colors;

console.log(first);  // 'red'
console.log(second); // 'green'
console.log(third);  // 'blue'

// Example 2: Skipping elements
const numbers = [1, 2, 3, 4, 5];
const [first, , third, , fifth] = numbers;

console.log(first);  // 1
console.log(third);  // 3
console.log(fifth);  // 5

// Example 3: Default values
const fruits = ['apple'];
const [firstFruit, secondFruit = 'banana', thirdFruit = 'orange'] = fruits;

console.log(firstFruit);  // 'apple'
console.log(secondFruit); // 'banana' (default)
console.log(thirdFruit);  // 'orange' (default)

// Example 4: Rest operator in destructuring
const numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
const [first, second, ...rest] = numbers;

console.log(first);  // 1
console.log(second); // 2
console.log(rest);   // [3, 4, 5, 6, 7, 8, 9, 10]

// Example 5: Swapping variables
let a = 1;
let b = 2;
[a, b] = [b, a];

console.log(a); // 2
console.log(b); // 1

// Example 6: Destructuring function parameters
function processCoordinates([x, y, z = 0]) {
    console.log(`X: ${x}, Y: ${y}, Z: ${z}`);
}

processCoordinates([10, 20]);     // X: 10, Y: 20, Z: 0
processCoordinates([10, 20, 30]); // X: 10, Y: 20, Z: 30

// Example 7: Destructuring with nested arrays
const nested = [1, [2, 3], [4, [5, 6]]];
const [a, [b, c], [d, [e, f]]] = nested;

console.log(a, b, c, d, e, f); // 1 2 3 4 5 6
```

### **Object Destructuring**

```javascript
// Example 8: Basic object destructuring
const person = {
    name: 'John',
    age: 30,
    city: 'New York',
    country: 'USA'
};

const { name, age, city } = person;

console.log(name); // 'John'
console.log(age);  // 30
console.log(city); // 'New York'

// Example 9: Destructuring with different variable names
const { name: fullName, age: years, city: location } = person;

console.log(fullName); // 'John'
console.log(years);    // 30
console.log(location); // 'New York'

// Example 10: Default values in object destructuring
const { name, age, email = 'no-email@example.com', phone = 'N/A' } = person;

console.log(name);  // 'John'
console.log(age);   // 30
console.log(email); // 'no-email@example.com' (default)
console.log(phone); // 'N/A' (default)

// Example 11: Nested object destructuring
const user = {
    id: 1,
    personalInfo: {
        name: 'John Doe',
        age: 30,
        address: {
            street: '123 Main St',
            city: 'New York',
            zipCode: '10001'
        }
    },
    preferences: {
        theme: 'dark',
        language: 'en'
    }
};

const {
    id,
    personalInfo: {
        name,
        address: { city, zipCode }
    },
    preferences: { theme }
} = user;

console.log(id);      // 1
console.log(name);    // 'John Doe'
console.log(city);    // 'New York'
console.log(zipCode); // '10001'
console.log(theme);   // 'dark'

// Example 12: Destructuring function parameters
function greetUser({ name, age, city = 'Unknown' }) {
    return `Hello ${name}, you are ${age} years old and live in ${city}`;
}

const user = { name: 'John', age: 30 };
console.log(greetUser(user)); // "Hello John, you are 30 years old and live in Unknown"

// Example 13: Destructuring in function return values
function getCoordinates() {
    return { x: 10, y: 20, z: 30 };
}

const { x, y, z } = getCoordinates();
console.log(x, y, z); // 10 20 30

// Example 14: Destructuring with computed property names
const prop = 'name';
const { [prop]: value } = person;
console.log(value); // 'John'

// Example 15: Destructuring with rest operator
const { name, age, ...otherInfo } = person;
console.log(name);      // 'John'
console.log(age);       // 30
console.log(otherInfo); // { city: 'New York', country: 'USA' }
```

## **6.2 Template Literals - String Interpolation**

### **Basic Template Literals**

```javascript
// Example 16: Basic template literals
const name = 'John';
const age = 30;
const city = 'New York';

// Old way with concatenation
const oldWay = 'Hello, my name is ' + name + ', I am ' + age + ' years old, and I live in ' + city;

// New way with template literals
const newWay = `Hello, my name is ${name}, I am ${age} years old, and I live in ${city}`;

console.log(oldWay); // "Hello, my name is John, I am 30 years old, and I live in New York"
console.log(newWay); // "Hello, my name is John, I am 30 years old, and I live in New York"

// Example 17: Multi-line strings
const multiLineOld = 'This is line 1\n' +
                    'This is line 2\n' +
                    'This is line 3';

const multiLineNew = `This is line 1
This is line 2
This is line 3`;

console.log(multiLineOld);
console.log(multiLineNew);

// Example 18: Expressions in template literals
const a = 10;
const b = 20;

const result = `The sum of ${a} and ${b} is ${a + b}`;
console.log(result); // "The sum of 10 and 20 is 30"

// Example 19: Function calls in template literals
function formatName(firstName, lastName) {
    return `${firstName} ${lastName}`.toUpperCase();
}

const firstName = 'john';
const lastName = 'doe';
const fullName = `Welcome, ${formatName(firstName, lastName)}!`;
console.log(fullName); // "Welcome, JOHN DOE!"

// Example 20: Conditional expressions in template literals
const user = { name: 'John', isAdmin: true, loginCount: 5 };

const message = `Welcome ${user.name}! ${user.isAdmin ? 'You have admin privileges.' : 'You are a regular user.'} You have logged in ${user.loginCount} time${user.loginCount !== 1 ? 's' : ''}.`;

console.log(message); // "Welcome John! You have admin privileges. You have logged in 5 times."
```

### **Tagged Template Literals**

```javascript
// Example 21: Basic tagged template literal
function highlight(strings, ...values) {
    return strings.reduce((result, string, i) => {
        const value = values[i] ? `<mark>${values[i]}</mark>` : '';
        return result + string + value;
    }, '');
}

const name = 'John';
const age = 30;
const highlighted = highlight`Hello, my name is ${name} and I am ${age} years old.`;

console.log(highlighted); // "Hello, my name is <mark>John</mark> and I am <mark>30</mark> years old."

// Example 22: SQL query builder with tagged template
function sql(strings, ...values) {
    let query = strings[0];
    for (let i = 0; i < values.length; i++) {
        const value = typeof values[i] === 'string' ? `'${values[i]}'` : values[i];
        query += value + strings[i + 1];
    }
    return query;
}

const tableName = 'users';
const id = 123;
const query = sql`SELECT * FROM ${tableName} WHERE id = ${id}`;
console.log(query); // "SELECT * FROM users WHERE id = 123"

// Example 23: HTML template with tagged template
function html(strings, ...values) {
    return strings.reduce((result, string, i) => {
        const value = values[i] ? escapeHtml(values[i]) : '';
        return result + string + value;
    }, '');
}

function escapeHtml(text) {
    const div = document.createElement('div');
    div.textContent = text;
    return div.innerHTML;
}

const title = 'My Blog Post';
const content = 'This is <script>alert("XSS")</script> dangerous content';
const htmlContent = html`<h1>${title}</h1><p>${content}</p>`;
console.log(htmlContent); // "<h1>My Blog Post</h1><p>This is &lt;script&gt;alert(&quot;XSS&quot;)&lt;/script&gt; dangerous content</p>"

// Example 24: i18n (internationalization) with tagged template
const translations = {
    en: {
        greeting: 'Hello',
        farewell: 'Goodbye'
    },
    es: {
        greeting: 'Hola',
        farewell: 'Adiós'
    }
};

function t(language) {
    return function(strings, ...keys) {
        return strings.reduce((result, string, i) => {
            const key = keys[i];
            const translation = translations[language][key] || key;
            return result + string + translation;
        }, '');
    };
}

const english = t('en');
const spanish = t('es');

const name = 'John';
console.log(english`${'greeting'}, ${name}!`); // "Hello, John!"
console.log(spanish`${'greeting'}, ${name}!`); // "Hola, John!"
```

## **6.3 Spread and Rest Operators**

### **Spread Operator**

```javascript
// Example 25: Array spread operator
const arr1 = [1, 2, 3];
const arr2 = [4, 5, 6];
const combined = [...arr1, ...arr2];

console.log(combined); // [1, 2, 3, 4, 5, 6]

// Example 26: Object spread operator
const obj1 = { a: 1, b: 2 };
const obj2 = { c: 3, d: 4 };
const combined = { ...obj1, ...obj2 };

console.log(combined); // { a: 1, b: 2, c: 3, d: 4 }

// Example 27: Spread with property overriding
const defaultConfig = {
    host: 'localhost',
    port: 3000,
    timeout: 5000,
    retries: 3
};

const userConfig = {
    port: 8080,
    timeout: 10000
};

const finalConfig = { ...defaultConfig, ...userConfig };
console.log(finalConfig); // { host: 'localhost', port: 8080, timeout: 10000, retries: 3 }

// Example 28: Spread in function calls
function sum(a, b, c) {
    return a + b + c;
}

const numbers = [1, 2, 3];
const result = sum(...numbers);
console.log(result); // 6

// Example 29: Spread with Math functions
const numbers = [1, 5, 3, 9, 2];
const max = Math.max(...numbers);
const min = Math.min(...numbers);

console.log(max); // 9
console.log(min); // 1

// Example 30: Spread for array copying and modification
const original = [1, 2, 3, 4, 5];
const copy = [...original];
const withNewElement = [...original, 6];
const withElementAtStart = [0, ...original];

console.log(copy);           // [1, 2, 3, 4, 5]
console.log(withNewElement); // [1, 2, 3, 4, 5, 6]
console.log(withElementAtStart); // [0, 1, 2, 3, 4, 5]

// Example 31: Spread for object copying and modification
const original = { name: 'John', age: 30 };
const copy = { ...original };
const withNewProperty = { ...original, city: 'New York' };
const withModifiedProperty = { ...original, age: 31 };

console.log(copy);               // { name: 'John', age: 30 }
console.log(withNewProperty);    // { name: 'John', age: 30, city: 'New York' }
console.log(withModifiedProperty); // { name: 'John', age: 31 }
```

### **Rest Operator**

```javascript
// Example 32: Rest operator in function parameters
function sum(...numbers) {
    return numbers.reduce((total, num) => total + num, 0);
}

console.log(sum(1, 2, 3));        // 6
console.log(sum(1, 2, 3, 4, 5)); // 15
console.log(sum());               // 0

// Example 33: Rest operator with other parameters
function greet(greeting, ...names) {
    return `${greeting} ${names.join(', ')}!`;
}

console.log(greet('Hello', 'John', 'Jane', 'Bob')); // "Hello John, Jane, Bob!"

// Example 34: Rest operator in destructuring
const [first, second, ...rest] = [1, 2, 3, 4, 5, 6];
console.log(first);  // 1
console.log(second); // 2
console.log(rest);   // [3, 4, 5, 6]

// Example 35: Rest operator with objects
const { name, age, ...otherInfo } = {
    name: 'John',
    age: 30,
    city: 'New York',
    country: 'USA',
    occupation: 'Developer'
};

console.log(name);      // 'John'
console.log(age);       // 30
console.log(otherInfo); // { city: 'New York', country: 'USA', occupation: 'Developer' }

// Example 36: Rest operator in arrow functions
const multiply = (...numbers) => numbers.reduce((total, num) => total * num, 1);

console.log(multiply(2, 3, 4)); // 24
console.log(multiply(5, 6));    // 30
console.log(multiply(10));      // 10
```

## **6.4 Modules - Import/Export**

### **ES6 Module Syntax**

```javascript
// Example 37: Named exports
// math.js
export const PI = 3.14159;
export const E = 2.71828;

export function add(a, b) {
    return a + b;
}

export function multiply(a, b) {
    return a * b;
}

export class Calculator {
    constructor() {
        this.result = 0;
    }
    
    add(num) {
        this.result += num;
        return this;
    }
    
    getResult() {
        return this.result;
    }
}

// Example 38: Default export
// utils.js
export default function formatDate(date) {
    return date.toLocaleDateString();
}

// You can also have both named and default exports
export const VERSION = '1.0.0';
export default function formatDate(date) {
    return date.toLocaleDateString();
}

// Example 39: Importing named exports
// main.js
import { add, multiply, PI, Calculator } from './math.js';

console.log(add(2, 3));        // 5
console.log(multiply(4, 5));   // 20
console.log(PI);               // 3.14159

const calc = new Calculator();
console.log(calc.add(5).add(3).getResult()); // 8

// Example 40: Importing with aliases
import { add as addition, multiply as multiplication } from './math.js';

console.log(addition(2, 3));        // 5
console.log(multiplication(4, 5));  // 20

// Example 41: Importing default export
import formatDate from './utils.js';

const date = new Date();
console.log(formatDate(date)); // "12/25/2023"

// Example 42: Importing everything
import * as math from './math.js';

console.log(math.add(2, 3));        // 5
console.log(math.PI);               // 3.14159
console.log(math.Calculator);       // Calculator class

// Example 43: Mixed imports
import formatDate, { VERSION } from './utils.js';

console.log(formatDate(new Date())); // "12/25/2023"
console.log(VERSION);                // "1.0.0"
```

### **Dynamic Imports**

```javascript
// Example 44: Dynamic import with async/await
async function loadModule() {
    try {
        const math = await import('./math.js');
        console.log(math.add(2, 3)); // 5
    } catch (error) {
        console.error('Failed to load module:', error);
    }
}

loadModule();

// Example 45: Dynamic import with .then()
import('./math.js')
    .then(math => {
        console.log(math.multiply(4, 5)); // 20
    })
    .catch(error => {
        console.error('Failed to load module:', error);
    });

// Example 46: Conditional module loading
async function loadModuleConditionally(shouldLoad) {
    if (shouldLoad) {
        const { heavyFunction } = await import('./heavy-module.js');
        return heavyFunction();
    }
    return 'Module not loaded';
}

loadModuleConditionally(true).then(result => {
    console.log(result);
});

// Example 47: Dynamic import with destructuring
async function loadSpecificFunctions() {
    const { add, multiply } = await import('./math.js');
    return { add, multiply };
}

loadSpecificFunctions().then(({ add, multiply }) => {
    console.log(add(1, 2));      // 3
    console.log(multiply(3, 4)); // 12
});
```

## **6.5 Arrow Functions - Concise Syntax**

### **Arrow Function Syntax**

```javascript
// Example 48: Basic arrow function syntax
const add = (a, b) => a + b;
const multiply = (a, b) => a * b;
const square = x => x * x;
const greet = () => 'Hello, World!';

console.log(add(2, 3));        // 5
console.log(multiply(4, 5));   // 20
console.log(square(6));        // 36
console.log(greet());          // "Hello, World!"

// Example 49: Arrow functions with block body
const processArray = (arr) => {
    const result = [];
    for (let i = 0; i < arr.length; i++) {
        result.push(arr[i] * 2);
    }
    return result;
};

console.log(processArray([1, 2, 3, 4, 5])); // [2, 4, 6, 8, 10]

// Example 50: Arrow functions with array methods
const numbers = [1, 2, 3, 4, 5];

const doubled = numbers.map(n => n * 2);
const evens = numbers.filter(n => n % 2 === 0);
const sum = numbers.reduce((acc, n) => acc + n, 0);

console.log(doubled); // [2, 4, 6, 8, 10]
console.log(evens);   // [2, 4]
console.log(sum);     // 15

// Example 51: Arrow functions with objects
const createPerson = (name, age) => ({ name, age });
const getFullName = (person) => `${person.firstName} ${person.lastName}`;

const person = createPerson('John', 30);
console.log(person); // { name: 'John', age: 30 }

const fullName = getFullName({ firstName: 'John', lastName: 'Doe' });
console.log(fullName); // "John Doe"

// Example 52: Arrow functions with destructuring
const processUser = ({ name, age, city = 'Unknown' }) => {
    return `User: ${name}, Age: ${age}, City: ${city}`;
};

const user = { name: 'John', age: 30 };
console.log(processUser(user)); // "User: John, Age: 30, City: Unknown"

// Example 53: Arrow functions with rest parameters
const sumAll = (...numbers) => numbers.reduce((total, num) => total + num, 0);

console.log(sumAll(1, 2, 3, 4, 5)); // 15
console.log(sumAll(10, 20));         // 30
```

### **Arrow Functions vs Regular Functions**

```javascript
// Example 54: 'this' binding differences
const obj = {
    name: 'Object',
    regularMethod: function() {
        console.log('Regular method:', this.name);
        
        function innerFunction() {
            console.log('Inner function:', this.name); // undefined (or global object)
        }
        innerFunction();
    },
    arrowMethod: function() {
        console.log('Arrow method:', this.name);
        
        const innerArrow = () => {
            console.log('Inner arrow:', this.name); // 'Object' (lexical this)
        };
        innerArrow();
    }
};

obj.regularMethod(); // "Regular method: Object" then "Inner function: undefined"
obj.arrowMethod();   // "Arrow method: Object" then "Inner arrow: Object"

// Example 55: Arrow functions cannot be used as constructors
const Person = (name) => {
    this.name = name; // TypeError: Person is not a constructor
};

// const person = new Person('John'); // This would throw an error

// Regular function can be used as constructor
function PersonRegular(name) {
    this.name = name;
}

const person = new PersonRegular('John');
console.log(person.name); // 'John'

// Example 56: Arrow functions don't have arguments object
function regularFunction() {
    console.log(arguments); // Arguments object
}

const arrowFunction = () => {
    console.log(arguments); // ReferenceError: arguments is not defined
};

regularFunction(1, 2, 3); // [1, 2, 3]
// arrowFunction(1, 2, 3); // Error

// Example 57: Arrow functions don't have prototype property
const regularFunc = function() {};
const arrowFunc = () => {};

console.log(regularFunc.prototype); // { constructor: f }
console.log(arrowFunc.prototype);   // undefined
```

## **6.6 Classes - Object-Oriented Programming**

### **ES6 Class Syntax**

```javascript
// Example 58: Basic class definition
class Person {
    constructor(name, age) {
        this.name = name;
        this.age = age;
    }
    
    greet() {
        return `Hello, I'm ${this.name}`;
    }
    
    getAge() {
        return this.age;
    }
    
    setAge(age) {
        this.age = age;
    }
}

const person = new Person('John', 30);
console.log(person.greet()); // "Hello, I'm John"
console.log(person.getAge()); // 30

// Example 59: Class with static methods
class MathUtils {
    static add(a, b) {
        return a + b;
    }
    
    static multiply(a, b) {
        return a * b;
    }
    
    static PI = 3.14159;
}

console.log(MathUtils.add(2, 3));        // 5
console.log(MathUtils.multiply(4, 5));   // 20
console.log(MathUtils.PI);               // 3.14159

// Example 60: Class inheritance
class Animal {
    constructor(name, species) {
        this.name = name;
        this.species = species;
    }
    
    eat() {
        return `${this.name} is eating`;
    }
    
    sleep() {
        return `${this.name} is sleeping`;
    }
}

class Dog extends Animal {
    constructor(name, breed) {
        super(name, 'Dog'); // Call parent constructor
        this.breed = breed;
    }
    
    bark() {
        return `${this.name} is barking`;
    }
    
    // Override parent method
    eat() {
        return `${this.name} the ${this.breed} is eating dog food`;
    }
}

const dog = new Dog('Buddy', 'Golden Retriever');
console.log(dog.bark()); // "Buddy is barking"
console.log(dog.eat());  // "Buddy the Golden Retriever is eating dog food"
console.log(dog.sleep()); // "Buddy is sleeping"

// Example 61: Class with getters and setters
class Circle {
    constructor(radius) {
        this._radius = radius;
    }
    
    get radius() {
        return this._radius;
    }
    
    set radius(value) {
        if (value < 0) {
            throw new Error('Radius cannot be negative');
        }
        this._radius = value;
    }
    
    get area() {
        return Math.PI * this._radius * this._radius;
    }
    
    get circumference() {
        return 2 * Math.PI * this._radius;
    }
}

const circle = new Circle(5);
console.log(circle.radius);      // 5
console.log(circle.area);        // 78.54
console.log(circle.circumference); // 31.42

circle.radius = 10;
console.log(circle.area);        // 314.16

// Example 62: Private fields (ES2022)
class BankAccount {
    #balance = 0;
    #accountNumber;
    
    constructor(accountNumber, initialBalance = 0) {
        this.#accountNumber = accountNumber;
        this.#balance = initialBalance;
    }
    
    deposit(amount) {
        if (amount > 0) {
            this.#balance += amount;
            return this.#balance;
        }
        throw new Error('Amount must be positive');
    }
    
    withdraw(amount) {
        if (amount > 0 && amount <= this.#balance) {
            this.#balance -= amount;
            return this.#balance;
        }
        throw new Error('Invalid amount or insufficient funds');
    }
    
    getBalance() {
        return this.#balance;
    }
    
    getAccountNumber() {
        return this.#accountNumber;
    }
}

const account = new BankAccount('123456', 1000);
console.log(account.getBalance()); // 1000
account.deposit(500);
console.log(account.getBalance()); // 1500
account.withdraw(200);
console.log(account.getBalance()); // 1300

// Private fields are not accessible from outside
// console.log(account.#balance); // SyntaxError: Private field '#balance' must be declared in an enclosing class
```

## **Follow-up Questions for Topic 6:**

### **Question 1:** "What are the benefits of using template literals over string concatenation?"

**Answer:** 
- **Readability**: Template literals are more readable and maintainable
- **Multi-line strings**: No need for escape characters or concatenation
- **Expression interpolation**: Can embed expressions directly
- **Tagged templates**: Enable powerful string processing functions

### **Question 2:** "What's the difference between spread and rest operators?"

**Answer:** 
- **Spread operator (`...`)**: Expands an iterable (array, object) into individual elements
- **Rest operator (`...`)**: Collects multiple elements into an array or object

**Example:**
```javascript
// Spread
const arr = [1, 2, 3];
const newArr = [...arr, 4, 5]; // [1, 2, 3, 4, 5]

// Rest
function sum(...numbers) {
    return numbers.reduce((a, b) => a + b, 0);
}
```

### **Question 3:** "When should you use arrow functions vs regular functions?"

**Answer:** 
**Use arrow functions when:**
- Writing short, simple functions
- Using array methods (map, filter, etc.)
- Need lexical `this` binding
- Don't need `arguments` object

**Use regular functions when:**
- Creating object methods
- Creating constructor functions
- Need the `arguments` object
- Creating event handlers where `this` should refer to the element

### **Question 4:** "What are the advantages of ES6 classes over constructor functions?"

**Answer:** 
- **Cleaner syntax**: More readable and familiar to developers from other languages
- **Built-in inheritance**: `extends` keyword makes inheritance clearer
- **Static methods**: Easier to define static methods
- **Hoisting**: Classes are hoisted but not initialized (like `let`/`const`)
- **Strict mode**: Classes automatically run in strict mode
- **Better tooling**: Better support in IDEs and debugging tools

---

This completes **Topic 6: ES6+ Features**. The explanations cover all major ES6+ features with practical examples, showing how they improve JavaScript development and when to use each feature.

Would you like me to continue with **Topic 7: Array Methods and Functional Programming** next?


```javascript
// Example 1: Basic array destructuring
const colors = ['red', 'green', 'blue'];
const [first, second, third] = colors;

console.log(first);  // 'red'
console.log(second); // 'green'
console.log(third);  // 'blue'

// Example 2: Skipping elements
const numbers = [1, 2, 3, 4, 5];
const [first, , third, , fifth] = numbers;

console.log(first);  // 1
console.log(third);  // 3
console.log(fifth);  // 5

// Example 3: Default values
const fruits = ['apple'];
const [firstFruit, secondFruit = 'banana', thirdFruit = 'orange'] = fruits;

console.log(firstFruit);  // 'apple'
console.log(secondFruit); // 'banana' (default)
console.log(thirdFruit);  // 'orange' (default)

// Example 4: Rest operator in destructuring
const numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
const [first, second, ...rest] = numbers;

console.log(first);  // 1
console.log(second); // 2
console.log(rest);   // [3, 4, 5, 6, 7, 8, 9, 10]

// Example 5: Swapping variables
let a = 1;
let b = 2;
[a, b] = [b, a];

console.log(a); // 2
console.log(b); // 1

// Example 6: Destructuring function parameters
function processCoordinates([x, y, z = 0]) {
    console.log(`X: ${x}, Y: ${y}, Z: ${z}`);
}

processCoordinates([10, 20]);     // X: 10, Y: 20, Z: 0
processCoordinates([10, 20, 30]); // X: 10, Y: 20, Z: 30

// Example 7: Destructuring with nested arrays
const nested = [1, [2, 3], [4, [5, 6]]];
const [a, [b, c], [d, [e, f]]] = nested;

console.log(a, b, c, d, e, f); // 1 2 3 4 5 6
```

```javascript
// Example 8: Basic object destructuring
const person = {
    name: 'John',
    age: 30,
    city: 'New York',
    country: 'USA'
};

const { name, age, city } = person;

console.log(name); // 'John'
console.log(age);  // 30
console.log(city); // 'New York'

// Example 9: Destructuring with different variable names
const { name: fullName, age: years, city: location } = person;

console.log(fullName); // 'John'
console.log(years);    // 30
console.log(location); // 'New York'

// Example 10: Default values in object destructuring
const { name, age, email = 'no-email@example.com', phone = 'N/A' } = person;

console.log(name);  // 'John'
console.log(age);   // 30
console.log(email); // 'no-email@example.com' (default)
console.log(phone); // 'N/A' (default)

// Example 11: Nested object destructuring
const user = {
    id: 1,
    personalInfo: {
        name: 'John Doe',
        age: 30,
        address: {
            street: '123 Main St',
            city: 'New York',
            zipCode: '10001'
        }
    },
    preferences: {
        theme: 'dark',
        language: 'en'
    }
};

const {
    id,
    personalInfo: {
        name,
        address: { city, zipCode }
    },
    preferences: { theme }
} = user;

console.log(id);      // 1
console.log(name);    // 'John Doe'
console.log(city);    // 'New York'
console.log(zipCode); // '10001'
console.log(theme);   // 'dark'

// Example 12: Destructuring function parameters
function greetUser({ name, age, city = 'Unknown' }) {
    return `Hello ${name}, you are ${age} years old and live in ${city}`;
}

const user = { name: 'John', age: 30 };
console.log(greetUser(user)); // "Hello John, you are 30 years old and live in Unknown"

// Example 13: Destructuring in function return values
function getCoordinates() {
    return { x: 10, y: 20, z: 30 };
}

const { x, y, z } = getCoordinates();
console.log(x, y, z); // 10 20 30

// Example 14: Destructuring with computed property names
const prop = 'name';
const { [prop]: value } = person;
console.log(value); // 'John'

// Example 15: Destructuring with rest operator
const { name, age, ...otherInfo } = person;
console.log(name);      // 'John'
console.log(age);       // 30
console.log(otherInfo); // { city: 'New York', country: 'USA' }
```

```javascript
// Example 16: Basic template literals
const name = 'John';
const age = 30;
const city = 'New York';

// Old way with concatenation
const oldWay = 'Hello, my name is ' + name + ', I am ' + age + ' years old, and I live in ' + city;

// New way with template literals
const newWay = `Hello, my name is ${name}, I am ${age} years old, and I live in ${city}`;

console.log(oldWay); // "Hello, my name is John, I am 30 years old, and I live in New York"
console.log(newWay); // "Hello, my name is John, I am 30 years old, and I live in New York"

// Example 17: Multi-line strings
const multiLineOld = 'This is line 1\n' +
                    'This is line 2\n' +
                    'This is line 3';

const multiLineNew = `This is line 1
This is line 2
This is line 3`;

console.log(multiLineOld);
console.log(multiLineNew);

// Example 18: Expressions in template literals
const a = 10;
const b = 20;

const result = `The sum of ${a} and ${b} is ${a + b}`;
console.log(result); // "The sum of 10 and 20 is 30"

// Example 19: Function calls in template literals
function formatName(firstName, lastName) {
    return `${firstName} ${lastName}`.toUpperCase();
}

const firstName = 'john';
const lastName = 'doe';
const fullName = `Welcome, ${formatName(firstName, lastName)}!`;
console.log(fullName); // "Welcome, JOHN DOE!"

// Example 20: Conditional expressions in template literals
const user = { name: 'John', isAdmin: true, loginCount: 5 };

const message = `Welcome ${user.name}! ${user.isAdmin ? 'You have admin privileges.' : 'You are a regular user.'} You have logged in ${user.loginCount} time${user.loginCount !== 1 ? 's' : ''}.`;

console.log(message); // "Welcome John! You have admin privileges. You have logged in 5 times."
```

```javascript
// Example 21: Basic tagged template literal
function highlight(strings, ...values) {
    return strings.reduce((result, string, i) => {
        const value = values[i] ? `<mark>${values[i]}</mark>` : '';
        return result + string + value;
    }, '');
}

const name = 'John';
const age = 30;
const highlighted = highlight`Hello, my name is ${name} and I am ${age} years old.`;

console.log(highlighted); // "Hello, my name is <mark>John</mark> and I am <mark>30</mark> years old."

// Example 22: SQL query builder with tagged template
function sql(strings, ...values) {
    let query = strings[0];
    for (let i = 0; i < values.length; i++) {
        const value = typeof values[i] === 'string' ? `'${values[i]}'` : values[i];
        query += value + strings[i + 1];
    }
    return query;
}

const tableName = 'users';
const id = 123;
const query = sql`SELECT * FROM ${tableName} WHERE id = ${id}`;
console.log(query); // "SELECT * FROM users WHERE id = 123"

// Example 23: HTML template with tagged template
function html(strings, ...values) {
    return strings.reduce((result, string, i) => {
        const value = values[i] ? escapeHtml(values[i]) : '';
        return result + string + value;
    }, '');
}

function escapeHtml(text) {
    const div = document.createElement('div');
    div.textContent = text;
    return div.innerHTML;
}

const title = 'My Blog Post';
const content = 'This is <script>alert("XSS")</script> dangerous content';
const htmlContent = html`<h1>${title}</h1><p>${content}</p>`;
console.log(htmlContent); // "<h1>My Blog Post</h1><p>This is &lt;script&gt;alert(&quot;XSS&quot;)&lt;/script&gt; dangerous content</p>"

// Example 24: i18n (internationalization) with tagged template
const translations = {
    en: {
        greeting: 'Hello',
        farewell: 'Goodbye'
    },
    es: {
        greeting: 'Hola',
        farewell: 'Adiós'
    }
};

function t(language) {
    return function(strings, ...keys) {
        return strings.reduce((result, string, i) => {
            const key = keys[i];
            const translation = translations[language][key] || key;
            return result + string + translation;
        }, '');
    };
}

const english = t('en');
const spanish = t('es');

const name = 'John';
console.log(english`${'greeting'}, ${name}!`); // "Hello, John!"
console.log(spanish`${'greeting'}, ${name}!`); // "Hola, John!"
```

```javascript
// Example 25: Array spread operator
const arr1 = [1, 2, 3];
const arr2 = [4, 5, 6];
const combined = [...arr1, ...arr2];

console.log(combined); // [1, 2, 3, 4, 5, 6]

// Example 26: Object spread operator
const obj1 = { a: 1, b: 2 };
const obj2 = { c: 3, d: 4 };
const combined = { ...obj1, ...obj2 };

console.log(combined); // { a: 1, b: 2, c: 3, d: 4 }

// Example 27: Spread with property overriding
const defaultConfig = {
    host: 'localhost',
    port: 3000,
    timeout: 5000,
    retries: 3
};

const userConfig = {
    port: 8080,
    timeout: 10000
};

const finalConfig = { ...defaultConfig, ...userConfig };
console.log(finalConfig); // { host: 'localhost', port: 8080, timeout: 10000, retries: 3 }

// Example 28: Spread in function calls
function sum(a, b, c) {
    return a + b + c;
}

const numbers = [1, 2, 3];
const result = sum(...numbers);
console.log(result); // 6

// Example 29: Spread with Math functions
const numbers = [1, 5, 3, 9, 2];
const max = Math.max(...numbers);
const min = Math.min(...numbers);

console.log(max); // 9
console.log(min); // 1

// Example 30: Spread for array copying and modification
const original = [1, 2, 3, 4, 5];
const copy = [...original];
const withNewElement = [...original, 6];
const withElementAtStart = [0, ...original];

console.log(copy);           // [1, 2, 3, 4, 5]
console.log(withNewElement); // [1, 2, 3, 4, 5, 6]
console.log(withElementAtStart); // [0, 1, 2, 3, 4, 5]

// Example 31: Spread for object copying and modification
const original = { name: 'John', age: 30 };
const copy = { ...original };
const withNewProperty = { ...original, city: 'New York' };
const withModifiedProperty = { ...original, age: 31 };

console.log(copy);               // { name: 'John', age: 30 }
console.log(withNewProperty);    // { name: 'John', age: 30, city: 'New York' }
console.log(withModifiedProperty); // { name: 'John', age: 31 }
```

```javascript
// Example 32: Rest operator in function parameters
function sum(...numbers) {
    return numbers.reduce((total, num) => total + num, 0);
}

console.log(sum(1, 2, 3));        // 6
console.log(sum(1, 2, 3, 4, 5)); // 15
console.log(sum());               // 0

// Example 33: Rest operator with other parameters
function greet(greeting, ...names) {
    return `${greeting} ${names.join(', ')}!`;
}

console.log(greet('Hello', 'John', 'Jane', 'Bob')); // "Hello John, Jane, Bob!"

// Example 34: Rest operator in destructuring
const [first, second, ...rest] = [1, 2, 3, 4, 5, 6];
console.log(first);  // 1
console.log(second); // 2
console.log(rest);   // [3, 4, 5, 6]

// Example 35: Rest operator with objects
const { name, age, ...otherInfo } = {
    name: 'John',
    age: 30,
    city: 'New York',
    country: 'USA',
    occupation: 'Developer'
};

console.log(name);      // 'John'
console.log(age);       // 30
console.log(otherInfo); // { city: 'New York', country: 'USA', occupation: 'Developer' }

// Example 36: Rest operator in arrow functions
const multiply = (...numbers) => numbers.reduce((total, num) => total * num, 1);

console.log(multiply(2, 3, 4)); // 24
console.log(multiply(5, 6));    // 30
console.log(multiply(10));      // 10
```

```javascript
// Example 37: Named exports
// math.js
export const PI = 3.14159;
export const E = 2.71828;

export function add(a, b) {
    return a + b;
}

export function multiply(a, b) {
    return a * b;
}

export class Calculator {
    constructor() {
        this.result = 0;
    }
    
    add(num) {
        this.result += num;
        return this;
    }
    
    getResult() {
        return this.result;
    }
}

// Example 38: Default export
// utils.js
export default function formatDate(date) {
    return date.toLocaleDateString();
}

// You can also have both named and default exports
export const VERSION = '1.0.0';
export default function formatDate(date) {
    return date.toLocaleDateString();
}

// Example 39: Importing named exports
// main.js
import { add, multiply, PI, Calculator } from './math.js';

console.log(add(2, 3));        // 5
console.log(multiply(4, 5));   // 20
console.log(PI);               // 3.14159

const calc = new Calculator();
console.log(calc.add(5).add(3).getResult()); // 8

// Example 40: Importing with aliases
import { add as addition, multiply as multiplication } from './math.js';

console.log(addition(2, 3));        // 5
console.log(multiplication(4, 5));  // 20

// Example 41: Importing default export
import formatDate from './utils.js';

const date = new Date();
console.log(formatDate(date)); // "12/25/2023"

// Example 42: Importing everything
import * as math from './math.js';

console.log(math.add(2, 3));        // 5
console.log(math.PI);               // 3.14159
console.log(math.Calculator);       // Calculator class

// Example 43: Mixed imports
import formatDate, { VERSION } from './utils.js';

console.log(formatDate(new Date())); // "12/25/2023"
console.log(VERSION);                // "1.0.0"
```

```javascript
// Example 44: Dynamic import with async/await
async function loadModule() {
    try {
        const math = await import('./math.js');
        console.log(math.add(2, 3)); // 5
    } catch (error) {
        console.error('Failed to load module:', error);
    }
}

loadModule();

// Example 45: Dynamic import with .then()
import('./math.js')
    .then(math => {
        console.log(math.multiply(4, 5)); // 20
    })
    .catch(error => {
        console.error('Failed to load module:', error);
    });

// Example 46: Conditional module loading
async function loadModuleConditionally(shouldLoad) {
    if (shouldLoad) {
        const { heavyFunction } = await import('./heavy-module.js');
        return heavyFunction();
    }
    return 'Module not loaded';
}

loadModuleConditionally(true).then(result => {
    console.log(result);
});

// Example 47: Dynamic import with destructuring
async function loadSpecificFunctions() {
    const { add, multiply } = await import('./math.js');
    return { add, multiply };
}

loadSpecificFunctions().then(({ add, multiply }) => {
    console.log(add(1, 2));      // 3
    console.log(multiply(3, 4)); // 12
});
```

```javascript
// Example 48: Basic arrow function syntax
const add = (a, b) => a + b;
const multiply = (a, b) => a * b;
const square = x => x * x;
const greet = () => 'Hello, World!';

console.log(add(2, 3));        // 5
console.log(multiply(4, 5));   // 20
console.log(square(6));        // 36
console.log(greet());          // "Hello, World!"

// Example 49: Arrow functions with block body
const processArray = (arr) => {
    const result = [];
    for (let i = 0; i < arr.length; i++) {
        result.push(arr[i] * 2);
    }
    return result;
};

console.log(processArray([1, 2, 3, 4, 5])); // [2, 4, 6, 8, 10]

// Example 50: Arrow functions with array methods
const numbers = [1, 2, 3, 4, 5];

const doubled = numbers.map(n => n * 2);
const evens = numbers.filter(n => n % 2 === 0);
const sum = numbers.reduce((acc, n) => acc + n, 0);

console.log(doubled); // [2, 4, 6, 8, 10]
console.log(evens);   // [2, 4]
console.log(sum);     // 15

// Example 51: Arrow functions with objects
const createPerson = (name, age) => ({ name, age });
const getFullName = (person) => `${person.firstName} ${person.lastName}`;

const person = createPerson('John', 30);
console.log(person); // { name: 'John', age: 30 }

const fullName = getFullName({ firstName: 'John', lastName: 'Doe' });
console.log(fullName); // "John Doe"

// Example 52: Arrow functions with destructuring
const processUser = ({ name, age, city = 'Unknown' }) => {
    return `User: ${name}, Age: ${age}, City: ${city}`;
};

const user = { name: 'John', age: 30 };
console.log(processUser(user)); // "User: John, Age: 30, City: Unknown"

// Example 53: Arrow functions with rest parameters
const sumAll = (...numbers) => numbers.reduce((total, num) => total + num, 0);

console.log(sumAll(1, 2, 3, 4, 5)); // 15
console.log(sumAll(10, 20));         // 30
```

```javascript
// Example 54: 'this' binding differences
const obj = {
    name: 'Object',
    regularMethod: function() {
        console.log('Regular method:', this.name);
        
        function innerFunction() {
            console.log('Inner function:', this.name); // undefined (or global object)
        }
        innerFunction();
    },
    arrowMethod: function() {
        console.log('Arrow method:', this.name);
        
        const innerArrow = () => {
            console.log('Inner arrow:', this.name); // 'Object' (lexical this)
        };
        innerArrow();
    }
};

obj.regularMethod(); // "Regular method: Object" then "Inner function: undefined"
obj.arrowMethod();   // "Arrow method: Object" then "Inner arrow: Object"

// Example 55: Arrow functions cannot be used as constructors
const Person = (name) => {
    this.name = name; // TypeError: Person is not a constructor
};

// const person = new Person('John'); // This would throw an error

// Regular function can be used as constructor
function PersonRegular(name) {
    this.name = name;
}

const person = new PersonRegular('John');
console.log(person.name); // 'John'

// Example 56: Arrow functions don't have arguments object
function regularFunction() {
    console.log(arguments); // Arguments object
}

const arrowFunction = () => {
    console.log(arguments); // ReferenceError: arguments is not defined
};

regularFunction(1, 2, 3); // [1, 2, 3]
// arrowFunction(1, 2, 3); // Error

// Example 57: Arrow functions don't have prototype property
const regularFunc = function() {};
const arrowFunc = () => {};

console.log(regularFunc.prototype); // { constructor: f }
console.log(arrowFunc.prototype);   // undefined
```

```javascript
// Example 58: Basic class definition
class Person {
    constructor(name, age) {
        this.name = name;
        this.age = age;
    }
    
    greet() {
        return `Hello, I'm ${this.name}`;
    }
    
    getAge() {
        return this.age;
    }
    
    setAge(age) {
        this.age = age;
    }
}

const person = new Person('John', 30);
console.log(person.greet()); // "Hello, I'm John"
console.log(person.getAge()); // 30

// Example 59: Class with static methods
class MathUtils {
    static add(a, b) {
        return a + b;
    }
    
    static multiply(a, b) {
        return a * b;
    }
    
    static PI = 3.14159;
}

console.log(MathUtils.add(2, 3));        // 5
console.log(MathUtils.multiply(4, 5));   // 20
console.log(MathUtils.PI);               // 3.14159

// Example 60: Class inheritance
class Animal {
    constructor(name, species) {
        this.name = name;
        this.species = species;
    }
    
    eat() {
        return `${this.name} is eating`;
    }
    
    sleep() {
        return `${this.name} is sleeping`;
    }
}

class Dog extends Animal {
    constructor(name, breed) {
        super(name, 'Dog'); // Call parent constructor
        this.breed = breed;
    }
    
    bark() {
        return `${this.name} is barking`;
    }
    
    // Override parent method
    eat() {
        return `${this.name} the ${this.breed} is eating dog food`;
    }
}

const dog = new Dog('Buddy', 'Golden Retriever');
console.log(dog.bark()); // "Buddy is barking"
console.log(dog.eat());  // "Buddy the Golden Retriever is eating dog food"
console.log(dog.sleep()); // "Buddy is sleeping"

// Example 61: Class with getters and setters
class Circle {
    constructor(radius) {
        this._radius = radius;
    }
    
    get radius() {
        return this._radius;
    }
    
    set radius(value) {
        if (value < 0) {
            throw new Error('Radius cannot be negative');
        }
        this._radius = value;
    }
    
    get area() {
        return Math.PI * this._radius * this._radius;
    }
    
    get circumference() {
        return 2 * Math.PI * this._radius;
    }
}

const circle = new Circle(5);
console.log(circle.radius);      // 5
console.log(circle.area);        // 78.54
console.log(circle.circumference); // 31.42

circle.radius = 10;
console.log(circle.area);        // 314.16

// Example 62: Private fields (ES2022)
class BankAccount {
    #balance = 0;
    #accountNumber;
    
    constructor(accountNumber, initialBalance = 0) {
        this.#accountNumber = accountNumber;
        this.#balance = initialBalance;
    }
    
    deposit(amount) {
        if (amount > 0) {
            this.#balance += amount;
            return this.#balance;
        }
        throw new Error('Amount must be positive');
    }
    
    withdraw(amount) {
        if (amount > 0 && amount <= this.#balance) {
            this.#balance -= amount;
            return this.#balance;
        }
        throw new Error('Invalid amount or insufficient funds');
    }
    
    getBalance() {
        return this.#balance;
    }
    
    getAccountNumber() {
        return this.#accountNumber;
    }
}

const account = new BankAccount('123456', 1000);
console.log(account.getBalance()); // 1000
account.deposit(500);
console.log(account.getBalance()); // 1500
account.withdraw(200);
console.log(account.getBalance()); // 1300

// Private fields are not accessible from outside
// console.log(account.#balance); // SyntaxError: Private field '#balance' must be declared in an enclosing class
```

```javascript
// Spread
const arr = [1, 2, 3];
const newArr = [...arr, 4, 5]; // [1, 2, 3, 4, 5]

// Rest
function sum(...numbers) {
    return numbers.reduce((a, b) => a + b, 0);
}
```

```javascript
// Example 1: Basic array destructuring
const colors = ['red', 'green', 'blue'];
const [first, second, third] = colors;

console.log(first);  // 'red'
console.log(second); // 'green'
console.log(third);  // 'blue'

// Example 2: Skipping elements
const numbers = [1, 2, 3, 4, 5];
const [first, , third, , fifth] = numbers;

console.log(first);  // 1
console.log(third);  // 3
console.log(fifth);  // 5

// Example 3: Default values
const fruits = ['apple'];
const [firstFruit, secondFruit = 'banana', thirdFruit = 'orange'] = fruits;

console.log(firstFruit);  // 'apple'
console.log(secondFruit); // 'banana' (default)
console.log(thirdFruit);  // 'orange' (default)

// Example 4: Rest operator in destructuring
const numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
const [first, second, ...rest] = numbers;

console.log(first);  // 1
console.log(second); // 2
console.log(rest);   // [3, 4, 5, 6, 7, 8, 9, 10]

// Example 5: Swapping variables
let a = 1;
let b = 2;
[a, b] = [b, a];

console.log(a); // 2
console.log(b); // 1

// Example 6: Destructuring function parameters
function processCoordinates([x, y, z = 0]) {
    console.log(`X: ${x}, Y: ${y}, Z: ${z}`);
}

processCoordinates([10, 20]);     // X: 10, Y: 20, Z: 0
processCoordinates([10, 20, 30]); // X: 10, Y: 20, Z: 30

// Example 7: Destructuring with nested arrays
const nested = [1, [2, 3], [4, [5, 6]]];
const [a, [b, c], [d, [e, f]]] = nested;

console.log(a, b, c, d, e, f); // 1 2 3 4 5 6
```

```javascript
// Example 8: Basic object destructuring
const person = {
    name: 'John',
    age: 30,
    city: 'New York',
    country: 'USA'
};

const { name, age, city } = person;

console.log(name); // 'John'
console.log(age);  // 30
console.log(city); // 'New York'

// Example 9: Destructuring with different variable names
const { name: fullName, age: years, city: location } = person;

console.log(fullName); // 'John'
console.log(years);    // 30
console.log(location); // 'New York'

// Example 10: Default values in object destructuring
const { name, age, email = 'no-email@example.com', phone = 'N/A' } = person;

console.log(name);  // 'John'
console.log(age);   // 30
console.log(email); // 'no-email@example.com' (default)
console.log(phone); // 'N/A' (default)

// Example 11: Nested object destructuring
const user = {
    id: 1,
    personalInfo: {
        name: 'John Doe',
        age: 30,
        address: {
            street: '123 Main St',
            city: 'New York',
            zipCode: '10001'
        }
    },
    preferences: {
        theme: 'dark',
        language: 'en'
    }
};

const {
    id,
    personalInfo: {
        name,
        address: { city, zipCode }
    },
    preferences: { theme }
} = user;

console.log(id);      // 1
console.log(name);    // 'John Doe'
console.log(city);    // 'New York'
console.log(zipCode); // '10001'
console.log(theme);   // 'dark'

// Example 12: Destructuring function parameters
function greetUser({ name, age, city = 'Unknown' }) {
    return `Hello ${name}, you are ${age} years old and live in ${city}`;
}

const user = { name: 'John', age: 30 };
console.log(greetUser(user)); // "Hello John, you are 30 years old and live in Unknown"

// Example 13: Destructuring in function return values
function getCoordinates() {
    return { x: 10, y: 20, z: 30 };
}

const { x, y, z } = getCoordinates();
console.log(x, y, z); // 10 20 30

// Example 14: Destructuring with computed property names
const prop = 'name';
const { [prop]: value } = person;
console.log(value); // 'John'

// Example 15: Destructuring with rest operator
const { name, age, ...otherInfo } = person;
console.log(name);      // 'John'
console.log(age);       // 30
console.log(otherInfo); // { city: 'New York', country: 'USA' }
```

```javascript
// Example 16: Basic template literals
const name = 'John';
const age = 30;
const city = 'New York';

// Old way with concatenation
const oldWay = 'Hello, my name is ' + name + ', I am ' + age + ' years old, and I live in ' + city;

// New way with template literals
const newWay = `Hello, my name is ${name}, I am ${age} years old, and I live in ${city}`;

console.log(oldWay); // "Hello, my name is John, I am 30 years old, and I live in New York"
console.log(newWay); // "Hello, my name is John, I am 30 years old, and I live in New York"

// Example 17: Multi-line strings
const multiLineOld = 'This is line 1\n' +
                    'This is line 2\n' +
                    'This is line 3';

const multiLineNew = `This is line 1
This is line 2
This is line 3`;

console.log(multiLineOld);
console.log(multiLineNew);

// Example 18: Expressions in template literals
const a = 10;
const b = 20;

const result = `The sum of ${a} and ${b} is ${a + b}`;
console.log(result); // "The sum of 10 and 20 is 30"

// Example 19: Function calls in template literals
function formatName(firstName, lastName) {
    return `${firstName} ${lastName}`.toUpperCase();
}

const firstName = 'john';
const lastName = 'doe';
const fullName = `Welcome, ${formatName(firstName, lastName)}!`;
console.log(fullName); // "Welcome, JOHN DOE!"

// Example 20: Conditional expressions in template literals
const user = { name: 'John', isAdmin: true, loginCount: 5 };

const message = `Welcome ${user.name}! ${user.isAdmin ? 'You have admin privileges.' : 'You are a regular user.'} You have logged in ${user.loginCount} time${user.loginCount !== 1 ? 's' : ''}.`;

console.log(message); // "Welcome John! You have admin privileges. You have logged in 5 times."
```

```javascript
// Example 21: Basic tagged template literal
function highlight(strings, ...values) {
    return strings.reduce((result, string, i) => {
        const value = values[i] ? `<mark>${values[i]}</mark>` : '';
        return result + string + value;
    }, '');
}

const name = 'John';
const age = 30;
const highlighted = highlight`Hello, my name is ${name} and I am ${age} years old.`;

console.log(highlighted); // "Hello, my name is <mark>John</mark> and I am <mark>30</mark> years old."

// Example 22: SQL query builder with tagged template
function sql(strings, ...values) {
    let query = strings[0];
    for (let i = 0; i < values.length; i++) {
        const value = typeof values[i] === 'string' ? `'${values[i]}'` : values[i];
        query += value + strings[i + 1];
    }
    return query;
}

const tableName = 'users';
const id = 123;
const query = sql`SELECT * FROM ${tableName} WHERE id = ${id}`;
console.log(query); // "SELECT * FROM users WHERE id = 123"

// Example 23: HTML template with tagged template
function html(strings, ...values) {
    return strings.reduce((result, string, i) => {
        const value = values[i] ? escapeHtml(values[i]) : '';
        return result + string + value;
    }, '');
}

function escapeHtml(text) {
    const div = document.createElement('div');
    div.textContent = text;
    return div.innerHTML;
}

const title = 'My Blog Post';
const content = 'This is <script>alert("XSS")</script> dangerous content';
const htmlContent = html`<h1>${title}</h1><p>${content}</p>`;
console.log(htmlContent); // "<h1>My Blog Post</h1><p>This is &lt;script&gt;alert(&quot;XSS&quot;)&lt;/script&gt; dangerous content</p>"

// Example 24: i18n (internationalization) with tagged template
const translations = {
    en: {
        greeting: 'Hello',
        farewell: 'Goodbye'
    },
    es: {
        greeting: 'Hola',
        farewell: 'Adiós'
    }
};

function t(language) {
    return function(strings, ...keys) {
        return strings.reduce((result, string, i) => {
            const key = keys[i];
            const translation = translations[language][key] || key;
            return result + string + translation;
        }, '');
    };
}

const english = t('en');
const spanish = t('es');

const name = 'John';
console.log(english`${'greeting'}, ${name}!`); // "Hello, John!"
console.log(spanish`${'greeting'}, ${name}!`); // "Hola, John!"
```

```javascript
// Example 25: Array spread operator
const arr1 = [1, 2, 3];
const arr2 = [4, 5, 6];
const combined = [...arr1, ...arr2];

console.log(combined); // [1, 2, 3, 4, 5, 6]

// Example 26: Object spread operator
const obj1 = { a: 1, b: 2 };
const obj2 = { c: 3, d: 4 };
const combined = { ...obj1, ...obj2 };

console.log(combined); // { a: 1, b: 2, c: 3, d: 4 }

// Example 27: Spread with property overriding
const defaultConfig = {
    host: 'localhost',
    port: 3000,
    timeout: 5000,
    retries: 3
};

const userConfig = {
    port: 8080,
    timeout: 10000
};

const finalConfig = { ...defaultConfig, ...userConfig };
console.log(finalConfig); // { host: 'localhost', port: 8080, timeout: 10000, retries: 3 }

// Example 28: Spread in function calls
function sum(a, b, c) {
    return a + b + c;
}

const numbers = [1, 2, 3];
const result = sum(...numbers);
console.log(result); // 6

// Example 29: Spread with Math functions
const numbers = [1, 5, 3, 9, 2];
const max = Math.max(...numbers);
const min = Math.min(...numbers);

console.log(max); // 9
console.log(min); // 1

// Example 30: Spread for array copying and modification
const original = [1, 2, 3, 4, 5];
const copy = [...original];
const withNewElement = [...original, 6];
const withElementAtStart = [0, ...original];

console.log(copy);           // [1, 2, 3, 4, 5]
console.log(withNewElement); // [1, 2, 3, 4, 5, 6]
console.log(withElementAtStart); // [0, 1, 2, 3, 4, 5]

// Example 31: Spread for object copying and modification
const original = { name: 'John', age: 30 };
const copy = { ...original };
const withNewProperty = { ...original, city: 'New York' };
const withModifiedProperty = { ...original, age: 31 };

console.log(copy);               // { name: 'John', age: 30 }
console.log(withNewProperty);    // { name: 'John', age: 30, city: 'New York' }
console.log(withModifiedProperty); // { name: 'John', age: 31 }
```

```javascript
// Example 32: Rest operator in function parameters
function sum(...numbers) {
    return numbers.reduce((total, num) => total + num, 0);
}

console.log(sum(1, 2, 3));        // 6
console.log(sum(1, 2, 3, 4, 5)); // 15
console.log(sum());               // 0

// Example 33: Rest operator with other parameters
function greet(greeting, ...names) {
    return `${greeting} ${names.join(', ')}!`;
}

console.log(greet('Hello', 'John', 'Jane', 'Bob')); // "Hello John, Jane, Bob!"

// Example 34: Rest operator in destructuring
const [first, second, ...rest] = [1, 2, 3, 4, 5, 6];
console.log(first);  // 1
console.log(second); // 2
console.log(rest);   // [3, 4, 5, 6]

// Example 35: Rest operator with objects
const { name, age, ...otherInfo } = {
    name: 'John',
    age: 30,
    city: 'New York',
    country: 'USA',
    occupation: 'Developer'
};

console.log(name);      // 'John'
console.log(age);       // 30
console.log(otherInfo); // { city: 'New York', country: 'USA', occupation: 'Developer' }

// Example 36: Rest operator in arrow functions
const multiply = (...numbers) => numbers.reduce((total, num) => total * num, 1);

console.log(multiply(2, 3, 4)); // 24
console.log(multiply(5, 6));    // 30
console.log(multiply(10));      // 10
```

```javascript
// Example 37: Named exports
// math.js
export const PI = 3.14159;
export const E = 2.71828;

export function add(a, b) {
    return a + b;
}

export function multiply(a, b) {
    return a * b;
}

export class Calculator {
    constructor() {
        this.result = 0;
    }
    
    add(num) {
        this.result += num;
        return this;
    }
    
    getResult() {
        return this.result;
    }
}

// Example 38: Default export
// utils.js
export default function formatDate(date) {
    return date.toLocaleDateString();
}

// You can also have both named and default exports
export const VERSION = '1.0.0';
export default function formatDate(date) {
    return date.toLocaleDateString();
}

// Example 39: Importing named exports
// main.js
import { add, multiply, PI, Calculator } from './math.js';

console.log(add(2, 3));        // 5
console.log(multiply(4, 5));   // 20
console.log(PI);               // 3.14159

const calc = new Calculator();
console.log(calc.add(5).add(3).getResult()); // 8

// Example 40: Importing with aliases
import { add as addition, multiply as multiplication } from './math.js';

console.log(addition(2, 3));        // 5
console.log(multiplication(4, 5));  // 20

// Example 41: Importing default export
import formatDate from './utils.js';

const date = new Date();
console.log(formatDate(date)); // "12/25/2023"

// Example 42: Importing everything
import * as math from './math.js';

console.log(math.add(2, 3));        // 5
console.log(math.PI);               // 3.14159
console.log(math.Calculator);       // Calculator class

// Example 43: Mixed imports
import formatDate, { VERSION } from './utils.js';

console.log(formatDate(new Date())); // "12/25/2023"
console.log(VERSION);                // "1.0.0"
```

```javascript
// Example 44: Dynamic import with async/await
async function loadModule() {
    try {
        const math = await import('./math.js');
        console.log(math.add(2, 3)); // 5
    } catch (error) {
        console.error('Failed to load module:', error);
    }
}

loadModule();

// Example 45: Dynamic import with .then()
import('./math.js')
    .then(math => {
        console.log(math.multiply(4, 5)); // 20
    })
    .catch(error => {
        console.error('Failed to load module:', error);
    });

// Example 46: Conditional module loading
async function loadModuleConditionally(shouldLoad) {
    if (shouldLoad) {
        const { heavyFunction } = await import('./heavy-module.js');
        return heavyFunction();
    }
    return 'Module not loaded';
}

loadModuleConditionally(true).then(result => {
    console.log(result);
});

// Example 47: Dynamic import with destructuring
async function loadSpecificFunctions() {
    const { add, multiply } = await import('./math.js');
    return { add, multiply };
}

loadSpecificFunctions().then(({ add, multiply }) => {
    console.log(add(1, 2));      // 3
    console.log(multiply(3, 4)); // 12
});
```

```javascript
// Example 48: Basic arrow function syntax
const add = (a, b) => a + b;
const multiply = (a, b) => a * b;
const square = x => x * x;
const greet = () => 'Hello, World!';

console.log(add(2, 3));        // 5
console.log(multiply(4, 5));   // 20
console.log(square(6));        // 36
console.log(greet());          // "Hello, World!"

// Example 49: Arrow functions with block body
const processArray = (arr) => {
    const result = [];
    for (let i = 0; i < arr.length; i++) {
        result.push(arr[i] * 2);
    }
    return result;
};

console.log(processArray([1, 2, 3, 4, 5])); // [2, 4, 6, 8, 10]

// Example 50: Arrow functions with array methods
const numbers = [1, 2, 3, 4, 5];

const doubled = numbers.map(n => n * 2);
const evens = numbers.filter(n => n % 2 === 0);
const sum = numbers.reduce((acc, n) => acc + n, 0);

console.log(doubled); // [2, 4, 6, 8, 10]
console.log(evens);   // [2, 4]
console.log(sum);     // 15

// Example 51: Arrow functions with objects
const createPerson = (name, age) => ({ name, age });
const getFullName = (person) => `${person.firstName} ${person.lastName}`;

const person = createPerson('John', 30);
console.log(person); // { name: 'John', age: 30 }

const fullName = getFullName({ firstName: 'John', lastName: 'Doe' });
console.log(fullName); // "John Doe"

// Example 52: Arrow functions with destructuring
const processUser = ({ name, age, city = 'Unknown' }) => {
    return `User: ${name}, Age: ${age}, City: ${city}`;
};

const user = { name: 'John', age: 30 };
console.log(processUser(user)); // "User: John, Age: 30, City: Unknown"

// Example 53: Arrow functions with rest parameters
const sumAll = (...numbers) => numbers.reduce((total, num) => total + num, 0);

console.log(sumAll(1, 2, 3, 4, 5)); // 15
console.log(sumAll(10, 20));         // 30
```

```javascript
// Example 54: 'this' binding differences
const obj = {
    name: 'Object',
    regularMethod: function() {
        console.log('Regular method:', this.name);
        
        function innerFunction() {
            console.log('Inner function:', this.name); // undefined (or global object)
        }
        innerFunction();
    },
    arrowMethod: function() {
        console.log('Arrow method:', this.name);
        
        const innerArrow = () => {
            console.log('Inner arrow:', this.name); // 'Object' (lexical this)
        };
        innerArrow();
    }
};

obj.regularMethod(); // "Regular method: Object" then "Inner function: undefined"
obj.arrowMethod();   // "Arrow method: Object" then "Inner arrow: Object"

// Example 55: Arrow functions cannot be used as constructors
const Person = (name) => {
    this.name = name; // TypeError: Person is not a constructor
};

// const person = new Person('John'); // This would throw an error

// Regular function can be used as constructor
function PersonRegular(name) {
    this.name = name;
}

const person = new PersonRegular('John');
console.log(person.name); // 'John'

// Example 56: Arrow functions don't have arguments object
function regularFunction() {
    console.log(arguments); // Arguments object
}

const arrowFunction = () => {
    console.log(arguments); // ReferenceError: arguments is not defined
};

regularFunction(1, 2, 3); // [1, 2, 3]
// arrowFunction(1, 2, 3); // Error

// Example 57: Arrow functions don't have prototype property
const regularFunc = function() {};
const arrowFunc = () => {};

console.log(regularFunc.prototype); // { constructor: f }
console.log(arrowFunc.prototype);   // undefined
```

```javascript
// Example 58: Basic class definition
class Person {
    constructor(name, age) {
        this.name = name;
        this.age = age;
    }
    
    greet() {
        return `Hello, I'm ${this.name}`;
    }
    
    getAge() {
        return this.age;
    }
    
    setAge(age) {
        this.age = age;
    }
}

const person = new Person('John', 30);
console.log(person.greet()); // "Hello, I'm John"
console.log(person.getAge()); // 30

// Example 59: Class with static methods
class MathUtils {
    static add(a, b) {
        return a + b;
    }
    
    static multiply(a, b) {
        return a * b;
    }
    
    static PI = 3.14159;
}

console.log(MathUtils.add(2, 3));        // 5
console.log(MathUtils.multiply(4, 5));   // 20
console.log(MathUtils.PI);               // 3.14159

// Example 60: Class inheritance
class Animal {
    constructor(name, species) {
        this.name = name;
        this.species = species;
    }
    
    eat() {
        return `${this.name} is eating`;
    }
    
    sleep() {
        return `${this.name} is sleeping`;
    }
}

class Dog extends Animal {
    constructor(name, breed) {
        super(name, 'Dog'); // Call parent constructor
        this.breed = breed;
    }
    
    bark() {
        return `${this.name} is barking`;
    }
    
    // Override parent method
    eat() {
        return `${this.name} the ${this.breed} is eating dog food`;
    }
}

const dog = new Dog('Buddy', 'Golden Retriever');
console.log(dog.bark()); // "Buddy is barking"
console.log(dog.eat());  // "Buddy the Golden Retriever is eating dog food"
console.log(dog.sleep()); // "Buddy is sleeping"

// Example 61: Class with getters and setters
class Circle {
    constructor(radius) {
        this._radius = radius;
    }
    
    get radius() {
        return this._radius;
    }
    
    set radius(value) {
        if (value < 0) {
            throw new Error('Radius cannot be negative');
        }
        this._radius = value;
    }
    
    get area() {
        return Math.PI * this._radius * this._radius;
    }
    
    get circumference() {
        return 2 * Math.PI * this._radius;
    }
}

const circle = new Circle(5);
console.log(circle.radius);      // 5
console.log(circle.area);        // 78.54
console.log(circle.circumference); // 31.42

circle.radius = 10;
console.log(circle.area);        // 314.16

// Example 62: Private fields (ES2022)
class BankAccount {
    #balance = 0;
    #accountNumber;
    
    constructor(accountNumber, initialBalance = 0) {
        this.#accountNumber = accountNumber;
        this.#balance = initialBalance;
    }
    
    deposit(amount) {
        if (amount > 0) {
            this.#balance += amount;
            return this.#balance;
        }
        throw new Error('Amount must be positive');
    }
    
    withdraw(amount) {
        if (amount > 0 && amount <= this.#balance) {
            this.#balance -= amount;
            return this.#balance;
        }
        throw new Error('Invalid amount or insufficient funds');
    }
    
    getBalance() {
        return this.#balance;
    }
    
    getAccountNumber() {
        return this.#accountNumber;
    }
}

const account = new BankAccount('123456', 1000);
console.log(account.getBalance()); // 1000
account.deposit(500);
console.log(account.getBalance()); // 1500
account.withdraw(200);
console.log(account.getBalance()); // 1300

// Private fields are not accessible from outside
// console.log(account.#balance); // SyntaxError: Private field '#balance' must be declared in an enclosing class
```

```javascript
// Spread
const arr = [1, 2, 3];
const newArr = [...arr, 4, 5]; // [1, 2, 3, 4, 5]

// Rest
function sum(...numbers) {
    return numbers.reduce((a, b) => a + b, 0);
}
```

# **TOPIC 7: ARRAY METHODS AND FUNCTIONAL PROGRAMMING**

## **7.1 Essential Array Methods - Deep Dive**

### **Transformation Methods**

#### **map() - Transform Each Element**

```javascript
// Example 1: Basic map() usage
const numbers = [1, 2, 3, 4, 5];
const doubled = numbers.map(num => num * 2);
console.log(doubled); // [2, 4, 6, 8, 10]

// Example 2: map() with objects
const users = [
    { id: 1, name: 'John', age: 30 },
    { id: 2, name: 'Jane', age: 25 },
    { id: 3, name: 'Bob', age: 35 }
];

const names = users.map(user => user.name);
console.log(names); // ['John', 'Jane', 'Bob']

const userCards = users.map(user => ({
    title: user.name,
    subtitle: `Age: ${user.age}`,
    id: user.id
}));
console.log(userCards);
// [
//   { title: 'John', subtitle: 'Age: 30', id: 1 },
//   { title: 'Jane', subtitle: 'Age: 25', id: 2 },
//   { title: 'Bob', subtitle: 'Age: 35', id: 3 }
// ]

// Example 3: map() with index
const fruits = ['apple', 'banana', 'orange'];
const indexedFruits = fruits.map((fruit, index) => `${index + 1}. ${fruit}`);
console.log(indexedFruits); // ['1. apple', '2. banana', '3. orange']

// Example 4: map() with this context
const calculator = {
    multiplier: 2,
    multiply: function(numbers) {
        return numbers.map(function(num) {
            return num * this.multiplier;
        }, this); // Pass 'this' context
    }
};

console.log(calculator.multiply([1, 2, 3])); // [2, 4, 6]

// Example 5: map() with arrow functions (lexical this)
const calculatorArrow = {
    multiplier: 3,
    multiply: function(numbers) {
        return numbers.map(num => num * this.multiplier);
    }
};

console.log(calculatorArrow.multiply([1, 2, 3])); // [3, 6, 9]

// Example 6: map() for data transformation
const products = [
    { name: 'Laptop', price: 1000, category: 'Electronics' },
    { name: 'Book', price: 20, category: 'Education' },
    { name: 'Phone', price: 800, category: 'Electronics' }
];

const productSummaries = products.map(product => ({
    ...product,
    priceWithTax: product.price * 1.1,
    isExpensive: product.price > 500
}));

console.log(productSummaries);
// [
//   { name: 'Laptop', price: 1000, category: 'Electronics', priceWithTax: 1100, isExpensive: true },
//   { name: 'Book', price: 20, category: 'Education', priceWithTax: 22, isExpensive: false },
//   { name: 'Phone', price: 800, category: 'Electronics', priceWithTax: 880, isExpensive: true }
// ]
```

#### **filter() - Select Elements**

```javascript
// Example 7: Basic filter() usage
const numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
const evens = numbers.filter(num => num % 2 === 0);
console.log(evens); // [2, 4, 6, 8, 10]

// Example 8: filter() with objects
const users = [
    { id: 1, name: 'John', age: 30, active: true },
    { id: 2, name: 'Jane', age: 25, active: false },
    { id: 3, name: 'Bob', age: 35, active: true },
    { id: 4, name: 'Alice', age: 20, active: true }
];

const activeUsers = users.filter(user => user.active);
console.log(activeUsers); // [{ id: 1, name: 'John', age: 30, active: true }, ...]

const adults = users.filter(user => user.age >= 25);
console.log(adults); // [{ id: 1, name: 'John', age: 30, active: true }, ...]

// Example 9: Complex filtering
const products = [
    { name: 'Laptop', price: 1000, category: 'Electronics', inStock: true },
    { name: 'Book', price: 20, category: 'Education', inStock: false },
    { name: 'Phone', price: 800, category: 'Electronics', inStock: true },
    { name: 'Pen', price: 5, category: 'Office', inStock: true }
];

const availableElectronics = products.filter(product => 
    product.category === 'Electronics' && product.inStock
);
console.log(availableElectronics); // [{ name: 'Laptop', ... }, { name: 'Phone', ... }]

// Example 10: filter() with index
const numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
const evenIndexed = numbers.filter((num, index) => index % 2 === 0);
console.log(evenIndexed); // [1, 3, 5, 7, 9]

// Example 11: filter() for removing falsy values
const mixedValues = [0, 1, false, 2, '', 3, null, undefined, 4, NaN];
const truthyValues = mixedValues.filter(Boolean);
console.log(truthyValues); // [1, 2, 3, 4]

// Example 12: filter() for unique values
const numbers = [1, 2, 2, 3, 3, 3, 4, 4, 4, 4];
const unique = numbers.filter((num, index, arr) => arr.indexOf(num) === index);
console.log(unique); // [1, 2, 3, 4]
```

#### **reduce() - Accumulate Values**

```javascript
// Example 13: Basic reduce() usage
const numbers = [1, 2, 3, 4, 5];
const sum = numbers.reduce((acc, num) => acc + num, 0);
console.log(sum); // 15

// Example 14: reduce() without initial value
const numbers = [1, 2, 3, 4, 5];
const sum = numbers.reduce((acc, num) => acc + num);
console.log(sum); // 15

// Example 15: reduce() for finding maximum
const numbers = [1, 5, 3, 9, 2, 8, 4];
const max = numbers.reduce((acc, num) => Math.max(acc, num));
console.log(max); // 9

// Example 16: reduce() for counting occurrences
const fruits = ['apple', 'banana', 'apple', 'orange', 'banana', 'apple'];
const fruitCount = fruits.reduce((acc, fruit) => {
    acc[fruit] = (acc[fruit] || 0) + 1;
    return acc;
}, {});
console.log(fruitCount); // { apple: 3, banana: 2, orange: 1 }

// Example 17: reduce() for grouping
const users = [
    { name: 'John', age: 30, department: 'IT' },
    { name: 'Jane', age: 25, department: 'HR' },
    { name: 'Bob', age: 35, department: 'IT' },
    { name: 'Alice', age: 28, department: 'Finance' }
];

const groupedByDept = users.reduce((acc, user) => {
    const dept = user.department;
    if (!acc[dept]) {
        acc[dept] = [];
    }
    acc[dept].push(user);
    return acc;
}, {});

console.log(groupedByDept);
// {
//   IT: [{ name: 'John', age: 30, department: 'IT' }, { name: 'Bob', age: 35, department: 'IT' }],
//   HR: [{ name: 'Jane', age: 25, department: 'HR' }],
//   Finance: [{ name: 'Alice', age: 28, department: 'Finance' }]
// }

// Example 18: reduce() for flattening arrays
const nested = [[1, 2], [3, 4], [5, 6]];
const flattened = nested.reduce((acc, arr) => acc.concat(arr), []);
console.log(flattened); // [1, 2, 3, 4, 5, 6]

// Example 19: reduce() for creating objects
const keyValuePairs = [
    ['name', 'John'],
    ['age', 30],
    ['city', 'New York']
];

const obj = keyValuePairs.reduce((acc, [key, value]) => {
    acc[key] = value;
    return acc;
}, {});
console.log(obj); // { name: 'John', age: 30, city: 'New York' }

// Example 20: reduce() for complex transformations
const orders = [
    { id: 1, items: [{ name: 'Laptop', price: 1000, quantity: 1 }] },
    { id: 2, items: [{ name: 'Mouse', price: 25, quantity: 2 }, { name: 'Keyboard', price: 75, quantity: 1 }] },
    { id: 3, items: [{ name: 'Monitor', price: 300, quantity: 1 }] }
];

const totalRevenue = orders.reduce((acc, order) => {
    const orderTotal = order.items.reduce((orderAcc, item) => {
        return orderAcc + (item.price * item.quantity);
    }, 0);
    return acc + orderTotal;
}, 0);

console.log(totalRevenue); // 1425
```

### **Search and Test Methods**

#### **find() and findIndex()**

```javascript
// Example 21: find() - returns first matching element
const users = [
    { id: 1, name: 'John', age: 30, active: true },
    { id: 2, name: 'Jane', age: 25, active: false },
    { id: 3, name: 'Bob', age: 35, active: true }
];

const user = users.find(user => user.age > 30);
console.log(user); // { id: 3, name: 'Bob', age: 35, active: true }

const inactiveUser = users.find(user => !user.active);
console.log(inactiveUser); // { id: 2, name: 'Jane', age: 25, active: false }

// Example 22: findIndex() - returns index of first matching element
const numbers = [1, 5, 3, 9, 2, 8, 4];
const index = numbers.findIndex(num => num > 5);
console.log(index); // 3 (index of 9)

const userIndex = users.findIndex(user => user.name === 'Bob');
console.log(userIndex); // 2

// Example 23: find() with complex conditions
const products = [
    { name: 'Laptop', price: 1000, category: 'Electronics', inStock: true },
    { name: 'Book', price: 20, category: 'Education', inStock: false },
    { name: 'Phone', price: 800, category: 'Electronics', inStock: true }
];

const expensiveElectronics = products.find(product => 
    product.category === 'Electronics' && product.price > 500
);
console.log(expensiveElectronics); // { name: 'Laptop', price: 1000, ... }
```

#### **some() and every()**

```javascript
// Example 24: some() - returns true if any element passes test
const numbers = [1, 2, 3, 4, 5];
const hasEven = numbers.some(num => num % 2 === 0);
console.log(hasEven); // true

const hasNegative = numbers.some(num => num < 0);
console.log(hasNegative); // false

// Example 25: every() - returns true if all elements pass test
const numbers = [2, 4, 6, 8, 10];
const allEven = numbers.every(num => num % 2 === 0);
console.log(allEven); // true

const allPositive = numbers.every(num => num > 0);
console.log(allPositive); // true

// Example 26: some() and every() with objects
const users = [
    { name: 'John', age: 30, active: true },
    { name: 'Jane', age: 25, active: true },
    { name: 'Bob', age: 35, active: true }
];

const hasActiveUser = users.some(user => user.active);
console.log(hasActiveUser); // true

const allAdults = users.every(user => user.age >= 18);
console.log(allAdults); // true

const allActive = users.every(user => user.active);
console.log(allActive); // true
```

### **Iteration Methods**

#### **forEach() - Execute for Each Element**

```javascript
// Example 27: Basic forEach() usage
const numbers = [1, 2, 3, 4, 5];
numbers.forEach(num => console.log(num * 2));
// 2, 4, 6, 8, 10

// Example 28: forEach() with index
const fruits = ['apple', 'banana', 'orange'];
fruits.forEach((fruit, index) => {
    console.log(`${index + 1}. ${fruit}`);
});
// 1. apple
// 2. banana
// 3. orange

// Example 29: forEach() with objects
const users = [
    { name: 'John', age: 30 },
    { name: 'Jane', age: 25 },
    { name: 'Bob', age: 35 }
];

users.forEach(user => {
    console.log(`${user.name} is ${user.age} years old`);
});
// John is 30 years old
// Jane is 25 years old
// Bob is 35 years old

// Example 30: forEach() vs map() - side effects vs transformation
const numbers = [1, 2, 3, 4, 5];

// forEach() - for side effects
const doubled = [];
numbers.forEach(num => {
    doubled.push(num * 2);
});
console.log(doubled); // [2, 4, 6, 8, 10]

// map() - for transformation
const doubledMap = numbers.map(num => num * 2);
console.log(doubledMap); // [2, 4, 6, 8, 10]

// Example 31: forEach() with this context
const calculator = {
    multiplier: 2,
    multiply: function(numbers) {
        numbers.forEach(function(num) {
            console.log(num * this.multiplier);
        }, this); // Pass 'this' context
    }
};

calculator.multiply([1, 2, 3]); // 2, 4, 6
```

## **7.2 Functional Programming Concepts**

### **Pure Functions**

```javascript
// Example 32: Pure function - same input always produces same output
function add(a, b) {
    return a + b;
}

console.log(add(2, 3)); // 5 (always)
console.log(add(2, 3)); // 5 (always)

// Example 33: Impure function - depends on external state
let counter = 0;
function impureAdd(a, b) {
    counter++;
    return a + b + counter;
}

console.log(impureAdd(2, 3)); // 6 (first call)
console.log(impureAdd(2, 3)); // 7 (second call - different result!)

// Example 34: Pure function with objects
function updateUser(user, newAge) {
    return {
        ...user,
        age: newAge
    };
}

const user = { name: 'John', age: 30 };
const updatedUser = updateUser(user, 31);
console.log(user);        // { name: 'John', age: 30 } (unchanged)
console.log(updatedUser); // { name: 'John', age: 31 } (new object)

// Example 35: Pure function for array operations
function addToArray(arr, item) {
    return [...arr, item];
}

function removeFromArray(arr, index) {
    return arr.filter((_, i) => i !== index);
}

const numbers = [1, 2, 3];
const newNumbers = addToArray(numbers, 4);
console.log(numbers);     // [1, 2, 3] (unchanged)
console.log(newNumbers);  // [1, 2, 3, 4] (new array)
```

### **Immutability**

```javascript
// Example 36: Immutable array operations
const original = [1, 2, 3, 4, 5];

// Adding elements
const withNewElement = [...original, 6];
const withElementAtStart = [0, ...original];

// Removing elements
const withoutFirst = original.slice(1);
const withoutLast = original.slice(0, -1);
const withoutMiddle = [...original.slice(0, 2), ...original.slice(3)];

// Updating elements
const withUpdatedElement = original.map((num, index) => 
    index === 2 ? num * 10 : num
);

console.log(original);           // [1, 2, 3, 4, 5] (unchanged)
console.log(withNewElement);     // [1, 2, 3, 4, 5, 6]
console.log(withElementAtStart); // [0, 1, 2, 3, 4, 5]
console.log(withoutFirst);       // [2, 3, 4, 5]
console.log(withoutLast);        // [1, 2, 3, 4]
console.log(withoutMiddle);      // [1, 2, 4, 5]
console.log(withUpdatedElement); // [1, 2, 30, 4, 5]

// Example 37: Immutable object operations
const original = { name: 'John', age: 30, city: 'New York' };

// Adding properties
const withNewProperty = { ...original, occupation: 'Developer' };

// Updating properties
const withUpdatedAge = { ...original, age: 31 };

// Removing properties
const { age, ...withoutAge } = original;

// Nested object updates
const user = {
    name: 'John',
    address: {
        street: '123 Main St',
        city: 'New York',
        zipCode: '10001'
    }
};

const updatedUser = {
    ...user,
    address: {
        ...user.address,
        city: 'Boston'
    }
};

console.log(original);        // { name: 'John', age: 30, city: 'New York' } (unchanged)
console.log(withNewProperty); // { name: 'John', age: 30, city: 'New York', occupation: 'Developer' }
console.log(withUpdatedAge);  // { name: 'John', age: 31, city: 'New York' }
console.log(withoutAge);      // { name: 'John', city: 'New York' }
console.log(updatedUser);     // { name: 'John', address: { street: '123 Main St', city: 'Boston', zipCode: '10001' } }
```

### **Higher-Order Functions**

```javascript
// Example 38: Functions that take functions as arguments
function withLogging(fn) {
    return function(...args) {
        console.log(`Calling function with arguments:`, args);
        const result = fn(...args);
        console.log(`Function returned:`, result);
        return result;
    };
}

const add = (a, b) => a + b;
const loggedAdd = withLogging(add);

console.log(loggedAdd(2, 3)); // Logs arguments and result, then returns 5

// Example 39: Functions that return functions
function createMultiplier(multiplier) {
    return function(number) {
        return number * multiplier;
    };
}

const double = createMultiplier(2);
const triple = createMultiplier(3);

console.log(double(5)); // 10
console.log(triple(5)); // 15

// Example 40: Array method as higher-order function
function createFilter(predicate) {
    return function(array) {
        return array.filter(predicate);
    };
}

const isEven = num => num % 2 === 0;
const isOdd = num => num % 2 !== 0;

const filterEven = createFilter(isEven);
const filterOdd = createFilter(isOdd);

const numbers = [1, 2, 3, 4, 5, 6];
console.log(filterEven(numbers)); // [2, 4, 6]
console.log(filterOdd(numbers));  // [1, 3, 5]

// Example 41: Function composition
function compose(f, g) {
    return function(x) {
        return f(g(x));
    };
}

const addOne = x => x + 1;
const multiplyByTwo = x => x * 2;

const addOneThenMultiplyByTwo = compose(multiplyByTwo, addOne);
console.log(addOneThenMultiplyByTwo(5)); // 12 (5 + 1 = 6, 6 * 2 = 12)

// Example 42: Pipeline with reduce
function pipe(...functions) {
    return function(value) {
        return functions.reduce((acc, fn) => fn(acc), value);
    };
}

const addOne = x => x + 1;
const multiplyByTwo = x => x * 2;
const square = x => x * x;

const pipeline = pipe(addOne, multiplyByTwo, square);
console.log(pipeline(5)); // 144 ((5 + 1) * 2 = 12, 12 * 12 = 144)
```

### **Currying and Partial Application**

```javascript
// Example 43: Basic currying
function add(a) {
    return function(b) {
        return a + b;
    };
}

const addFive = add(5);
console.log(addFive(3)); // 8

// Example 44: Arrow function currying
const add = a => b => a + b;
const multiply = a => b => a * b;

const addFive = add(5);
const multiplyByThree = multiply(3);

console.log(addFive(3));        // 8
console.log(multiplyByThree(4)); // 12

// Example 45: Generic curry function
function curry(fn) {
    return function curried(...args) {
        if (args.length >= fn.length) {
            return fn.apply(this, args);
        } else {
            return function(...nextArgs) {
                return curried.apply(this, args.concat(nextArgs));
            };
        }
    };
}

function addThree(a, b, c) {
    return a + b + c;
}

const curriedAddThree = curry(addThree);
console.log(curriedAddThree(1)(2)(3)); // 6
console.log(curriedAddThree(1, 2)(3)); // 6
console.log(curriedAddThree(1)(2, 3)); // 6

// Example 46: Partial application
function partial(fn, ...presetArgs) {
    return function(...laterArgs) {
        return fn(...presetArgs, ...laterArgs);
    };
}

function greet(greeting, name, punctuation) {
    return `${greeting} ${name}${punctuation}`;
}

const sayHello = partial(greet, 'Hello');
const sayHelloToJohn = partial(greet, 'Hello', 'John');

console.log(sayHello('Jane', '!'));     // "Hello Jane!"
console.log(sayHelloToJohn('!'));       // "Hello John!"
console.log(sayHelloToJohn('?'));       // "Hello John?"

// Example 47: Practical currying example
function createValidator(rules) {
    return function validate(data) {
        return rules.every(rule => rule(data));
    };
}

const isString = data => typeof data === 'string';
const isNotEmpty = data => data.length > 0;
const isEmail = data => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(data);

const validateEmail = createValidator([isString, isNotEmpty, isEmail]);

console.log(validateEmail('test@example.com')); // true
console.log(validateEmail('invalid-email'));    // false
console.log(validateEmail(''));                 // false
```

## **7.3 Advanced Array Methods**

### **flat() and flatMap()**

```javascript
// Example 48: flat() - flattening nested arrays
const nested = [1, [2, 3], [4, [5, 6]]];
const flattened = nested.flat();
console.log(flattened); // [1, 2, 3, 4, [5, 6]]

const fullyFlattened = nested.flat(2);
console.log(fullyFlattened); // [1, 2, 3, 4, 5, 6]

// Example 49: flatMap() - map then flatten
const sentences = ['Hello world', 'How are you', 'JavaScript is great'];
const words = sentences.flatMap(sentence => sentence.split(' '));
console.log(words); // ['Hello', 'world', 'How', 'are', 'you', 'JavaScript', 'is', 'great']

// Example 50: flatMap() for filtering and mapping
const numbers = [1, 2, 3, 4, 5];
const doubledEvens = numbers.flatMap(num => 
    num % 2 === 0 ? [num * 2] : []
);
console.log(doubledEvens); // [4, 8]

// Example 51: flatMap() with objects
const users = [
    { name: 'John', hobbies: ['reading', 'coding'] },
    { name: 'Jane', hobbies: ['painting', 'cooking'] }
];

const allHobbies = users.flatMap(user => 
    user.hobbies.map(hobby => ({ user: user.name, hobby }))
);
console.log(allHobbies);
// [
//   { user: 'John', hobby: 'reading' },
//   { user: 'John', hobby: 'coding' },
//   { user: 'Jane', hobby: 'painting' },
//   { user: 'Jane', hobby: 'cooking' }
// ]
```

### **sort() and reverse()**

```javascript
// Example 52: sort() with numbers
const numbers = [3, 1, 4, 1, 5, 9, 2, 6];
numbers.sort((a, b) => a - b);
console.log(numbers); // [1, 1, 2, 3, 4, 5, 6, 9]

numbers.sort((a, b) => b - a);
console.log(numbers); // [9, 6, 5, 4, 3, 2, 1, 1]

// Example 53: sort() with strings
const fruits = ['banana', 'apple', 'cherry', 'date'];
fruits.sort();
console.log(fruits); // ['apple', 'banana', 'cherry', 'date']

fruits.sort((a, b) => b.localeCompare(a));
console.log(fruits); // ['date', 'cherry', 'banana', 'apple']

// Example 54: sort() with objects
const users = [
    { name: 'John', age: 30 },
    { name: 'Jane', age: 25 },
    { name: 'Bob', age: 35 }
];

users.sort((a, b) => a.age - b.age);
console.log(users); // [{ name: 'Jane', age: 25 }, { name: 'John', age: 30 }, { name: 'Bob', age: 35 }]

users.sort((a, b) => a.name.localeCompare(b.name));
console.log(users); // [{ name: 'Bob', age: 35 }, { name: 'Jane', age: 25 }, { name: 'John', age: 30 }]

// Example 55: reverse() - reverses array in place
const numbers = [1, 2, 3, 4, 5];
numbers.reverse();
console.log(numbers); // [5, 4, 3, 2, 1]

// Example 56: Creating a reversed copy
const numbers = [1, 2, 3, 4, 5];
const reversed = [...numbers].reverse();
console.log(numbers);  // [1, 2, 3, 4, 5] (unchanged)
console.log(reversed); // [5, 4, 3, 2, 1]
```

### **slice() and splice()**

```javascript
// Example 57: slice() - creates a shallow copy
const numbers = [1, 2, 3, 4, 5];
const sliced = numbers.slice(1, 4);
console.log(sliced); // [2, 3, 4]
console.log(numbers); // [1, 2, 3, 4, 5] (unchanged)

// Example 58: slice() with negative indices
const numbers = [1, 2, 3, 4, 5];
const lastThree = numbers.slice(-3);
console.log(lastThree); // [3, 4, 5]

const middle = numbers.slice(1, -1);
console.log(middle); // [2, 3, 4]

// Example 59: splice() - modifies array in place
const numbers = [1, 2, 3, 4, 5];
const removed = numbers.splice(1, 2);
console.log(removed); // [2, 3]
console.log(numbers); // [1, 4, 5]

// Example 60: splice() for inserting elements
const numbers = [1, 2, 3, 4, 5];
numbers.splice(2, 0, 'a', 'b');
console.log(numbers); // [1, 2, 'a', 'b', 3, 4, 5]

// Example 61: splice() for replacing elements
const numbers = [1, 2, 3, 4, 5];
const replaced = numbers.splice(1, 2, 'x', 'y');
console.log(replaced); // [2, 3]
console.log(numbers); // [1, 'x', 'y', 4, 5]
```

## **Follow-up Questions for Topic 7:**

### **Question 1:** "What's the difference between map() and forEach()?"

**Answer:** 
- **map()**: Returns a new array with transformed elements. Used for data transformation.
- **forEach()**: Executes a function for each element but returns `undefined`. Used for side effects.

**Example:**
```javascript
const numbers = [1, 2, 3];
const doubled = numbers.map(n => n * 2); // [2, 4, 6]
numbers.forEach(n => console.log(n)); // 1, 2, 3 (side effect)
```

### **Question 2:** "When would you use reduce() instead of map() or filter()?"

**Answer:** 
Use `reduce()` when you need to:
- Transform an array into a single value
- Group elements by a property
- Create objects from arrays
- Perform complex transformations that can't be done with map/filter

### **Question 3:** "What are the benefits of functional programming?"

**Answer:** 
- **Predictability**: Pure functions always produce the same output for the same input
- **Testability**: Easier to test pure functions
- **Immutability**: Prevents bugs from unexpected state changes
- **Composability**: Functions can be easily combined
- **Debugging**: Easier to trace issues in pure functions

### **Question 4:** "How do you handle side effects in functional programming?"

**Answer:** 
- **Separate pure functions from side effects**: Keep business logic pure, handle side effects at the edges
- **Use monads**: Wrap side effects in containers
- **Dependency injection**: Pass side effects as parameters
- **Use libraries**: Like Redux for state management

---

This completes **Topic 7: Array Methods and Functional Programming**. The explanations cover all essential array methods, functional programming concepts, and practical examples for modern JavaScript development.

Would you like me to continue with **Topic 8: Error Handling** next?


```javascript
// Example 1: Basic map() usage
const numbers = [1, 2, 3, 4, 5];
const doubled = numbers.map(num => num * 2);
console.log(doubled); // [2, 4, 6, 8, 10]

// Example 2: map() with objects
const users = [
    { id: 1, name: 'John', age: 30 },
    { id: 2, name: 'Jane', age: 25 },
    { id: 3, name: 'Bob', age: 35 }
];

const names = users.map(user => user.name);
console.log(names); // ['John', 'Jane', 'Bob']

const userCards = users.map(user => ({
    title: user.name,
    subtitle: `Age: ${user.age}`,
    id: user.id
}));
console.log(userCards);
// [
//   { title: 'John', subtitle: 'Age: 30', id: 1 },
//   { title: 'Jane', subtitle: 'Age: 25', id: 2 },
//   { title: 'Bob', subtitle: 'Age: 35', id: 3 }
// ]

// Example 3: map() with index
const fruits = ['apple', 'banana', 'orange'];
const indexedFruits = fruits.map((fruit, index) => `${index + 1}. ${fruit}`);
console.log(indexedFruits); // ['1. apple', '2. banana', '3. orange']

// Example 4: map() with this context
const calculator = {
    multiplier: 2,
    multiply: function(numbers) {
        return numbers.map(function(num) {
            return num * this.multiplier;
        }, this); // Pass 'this' context
    }
};

console.log(calculator.multiply([1, 2, 3])); // [2, 4, 6]

// Example 5: map() with arrow functions (lexical this)
const calculatorArrow = {
    multiplier: 3,
    multiply: function(numbers) {
        return numbers.map(num => num * this.multiplier);
    }
};

console.log(calculatorArrow.multiply([1, 2, 3])); // [3, 6, 9]

// Example 6: map() for data transformation
const products = [
    { name: 'Laptop', price: 1000, category: 'Electronics' },
    { name: 'Book', price: 20, category: 'Education' },
    { name: 'Phone', price: 800, category: 'Electronics' }
];

const productSummaries = products.map(product => ({
    ...product,
    priceWithTax: product.price * 1.1,
    isExpensive: product.price > 500
}));

console.log(productSummaries);
// [
//   { name: 'Laptop', price: 1000, category: 'Electronics', priceWithTax: 1100, isExpensive: true },
//   { name: 'Book', price: 20, category: 'Education', priceWithTax: 22, isExpensive: false },
//   { name: 'Phone', price: 800, category: 'Electronics', priceWithTax: 880, isExpensive: true }
// ]
```

```javascript
// Example 7: Basic filter() usage
const numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
const evens = numbers.filter(num => num % 2 === 0);
console.log(evens); // [2, 4, 6, 8, 10]

// Example 8: filter() with objects
const users = [
    { id: 1, name: 'John', age: 30, active: true },
    { id: 2, name: 'Jane', age: 25, active: false },
    { id: 3, name: 'Bob', age: 35, active: true },
    { id: 4, name: 'Alice', age: 20, active: true }
];

const activeUsers = users.filter(user => user.active);
console.log(activeUsers); // [{ id: 1, name: 'John', age: 30, active: true }, ...]

const adults = users.filter(user => user.age >= 25);
console.log(adults); // [{ id: 1, name: 'John', age: 30, active: true }, ...]

// Example 9: Complex filtering
const products = [
    { name: 'Laptop', price: 1000, category: 'Electronics', inStock: true },
    { name: 'Book', price: 20, category: 'Education', inStock: false },
    { name: 'Phone', price: 800, category: 'Electronics', inStock: true },
    { name: 'Pen', price: 5, category: 'Office', inStock: true }
];

const availableElectronics = products.filter(product => 
    product.category === 'Electronics' && product.inStock
);
console.log(availableElectronics); // [{ name: 'Laptop', ... }, { name: 'Phone', ... }]

// Example 10: filter() with index
const numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
const evenIndexed = numbers.filter((num, index) => index % 2 === 0);
console.log(evenIndexed); // [1, 3, 5, 7, 9]

// Example 11: filter() for removing falsy values
const mixedValues = [0, 1, false, 2, '', 3, null, undefined, 4, NaN];
const truthyValues = mixedValues.filter(Boolean);
console.log(truthyValues); // [1, 2, 3, 4]

// Example 12: filter() for unique values
const numbers = [1, 2, 2, 3, 3, 3, 4, 4, 4, 4];
const unique = numbers.filter((num, index, arr) => arr.indexOf(num) === index);
console.log(unique); // [1, 2, 3, 4]
```

```javascript
// Example 13: Basic reduce() usage
const numbers = [1, 2, 3, 4, 5];
const sum = numbers.reduce((acc, num) => acc + num, 0);
console.log(sum); // 15

// Example 14: reduce() without initial value
const numbers = [1, 2, 3, 4, 5];
const sum = numbers.reduce((acc, num) => acc + num);
console.log(sum); // 15

// Example 15: reduce() for finding maximum
const numbers = [1, 5, 3, 9, 2, 8, 4];
const max = numbers.reduce((acc, num) => Math.max(acc, num));
console.log(max); // 9

// Example 16: reduce() for counting occurrences
const fruits = ['apple', 'banana', 'apple', 'orange', 'banana', 'apple'];
const fruitCount = fruits.reduce((acc, fruit) => {
    acc[fruit] = (acc[fruit] || 0) + 1;
    return acc;
}, {});
console.log(fruitCount); // { apple: 3, banana: 2, orange: 1 }

// Example 17: reduce() for grouping
const users = [
    { name: 'John', age: 30, department: 'IT' },
    { name: 'Jane', age: 25, department: 'HR' },
    { name: 'Bob', age: 35, department: 'IT' },
    { name: 'Alice', age: 28, department: 'Finance' }
];

const groupedByDept = users.reduce((acc, user) => {
    const dept = user.department;
    if (!acc[dept]) {
        acc[dept] = [];
    }
    acc[dept].push(user);
    return acc;
}, {});

console.log(groupedByDept);
// {
//   IT: [{ name: 'John', age: 30, department: 'IT' }, { name: 'Bob', age: 35, department: 'IT' }],
//   HR: [{ name: 'Jane', age: 25, department: 'HR' }],
//   Finance: [{ name: 'Alice', age: 28, department: 'Finance' }]
// }

// Example 18: reduce() for flattening arrays
const nested = [[1, 2], [3, 4], [5, 6]];
const flattened = nested.reduce((acc, arr) => acc.concat(arr), []);
console.log(flattened); // [1, 2, 3, 4, 5, 6]

// Example 19: reduce() for creating objects
const keyValuePairs = [
    ['name', 'John'],
    ['age', 30],
    ['city', 'New York']
];

const obj = keyValuePairs.reduce((acc, [key, value]) => {
    acc[key] = value;
    return acc;
}, {});
console.log(obj); // { name: 'John', age: 30, city: 'New York' }

// Example 20: reduce() for complex transformations
const orders = [
    { id: 1, items: [{ name: 'Laptop', price: 1000, quantity: 1 }] },
    { id: 2, items: [{ name: 'Mouse', price: 25, quantity: 2 }, { name: 'Keyboard', price: 75, quantity: 1 }] },
    { id: 3, items: [{ name: 'Monitor', price: 300, quantity: 1 }] }
];

const totalRevenue = orders.reduce((acc, order) => {
    const orderTotal = order.items.reduce((orderAcc, item) => {
        return orderAcc + (item.price * item.quantity);
    }, 0);
    return acc + orderTotal;
}, 0);

console.log(totalRevenue); // 1425
```

```javascript
// Example 21: find() - returns first matching element
const users = [
    { id: 1, name: 'John', age: 30, active: true },
    { id: 2, name: 'Jane', age: 25, active: false },
    { id: 3, name: 'Bob', age: 35, active: true }
];

const user = users.find(user => user.age > 30);
console.log(user); // { id: 3, name: 'Bob', age: 35, active: true }

const inactiveUser = users.find(user => !user.active);
console.log(inactiveUser); // { id: 2, name: 'Jane', age: 25, active: false }

// Example 22: findIndex() - returns index of first matching element
const numbers = [1, 5, 3, 9, 2, 8, 4];
const index = numbers.findIndex(num => num > 5);
console.log(index); // 3 (index of 9)

const userIndex = users.findIndex(user => user.name === 'Bob');
console.log(userIndex); // 2

// Example 23: find() with complex conditions
const products = [
    { name: 'Laptop', price: 1000, category: 'Electronics', inStock: true },
    { name: 'Book', price: 20, category: 'Education', inStock: false },
    { name: 'Phone', price: 800, category: 'Electronics', inStock: true }
];

const expensiveElectronics = products.find(product => 
    product.category === 'Electronics' && product.price > 500
);
console.log(expensiveElectronics); // { name: 'Laptop', price: 1000, ... }
```

```javascript
// Example 24: some() - returns true if any element passes test
const numbers = [1, 2, 3, 4, 5];
const hasEven = numbers.some(num => num % 2 === 0);
console.log(hasEven); // true

const hasNegative = numbers.some(num => num < 0);
console.log(hasNegative); // false

// Example 25: every() - returns true if all elements pass test
const numbers = [2, 4, 6, 8, 10];
const allEven = numbers.every(num => num % 2 === 0);
console.log(allEven); // true

const allPositive = numbers.every(num => num > 0);
console.log(allPositive); // true

// Example 26: some() and every() with objects
const users = [
    { name: 'John', age: 30, active: true },
    { name: 'Jane', age: 25, active: true },
    { name: 'Bob', age: 35, active: true }
];

const hasActiveUser = users.some(user => user.active);
console.log(hasActiveUser); // true

const allAdults = users.every(user => user.age >= 18);
console.log(allAdults); // true

const allActive = users.every(user => user.active);
console.log(allActive); // true
```

```javascript
// Example 27: Basic forEach() usage
const numbers = [1, 2, 3, 4, 5];
numbers.forEach(num => console.log(num * 2));
// 2, 4, 6, 8, 10

// Example 28: forEach() with index
const fruits = ['apple', 'banana', 'orange'];
fruits.forEach((fruit, index) => {
    console.log(`${index + 1}. ${fruit}`);
});
// 1. apple
// 2. banana
// 3. orange

// Example 29: forEach() with objects
const users = [
    { name: 'John', age: 30 },
    { name: 'Jane', age: 25 },
    { name: 'Bob', age: 35 }
];

users.forEach(user => {
    console.log(`${user.name} is ${user.age} years old`);
});
// John is 30 years old
// Jane is 25 years old
// Bob is 35 years old

// Example 30: forEach() vs map() - side effects vs transformation
const numbers = [1, 2, 3, 4, 5];

// forEach() - for side effects
const doubled = [];
numbers.forEach(num => {
    doubled.push(num * 2);
});
console.log(doubled); // [2, 4, 6, 8, 10]

// map() - for transformation
const doubledMap = numbers.map(num => num * 2);
console.log(doubledMap); // [2, 4, 6, 8, 10]

// Example 31: forEach() with this context
const calculator = {
    multiplier: 2,
    multiply: function(numbers) {
        numbers.forEach(function(num) {
            console.log(num * this.multiplier);
        }, this); // Pass 'this' context
    }
};

calculator.multiply([1, 2, 3]); // 2, 4, 6
```

```javascript
// Example 32: Pure function - same input always produces same output
function add(a, b) {
    return a + b;
}

console.log(add(2, 3)); // 5 (always)
console.log(add(2, 3)); // 5 (always)

// Example 33: Impure function - depends on external state
let counter = 0;
function impureAdd(a, b) {
    counter++;
    return a + b + counter;
}

console.log(impureAdd(2, 3)); // 6 (first call)
console.log(impureAdd(2, 3)); // 7 (second call - different result!)

// Example 34: Pure function with objects
function updateUser(user, newAge) {
    return {
        ...user,
        age: newAge
    };
}

const user = { name: 'John', age: 30 };
const updatedUser = updateUser(user, 31);
console.log(user);        // { name: 'John', age: 30 } (unchanged)
console.log(updatedUser); // { name: 'John', age: 31 } (new object)

// Example 35: Pure function for array operations
function addToArray(arr, item) {
    return [...arr, item];
}

function removeFromArray(arr, index) {
    return arr.filter((_, i) => i !== index);
}

const numbers = [1, 2, 3];
const newNumbers = addToArray(numbers, 4);
console.log(numbers);     // [1, 2, 3] (unchanged)
console.log(newNumbers);  // [1, 2, 3, 4] (new array)
```

```javascript
// Example 36: Immutable array operations
const original = [1, 2, 3, 4, 5];

// Adding elements
const withNewElement = [...original, 6];
const withElementAtStart = [0, ...original];

// Removing elements
const withoutFirst = original.slice(1);
const withoutLast = original.slice(0, -1);
const withoutMiddle = [...original.slice(0, 2), ...original.slice(3)];

// Updating elements
const withUpdatedElement = original.map((num, index) => 
    index === 2 ? num * 10 : num
);

console.log(original);           // [1, 2, 3, 4, 5] (unchanged)
console.log(withNewElement);     // [1, 2, 3, 4, 5, 6]
console.log(withElementAtStart); // [0, 1, 2, 3, 4, 5]
console.log(withoutFirst);       // [2, 3, 4, 5]
console.log(withoutLast);        // [1, 2, 3, 4]
console.log(withoutMiddle);      // [1, 2, 4, 5]
console.log(withUpdatedElement); // [1, 2, 30, 4, 5]

// Example 37: Immutable object operations
const original = { name: 'John', age: 30, city: 'New York' };

// Adding properties
const withNewProperty = { ...original, occupation: 'Developer' };

// Updating properties
const withUpdatedAge = { ...original, age: 31 };

// Removing properties
const { age, ...withoutAge } = original;

// Nested object updates
const user = {
    name: 'John',
    address: {
        street: '123 Main St',
        city: 'New York',
        zipCode: '10001'
    }
};

const updatedUser = {
    ...user,
    address: {
        ...user.address,
        city: 'Boston'
    }
};

console.log(original);        // { name: 'John', age: 30, city: 'New York' } (unchanged)
console.log(withNewProperty); // { name: 'John', age: 30, city: 'New York', occupation: 'Developer' }
console.log(withUpdatedAge);  // { name: 'John', age: 31, city: 'New York' }
console.log(withoutAge);      // { name: 'John', city: 'New York' }
console.log(updatedUser);     // { name: 'John', address: { street: '123 Main St', city: 'Boston', zipCode: '10001' } }
```

```javascript
// Example 38: Functions that take functions as arguments
function withLogging(fn) {
    return function(...args) {
        console.log(`Calling function with arguments:`, args);
        const result = fn(...args);
        console.log(`Function returned:`, result);
        return result;
    };
}

const add = (a, b) => a + b;
const loggedAdd = withLogging(add);

console.log(loggedAdd(2, 3)); // Logs arguments and result, then returns 5

// Example 39: Functions that return functions
function createMultiplier(multiplier) {
    return function(number) {
        return number * multiplier;
    };
}

const double = createMultiplier(2);
const triple = createMultiplier(3);

console.log(double(5)); // 10
console.log(triple(5)); // 15

// Example 40: Array method as higher-order function
function createFilter(predicate) {
    return function(array) {
        return array.filter(predicate);
    };
}

const isEven = num => num % 2 === 0;
const isOdd = num => num % 2 !== 0;

const filterEven = createFilter(isEven);
const filterOdd = createFilter(isOdd);

const numbers = [1, 2, 3, 4, 5, 6];
console.log(filterEven(numbers)); // [2, 4, 6]
console.log(filterOdd(numbers));  // [1, 3, 5]

// Example 41: Function composition
function compose(f, g) {
    return function(x) {
        return f(g(x));
    };
}

const addOne = x => x + 1;
const multiplyByTwo = x => x * 2;

const addOneThenMultiplyByTwo = compose(multiplyByTwo, addOne);
console.log(addOneThenMultiplyByTwo(5)); // 12 (5 + 1 = 6, 6 * 2 = 12)

// Example 42: Pipeline with reduce
function pipe(...functions) {
    return function(value) {
        return functions.reduce((acc, fn) => fn(acc), value);
    };
}

const addOne = x => x + 1;
const multiplyByTwo = x => x * 2;
const square = x => x * x;

const pipeline = pipe(addOne, multiplyByTwo, square);
console.log(pipeline(5)); // 144 ((5 + 1) * 2 = 12, 12 * 12 = 144)
```

```javascript
// Example 43: Basic currying
function add(a) {
    return function(b) {
        return a + b;
    };
}

const addFive = add(5);
console.log(addFive(3)); // 8

// Example 44: Arrow function currying
const add = a => b => a + b;
const multiply = a => b => a * b;

const addFive = add(5);
const multiplyByThree = multiply(3);

console.log(addFive(3));        // 8
console.log(multiplyByThree(4)); // 12

// Example 45: Generic curry function
function curry(fn) {
    return function curried(...args) {
        if (args.length >= fn.length) {
            return fn.apply(this, args);
        } else {
            return function(...nextArgs) {
                return curried.apply(this, args.concat(nextArgs));
            };
        }
    };
}

function addThree(a, b, c) {
    return a + b + c;
}

const curriedAddThree = curry(addThree);
console.log(curriedAddThree(1)(2)(3)); // 6
console.log(curriedAddThree(1, 2)(3)); // 6
console.log(curriedAddThree(1)(2, 3)); // 6

// Example 46: Partial application
function partial(fn, ...presetArgs) {
    return function(...laterArgs) {
        return fn(...presetArgs, ...laterArgs);
    };
}

function greet(greeting, name, punctuation) {
    return `${greeting} ${name}${punctuation}`;
}

const sayHello = partial(greet, 'Hello');
const sayHelloToJohn = partial(greet, 'Hello', 'John');

console.log(sayHello('Jane', '!'));     // "Hello Jane!"
console.log(sayHelloToJohn('!'));       // "Hello John!"
console.log(sayHelloToJohn('?'));       // "Hello John?"

// Example 47: Practical currying example
function createValidator(rules) {
    return function validate(data) {
        return rules.every(rule => rule(data));
    };
}

const isString = data => typeof data === 'string';
const isNotEmpty = data => data.length > 0;
const isEmail = data => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(data);

const validateEmail = createValidator([isString, isNotEmpty, isEmail]);

console.log(validateEmail('test@example.com')); // true
console.log(validateEmail('invalid-email'));    // false
console.log(validateEmail(''));                 // false
```

```javascript
// Example 48: flat() - flattening nested arrays
const nested = [1, [2, 3], [4, [5, 6]]];
const flattened = nested.flat();
console.log(flattened); // [1, 2, 3, 4, [5, 6]]

const fullyFlattened = nested.flat(2);
console.log(fullyFlattened); // [1, 2, 3, 4, 5, 6]

// Example 49: flatMap() - map then flatten
const sentences = ['Hello world', 'How are you', 'JavaScript is great'];
const words = sentences.flatMap(sentence => sentence.split(' '));
console.log(words); // ['Hello', 'world', 'How', 'are', 'you', 'JavaScript', 'is', 'great']

// Example 50: flatMap() for filtering and mapping
const numbers = [1, 2, 3, 4, 5];
const doubledEvens = numbers.flatMap(num => 
    num % 2 === 0 ? [num * 2] : []
);
console.log(doubledEvens); // [4, 8]

// Example 51: flatMap() with objects
const users = [
    { name: 'John', hobbies: ['reading', 'coding'] },
    { name: 'Jane', hobbies: ['painting', 'cooking'] }
];

const allHobbies = users.flatMap(user => 
    user.hobbies.map(hobby => ({ user: user.name, hobby }))
);
console.log(allHobbies);
// [
//   { user: 'John', hobby: 'reading' },
//   { user: 'John', hobby: 'coding' },
//   { user: 'Jane', hobby: 'painting' },
//   { user: 'Jane', hobby: 'cooking' }
// ]
```

```javascript
// Example 52: sort() with numbers
const numbers = [3, 1, 4, 1, 5, 9, 2, 6];
numbers.sort((a, b) => a - b);
console.log(numbers); // [1, 1, 2, 3, 4, 5, 6, 9]

numbers.sort((a, b) => b - a);
console.log(numbers); // [9, 6, 5, 4, 3, 2, 1, 1]

// Example 53: sort() with strings
const fruits = ['banana', 'apple', 'cherry', 'date'];
fruits.sort();
console.log(fruits); // ['apple', 'banana', 'cherry', 'date']

fruits.sort((a, b) => b.localeCompare(a));
console.log(fruits); // ['date', 'cherry', 'banana', 'apple']

// Example 54: sort() with objects
const users = [
    { name: 'John', age: 30 },
    { name: 'Jane', age: 25 },
    { name: 'Bob', age: 35 }
];

users.sort((a, b) => a.age - b.age);
console.log(users); // [{ name: 'Jane', age: 25 }, { name: 'John', age: 30 }, { name: 'Bob', age: 35 }]

users.sort((a, b) => a.name.localeCompare(b.name));
console.log(users); // [{ name: 'Bob', age: 35 }, { name: 'Jane', age: 25 }, { name: 'John', age: 30 }]

// Example 55: reverse() - reverses array in place
const numbers = [1, 2, 3, 4, 5];
numbers.reverse();
console.log(numbers); // [5, 4, 3, 2, 1]

// Example 56: Creating a reversed copy
const numbers = [1, 2, 3, 4, 5];
const reversed = [...numbers].reverse();
console.log(numbers);  // [1, 2, 3, 4, 5] (unchanged)
console.log(reversed); // [5, 4, 3, 2, 1]
```

```javascript
// Example 57: slice() - creates a shallow copy
const numbers = [1, 2, 3, 4, 5];
const sliced = numbers.slice(1, 4);
console.log(sliced); // [2, 3, 4]
console.log(numbers); // [1, 2, 3, 4, 5] (unchanged)

// Example 58: slice() with negative indices
const numbers = [1, 2, 3, 4, 5];
const lastThree = numbers.slice(-3);
console.log(lastThree); // [3, 4, 5]

const middle = numbers.slice(1, -1);
console.log(middle); // [2, 3, 4]

// Example 59: splice() - modifies array in place
const numbers = [1, 2, 3, 4, 5];
const removed = numbers.splice(1, 2);
console.log(removed); // [2, 3]
console.log(numbers); // [1, 4, 5]

// Example 60: splice() for inserting elements
const numbers = [1, 2, 3, 4, 5];
numbers.splice(2, 0, 'a', 'b');
console.log(numbers); // [1, 2, 'a', 'b', 3, 4, 5]

// Example 61: splice() for replacing elements
const numbers = [1, 2, 3, 4, 5];
const replaced = numbers.splice(1, 2, 'x', 'y');
console.log(replaced); // [2, 3]
console.log(numbers); // [1, 'x', 'y', 4, 5]
```

```javascript
const numbers = [1, 2, 3];
const doubled = numbers.map(n => n * 2); // [2, 4, 6]
numbers.forEach(n => console.log(n)); // 1, 2, 3 (side effect)
```

```javascript
// Example 1: Basic map() usage
const numbers = [1, 2, 3, 4, 5];
const doubled = numbers.map(num => num * 2);
console.log(doubled); // [2, 4, 6, 8, 10]

// Example 2: map() with objects
const users = [
    { id: 1, name: 'John', age: 30 },
    { id: 2, name: 'Jane', age: 25 },
    { id: 3, name: 'Bob', age: 35 }
];

const names = users.map(user => user.name);
console.log(names); // ['John', 'Jane', 'Bob']

const userCards = users.map(user => ({
    title: user.name,
    subtitle: `Age: ${user.age}`,
    id: user.id
}));
console.log(userCards);
// [
//   { title: 'John', subtitle: 'Age: 30', id: 1 },
//   { title: 'Jane', subtitle: 'Age: 25', id: 2 },
//   { title: 'Bob', subtitle: 'Age: 35', id: 3 }
// ]

// Example 3: map() with index
const fruits = ['apple', 'banana', 'orange'];
const indexedFruits = fruits.map((fruit, index) => `${index + 1}. ${fruit}`);
console.log(indexedFruits); // ['1. apple', '2. banana', '3. orange']

// Example 4: map() with this context
const calculator = {
    multiplier: 2,
    multiply: function(numbers) {
        return numbers.map(function(num) {
            return num * this.multiplier;
        }, this); // Pass 'this' context
    }
};

console.log(calculator.multiply([1, 2, 3])); // [2, 4, 6]

// Example 5: map() with arrow functions (lexical this)
const calculatorArrow = {
    multiplier: 3,
    multiply: function(numbers) {
        return numbers.map(num => num * this.multiplier);
    }
};

console.log(calculatorArrow.multiply([1, 2, 3])); // [3, 6, 9]

// Example 6: map() for data transformation
const products = [
    { name: 'Laptop', price: 1000, category: 'Electronics' },
    { name: 'Book', price: 20, category: 'Education' },
    { name: 'Phone', price: 800, category: 'Electronics' }
];

const productSummaries = products.map(product => ({
    ...product,
    priceWithTax: product.price * 1.1,
    isExpensive: product.price > 500
}));

console.log(productSummaries);
// [
//   { name: 'Laptop', price: 1000, category: 'Electronics', priceWithTax: 1100, isExpensive: true },
//   { name: 'Book', price: 20, category: 'Education', priceWithTax: 22, isExpensive: false },
//   { name: 'Phone', price: 800, category: 'Electronics', priceWithTax: 880, isExpensive: true }
// ]
```

```javascript
// Example 7: Basic filter() usage
const numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
const evens = numbers.filter(num => num % 2 === 0);
console.log(evens); // [2, 4, 6, 8, 10]

// Example 8: filter() with objects
const users = [
    { id: 1, name: 'John', age: 30, active: true },
    { id: 2, name: 'Jane', age: 25, active: false },
    { id: 3, name: 'Bob', age: 35, active: true },
    { id: 4, name: 'Alice', age: 20, active: true }
];

const activeUsers = users.filter(user => user.active);
console.log(activeUsers); // [{ id: 1, name: 'John', age: 30, active: true }, ...]

const adults = users.filter(user => user.age >= 25);
console.log(adults); // [{ id: 1, name: 'John', age: 30, active: true }, ...]

// Example 9: Complex filtering
const products = [
    { name: 'Laptop', price: 1000, category: 'Electronics', inStock: true },
    { name: 'Book', price: 20, category: 'Education', inStock: false },
    { name: 'Phone', price: 800, category: 'Electronics', inStock: true },
    { name: 'Pen', price: 5, category: 'Office', inStock: true }
];

const availableElectronics = products.filter(product => 
    product.category === 'Electronics' && product.inStock
);
console.log(availableElectronics); // [{ name: 'Laptop', ... }, { name: 'Phone', ... }]

// Example 10: filter() with index
const numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
const evenIndexed = numbers.filter((num, index) => index % 2 === 0);
console.log(evenIndexed); // [1, 3, 5, 7, 9]

// Example 11: filter() for removing falsy values
const mixedValues = [0, 1, false, 2, '', 3, null, undefined, 4, NaN];
const truthyValues = mixedValues.filter(Boolean);
console.log(truthyValues); // [1, 2, 3, 4]

// Example 12: filter() for unique values
const numbers = [1, 2, 2, 3, 3, 3, 4, 4, 4, 4];
const unique = numbers.filter((num, index, arr) => arr.indexOf(num) === index);
console.log(unique); // [1, 2, 3, 4]
```

```javascript
// Example 13: Basic reduce() usage
const numbers = [1, 2, 3, 4, 5];
const sum = numbers.reduce((acc, num) => acc + num, 0);
console.log(sum); // 15

// Example 14: reduce() without initial value
const numbers = [1, 2, 3, 4, 5];
const sum = numbers.reduce((acc, num) => acc + num);
console.log(sum); // 15

// Example 15: reduce() for finding maximum
const numbers = [1, 5, 3, 9, 2, 8, 4];
const max = numbers.reduce((acc, num) => Math.max(acc, num));
console.log(max); // 9

// Example 16: reduce() for counting occurrences
const fruits = ['apple', 'banana', 'apple', 'orange', 'banana', 'apple'];
const fruitCount = fruits.reduce((acc, fruit) => {
    acc[fruit] = (acc[fruit] || 0) + 1;
    return acc;
}, {});
console.log(fruitCount); // { apple: 3, banana: 2, orange: 1 }

// Example 17: reduce() for grouping
const users = [
    { name: 'John', age: 30, department: 'IT' },
    { name: 'Jane', age: 25, department: 'HR' },
    { name: 'Bob', age: 35, department: 'IT' },
    { name: 'Alice', age: 28, department: 'Finance' }
];

const groupedByDept = users.reduce((acc, user) => {
    const dept = user.department;
    if (!acc[dept]) {
        acc[dept] = [];
    }
    acc[dept].push(user);
    return acc;
}, {});

console.log(groupedByDept);
// {
//   IT: [{ name: 'John', age: 30, department: 'IT' }, { name: 'Bob', age: 35, department: 'IT' }],
//   HR: [{ name: 'Jane', age: 25, department: 'HR' }],
//   Finance: [{ name: 'Alice', age: 28, department: 'Finance' }]
// }

// Example 18: reduce() for flattening arrays
const nested = [[1, 2], [3, 4], [5, 6]];
const flattened = nested.reduce((acc, arr) => acc.concat(arr), []);
console.log(flattened); // [1, 2, 3, 4, 5, 6]

// Example 19: reduce() for creating objects
const keyValuePairs = [
    ['name', 'John'],
    ['age', 30],
    ['city', 'New York']
];

const obj = keyValuePairs.reduce((acc, [key, value]) => {
    acc[key] = value;
    return acc;
}, {});
console.log(obj); // { name: 'John', age: 30, city: 'New York' }

// Example 20: reduce() for complex transformations
const orders = [
    { id: 1, items: [{ name: 'Laptop', price: 1000, quantity: 1 }] },
    { id: 2, items: [{ name: 'Mouse', price: 25, quantity: 2 }, { name: 'Keyboard', price: 75, quantity: 1 }] },
    { id: 3, items: [{ name: 'Monitor', price: 300, quantity: 1 }] }
];

const totalRevenue = orders.reduce((acc, order) => {
    const orderTotal = order.items.reduce((orderAcc, item) => {
        return orderAcc + (item.price * item.quantity);
    }, 0);
    return acc + orderTotal;
}, 0);

console.log(totalRevenue); // 1425
```

```javascript
// Example 21: find() - returns first matching element
const users = [
    { id: 1, name: 'John', age: 30, active: true },
    { id: 2, name: 'Jane', age: 25, active: false },
    { id: 3, name: 'Bob', age: 35, active: true }
];

const user = users.find(user => user.age > 30);
console.log(user); // { id: 3, name: 'Bob', age: 35, active: true }

const inactiveUser = users.find(user => !user.active);
console.log(inactiveUser); // { id: 2, name: 'Jane', age: 25, active: false }

// Example 22: findIndex() - returns index of first matching element
const numbers = [1, 5, 3, 9, 2, 8, 4];
const index = numbers.findIndex(num => num > 5);
console.log(index); // 3 (index of 9)

const userIndex = users.findIndex(user => user.name === 'Bob');
console.log(userIndex); // 2

// Example 23: find() with complex conditions
const products = [
    { name: 'Laptop', price: 1000, category: 'Electronics', inStock: true },
    { name: 'Book', price: 20, category: 'Education', inStock: false },
    { name: 'Phone', price: 800, category: 'Electronics', inStock: true }
];

const expensiveElectronics = products.find(product => 
    product.category === 'Electronics' && product.price > 500
);
console.log(expensiveElectronics); // { name: 'Laptop', price: 1000, ... }
```

```javascript
// Example 24: some() - returns true if any element passes test
const numbers = [1, 2, 3, 4, 5];
const hasEven = numbers.some(num => num % 2 === 0);
console.log(hasEven); // true

const hasNegative = numbers.some(num => num < 0);
console.log(hasNegative); // false

// Example 25: every() - returns true if all elements pass test
const numbers = [2, 4, 6, 8, 10];
const allEven = numbers.every(num => num % 2 === 0);
console.log(allEven); // true

const allPositive = numbers.every(num => num > 0);
console.log(allPositive); // true

// Example 26: some() and every() with objects
const users = [
    { name: 'John', age: 30, active: true },
    { name: 'Jane', age: 25, active: true },
    { name: 'Bob', age: 35, active: true }
];

const hasActiveUser = users.some(user => user.active);
console.log(hasActiveUser); // true

const allAdults = users.every(user => user.age >= 18);
console.log(allAdults); // true

const allActive = users.every(user => user.active);
console.log(allActive); // true
```

```javascript
// Example 27: Basic forEach() usage
const numbers = [1, 2, 3, 4, 5];
numbers.forEach(num => console.log(num * 2));
// 2, 4, 6, 8, 10

// Example 28: forEach() with index
const fruits = ['apple', 'banana', 'orange'];
fruits.forEach((fruit, index) => {
    console.log(`${index + 1}. ${fruit}`);
});
// 1. apple
// 2. banana
// 3. orange

// Example 29: forEach() with objects
const users = [
    { name: 'John', age: 30 },
    { name: 'Jane', age: 25 },
    { name: 'Bob', age: 35 }
];

users.forEach(user => {
    console.log(`${user.name} is ${user.age} years old`);
});
// John is 30 years old
// Jane is 25 years old
// Bob is 35 years old

// Example 30: forEach() vs map() - side effects vs transformation
const numbers = [1, 2, 3, 4, 5];

// forEach() - for side effects
const doubled = [];
numbers.forEach(num => {
    doubled.push(num * 2);
});
console.log(doubled); // [2, 4, 6, 8, 10]

// map() - for transformation
const doubledMap = numbers.map(num => num * 2);
console.log(doubledMap); // [2, 4, 6, 8, 10]

// Example 31: forEach() with this context
const calculator = {
    multiplier: 2,
    multiply: function(numbers) {
        numbers.forEach(function(num) {
            console.log(num * this.multiplier);
        }, this); // Pass 'this' context
    }
};

calculator.multiply([1, 2, 3]); // 2, 4, 6
```

```javascript
// Example 32: Pure function - same input always produces same output
function add(a, b) {
    return a + b;
}

console.log(add(2, 3)); // 5 (always)
console.log(add(2, 3)); // 5 (always)

// Example 33: Impure function - depends on external state
let counter = 0;
function impureAdd(a, b) {
    counter++;
    return a + b + counter;
}

console.log(impureAdd(2, 3)); // 6 (first call)
console.log(impureAdd(2, 3)); // 7 (second call - different result!)

// Example 34: Pure function with objects
function updateUser(user, newAge) {
    return {
        ...user,
        age: newAge
    };
}

const user = { name: 'John', age: 30 };
const updatedUser = updateUser(user, 31);
console.log(user);        // { name: 'John', age: 30 } (unchanged)
console.log(updatedUser); // { name: 'John', age: 31 } (new object)

// Example 35: Pure function for array operations
function addToArray(arr, item) {
    return [...arr, item];
}

function removeFromArray(arr, index) {
    return arr.filter((_, i) => i !== index);
}

const numbers = [1, 2, 3];
const newNumbers = addToArray(numbers, 4);
console.log(numbers);     // [1, 2, 3] (unchanged)
console.log(newNumbers);  // [1, 2, 3, 4] (new array)
```

```javascript
// Example 36: Immutable array operations
const original = [1, 2, 3, 4, 5];

// Adding elements
const withNewElement = [...original, 6];
const withElementAtStart = [0, ...original];

// Removing elements
const withoutFirst = original.slice(1);
const withoutLast = original.slice(0, -1);
const withoutMiddle = [...original.slice(0, 2), ...original.slice(3)];

// Updating elements
const withUpdatedElement = original.map((num, index) => 
    index === 2 ? num * 10 : num
);

console.log(original);           // [1, 2, 3, 4, 5] (unchanged)
console.log(withNewElement);     // [1, 2, 3, 4, 5, 6]
console.log(withElementAtStart); // [0, 1, 2, 3, 4, 5]
console.log(withoutFirst);       // [2, 3, 4, 5]
console.log(withoutLast);        // [1, 2, 3, 4]
console.log(withoutMiddle);      // [1, 2, 4, 5]
console.log(withUpdatedElement); // [1, 2, 30, 4, 5]

// Example 37: Immutable object operations
const original = { name: 'John', age: 30, city: 'New York' };

// Adding properties
const withNewProperty = { ...original, occupation: 'Developer' };

// Updating properties
const withUpdatedAge = { ...original, age: 31 };

// Removing properties
const { age, ...withoutAge } = original;

// Nested object updates
const user = {
    name: 'John',
    address: {
        street: '123 Main St',
        city: 'New York',
        zipCode: '10001'
    }
};

const updatedUser = {
    ...user,
    address: {
        ...user.address,
        city: 'Boston'
    }
};

console.log(original);        // { name: 'John', age: 30, city: 'New York' } (unchanged)
console.log(withNewProperty); // { name: 'John', age: 30, city: 'New York', occupation: 'Developer' }
console.log(withUpdatedAge);  // { name: 'John', age: 31, city: 'New York' }
console.log(withoutAge);      // { name: 'John', city: 'New York' }
console.log(updatedUser);     // { name: 'John', address: { street: '123 Main St', city: 'Boston', zipCode: '10001' } }
```

```javascript
// Example 38: Functions that take functions as arguments
function withLogging(fn) {
    return function(...args) {
        console.log(`Calling function with arguments:`, args);
        const result = fn(...args);
        console.log(`Function returned:`, result);
        return result;
    };
}

const add = (a, b) => a + b;
const loggedAdd = withLogging(add);

console.log(loggedAdd(2, 3)); // Logs arguments and result, then returns 5

// Example 39: Functions that return functions
function createMultiplier(multiplier) {
    return function(number) {
        return number * multiplier;
    };
}

const double = createMultiplier(2);
const triple = createMultiplier(3);

console.log(double(5)); // 10
console.log(triple(5)); // 15

// Example 40: Array method as higher-order function
function createFilter(predicate) {
    return function(array) {
        return array.filter(predicate);
    };
}

const isEven = num => num % 2 === 0;
const isOdd = num => num % 2 !== 0;

const filterEven = createFilter(isEven);
const filterOdd = createFilter(isOdd);

const numbers = [1, 2, 3, 4, 5, 6];
console.log(filterEven(numbers)); // [2, 4, 6]
console.log(filterOdd(numbers));  // [1, 3, 5]

// Example 41: Function composition
function compose(f, g) {
    return function(x) {
        return f(g(x));
    };
}

const addOne = x => x + 1;
const multiplyByTwo = x => x * 2;

const addOneThenMultiplyByTwo = compose(multiplyByTwo, addOne);
console.log(addOneThenMultiplyByTwo(5)); // 12 (5 + 1 = 6, 6 * 2 = 12)

// Example 42: Pipeline with reduce
function pipe(...functions) {
    return function(value) {
        return functions.reduce((acc, fn) => fn(acc), value);
    };
}

const addOne = x => x + 1;
const multiplyByTwo = x => x * 2;
const square = x => x * x;

const pipeline = pipe(addOne, multiplyByTwo, square);
console.log(pipeline(5)); // 144 ((5 + 1) * 2 = 12, 12 * 12 = 144)
```

```javascript
// Example 43: Basic currying
function add(a) {
    return function(b) {
        return a + b;
    };
}

const addFive = add(5);
console.log(addFive(3)); // 8

// Example 44: Arrow function currying
const add = a => b => a + b;
const multiply = a => b => a * b;

const addFive = add(5);
const multiplyByThree = multiply(3);

console.log(addFive(3));        // 8
console.log(multiplyByThree(4)); // 12

// Example 45: Generic curry function
function curry(fn) {
    return function curried(...args) {
        if (args.length >= fn.length) {
            return fn.apply(this, args);
        } else {
            return function(...nextArgs) {
                return curried.apply(this, args.concat(nextArgs));
            };
        }
    };
}

function addThree(a, b, c) {
    return a + b + c;
}

const curriedAddThree = curry(addThree);
console.log(curriedAddThree(1)(2)(3)); // 6
console.log(curriedAddThree(1, 2)(3)); // 6
console.log(curriedAddThree(1)(2, 3)); // 6

// Example 46: Partial application
function partial(fn, ...presetArgs) {
    return function(...laterArgs) {
        return fn(...presetArgs, ...laterArgs);
    };
}

function greet(greeting, name, punctuation) {
    return `${greeting} ${name}${punctuation}`;
}

const sayHello = partial(greet, 'Hello');
const sayHelloToJohn = partial(greet, 'Hello', 'John');

console.log(sayHello('Jane', '!'));     // "Hello Jane!"
console.log(sayHelloToJohn('!'));       // "Hello John!"
console.log(sayHelloToJohn('?'));       // "Hello John?"

// Example 47: Practical currying example
function createValidator(rules) {
    return function validate(data) {
        return rules.every(rule => rule(data));
    };
}

const isString = data => typeof data === 'string';
const isNotEmpty = data => data.length > 0;
const isEmail = data => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(data);

const validateEmail = createValidator([isString, isNotEmpty, isEmail]);

console.log(validateEmail('test@example.com')); // true
console.log(validateEmail('invalid-email'));    // false
console.log(validateEmail(''));                 // false
```

```javascript
// Example 48: flat() - flattening nested arrays
const nested = [1, [2, 3], [4, [5, 6]]];
const flattened = nested.flat();
console.log(flattened); // [1, 2, 3, 4, [5, 6]]

const fullyFlattened = nested.flat(2);
console.log(fullyFlattened); // [1, 2, 3, 4, 5, 6]

// Example 49: flatMap() - map then flatten
const sentences = ['Hello world', 'How are you', 'JavaScript is great'];
const words = sentences.flatMap(sentence => sentence.split(' '));
console.log(words); // ['Hello', 'world', 'How', 'are', 'you', 'JavaScript', 'is', 'great']

// Example 50: flatMap() for filtering and mapping
const numbers = [1, 2, 3, 4, 5];
const doubledEvens = numbers.flatMap(num => 
    num % 2 === 0 ? [num * 2] : []
);
console.log(doubledEvens); // [4, 8]

// Example 51: flatMap() with objects
const users = [
    { name: 'John', hobbies: ['reading', 'coding'] },
    { name: 'Jane', hobbies: ['painting', 'cooking'] }
];

const allHobbies = users.flatMap(user => 
    user.hobbies.map(hobby => ({ user: user.name, hobby }))
);
console.log(allHobbies);
// [
//   { user: 'John', hobby: 'reading' },
//   { user: 'John', hobby: 'coding' },
//   { user: 'Jane', hobby: 'painting' },
//   { user: 'Jane', hobby: 'cooking' }
// ]
```

```javascript
// Example 52: sort() with numbers
const numbers = [3, 1, 4, 1, 5, 9, 2, 6];
numbers.sort((a, b) => a - b);
console.log(numbers); // [1, 1, 2, 3, 4, 5, 6, 9]

numbers.sort((a, b) => b - a);
console.log(numbers); // [9, 6, 5, 4, 3, 2, 1, 1]

// Example 53: sort() with strings
const fruits = ['banana', 'apple', 'cherry', 'date'];
fruits.sort();
console.log(fruits); // ['apple', 'banana', 'cherry', 'date']

fruits.sort((a, b) => b.localeCompare(a));
console.log(fruits); // ['date', 'cherry', 'banana', 'apple']

// Example 54: sort() with objects
const users = [
    { name: 'John', age: 30 },
    { name: 'Jane', age: 25 },
    { name: 'Bob', age: 35 }
];

users.sort((a, b) => a.age - b.age);
console.log(users); // [{ name: 'Jane', age: 25 }, { name: 'John', age: 30 }, { name: 'Bob', age: 35 }]

users.sort((a, b) => a.name.localeCompare(b.name));
console.log(users); // [{ name: 'Bob', age: 35 }, { name: 'Jane', age: 25 }, { name: 'John', age: 30 }]

// Example 55: reverse() - reverses array in place
const numbers = [1, 2, 3, 4, 5];
numbers.reverse();
console.log(numbers); // [5, 4, 3, 2, 1]

// Example 56: Creating a reversed copy
const numbers = [1, 2, 3, 4, 5];
const reversed = [...numbers].reverse();
console.log(numbers);  // [1, 2, 3, 4, 5] (unchanged)
console.log(reversed); // [5, 4, 3, 2, 1]
```

```javascript
// Example 57: slice() - creates a shallow copy
const numbers = [1, 2, 3, 4, 5];
const sliced = numbers.slice(1, 4);
console.log(sliced); // [2, 3, 4]
console.log(numbers); // [1, 2, 3, 4, 5] (unchanged)

// Example 58: slice() with negative indices
const numbers = [1, 2, 3, 4, 5];
const lastThree = numbers.slice(-3);
console.log(lastThree); // [3, 4, 5]

const middle = numbers.slice(1, -1);
console.log(middle); // [2, 3, 4]

// Example 59: splice() - modifies array in place
const numbers = [1, 2, 3, 4, 5];
const removed = numbers.splice(1, 2);
console.log(removed); // [2, 3]
console.log(numbers); // [1, 4, 5]

// Example 60: splice() for inserting elements
const numbers = [1, 2, 3, 4, 5];
numbers.splice(2, 0, 'a', 'b');
console.log(numbers); // [1, 2, 'a', 'b', 3, 4, 5]

// Example 61: splice() for replacing elements
const numbers = [1, 2, 3, 4, 5];
const replaced = numbers.splice(1, 2, 'x', 'y');
console.log(replaced); // [2, 3]
console.log(numbers); // [1, 'x', 'y', 4, 5]
```

```javascript
const numbers = [1, 2, 3];
const doubled = numbers.map(n => n * 2); // [2, 4, 6]
numbers.forEach(n => console.log(n)); // 1, 2, 3 (side effect)
```

# **TOPIC 8: ERROR HANDLING**

## **8.1 Understanding JavaScript Errors**

### **Types of JavaScript Errors**

```javascript
// Example 1: SyntaxError - Invalid syntax
// const invalid = { name: 'John', age: 30, }; // SyntaxError: Unexpected token }

// Example 2: ReferenceError - Variable not declared
// console.log(undeclaredVariable); // ReferenceError: undeclaredVariable is not defined

// Example 3: TypeError - Wrong type of value
const obj = null;
// console.log(obj.name); // TypeError: Cannot read property 'name' of null

// Example 4: RangeError - Value out of range
// const arr = new Array(-1); // RangeError: Invalid array length

// Example 5: URIError - Invalid URI
// decodeURIComponent('%'); // URIError: URI malformed

// Example 6: EvalError - Error in eval() function
// eval('const x ='); // EvalError: Unexpected end of input

// Example 7: Custom Error
class CustomError extends Error {
    constructor(message, code) {
        super(message);
        this.name = 'CustomError';
        this.code = code;
    }
}

const customError = new CustomError('Something went wrong', 'CUSTOM_001');
console.log(customError.name);    // 'CustomError'
console.log(customError.message); // 'Something went wrong'
console.log(customError.code);    // 'CUSTOM_001'
```

### **Error Object Properties**

```javascript
// Example 8: Error object properties
function demonstrateError() {
    try {
        throw new Error('This is a test error');
    } catch (error) {
        console.log('Error name:', error.name);           // 'Error'
        console.log('Error message:', error.message);     // 'This is a test error'
        console.log('Error stack:', error.stack);         // Stack trace
        console.log('Error constructor:', error.constructor.name); // 'Error'
    }
}

demonstrateError();

// Example 9: Creating custom error with stack trace
function createCustomError(message) {
    const error = new Error(message);
    error.name = 'CustomError';
    error.timestamp = new Date().toISOString();
    return error;
}

try {
    throw createCustomError('Custom error occurred');
} catch (error) {
    console.log('Name:', error.name);
    console.log('Message:', error.message);
    console.log('Timestamp:', error.timestamp);
    console.log('Stack:', error.stack);
}
```

## **8.2 Try-Catch-Finally Blocks**

### **Basic Try-Catch**

```javascript
// Example 10: Basic try-catch
function divide(a, b) {
    try {
        if (b === 0) {
            throw new Error('Division by zero is not allowed');
        }
        return a / b;
    } catch (error) {
        console.error('Error occurred:', error.message);
        return null;
    }
}

console.log(divide(10, 2)); // 5
console.log(divide(10, 0)); // null (with error message)

// Example 11: Try-catch with different error types
function processData(data) {
    try {
        if (!data) {
            throw new Error('Data is required');
        }
        
        if (typeof data !== 'object') {
            throw new TypeError('Data must be an object');
        }
        
        if (!data.name) {
            throw new ReferenceError('Data must have a name property');
        }
        
        return `Processing ${data.name}`;
    } catch (error) {
        if (error instanceof TypeError) {
            console.error('Type error:', error.message);
        } else if (error instanceof ReferenceError) {
            console.error('Reference error:', error.message);
        } else {
            console.error('General error:', error.message);
        }
        return null;
    }
}

console.log(processData(null));           // null (with error message)
console.log(processData('string'));       // null (with type error message)
console.log(processData({}));             // null (with reference error message)
console.log(processData({ name: 'John' })); // "Processing John"

// Example 12: Try-catch with async operations
async function fetchUserData(userId) {
    try {
        const response = await fetch(`/api/users/${userId}`);
        
        if (!response.ok) {
            throw new Error(`HTTP ${response.status}: ${response.statusText}`);
        }
        
        const userData = await response.json();
        return userData;
    } catch (error) {
        console.error('Failed to fetch user data:', error.message);
        throw error; // Re-throw to let caller handle
    }
}

// Usage
fetchUserData(123)
    .then(userData => console.log('User data:', userData))
    .catch(error => console.error('Error in caller:', error.message));
```

### **Finally Block**

```javascript
// Example 13: Finally block - always executes
function riskyOperation() {
    let resource = null;
    
    try {
        resource = acquireResource();
        console.log('Resource acquired');
        
        // Simulate some operation that might fail
        if (Math.random() > 0.5) {
            throw new Error('Operation failed');
        }
        
        console.log('Operation successful');
        return 'Success';
    } catch (error) {
        console.error('Operation failed:', error.message);
        return 'Failed';
    } finally {
        // This always executes, regardless of success or failure
        if (resource) {
            releaseResource(resource);
            console.log('Resource released');
        }
    }
}

function acquireResource() {
    console.log('Acquiring resource...');
    return { id: 1, type: 'database' };
}

function releaseResource(resource) {
    console.log(`Releasing resource ${resource.id}...`);
}

console.log(riskyOperation());

// Example 14: Finally block with return values
function testFinally() {
    try {
        console.log('In try block');
        return 'try';
    } catch (error) {
        console.log('In catch block');
        return 'catch';
    } finally {
        console.log('In finally block');
        // If you return here, it overrides the try/catch return
        // return 'finally';
    }
}

console.log(testFinally()); // "try" (finally doesn't return)

// Example 15: Finally block with exceptions
function testFinallyException() {
    try {
        console.log('In try block');
        return 'try';
    } catch (error) {
        console.log('In catch block');
        return 'catch';
    } finally {
        console.log('In finally block');
        throw new Error('Exception in finally');
    }
}

try {
    console.log(testFinallyException());
} catch (error) {
    console.error('Caught exception:', error.message); // "Exception in finally"
}
```

### **Nested Try-Catch**

```javascript
// Example 16: Nested try-catch blocks
function outerFunction() {
    try {
        console.log('Outer try block');
        innerFunction();
    } catch (error) {
        console.error('Outer catch:', error.message);
    }
}

function innerFunction() {
    try {
        console.log('Inner try block');
        throw new Error('Inner error');
    } catch (error) {
        console.error('Inner catch:', error.message);
        throw new Error('Re-thrown from inner'); // Re-throw
    }
}

outerFunction();

// Example 17: Error propagation
function level1() {
    try {
        level2();
    } catch (error) {
        console.error('Level 1 caught:', error.message);
        throw new Error(`Level 1: ${error.message}`);
    }
}

function level2() {
    try {
        level3();
    } catch (error) {
        console.error('Level 2 caught:', error.message);
        throw new Error(`Level 2: ${error.message}`);
    }
}

function level3() {
    throw new Error('Original error from level 3');
}

try {
    level1();
} catch (error) {
    console.error('Final catch:', error.message); // "Level 1: Level 2: Original error from level 3"
}
```

## **8.3 Promise Error Handling**

### **Promise.catch()**

```javascript
// Example 18: Basic promise error handling
function fetchData() {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            const success = Math.random() > 0.5;
            if (success) {
                resolve({ data: 'Success data' });
            } else {
                reject(new Error('Failed to fetch data'));
            }
        }, 1000);
    });
}

fetchData()
    .then(data => {
        console.log('Success:', data);
    })
    .catch(error => {
        console.error('Error:', error.message);
    });

// Example 19: Promise error handling with multiple .then()
function processData() {
    return fetchData()
        .then(data => {
            console.log('Step 1:', data);
            return data.data.toUpperCase();
        })
        .then(upperData => {
            console.log('Step 2:', upperData);
            return upperData.length;
        })
        .then(length => {
            console.log('Step 3:', length);
            return length * 2;
        })
        .catch(error => {
            console.error('Error in any step:', error.message);
            return 0; // Default value
        });
}

processData().then(result => {
    console.log('Final result:', result);
});

// Example 20: Promise error handling with async/await
async function processDataAsync() {
    try {
        const data = await fetchData();
        console.log('Step 1:', data);
        
        const upperData = data.data.toUpperCase();
        console.log('Step 2:', upperData);
        
        const length = upperData.length;
        console.log('Step 3:', length);
        
        return length * 2;
    } catch (error) {
        console.error('Error in async function:', error.message);
        return 0; // Default value
    }
}

processDataAsync().then(result => {
    console.log('Final result:', result);
});
```

### **Promise.all() Error Handling**

```javascript
// Example 21: Promise.all() error handling
function fetchUser(id) {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            if (id === 2) {
                reject(new Error(`User ${id} not found`));
            } else {
                resolve({ id, name: `User ${id}` });
            }
        }, Math.random() * 1000);
    });
}

// Promise.all() fails if any promise rejects
Promise.all([
    fetchUser(1),
    fetchUser(2), // This will reject
    fetchUser(3)
])
.then(users => {
    console.log('All users:', users);
})
.catch(error => {
    console.error('Promise.all failed:', error.message);
});

// Example 22: Promise.allSettled() - handles all promises
Promise.allSettled([
    fetchUser(1),
    fetchUser(2), // This will reject
    fetchUser(3)
])
.then(results => {
    results.forEach((result, index) => {
        if (result.status === 'fulfilled') {
            console.log(`User ${index + 1}:`, result.value);
        } else {
            console.error(`User ${index + 1} failed:`, result.reason.message);
        }
    });
});

// Example 23: Promise.race() error handling
function timeoutPromise(ms) {
    return new Promise((_, reject) => {
        setTimeout(() => reject(new Error('Timeout')), ms);
    });
}

function fetchWithTimeout(url, timeout = 5000) {
    return Promise.race([
        fetch(url),
        timeoutPromise(timeout)
    ]);
}

fetchWithTimeout('/api/data', 3000)
    .then(response => response.json())
    .then(data => console.log('Data:', data))
    .catch(error => {
        if (error.message === 'Timeout') {
            console.error('Request timed out');
        } else {
            console.error('Request failed:', error.message);
        }
    });
```

### **Async/Await Error Handling**

```javascript
// Example 24: Async/await error handling patterns
async function fetchUserData(userId) {
    try {
        const response = await fetch(`/api/users/${userId}`);
        
        if (!response.ok) {
            throw new Error(`HTTP ${response.status}: ${response.statusText}`);
        }
        
        const userData = await response.json();
        return userData;
    } catch (error) {
        console.error('Failed to fetch user data:', error.message);
        throw error; // Re-throw to let caller handle
    }
}

// Example 25: Multiple async operations with error handling
async function fetchMultipleUsers(userIds) {
    const results = [];
    const errors = [];
    
    for (const userId of userIds) {
        try {
            const userData = await fetchUserData(userId);
            results.push(userData);
        } catch (error) {
            errors.push({ userId, error: error.message });
        }
    }
    
    return { results, errors };
}

// Example 26: Parallel async operations with error handling
async function fetchMultipleUsersParallel(userIds) {
    const promises = userIds.map(async (userId) => {
        try {
            return await fetchUserData(userId);
        } catch (error) {
            return { error: error.message, userId };
        }
    });
    
    const results = await Promise.all(promises);
    return results;
}

// Example 27: Retry mechanism with async/await
async function fetchWithRetry(url, maxRetries = 3) {
    for (let i = 0; i < maxRetries; i++) {
        try {
            const response = await fetch(url);
            if (response.ok) {
                return await response.json();
            }
            throw new Error(`HTTP ${response.status}`);
        } catch (error) {
            console.log(`Attempt ${i + 1} failed:`, error.message);
            if (i === maxRetries - 1) {
                throw new Error(`Failed after ${maxRetries} attempts: ${error.message}`);
            }
            // Wait before retrying
            await new Promise(resolve => setTimeout(resolve, 1000 * (i + 1)));
        }
    }
}
```

## **8.4 Custom Error Classes**

### **Creating Custom Error Classes**

```javascript
// Example 28: Basic custom error class
class ValidationError extends Error {
    constructor(message, field) {
        super(message);
        this.name = 'ValidationError';
        this.field = field;
    }
}

class NetworkError extends Error {
    constructor(message, statusCode) {
        super(message);
        this.name = 'NetworkError';
        this.statusCode = statusCode;
    }
}

class DatabaseError extends Error {
    constructor(message, operation) {
        super(message);
        this.name = 'DatabaseError';
        this.operation = operation;
    }
}

// Example 29: Using custom error classes
function validateUser(user) {
    if (!user.name) {
        throw new ValidationError('Name is required', 'name');
    }
    
    if (!user.email) {
        throw new ValidationError('Email is required', 'email');
    }
    
    if (!user.email.includes('@')) {
        throw new ValidationError('Invalid email format', 'email');
    }
    
    return true;
}

function saveUser(user) {
    try {
        validateUser(user);
        // Simulate database save
        if (Math.random() > 0.7) {
            throw new DatabaseError('Failed to save user', 'INSERT');
        }
        return { success: true, id: Math.random() };
    } catch (error) {
        if (error instanceof ValidationError) {
            console.error(`Validation error in field '${error.field}': ${error.message}`);
        } else if (error instanceof DatabaseError) {
            console.error(`Database error during ${error.operation}: ${error.message}`);
        } else {
            console.error('Unexpected error:', error.message);
        }
        throw error;
    }
}

// Example 30: Error hierarchy
class AppError extends Error {
    constructor(message, code) {
        super(message);
        this.name = 'AppError';
        this.code = code;
        this.timestamp = new Date().toISOString();
    }
}

class UserError extends AppError {
    constructor(message, code, userId) {
        super(message, code);
        this.name = 'UserError';
        this.userId = userId;
    }
}

class PermissionError extends UserError {
    constructor(message, userId, requiredPermission) {
        super(message, 'PERMISSION_DENIED', userId);
        this.name = 'PermissionError';
        this.requiredPermission = requiredPermission;
    }
}

// Example 31: Error handling with custom error classes
function checkPermission(userId, permission) {
    if (!userId) {
        throw new UserError('User ID is required', 'MISSING_USER_ID');
    }
    
    if (!permission) {
        throw new UserError('Permission is required', 'MISSING_PERMISSION', userId);
    }
    
    // Simulate permission check
    if (Math.random() > 0.5) {
        throw new PermissionError('Insufficient permissions', userId, permission);
    }
    
    return true;
}

try {
    checkPermission('user123', 'admin');
} catch (error) {
    if (error instanceof PermissionError) {
        console.error(`Permission denied for user ${error.userId}: ${error.message}`);
        console.error(`Required permission: ${error.requiredPermission}`);
    } else if (error instanceof UserError) {
        console.error(`User error: ${error.message} (Code: ${error.code})`);
    } else if (error instanceof AppError) {
        console.error(`App error: ${error.message} (Code: ${error.code})`);
    } else {
        console.error(`Unexpected error: ${error.message}`);
    }
}
```

### **Error Handling Patterns**

```javascript
// Example 32: Error boundary pattern
class ErrorBoundary {
    constructor() {
        this.errors = [];
    }
    
    async execute(operation) {
        try {
            return await operation();
        } catch (error) {
            this.errors.push({
                error,
                timestamp: new Date().toISOString(),
                operation: operation.name || 'anonymous'
            });
            throw error;
        }
    }
    
    getErrors() {
        return this.errors;
    }
    
    clearErrors() {
        this.errors = [];
    }
}

// Example 33: Result pattern for error handling
class Result {
    constructor(success, data, error) {
        this.success = success;
        this.data = data;
        this.error = error;
    }
    
    static success(data) {
        return new Result(true, data, null);
    }
    
    static failure(error) {
        return new Result(false, null, error);
    }
    
    isSuccess() {
        return this.success;
    }
    
    isFailure() {
        return !this.success;
    }
    
    getData() {
        if (this.success) {
            return this.data;
        }
        throw new Error('Cannot get data from failed result');
    }
    
    getError() {
        if (this.isFailure()) {
            return this.error;
        }
        throw new Error('Cannot get error from successful result');
    }
}

// Example 34: Using Result pattern
function divide(a, b) {
    if (b === 0) {
        return Result.failure(new Error('Division by zero'));
    }
    return Result.success(a / b);
}

function processDivision(a, b) {
    const result = divide(a, b);
    
    if (result.isSuccess()) {
        console.log('Result:', result.getData());
    } else {
        console.error('Error:', result.getError().message);
    }
    
    return result;
}

processDivision(10, 2); // "Result: 5"
processDivision(10, 0); // "Error: Division by zero"

// Example 35: Error handling middleware pattern
class ErrorHandler {
    constructor() {
        this.handlers = new Map();
    }
    
    register(errorType, handler) {
        this.handlers.set(errorType, handler);
    }
    
    handle(error) {
        const errorType = error.constructor;
        const handler = this.handlers.get(errorType);
        
        if (handler) {
            return handler(error);
        }
        
        // Default handler
        console.error('Unhandled error:', error.message);
        return false;
    }
}

const errorHandler = new ErrorHandler();

errorHandler.register(ValidationError, (error) => {
    console.error(`Validation error: ${error.message} in field '${error.field}'`);
    return true;
});

errorHandler.register(NetworkError, (error) => {
    console.error(`Network error: ${error.message} (Status: ${error.statusCode})`);
    return true;
});

// Usage
try {
    throw new ValidationError('Invalid input', 'email');
} catch (error) {
    errorHandler.handle(error);
}
```

## **Follow-up Questions for Topic 8:**

### **Question 1:** "What's the difference between throw and return in error handling?"

**Answer:** 
- **throw**: Stops execution and propagates the error up the call stack. Used for exceptional conditions.
- **return**: Returns a value and continues normal execution. Used for expected conditions.

**Example:**
```javascript
function divide(a, b) {
    if (b === 0) {
        throw new Error('Division by zero'); // Stops execution
    }
    return a / b; // Returns value and continues
}
```

### **Question 2:** "How do you handle errors in async/await vs promises?"

**Answer:** 
**Async/await:**
```javascript
try {
    const result = await asyncFunction();
} catch (error) {
    console.error(error);
}
```

**Promises:**
```javascript
asyncFunction()
    .then(result => console.log(result))
    .catch(error => console.error(error));
```

### **Question 3:** "What's the difference between Promise.all() and Promise.allSettled() for error handling?"

**Answer:** 
- **Promise.all()**: Fails fast - if any promise rejects, the entire operation fails
- **Promise.allSettled()**: Waits for all promises to settle (resolve or reject) and returns results for all

### **Question 4:** "When should you create custom error classes?"

**Answer:** 
Create custom error classes when you need to:
- Distinguish between different types of errors
- Add additional context (error codes, timestamps, etc.)
- Implement specific error handling logic
- Provide better debugging information
- Create error hierarchies for complex applications

---

This completes **Topic 8: Error Handling**. The explanations cover all aspects of error handling in JavaScript, from basic try-catch to advanced patterns, with practical examples and best practices.

Would you like me to continue with **Topic 9: DOM Manipulation** next?


```javascript
// Example 1: SyntaxError - Invalid syntax
// const invalid = { name: 'John', age: 30, }; // SyntaxError: Unexpected token }

// Example 2: ReferenceError - Variable not declared
// console.log(undeclaredVariable); // ReferenceError: undeclaredVariable is not defined

// Example 3: TypeError - Wrong type of value
const obj = null;
// console.log(obj.name); // TypeError: Cannot read property 'name' of null

// Example 4: RangeError - Value out of range
// const arr = new Array(-1); // RangeError: Invalid array length

// Example 5: URIError - Invalid URI
// decodeURIComponent('%'); // URIError: URI malformed

// Example 6: EvalError - Error in eval() function
// eval('const x ='); // EvalError: Unexpected end of input

// Example 7: Custom Error
class CustomError extends Error {
    constructor(message, code) {
        super(message);
        this.name = 'CustomError';
        this.code = code;
    }
}

const customError = new CustomError('Something went wrong', 'CUSTOM_001');
console.log(customError.name);    // 'CustomError'
console.log(customError.message); // 'Something went wrong'
console.log(customError.code);    // 'CUSTOM_001'
```

```javascript
// Example 8: Error object properties
function demonstrateError() {
    try {
        throw new Error('This is a test error');
    } catch (error) {
        console.log('Error name:', error.name);           // 'Error'
        console.log('Error message:', error.message);     // 'This is a test error'
        console.log('Error stack:', error.stack);         // Stack trace
        console.log('Error constructor:', error.constructor.name); // 'Error'
    }
}

demonstrateError();

// Example 9: Creating custom error with stack trace
function createCustomError(message) {
    const error = new Error(message);
    error.name = 'CustomError';
    error.timestamp = new Date().toISOString();
    return error;
}

try {
    throw createCustomError('Custom error occurred');
} catch (error) {
    console.log('Name:', error.name);
    console.log('Message:', error.message);
    console.log('Timestamp:', error.timestamp);
    console.log('Stack:', error.stack);
}
```

```javascript
// Example 10: Basic try-catch
function divide(a, b) {
    try {
        if (b === 0) {
            throw new Error('Division by zero is not allowed');
        }
        return a / b;
    } catch (error) {
        console.error('Error occurred:', error.message);
        return null;
    }
}

console.log(divide(10, 2)); // 5
console.log(divide(10, 0)); // null (with error message)

// Example 11: Try-catch with different error types
function processData(data) {
    try {
        if (!data) {
            throw new Error('Data is required');
        }
        
        if (typeof data !== 'object') {
            throw new TypeError('Data must be an object');
        }
        
        if (!data.name) {
            throw new ReferenceError('Data must have a name property');
        }
        
        return `Processing ${data.name}`;
    } catch (error) {
        if (error instanceof TypeError) {
            console.error('Type error:', error.message);
        } else if (error instanceof ReferenceError) {
            console.error('Reference error:', error.message);
        } else {
            console.error('General error:', error.message);
        }
        return null;
    }
}

console.log(processData(null));           // null (with error message)
console.log(processData('string'));       // null (with type error message)
console.log(processData({}));             // null (with reference error message)
console.log(processData({ name: 'John' })); // "Processing John"

// Example 12: Try-catch with async operations
async function fetchUserData(userId) {
    try {
        const response = await fetch(`/api/users/${userId}`);
        
        if (!response.ok) {
            throw new Error(`HTTP ${response.status}: ${response.statusText}`);
        }
        
        const userData = await response.json();
        return userData;
    } catch (error) {
        console.error('Failed to fetch user data:', error.message);
        throw error; // Re-throw to let caller handle
    }
}

// Usage
fetchUserData(123)
    .then(userData => console.log('User data:', userData))
    .catch(error => console.error('Error in caller:', error.message));
```

```javascript
// Example 13: Finally block - always executes
function riskyOperation() {
    let resource = null;
    
    try {
        resource = acquireResource();
        console.log('Resource acquired');
        
        // Simulate some operation that might fail
        if (Math.random() > 0.5) {
            throw new Error('Operation failed');
        }
        
        console.log('Operation successful');
        return 'Success';
    } catch (error) {
        console.error('Operation failed:', error.message);
        return 'Failed';
    } finally {
        // This always executes, regardless of success or failure
        if (resource) {
            releaseResource(resource);
            console.log('Resource released');
        }
    }
}

function acquireResource() {
    console.log('Acquiring resource...');
    return { id: 1, type: 'database' };
}

function releaseResource(resource) {
    console.log(`Releasing resource ${resource.id}...`);
}

console.log(riskyOperation());

// Example 14: Finally block with return values
function testFinally() {
    try {
        console.log('In try block');
        return 'try';
    } catch (error) {
        console.log('In catch block');
        return 'catch';
    } finally {
        console.log('In finally block');
        // If you return here, it overrides the try/catch return
        // return 'finally';
    }
}

console.log(testFinally()); // "try" (finally doesn't return)

// Example 15: Finally block with exceptions
function testFinallyException() {
    try {
        console.log('In try block');
        return 'try';
    } catch (error) {
        console.log('In catch block');
        return 'catch';
    } finally {
        console.log('In finally block');
        throw new Error('Exception in finally');
    }
}

try {
    console.log(testFinallyException());
} catch (error) {
    console.error('Caught exception:', error.message); // "Exception in finally"
}
```

```javascript
// Example 16: Nested try-catch blocks
function outerFunction() {
    try {
        console.log('Outer try block');
        innerFunction();
    } catch (error) {
        console.error('Outer catch:', error.message);
    }
}

function innerFunction() {
    try {
        console.log('Inner try block');
        throw new Error('Inner error');
    } catch (error) {
        console.error('Inner catch:', error.message);
        throw new Error('Re-thrown from inner'); // Re-throw
    }
}

outerFunction();

// Example 17: Error propagation
function level1() {
    try {
        level2();
    } catch (error) {
        console.error('Level 1 caught:', error.message);
        throw new Error(`Level 1: ${error.message}`);
    }
}

function level2() {
    try {
        level3();
    } catch (error) {
        console.error('Level 2 caught:', error.message);
        throw new Error(`Level 2: ${error.message}`);
    }
}

function level3() {
    throw new Error('Original error from level 3');
}

try {
    level1();
} catch (error) {
    console.error('Final catch:', error.message); // "Level 1: Level 2: Original error from level 3"
}
```

```javascript
// Example 18: Basic promise error handling
function fetchData() {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            const success = Math.random() > 0.5;
            if (success) {
                resolve({ data: 'Success data' });
            } else {
                reject(new Error('Failed to fetch data'));
            }
        }, 1000);
    });
}

fetchData()
    .then(data => {
        console.log('Success:', data);
    })
    .catch(error => {
        console.error('Error:', error.message);
    });

// Example 19: Promise error handling with multiple .then()
function processData() {
    return fetchData()
        .then(data => {
            console.log('Step 1:', data);
            return data.data.toUpperCase();
        })
        .then(upperData => {
            console.log('Step 2:', upperData);
            return upperData.length;
        })
        .then(length => {
            console.log('Step 3:', length);
            return length * 2;
        })
        .catch(error => {
            console.error('Error in any step:', error.message);
            return 0; // Default value
        });
}

processData().then(result => {
    console.log('Final result:', result);
});

// Example 20: Promise error handling with async/await
async function processDataAsync() {
    try {
        const data = await fetchData();
        console.log('Step 1:', data);
        
        const upperData = data.data.toUpperCase();
        console.log('Step 2:', upperData);
        
        const length = upperData.length;
        console.log('Step 3:', length);
        
        return length * 2;
    } catch (error) {
        console.error('Error in async function:', error.message);
        return 0; // Default value
    }
}

processDataAsync().then(result => {
    console.log('Final result:', result);
});
```

```javascript
// Example 21: Promise.all() error handling
function fetchUser(id) {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            if (id === 2) {
                reject(new Error(`User ${id} not found`));
            } else {
                resolve({ id, name: `User ${id}` });
            }
        }, Math.random() * 1000);
    });
}

// Promise.all() fails if any promise rejects
Promise.all([
    fetchUser(1),
    fetchUser(2), // This will reject
    fetchUser(3)
])
.then(users => {
    console.log('All users:', users);
})
.catch(error => {
    console.error('Promise.all failed:', error.message);
});

// Example 22: Promise.allSettled() - handles all promises
Promise.allSettled([
    fetchUser(1),
    fetchUser(2), // This will reject
    fetchUser(3)
])
.then(results => {
    results.forEach((result, index) => {
        if (result.status === 'fulfilled') {
            console.log(`User ${index + 1}:`, result.value);
        } else {
            console.error(`User ${index + 1} failed:`, result.reason.message);
        }
    });
});

// Example 23: Promise.race() error handling
function timeoutPromise(ms) {
    return new Promise((_, reject) => {
        setTimeout(() => reject(new Error('Timeout')), ms);
    });
}

function fetchWithTimeout(url, timeout = 5000) {
    return Promise.race([
        fetch(url),
        timeoutPromise(timeout)
    ]);
}

fetchWithTimeout('/api/data', 3000)
    .then(response => response.json())
    .then(data => console.log('Data:', data))
    .catch(error => {
        if (error.message === 'Timeout') {
            console.error('Request timed out');
        } else {
            console.error('Request failed:', error.message);
        }
    });
```

```javascript
// Example 24: Async/await error handling patterns
async function fetchUserData(userId) {
    try {
        const response = await fetch(`/api/users/${userId}`);
        
        if (!response.ok) {
            throw new Error(`HTTP ${response.status}: ${response.statusText}`);
        }
        
        const userData = await response.json();
        return userData;
    } catch (error) {
        console.error('Failed to fetch user data:', error.message);
        throw error; // Re-throw to let caller handle
    }
}

// Example 25: Multiple async operations with error handling
async function fetchMultipleUsers(userIds) {
    const results = [];
    const errors = [];
    
    for (const userId of userIds) {
        try {
            const userData = await fetchUserData(userId);
            results.push(userData);
        } catch (error) {
            errors.push({ userId, error: error.message });
        }
    }
    
    return { results, errors };
}

// Example 26: Parallel async operations with error handling
async function fetchMultipleUsersParallel(userIds) {
    const promises = userIds.map(async (userId) => {
        try {
            return await fetchUserData(userId);
        } catch (error) {
            return { error: error.message, userId };
        }
    });
    
    const results = await Promise.all(promises);
    return results;
}

// Example 27: Retry mechanism with async/await
async function fetchWithRetry(url, maxRetries = 3) {
    for (let i = 0; i < maxRetries; i++) {
        try {
            const response = await fetch(url);
            if (response.ok) {
                return await response.json();
            }
            throw new Error(`HTTP ${response.status}`);
        } catch (error) {
            console.log(`Attempt ${i + 1} failed:`, error.message);
            if (i === maxRetries - 1) {
                throw new Error(`Failed after ${maxRetries} attempts: ${error.message}`);
            }
            // Wait before retrying
            await new Promise(resolve => setTimeout(resolve, 1000 * (i + 1)));
        }
    }
}
```

```javascript
// Example 28: Basic custom error class
class ValidationError extends Error {
    constructor(message, field) {
        super(message);
        this.name = 'ValidationError';
        this.field = field;
    }
}

class NetworkError extends Error {
    constructor(message, statusCode) {
        super(message);
        this.name = 'NetworkError';
        this.statusCode = statusCode;
    }
}

class DatabaseError extends Error {
    constructor(message, operation) {
        super(message);
        this.name = 'DatabaseError';
        this.operation = operation;
    }
}

// Example 29: Using custom error classes
function validateUser(user) {
    if (!user.name) {
        throw new ValidationError('Name is required', 'name');
    }
    
    if (!user.email) {
        throw new ValidationError('Email is required', 'email');
    }
    
    if (!user.email.includes('@')) {
        throw new ValidationError('Invalid email format', 'email');
    }
    
    return true;
}

function saveUser(user) {
    try {
        validateUser(user);
        // Simulate database save
        if (Math.random() > 0.7) {
            throw new DatabaseError('Failed to save user', 'INSERT');
        }
        return { success: true, id: Math.random() };
    } catch (error) {
        if (error instanceof ValidationError) {
            console.error(`Validation error in field '${error.field}': ${error.message}`);
        } else if (error instanceof DatabaseError) {
            console.error(`Database error during ${error.operation}: ${error.message}`);
        } else {
            console.error('Unexpected error:', error.message);
        }
        throw error;
    }
}

// Example 30: Error hierarchy
class AppError extends Error {
    constructor(message, code) {
        super(message);
        this.name = 'AppError';
        this.code = code;
        this.timestamp = new Date().toISOString();
    }
}

class UserError extends AppError {
    constructor(message, code, userId) {
        super(message, code);
        this.name = 'UserError';
        this.userId = userId;
    }
}

class PermissionError extends UserError {
    constructor(message, userId, requiredPermission) {
        super(message, 'PERMISSION_DENIED', userId);
        this.name = 'PermissionError';
        this.requiredPermission = requiredPermission;
    }
}

// Example 31: Error handling with custom error classes
function checkPermission(userId, permission) {
    if (!userId) {
        throw new UserError('User ID is required', 'MISSING_USER_ID');
    }
    
    if (!permission) {
        throw new UserError('Permission is required', 'MISSING_PERMISSION', userId);
    }
    
    // Simulate permission check
    if (Math.random() > 0.5) {
        throw new PermissionError('Insufficient permissions', userId, permission);
    }
    
    return true;
}

try {
    checkPermission('user123', 'admin');
} catch (error) {
    if (error instanceof PermissionError) {
        console.error(`Permission denied for user ${error.userId}: ${error.message}`);
        console.error(`Required permission: ${error.requiredPermission}`);
    } else if (error instanceof UserError) {
        console.error(`User error: ${error.message} (Code: ${error.code})`);
    } else if (error instanceof AppError) {
        console.error(`App error: ${error.message} (Code: ${error.code})`);
    } else {
        console.error(`Unexpected error: ${error.message}`);
    }
}
```

```javascript
// Example 32: Error boundary pattern
class ErrorBoundary {
    constructor() {
        this.errors = [];
    }
    
    async execute(operation) {
        try {
            return await operation();
        } catch (error) {
            this.errors.push({
                error,
                timestamp: new Date().toISOString(),
                operation: operation.name || 'anonymous'
            });
            throw error;
        }
    }
    
    getErrors() {
        return this.errors;
    }
    
    clearErrors() {
        this.errors = [];
    }
}

// Example 33: Result pattern for error handling
class Result {
    constructor(success, data, error) {
        this.success = success;
        this.data = data;
        this.error = error;
    }
    
    static success(data) {
        return new Result(true, data, null);
    }
    
    static failure(error) {
        return new Result(false, null, error);
    }
    
    isSuccess() {
        return this.success;
    }
    
    isFailure() {
        return !this.success;
    }
    
    getData() {
        if (this.success) {
            return this.data;
        }
        throw new Error('Cannot get data from failed result');
    }
    
    getError() {
        if (this.isFailure()) {
            return this.error;
        }
        throw new Error('Cannot get error from successful result');
    }
}

// Example 34: Using Result pattern
function divide(a, b) {
    if (b === 0) {
        return Result.failure(new Error('Division by zero'));
    }
    return Result.success(a / b);
}

function processDivision(a, b) {
    const result = divide(a, b);
    
    if (result.isSuccess()) {
        console.log('Result:', result.getData());
    } else {
        console.error('Error:', result.getError().message);
    }
    
    return result;
}

processDivision(10, 2); // "Result: 5"
processDivision(10, 0); // "Error: Division by zero"

// Example 35: Error handling middleware pattern
class ErrorHandler {
    constructor() {
        this.handlers = new Map();
    }
    
    register(errorType, handler) {
        this.handlers.set(errorType, handler);
    }
    
    handle(error) {
        const errorType = error.constructor;
        const handler = this.handlers.get(errorType);
        
        if (handler) {
            return handler(error);
        }
        
        // Default handler
        console.error('Unhandled error:', error.message);
        return false;
    }
}

const errorHandler = new ErrorHandler();

errorHandler.register(ValidationError, (error) => {
    console.error(`Validation error: ${error.message} in field '${error.field}'`);
    return true;
});

errorHandler.register(NetworkError, (error) => {
    console.error(`Network error: ${error.message} (Status: ${error.statusCode})`);
    return true;
});

// Usage
try {
    throw new ValidationError('Invalid input', 'email');
} catch (error) {
    errorHandler.handle(error);
}
```

```javascript
function divide(a, b) {
    if (b === 0) {
        throw new Error('Division by zero'); // Stops execution
    }
    return a / b; // Returns value and continues
}
```

```javascript
try {
    const result = await asyncFunction();
} catch (error) {
    console.error(error);
}
```

```javascript
asyncFunction()
    .then(result => console.log(result))
    .catch(error => console.error(error));
```

```javascript
// Example 1: SyntaxError - Invalid syntax
// const invalid = { name: 'John', age: 30, }; // SyntaxError: Unexpected token }

// Example 2: ReferenceError - Variable not declared
// console.log(undeclaredVariable); // ReferenceError: undeclaredVariable is not defined

// Example 3: TypeError - Wrong type of value
const obj = null;
// console.log(obj.name); // TypeError: Cannot read property 'name' of null

// Example 4: RangeError - Value out of range
// const arr = new Array(-1); // RangeError: Invalid array length

// Example 5: URIError - Invalid URI
// decodeURIComponent('%'); // URIError: URI malformed

// Example 6: EvalError - Error in eval() function
// eval('const x ='); // EvalError: Unexpected end of input

// Example 7: Custom Error
class CustomError extends Error {
    constructor(message, code) {
        super(message);
        this.name = 'CustomError';
        this.code = code;
    }
}

const customError = new CustomError('Something went wrong', 'CUSTOM_001');
console.log(customError.name);    // 'CustomError'
console.log(customError.message); // 'Something went wrong'
console.log(customError.code);    // 'CUSTOM_001'
```

```javascript
// Example 8: Error object properties
function demonstrateError() {
    try {
        throw new Error('This is a test error');
    } catch (error) {
        console.log('Error name:', error.name);           // 'Error'
        console.log('Error message:', error.message);     // 'This is a test error'
        console.log('Error stack:', error.stack);         // Stack trace
        console.log('Error constructor:', error.constructor.name); // 'Error'
    }
}

demonstrateError();

// Example 9: Creating custom error with stack trace
function createCustomError(message) {
    const error = new Error(message);
    error.name = 'CustomError';
    error.timestamp = new Date().toISOString();
    return error;
}

try {
    throw createCustomError('Custom error occurred');
} catch (error) {
    console.log('Name:', error.name);
    console.log('Message:', error.message);
    console.log('Timestamp:', error.timestamp);
    console.log('Stack:', error.stack);
}
```

```javascript
// Example 10: Basic try-catch
function divide(a, b) {
    try {
        if (b === 0) {
            throw new Error('Division by zero is not allowed');
        }
        return a / b;
    } catch (error) {
        console.error('Error occurred:', error.message);
        return null;
    }
}

console.log(divide(10, 2)); // 5
console.log(divide(10, 0)); // null (with error message)

// Example 11: Try-catch with different error types
function processData(data) {
    try {
        if (!data) {
            throw new Error('Data is required');
        }
        
        if (typeof data !== 'object') {
            throw new TypeError('Data must be an object');
        }
        
        if (!data.name) {
            throw new ReferenceError('Data must have a name property');
        }
        
        return `Processing ${data.name}`;
    } catch (error) {
        if (error instanceof TypeError) {
            console.error('Type error:', error.message);
        } else if (error instanceof ReferenceError) {
            console.error('Reference error:', error.message);
        } else {
            console.error('General error:', error.message);
        }
        return null;
    }
}

console.log(processData(null));           // null (with error message)
console.log(processData('string'));       // null (with type error message)
console.log(processData({}));             // null (with reference error message)
console.log(processData({ name: 'John' })); // "Processing John"

// Example 12: Try-catch with async operations
async function fetchUserData(userId) {
    try {
        const response = await fetch(`/api/users/${userId}`);
        
        if (!response.ok) {
            throw new Error(`HTTP ${response.status}: ${response.statusText}`);
        }
        
        const userData = await response.json();
        return userData;
    } catch (error) {
        console.error('Failed to fetch user data:', error.message);
        throw error; // Re-throw to let caller handle
    }
}

// Usage
fetchUserData(123)
    .then(userData => console.log('User data:', userData))
    .catch(error => console.error('Error in caller:', error.message));
```

```javascript
// Example 13: Finally block - always executes
function riskyOperation() {
    let resource = null;
    
    try {
        resource = acquireResource();
        console.log('Resource acquired');
        
        // Simulate some operation that might fail
        if (Math.random() > 0.5) {
            throw new Error('Operation failed');
        }
        
        console.log('Operation successful');
        return 'Success';
    } catch (error) {
        console.error('Operation failed:', error.message);
        return 'Failed';
    } finally {
        // This always executes, regardless of success or failure
        if (resource) {
            releaseResource(resource);
            console.log('Resource released');
        }
    }
}

function acquireResource() {
    console.log('Acquiring resource...');
    return { id: 1, type: 'database' };
}

function releaseResource(resource) {
    console.log(`Releasing resource ${resource.id}...`);
}

console.log(riskyOperation());

// Example 14: Finally block with return values
function testFinally() {
    try {
        console.log('In try block');
        return 'try';
    } catch (error) {
        console.log('In catch block');
        return 'catch';
    } finally {
        console.log('In finally block');
        // If you return here, it overrides the try/catch return
        // return 'finally';
    }
}

console.log(testFinally()); // "try" (finally doesn't return)

// Example 15: Finally block with exceptions
function testFinallyException() {
    try {
        console.log('In try block');
        return 'try';
    } catch (error) {
        console.log('In catch block');
        return 'catch';
    } finally {
        console.log('In finally block');
        throw new Error('Exception in finally');
    }
}

try {
    console.log(testFinallyException());
} catch (error) {
    console.error('Caught exception:', error.message); // "Exception in finally"
}
```

```javascript
// Example 16: Nested try-catch blocks
function outerFunction() {
    try {
        console.log('Outer try block');
        innerFunction();
    } catch (error) {
        console.error('Outer catch:', error.message);
    }
}

function innerFunction() {
    try {
        console.log('Inner try block');
        throw new Error('Inner error');
    } catch (error) {
        console.error('Inner catch:', error.message);
        throw new Error('Re-thrown from inner'); // Re-throw
    }
}

outerFunction();

// Example 17: Error propagation
function level1() {
    try {
        level2();
    } catch (error) {
        console.error('Level 1 caught:', error.message);
        throw new Error(`Level 1: ${error.message}`);
    }
}

function level2() {
    try {
        level3();
    } catch (error) {
        console.error('Level 2 caught:', error.message);
        throw new Error(`Level 2: ${error.message}`);
    }
}

function level3() {
    throw new Error('Original error from level 3');
}

try {
    level1();
} catch (error) {
    console.error('Final catch:', error.message); // "Level 1: Level 2: Original error from level 3"
}
```

```javascript
// Example 18: Basic promise error handling
function fetchData() {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            const success = Math.random() > 0.5;
            if (success) {
                resolve({ data: 'Success data' });
            } else {
                reject(new Error('Failed to fetch data'));
            }
        }, 1000);
    });
}

fetchData()
    .then(data => {
        console.log('Success:', data);
    })
    .catch(error => {
        console.error('Error:', error.message);
    });

// Example 19: Promise error handling with multiple .then()
function processData() {
    return fetchData()
        .then(data => {
            console.log('Step 1:', data);
            return data.data.toUpperCase();
        })
        .then(upperData => {
            console.log('Step 2:', upperData);
            return upperData.length;
        })
        .then(length => {
            console.log('Step 3:', length);
            return length * 2;
        })
        .catch(error => {
            console.error('Error in any step:', error.message);
            return 0; // Default value
        });
}

processData().then(result => {
    console.log('Final result:', result);
});

// Example 20: Promise error handling with async/await
async function processDataAsync() {
    try {
        const data = await fetchData();
        console.log('Step 1:', data);
        
        const upperData = data.data.toUpperCase();
        console.log('Step 2:', upperData);
        
        const length = upperData.length;
        console.log('Step 3:', length);
        
        return length * 2;
    } catch (error) {
        console.error('Error in async function:', error.message);
        return 0; // Default value
    }
}

processDataAsync().then(result => {
    console.log('Final result:', result);
});
```

```javascript
// Example 21: Promise.all() error handling
function fetchUser(id) {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            if (id === 2) {
                reject(new Error(`User ${id} not found`));
            } else {
                resolve({ id, name: `User ${id}` });
            }
        }, Math.random() * 1000);
    });
}

// Promise.all() fails if any promise rejects
Promise.all([
    fetchUser(1),
    fetchUser(2), // This will reject
    fetchUser(3)
])
.then(users => {
    console.log('All users:', users);
})
.catch(error => {
    console.error('Promise.all failed:', error.message);
});

// Example 22: Promise.allSettled() - handles all promises
Promise.allSettled([
    fetchUser(1),
    fetchUser(2), // This will reject
    fetchUser(3)
])
.then(results => {
    results.forEach((result, index) => {
        if (result.status === 'fulfilled') {
            console.log(`User ${index + 1}:`, result.value);
        } else {
            console.error(`User ${index + 1} failed:`, result.reason.message);
        }
    });
});

// Example 23: Promise.race() error handling
function timeoutPromise(ms) {
    return new Promise((_, reject) => {
        setTimeout(() => reject(new Error('Timeout')), ms);
    });
}

function fetchWithTimeout(url, timeout = 5000) {
    return Promise.race([
        fetch(url),
        timeoutPromise(timeout)
    ]);
}

fetchWithTimeout('/api/data', 3000)
    .then(response => response.json())
    .then(data => console.log('Data:', data))
    .catch(error => {
        if (error.message === 'Timeout') {
            console.error('Request timed out');
        } else {
            console.error('Request failed:', error.message);
        }
    });
```

```javascript
// Example 24: Async/await error handling patterns
async function fetchUserData(userId) {
    try {
        const response = await fetch(`/api/users/${userId}`);
        
        if (!response.ok) {
            throw new Error(`HTTP ${response.status}: ${response.statusText}`);
        }
        
        const userData = await response.json();
        return userData;
    } catch (error) {
        console.error('Failed to fetch user data:', error.message);
        throw error; // Re-throw to let caller handle
    }
}

// Example 25: Multiple async operations with error handling
async function fetchMultipleUsers(userIds) {
    const results = [];
    const errors = [];
    
    for (const userId of userIds) {
        try {
            const userData = await fetchUserData(userId);
            results.push(userData);
        } catch (error) {
            errors.push({ userId, error: error.message });
        }
    }
    
    return { results, errors };
}

// Example 26: Parallel async operations with error handling
async function fetchMultipleUsersParallel(userIds) {
    const promises = userIds.map(async (userId) => {
        try {
            return await fetchUserData(userId);
        } catch (error) {
            return { error: error.message, userId };
        }
    });
    
    const results = await Promise.all(promises);
    return results;
}

// Example 27: Retry mechanism with async/await
async function fetchWithRetry(url, maxRetries = 3) {
    for (let i = 0; i < maxRetries; i++) {
        try {
            const response = await fetch(url);
            if (response.ok) {
                return await response.json();
            }
            throw new Error(`HTTP ${response.status}`);
        } catch (error) {
            console.log(`Attempt ${i + 1} failed:`, error.message);
            if (i === maxRetries - 1) {
                throw new Error(`Failed after ${maxRetries} attempts: ${error.message}`);
            }
            // Wait before retrying
            await new Promise(resolve => setTimeout(resolve, 1000 * (i + 1)));
        }
    }
}
```

```javascript
// Example 28: Basic custom error class
class ValidationError extends Error {
    constructor(message, field) {
        super(message);
        this.name = 'ValidationError';
        this.field = field;
    }
}

class NetworkError extends Error {
    constructor(message, statusCode) {
        super(message);
        this.name = 'NetworkError';
        this.statusCode = statusCode;
    }
}

class DatabaseError extends Error {
    constructor(message, operation) {
        super(message);
        this.name = 'DatabaseError';
        this.operation = operation;
    }
}

// Example 29: Using custom error classes
function validateUser(user) {
    if (!user.name) {
        throw new ValidationError('Name is required', 'name');
    }
    
    if (!user.email) {
        throw new ValidationError('Email is required', 'email');
    }
    
    if (!user.email.includes('@')) {
        throw new ValidationError('Invalid email format', 'email');
    }
    
    return true;
}

function saveUser(user) {
    try {
        validateUser(user);
        // Simulate database save
        if (Math.random() > 0.7) {
            throw new DatabaseError('Failed to save user', 'INSERT');
        }
        return { success: true, id: Math.random() };
    } catch (error) {
        if (error instanceof ValidationError) {
            console.error(`Validation error in field '${error.field}': ${error.message}`);
        } else if (error instanceof DatabaseError) {
            console.error(`Database error during ${error.operation}: ${error.message}`);
        } else {
            console.error('Unexpected error:', error.message);
        }
        throw error;
    }
}

// Example 30: Error hierarchy
class AppError extends Error {
    constructor(message, code) {
        super(message);
        this.name = 'AppError';
        this.code = code;
        this.timestamp = new Date().toISOString();
    }
}

class UserError extends AppError {
    constructor(message, code, userId) {
        super(message, code);
        this.name = 'UserError';
        this.userId = userId;
    }
}

class PermissionError extends UserError {
    constructor(message, userId, requiredPermission) {
        super(message, 'PERMISSION_DENIED', userId);
        this.name = 'PermissionError';
        this.requiredPermission = requiredPermission;
    }
}

// Example 31: Error handling with custom error classes
function checkPermission(userId, permission) {
    if (!userId) {
        throw new UserError('User ID is required', 'MISSING_USER_ID');
    }
    
    if (!permission) {
        throw new UserError('Permission is required', 'MISSING_PERMISSION', userId);
    }
    
    // Simulate permission check
    if (Math.random() > 0.5) {
        throw new PermissionError('Insufficient permissions', userId, permission);
    }
    
    return true;
}

try {
    checkPermission('user123', 'admin');
} catch (error) {
    if (error instanceof PermissionError) {
        console.error(`Permission denied for user ${error.userId}: ${error.message}`);
        console.error(`Required permission: ${error.requiredPermission}`);
    } else if (error instanceof UserError) {
        console.error(`User error: ${error.message} (Code: ${error.code})`);
    } else if (error instanceof AppError) {
        console.error(`App error: ${error.message} (Code: ${error.code})`);
    } else {
        console.error(`Unexpected error: ${error.message}`);
    }
}
```

```javascript
// Example 32: Error boundary pattern
class ErrorBoundary {
    constructor() {
        this.errors = [];
    }
    
    async execute(operation) {
        try {
            return await operation();
        } catch (error) {
            this.errors.push({
                error,
                timestamp: new Date().toISOString(),
                operation: operation.name || 'anonymous'
            });
            throw error;
        }
    }
    
    getErrors() {
        return this.errors;
    }
    
    clearErrors() {
        this.errors = [];
    }
}

// Example 33: Result pattern for error handling
class Result {
    constructor(success, data, error) {
        this.success = success;
        this.data = data;
        this.error = error;
    }
    
    static success(data) {
        return new Result(true, data, null);
    }
    
    static failure(error) {
        return new Result(false, null, error);
    }
    
    isSuccess() {
        return this.success;
    }
    
    isFailure() {
        return !this.success;
    }
    
    getData() {
        if (this.success) {
            return this.data;
        }
        throw new Error('Cannot get data from failed result');
    }
    
    getError() {
        if (this.isFailure()) {
            return this.error;
        }
        throw new Error('Cannot get error from successful result');
    }
}

// Example 34: Using Result pattern
function divide(a, b) {
    if (b === 0) {
        return Result.failure(new Error('Division by zero'));
    }
    return Result.success(a / b);
}

function processDivision(a, b) {
    const result = divide(a, b);
    
    if (result.isSuccess()) {
        console.log('Result:', result.getData());
    } else {
        console.error('Error:', result.getError().message);
    }
    
    return result;
}

processDivision(10, 2); // "Result: 5"
processDivision(10, 0); // "Error: Division by zero"

// Example 35: Error handling middleware pattern
class ErrorHandler {
    constructor() {
        this.handlers = new Map();
    }
    
    register(errorType, handler) {
        this.handlers.set(errorType, handler);
    }
    
    handle(error) {
        const errorType = error.constructor;
        const handler = this.handlers.get(errorType);
        
        if (handler) {
            return handler(error);
        }
        
        // Default handler
        console.error('Unhandled error:', error.message);
        return false;
    }
}

const errorHandler = new ErrorHandler();

errorHandler.register(ValidationError, (error) => {
    console.error(`Validation error: ${error.message} in field '${error.field}'`);
    return true;
});

errorHandler.register(NetworkError, (error) => {
    console.error(`Network error: ${error.message} (Status: ${error.statusCode})`);
    return true;
});

// Usage
try {
    throw new ValidationError('Invalid input', 'email');
} catch (error) {
    errorHandler.handle(error);
}
```

```javascript
function divide(a, b) {
    if (b === 0) {
        throw new Error('Division by zero'); // Stops execution
    }
    return a / b; // Returns value and continues
}
```

```javascript
try {
    const result = await asyncFunction();
} catch (error) {
    console.error(error);
}
```

```javascript
asyncFunction()
    .then(result => console.log(result))
    .catch(error => console.error(error));
```

# **TOPIC 9: DOM MANIPULATION**

## **9.1 Understanding the DOM**

### **What is the DOM?**
The Document Object Model (DOM) is a programming interface that represents HTML and XML documents as a tree structure. Each element, attribute, and text node becomes an object that can be manipulated with JavaScript.

### **DOM Tree Structure**

```javascript
// Example 1: Understanding DOM structure
// HTML:
// <html>
//   <head>
//     <title>My Page</title>
//   </head>
//   <body>
//     <div id="container">
//       <h1>Hello World</h1>
//       <p>This is a paragraph</p>
//     </div>
//   </body>
// </html>

// JavaScript can access and manipulate this structure
console.log(document.documentElement); // <html> element
console.log(document.head);            // <head> element
console.log(document.body);            // <body> element
console.log(document.title);           // "My Page"

// Example 2: DOM node types
function analyzeNode(node, depth = 0) {
    const indent = '  '.repeat(depth);
    const nodeType = node.nodeType;
    const nodeName = node.nodeName;
    const nodeValue = node.nodeValue;
    
    console.log(`${indent}Type: ${nodeType}, Name: ${nodeName}, Value: ${nodeValue}`);
    
    // Recursively analyze child nodes
    for (let child of node.childNodes) {
        analyzeNode(child, depth + 1);
    }
}

// analyzeNode(document.body); // This would show the entire DOM tree
```

## **9.2 Element Selection**

### **Basic Selection Methods**

```javascript
// Example 3: getElementById() - selects element by ID
const container = document.getElementById('container');
console.log(container); // <div id="container">...</div>

// Example 4: getElementsByClassName() - selects elements by class
const elements = document.getElementsByClassName('my-class');
console.log(elements); // HTMLCollection of elements with class 'my-class'

// Example 5: getElementsByTagName() - selects elements by tag name
const paragraphs = document.getElementsByTagName('p');
console.log(paragraphs); // HTMLCollection of all <p> elements

// Example 6: querySelector() - CSS selector syntax
const firstDiv = document.querySelector('div');
const firstParagraph = document.querySelector('p');
const elementById = document.querySelector('#container');
const elementByClass = document.querySelector('.my-class');
const complexSelector = document.querySelector('div.container > p:first-child');

console.log(firstDiv);
console.log(firstParagraph);
console.log(elementById);
console.log(elementByClass);
console.log(complexSelector);

// Example 7: querySelectorAll() - selects all matching elements
const allDivs = document.querySelectorAll('div');
const allParagraphs = document.querySelectorAll('p');
const allElementsWithClass = document.querySelectorAll('.my-class');

console.log(allDivs);        // NodeList of all <div> elements
console.log(allParagraphs);  // NodeList of all <p> elements
console.log(allElementsWithClass); // NodeList of all elements with class 'my-class'

// Example 8: Selecting by attributes
const elementsWithDataAttr = document.querySelectorAll('[data-id]');
const elementsWithSpecificDataAttr = document.querySelectorAll('[data-id="123"]');
const elementsWithClassContaining = document.querySelectorAll('[class*="container"]');

console.log(elementsWithDataAttr);
console.log(elementsWithSpecificDataAttr);
console.log(elementsWithClassContaining);
```

### **Advanced Selection Patterns**

```javascript
// Example 9: Selecting within a specific container
const container = document.getElementById('container');
const paragraphsInContainer = container.querySelectorAll('p');
const firstParagraphInContainer = container.querySelector('p');

console.log(paragraphsInContainer);
console.log(firstParagraphInContainer);

// Example 10: Selecting parent, children, and siblings
const paragraph = document.querySelector('p');

// Parent
const parent = paragraph.parentElement;
console.log(parent);

// Children
const children = paragraph.children;
const firstChild = paragraph.firstElementChild;
const lastChild = paragraph.lastElementChild;

console.log(children);
console.log(firstChild);
console.log(lastChild);

// Siblings
const nextSibling = paragraph.nextElementSibling;
const previousSibling = paragraph.previousElementSibling;

console.log(nextSibling);
console.log(previousSibling);

// Example 11: Selecting by position
const firstElement = document.querySelector('div:first-child');
const lastElement = document.querySelector('div:last-child');
const nthElement = document.querySelector('div:nth-child(2)');
const oddElements = document.querySelectorAll('div:nth-child(odd)');
const evenElements = document.querySelectorAll('div:nth-child(even)');

console.log(firstElement);
console.log(lastElement);
console.log(nthElement);
console.log(oddElements);
console.log(evenElements);

// Example 12: Selecting by content
const elementsWithText = document.querySelectorAll('*:contains("Hello")');
const emptyElements = document.querySelectorAll('*:empty');
const elementsWithAttribute = document.querySelectorAll('*[title]');

console.log(elementsWithText);
console.log(emptyElements);
console.log(elementsWithAttribute);
```

## **9.3 Element Creation and Manipulation**

### **Creating Elements**

```javascript
// Example 13: Creating elements
const div = document.createElement('div');
const paragraph = document.createElement('p');
const span = document.createElement('span');
const button = document.createElement('button');

console.log(div);     // <div></div>
console.log(paragraph); // <p></p>
console.log(span);    // <span></span>
console.log(button);  // <button></button>

// Example 14: Creating elements with attributes
const link = document.createElement('a');
link.href = 'https://example.com';
link.target = '_blank';
link.textContent = 'Visit Example';
link.className = 'external-link';
link.id = 'example-link';

console.log(link); // <a href="https://example.com" target="_blank" class="external-link" id="example-link">Visit Example</a>

// Example 15: Creating elements with data attributes
const card = document.createElement('div');
card.setAttribute('data-id', '123');
card.setAttribute('data-category', 'product');
card.setAttribute('data-price', '29.99');

console.log(card); // <div data-id="123" data-category="product" data-price="29.99"></div>

// Example 16: Creating elements with innerHTML
const container = document.createElement('div');
container.innerHTML = `
    <h2>Product Title</h2>
    <p>Product description</p>
    <button>Add to Cart</button>
`;

console.log(container);

// Example 17: Creating elements with DocumentFragment
const fragment = document.createDocumentFragment();
const items = ['Item 1', 'Item 2', 'Item 3'];

items.forEach(item => {
    const li = document.createElement('li');
    li.textContent = item;
    fragment.appendChild(li);
});

// Append all items at once (more efficient)
const ul = document.createElement('ul');
ul.appendChild(fragment);
console.log(ul);
```

### **Adding and Removing Elements**

```javascript
// Example 18: Adding elements to the DOM
const container = document.getElementById('container');
const newDiv = document.createElement('div');
newDiv.textContent = 'New div';
newDiv.className = 'new-element';

// appendChild() - adds to the end
container.appendChild(newDiv);

// insertBefore() - adds before a specific element
const existingElement = container.querySelector('p');
const newParagraph = document.createElement('p');
newParagraph.textContent = 'New paragraph';
container.insertBefore(newParagraph, existingElement);

// insertAdjacentElement() - more flexible positioning
const newSpan = document.createElement('span');
newSpan.textContent = 'New span';
existingElement.insertAdjacentElement('afterend', newSpan);

// Example 19: Removing elements
const elementToRemove = container.querySelector('.new-element');
container.removeChild(elementToRemove);

// Modern way to remove
const anotherElement = container.querySelector('span');
anotherElement.remove();

// Example 20: Replacing elements
const oldElement = container.querySelector('p');
const newElement = document.createElement('div');
newElement.textContent = 'Replaced element';
newElement.className = 'replaced';

container.replaceChild(newElement, oldElement);

// Modern way to replace
const anotherOldElement = container.querySelector('div');
const anotherNewElement = document.createElement('span');
anotherNewElement.textContent = 'Another replaced element';
anotherOldElement.replaceWith(anotherNewElement);

// Example 21: Cloning elements
const originalElement = container.querySelector('.replaced');
const clonedElement = originalElement.cloneNode(true); // true = deep clone
clonedElement.textContent = 'Cloned element';
container.appendChild(clonedElement);

// Shallow clone (only the element itself)
const shallowClone = originalElement.cloneNode(false);
console.log(shallowClone); // <div class="replaced"></div>
```

### **Modifying Element Content**

```javascript
// Example 22: Modifying text content
const paragraph = document.querySelector('p');

// textContent - gets/sets text content
paragraph.textContent = 'New text content';
console.log(paragraph.textContent); // "New text content"

// innerText - gets/sets visible text (respects CSS)
paragraph.innerText = 'New inner text';
console.log(paragraph.innerText); // "New inner text"

// innerHTML - gets/sets HTML content
paragraph.innerHTML = '<strong>Bold text</strong> and <em>italic text</em>';
console.log(paragraph.innerHTML); // "<strong>Bold text</strong> and <em>italic text</em>"

// Example 23: Modifying attributes
const link = document.createElement('a');
link.href = 'https://example.com';
link.target = '_blank';
link.className = 'external-link';

// Getting attributes
console.log(link.href);        // "https://example.com"
console.log(link.target);      // "_blank"
console.log(link.className);   // "external-link"

// Setting attributes
link.href = 'https://new-example.com';
link.target = '_self';
link.className = 'internal-link';

// Using setAttribute/getAttribute
link.setAttribute('data-id', '123');
link.setAttribute('aria-label', 'Visit new example');
console.log(link.getAttribute('data-id')); // "123"
console.log(link.getAttribute('aria-label')); // "Visit new example"

// Example 24: Modifying CSS classes
const element = document.createElement('div');

// Adding classes
element.classList.add('class1', 'class2');
element.classList.add('class3');

// Removing classes
element.classList.remove('class2');
element.classList.remove('class1', 'class3');

// Toggling classes
element.classList.toggle('active');
element.classList.toggle('active'); // Toggles off

// Checking if class exists
if (element.classList.contains('active')) {
    console.log('Element has active class');
}

// Replacing classes
element.classList.replace('class1', 'new-class');

// Example 25: Modifying styles
const styledElement = document.createElement('div');

// Setting individual styles
styledElement.style.color = 'red';
styledElement.style.backgroundColor = 'blue';
styledElement.style.fontSize = '16px';
styledElement.style.padding = '10px';

// Setting multiple styles at once
styledElement.style.cssText = 'color: red; background-color: blue; font-size: 16px; padding: 10px;';

// Getting computed styles
const computedStyle = window.getComputedStyle(styledElement);
console.log(computedStyle.color); // "rgb(255, 0, 0)"
console.log(computedStyle.backgroundColor); // "rgb(0, 0, 255)"

// Example 26: Modifying data attributes
const dataElement = document.createElement('div');
dataElement.dataset.id = '123';
dataElement.dataset.category = 'product';
dataElement.dataset.price = '29.99';

console.log(dataElement.dataset.id); // "123"
console.log(dataElement.dataset.category); // "product"
console.log(dataElement.dataset.price); // "29.99"

// Modifying data attributes
dataElement.dataset.id = '456';
dataElement.dataset.category = 'service';
delete dataElement.dataset.price;

console.log(dataElement.dataset); // { id: "456", category: "service" }
```

## **9.4 Event Handling**

### **Basic Event Handling**

```javascript
// Example 27: Adding event listeners
const button = document.createElement('button');
button.textContent = 'Click me';

// addEventListener() - modern way
button.addEventListener('click', function(event) {
    console.log('Button clicked!');
    console.log('Event:', event);
    console.log('Target:', event.target);
    console.log('Current target:', event.currentTarget);
});

// Adding multiple event listeners
button.addEventListener('mouseover', function() {
    console.log('Mouse over button');
});

button.addEventListener('mouseout', function() {
    console.log('Mouse out of button');
});

// Example 28: Event object properties
button.addEventListener('click', function(event) {
    console.log('Event type:', event.type);
    console.log('Event target:', event.target);
    console.log('Event current target:', event.currentTarget);
    console.log('Event bubbles:', event.bubbles);
    console.log('Event cancelable:', event.cancelable);
    console.log('Event default prevented:', event.defaultPrevented);
    console.log('Event timestamp:', event.timeStamp);
    console.log('Event phase:', event.eventPhase);
});

// Example 29: Preventing default behavior
const link = document.createElement('a');
link.href = 'https://example.com';
link.textContent = 'Click me';

link.addEventListener('click', function(event) {
    event.preventDefault(); // Prevents navigation
    console.log('Link clicked but navigation prevented');
});

// Example 30: Stopping event propagation
const container = document.createElement('div');
const button = document.createElement('button');
button.textContent = 'Click me';
container.appendChild(button);

container.addEventListener('click', function() {
    console.log('Container clicked');
});

button.addEventListener('click', function(event) {
    event.stopPropagation(); // Prevents event from bubbling up
    console.log('Button clicked');
});

// Example 31: Event delegation
const list = document.createElement('ul');
list.innerHTML = `
    <li>Item 1</li>
    <li>Item 2</li>
    <li>Item 3</li>
`;

// Instead of adding listeners to each li, add one to the ul
list.addEventListener('click', function(event) {
    if (event.target.tagName === 'LI') {
        console.log('List item clicked:', event.target.textContent);
    }
});

// Adding new items dynamically
const newItem = document.createElement('li');
newItem.textContent = 'Item 4';
list.appendChild(newItem); // This will also work with the delegated listener
```

### **Advanced Event Handling**

```javascript
// Example 32: Custom events
const button = document.createElement('button');
button.textContent = 'Trigger custom event';

// Creating and dispatching custom events
button.addEventListener('click', function() {
    const customEvent = new CustomEvent('myCustomEvent', {
        detail: { message: 'Hello from custom event!' },
        bubbles: true,
        cancelable: true
    });
    
    this.dispatchEvent(customEvent);
});

// Listening for custom events
button.addEventListener('myCustomEvent', function(event) {
    console.log('Custom event received:', event.detail.message);
});

// Example 33: Event listener options
const button = document.createElement('button');
button.textContent = 'Click me';

// Using options object
button.addEventListener('click', function() {
    console.log('Button clicked');
}, {
    once: true,        // Listener will only fire once
    passive: true,     // Listener cannot call preventDefault()
    capture: false     // Listener will not be called during capture phase
});

// Example 34: Removing event listeners
const button = document.createElement('button');
button.textContent = 'Click me';

function handleClick() {
    console.log('Button clicked');
}

// Adding listener
button.addEventListener('click', handleClick);

// Removing listener (must be the same function reference)
button.removeEventListener('click', handleClick);

// Example 35: Event phases (capture, target, bubble)
const container = document.createElement('div');
const button = document.createElement('button');
button.textContent = 'Click me';
container.appendChild(button);

// Capture phase (event goes down the DOM tree)
container.addEventListener('click', function() {
    console.log('Container - capture phase');
}, true);

// Target phase (event reaches the target element)
button.addEventListener('click', function() {
    console.log('Button - target phase');
});

// Bubble phase (event bubbles up the DOM tree)
container.addEventListener('click', function() {
    console.log('Container - bubble phase');
}, false);

// Example 36: Keyboard events
const input = document.createElement('input');
input.type = 'text';
input.placeholder = 'Type something...';

input.addEventListener('keydown', function(event) {
    console.log('Key down:', event.key);
    console.log('Key code:', event.keyCode);
    console.log('Ctrl key:', event.ctrlKey);
    console.log('Shift key:', event.shiftKey);
    console.log('Alt key:', event.altKey);
});

input.addEventListener('keyup', function(event) {
    console.log('Key up:', event.key);
});

input.addEventListener('keypress', function(event) {
    console.log('Key press:', event.key);
});

// Example 37: Form events
const form = document.createElement('form');
const input = document.createElement('input');
input.type = 'text';
input.name = 'username';
input.required = true;

const submitButton = document.createElement('button');
submitButton.type = 'submit';
submitButton.textContent = 'Submit';

form.appendChild(input);
form.appendChild(submitButton);

form.addEventListener('submit', function(event) {
    event.preventDefault(); // Prevent form submission
    console.log('Form submitted');
    console.log('Username:', input.value);
});

input.addEventListener('input', function(event) {
    console.log('Input changed:', event.target.value);
});

input.addEventListener('focus', function() {
    console.log('Input focused');
});

input.addEventListener('blur', function() {
    console.log('Input blurred');
});
```

## **9.5 Advanced DOM Manipulation**

### **Working with Forms**

```javascript
// Example 38: Form data collection
const form = document.createElement('form');
form.innerHTML = `
    <input type="text" name="username" value="john" required>
    <input type="email" name="email" value="john@example.com" required>
    <input type="password" name="password" value="secret123" required>
    <select name="country">
        <option value="us">United States</option>
        <option value="ca">Canada</option>
        <option value="uk">United Kingdom</option>
    </select>
    <input type="checkbox" name="newsletter" checked>
    <input type="radio" name="gender" value="male" checked>
    <input type="radio" name="gender" value="female">
    <textarea name="comments">Hello world</textarea>
`;

// Using FormData
const formData = new FormData(form);
console.log(formData.get('username')); // "john"
console.log(formData.get('email'));    // "john@example.com"
console.log(formData.get('country'));  // "us"
console.log(formData.get('newsletter')); // "on"
console.log(formData.get('gender'));   // "male"
console.log(formData.get('comments')); // "Hello world"

// Iterating over form data
for (let [key, value] of formData.entries()) {
    console.log(`${key}: ${value}`);
}

// Example 39: Form validation
function validateForm(form) {
    const errors = [];
    
    // Required field validation
    const requiredFields = form.querySelectorAll('[required]');
    requiredFields.forEach(field => {
        if (!field.value.trim()) {
            errors.push(`${field.name} is required`);
        }
    });
    
    // Email validation
    const emailField = form.querySelector('input[type="email"]');
    if (emailField && emailField.value) {
        const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
        if (!emailRegex.test(emailField.value)) {
            errors.push('Invalid email format');
        }
    }
    
    // Password validation
    const passwordField = form.querySelector('input[type="password"]');
    if (passwordField && passwordField.value) {
        if (passwordField.value.length < 8) {
            errors.push('Password must be at least 8 characters long');
        }
    }
    
    return errors;
}

const errors = validateForm(form);
if (errors.length > 0) {
    console.error('Validation errors:', errors);
} else {
    console.log('Form is valid');
}

// Example 40: Form reset and clear
function resetForm(form) {
    form.reset(); // Resets to default values
}

function clearForm(form) {
    const inputs = form.querySelectorAll('input, textarea, select');
    inputs.forEach(input => {
        if (input.type === 'checkbox' || input.type === 'radio') {
            input.checked = false;
        } else {
            input.value = '';
        }
    });
}

// Example 41: Dynamic form generation
function createDynamicForm() {
    const form = document.createElement('form');
    form.id = 'dynamic-form';
    
    const fields = [
        { type: 'text', name: 'firstName', label: 'First Name', required: true },
        { type: 'text', name: 'lastName', label: 'Last Name', required: true },
        { type: 'email', name: 'email', label: 'Email', required: true },
        { type: 'tel', name: 'phone', label: 'Phone', required: false },
        { type: 'date', name: 'birthDate', label: 'Birth Date', required: false }
    ];
    
    fields.forEach(field => {
        const fieldContainer = document.createElement('div');
        fieldContainer.className = 'field-container';
        
        const label = document.createElement('label');
        label.textContent = field.label;
        label.setAttribute('for', field.name);
        
        const input = document.createElement('input');
        input.type = field.type;
        input.name = field.name;
        input.id = field.name;
        input.required = field.required;
        
        fieldContainer.appendChild(label);
        fieldContainer.appendChild(input);
        form.appendChild(fieldContainer);
    });
    
    const submitButton = document.createElement('button');
    submitButton.type = 'submit';
    submitButton.textContent = 'Submit';
    form.appendChild(submitButton);
    
    return form;
}

const dynamicForm = createDynamicForm();
console.log(dynamicForm);
```

### **Working with Tables**

```javascript
// Example 42: Creating dynamic tables
function createTable(data) {
    const table = document.createElement('table');
    table.className = 'data-table';
    
    // Create header
    const thead = document.createElement('thead');
    const headerRow = document.createElement('tr');
    
    if (data.length > 0) {
        Object.keys(data[0]).forEach(key => {
            const th = document.createElement('th');
            th.textContent = key.charAt(0).toUpperCase() + key.slice(1);
            headerRow.appendChild(th);
        });
    }
    
    thead.appendChild(headerRow);
    table.appendChild(thead);
    
    // Create body
    const tbody = document.createElement('tbody');
    data.forEach((row, index) => {
        const tr = document.createElement('tr');
        tr.setAttribute('data-index', index);
        
        Object.values(row).forEach(value => {
            const td = document.createElement('td');
            td.textContent = value;
            tr.appendChild(td);
        });
        
        tbody.appendChild(tr);
    });
    
    table.appendChild(tbody);
    return table;
}

const sampleData = [
    { name: 'John', age: 30, city: 'New York' },
    { name: 'Jane', age: 25, city: 'Los Angeles' },
    { name: 'Bob', age: 35, city: 'Chicago' }
];

const table = createTable(sampleData);
console.log(table);

// Example 43: Table sorting
function addTableSorting(table) {
    const headers = table.querySelectorAll('th');
    
    headers.forEach((header, index) => {
        header.style.cursor = 'pointer';
        header.addEventListener('click', () => {
            sortTable(table, index);
        });
    });
}

function sortTable(table, columnIndex) {
    const tbody = table.querySelector('tbody');
    const rows = Array.from(tbody.querySelectorAll('tr'));
    
    rows.sort((a, b) => {
        const aValue = a.cells[columnIndex].textContent;
        const bValue = b.cells[columnIndex].textContent;
        
        // Try to parse as numbers
        const aNum = parseFloat(aValue);
        const bNum = parseFloat(bValue);
        
        if (!isNaN(aNum) && !isNaN(bNum)) {
            return aNum - bNum;
        }
        
        // Sort as strings
        return aValue.localeCompare(bValue);
    });
    
    // Re-append sorted rows
    rows.forEach(row => tbody.appendChild(row));
}

addTableSorting(table);

// Example 44: Table filtering
function addTableFiltering(table) {
    const tbody = table.querySelector('tbody');
    const rows = tbody.querySelectorAll('tr');
    
    return function(filterText) {
        rows.forEach(row => {
            const text = row.textContent.toLowerCase();
            const matches = text.includes(filterText.toLowerCase());
            row.style.display = matches ? '' : 'none';
        });
    };
}

const filterTable = addTableFiltering(table);
filterTable('John'); // Show only rows containing 'John'
```

## **Follow-up Questions for Topic 9:**

### **Question 1:** "What's the difference between getElementById and querySelector?"

**Answer:** 
- **getElementById()**: Faster, only selects by ID, returns single element or null
- **querySelector()**: More flexible, uses CSS selectors, returns single element or null

**Example:**
```javascript
const byId = document.getElementById('myId');
const bySelector = document.querySelector('#myId');
```

### **Question 2:** "What's the difference between innerHTML and textContent?"

**Answer:** 
- **innerHTML**: Gets/sets HTML content, can include tags
- **textContent**: Gets/sets text content only, treats content as plain text

**Example:**
```javascript
element.innerHTML = '<strong>Bold</strong>'; // Renders as bold
element.textContent = '<strong>Bold</strong>'; // Shows as plain text
```

### **Question 3:** "What is event delegation and why is it useful?"

**Answer:** 
Event delegation is attaching a single event listener to a parent element to handle events for multiple child elements. It's useful for:
- Dynamic content (new elements automatically work)
- Performance (fewer event listeners)
- Memory efficiency

### **Question 4:** "What's the difference between appendChild and insertBefore?"

**Answer:** 
- **appendChild()**: Adds element as the last child
- **insertBefore()**: Adds element before a specific child element

**Example:**
```javascript
parent.appendChild(newElement); // Adds to end
parent.insertBefore(newElement, existingElement); // Adds before existing
```

---

This completes **Topic 9: DOM Manipulation**. The explanations cover all aspects of DOM manipulation in JavaScript, from basic element selection to advanced patterns, with practical examples and best practices.

Would you like me to continue with **Topic 10: Memory Management** next?


```javascript
// Example 1: Understanding DOM structure
// HTML:
// <html>
//   <head>
//     <title>My Page</title>
//   </head>
//   <body>
//     <div id="container">
//       <h1>Hello World</h1>
//       <p>This is a paragraph</p>
//     </div>
//   </body>
// </html>

// JavaScript can access and manipulate this structure
console.log(document.documentElement); // <html> element
console.log(document.head);            // <head> element
console.log(document.body);            // <body> element
console.log(document.title);           // "My Page"

// Example 2: DOM node types
function analyzeNode(node, depth = 0) {
    const indent = '  '.repeat(depth);
    const nodeType = node.nodeType;
    const nodeName = node.nodeName;
    const nodeValue = node.nodeValue;
    
    console.log(`${indent}Type: ${nodeType}, Name: ${nodeName}, Value: ${nodeValue}`);
    
    // Recursively analyze child nodes
    for (let child of node.childNodes) {
        analyzeNode(child, depth + 1);
    }
}

// analyzeNode(document.body); // This would show the entire DOM tree
```

```javascript
// Example 3: getElementById() - selects element by ID
const container = document.getElementById('container');
console.log(container); // <div id="container">...</div>

// Example 4: getElementsByClassName() - selects elements by class
const elements = document.getElementsByClassName('my-class');
console.log(elements); // HTMLCollection of elements with class 'my-class'

// Example 5: getElementsByTagName() - selects elements by tag name
const paragraphs = document.getElementsByTagName('p');
console.log(paragraphs); // HTMLCollection of all <p> elements

// Example 6: querySelector() - CSS selector syntax
const firstDiv = document.querySelector('div');
const firstParagraph = document.querySelector('p');
const elementById = document.querySelector('#container');
const elementByClass = document.querySelector('.my-class');
const complexSelector = document.querySelector('div.container > p:first-child');

console.log(firstDiv);
console.log(firstParagraph);
console.log(elementById);
console.log(elementByClass);
console.log(complexSelector);

// Example 7: querySelectorAll() - selects all matching elements
const allDivs = document.querySelectorAll('div');
const allParagraphs = document.querySelectorAll('p');
const allElementsWithClass = document.querySelectorAll('.my-class');

console.log(allDivs);        // NodeList of all <div> elements
console.log(allParagraphs);  // NodeList of all <p> elements
console.log(allElementsWithClass); // NodeList of all elements with class 'my-class'

// Example 8: Selecting by attributes
const elementsWithDataAttr = document.querySelectorAll('[data-id]');
const elementsWithSpecificDataAttr = document.querySelectorAll('[data-id="123"]');
const elementsWithClassContaining = document.querySelectorAll('[class*="container"]');

console.log(elementsWithDataAttr);
console.log(elementsWithSpecificDataAttr);
console.log(elementsWithClassContaining);
```

```javascript
// Example 9: Selecting within a specific container
const container = document.getElementById('container');
const paragraphsInContainer = container.querySelectorAll('p');
const firstParagraphInContainer = container.querySelector('p');

console.log(paragraphsInContainer);
console.log(firstParagraphInContainer);

// Example 10: Selecting parent, children, and siblings
const paragraph = document.querySelector('p');

// Parent
const parent = paragraph.parentElement;
console.log(parent);

// Children
const children = paragraph.children;
const firstChild = paragraph.firstElementChild;
const lastChild = paragraph.lastElementChild;

console.log(children);
console.log(firstChild);
console.log(lastChild);

// Siblings
const nextSibling = paragraph.nextElementSibling;
const previousSibling = paragraph.previousElementSibling;

console.log(nextSibling);
console.log(previousSibling);

// Example 11: Selecting by position
const firstElement = document.querySelector('div:first-child');
const lastElement = document.querySelector('div:last-child');
const nthElement = document.querySelector('div:nth-child(2)');
const oddElements = document.querySelectorAll('div:nth-child(odd)');
const evenElements = document.querySelectorAll('div:nth-child(even)');

console.log(firstElement);
console.log(lastElement);
console.log(nthElement);
console.log(oddElements);
console.log(evenElements);

// Example 12: Selecting by content
const elementsWithText = document.querySelectorAll('*:contains("Hello")');
const emptyElements = document.querySelectorAll('*:empty');
const elementsWithAttribute = document.querySelectorAll('*[title]');

console.log(elementsWithText);
console.log(emptyElements);
console.log(elementsWithAttribute);
```

```javascript
// Example 13: Creating elements
const div = document.createElement('div');
const paragraph = document.createElement('p');
const span = document.createElement('span');
const button = document.createElement('button');

console.log(div);     // <div></div>
console.log(paragraph); // <p></p>
console.log(span);    // <span></span>
console.log(button);  // <button></button>

// Example 14: Creating elements with attributes
const link = document.createElement('a');
link.href = 'https://example.com';
link.target = '_blank';
link.textContent = 'Visit Example';
link.className = 'external-link';
link.id = 'example-link';

console.log(link); // <a href="https://example.com" target="_blank" class="external-link" id="example-link">Visit Example</a>

// Example 15: Creating elements with data attributes
const card = document.createElement('div');
card.setAttribute('data-id', '123');
card.setAttribute('data-category', 'product');
card.setAttribute('data-price', '29.99');

console.log(card); // <div data-id="123" data-category="product" data-price="29.99"></div>

// Example 16: Creating elements with innerHTML
const container = document.createElement('div');
container.innerHTML = `
    <h2>Product Title</h2>
    <p>Product description</p>
    <button>Add to Cart</button>
`;

console.log(container);

// Example 17: Creating elements with DocumentFragment
const fragment = document.createDocumentFragment();
const items = ['Item 1', 'Item 2', 'Item 3'];

items.forEach(item => {
    const li = document.createElement('li');
    li.textContent = item;
    fragment.appendChild(li);
});

// Append all items at once (more efficient)
const ul = document.createElement('ul');
ul.appendChild(fragment);
console.log(ul);
```

```javascript
// Example 18: Adding elements to the DOM
const container = document.getElementById('container');
const newDiv = document.createElement('div');
newDiv.textContent = 'New div';
newDiv.className = 'new-element';

// appendChild() - adds to the end
container.appendChild(newDiv);

// insertBefore() - adds before a specific element
const existingElement = container.querySelector('p');
const newParagraph = document.createElement('p');
newParagraph.textContent = 'New paragraph';
container.insertBefore(newParagraph, existingElement);

// insertAdjacentElement() - more flexible positioning
const newSpan = document.createElement('span');
newSpan.textContent = 'New span';
existingElement.insertAdjacentElement('afterend', newSpan);

// Example 19: Removing elements
const elementToRemove = container.querySelector('.new-element');
container.removeChild(elementToRemove);

// Modern way to remove
const anotherElement = container.querySelector('span');
anotherElement.remove();

// Example 20: Replacing elements
const oldElement = container.querySelector('p');
const newElement = document.createElement('div');
newElement.textContent = 'Replaced element';
newElement.className = 'replaced';

container.replaceChild(newElement, oldElement);

// Modern way to replace
const anotherOldElement = container.querySelector('div');
const anotherNewElement = document.createElement('span');
anotherNewElement.textContent = 'Another replaced element';
anotherOldElement.replaceWith(anotherNewElement);

// Example 21: Cloning elements
const originalElement = container.querySelector('.replaced');
const clonedElement = originalElement.cloneNode(true); // true = deep clone
clonedElement.textContent = 'Cloned element';
container.appendChild(clonedElement);

// Shallow clone (only the element itself)
const shallowClone = originalElement.cloneNode(false);
console.log(shallowClone); // <div class="replaced"></div>
```

```javascript
// Example 22: Modifying text content
const paragraph = document.querySelector('p');

// textContent - gets/sets text content
paragraph.textContent = 'New text content';
console.log(paragraph.textContent); // "New text content"

// innerText - gets/sets visible text (respects CSS)
paragraph.innerText = 'New inner text';
console.log(paragraph.innerText); // "New inner text"

// innerHTML - gets/sets HTML content
paragraph.innerHTML = '<strong>Bold text</strong> and <em>italic text</em>';
console.log(paragraph.innerHTML); // "<strong>Bold text</strong> and <em>italic text</em>"

// Example 23: Modifying attributes
const link = document.createElement('a');
link.href = 'https://example.com';
link.target = '_blank';
link.className = 'external-link';

// Getting attributes
console.log(link.href);        // "https://example.com"
console.log(link.target);      // "_blank"
console.log(link.className);   // "external-link"

// Setting attributes
link.href = 'https://new-example.com';
link.target = '_self';
link.className = 'internal-link';

// Using setAttribute/getAttribute
link.setAttribute('data-id', '123');
link.setAttribute('aria-label', 'Visit new example');
console.log(link.getAttribute('data-id')); // "123"
console.log(link.getAttribute('aria-label')); // "Visit new example"

// Example 24: Modifying CSS classes
const element = document.createElement('div');

// Adding classes
element.classList.add('class1', 'class2');
element.classList.add('class3');

// Removing classes
element.classList.remove('class2');
element.classList.remove('class1', 'class3');

// Toggling classes
element.classList.toggle('active');
element.classList.toggle('active'); // Toggles off

// Checking if class exists
if (element.classList.contains('active')) {
    console.log('Element has active class');
}

// Replacing classes
element.classList.replace('class1', 'new-class');

// Example 25: Modifying styles
const styledElement = document.createElement('div');

// Setting individual styles
styledElement.style.color = 'red';
styledElement.style.backgroundColor = 'blue';
styledElement.style.fontSize = '16px';
styledElement.style.padding = '10px';

// Setting multiple styles at once
styledElement.style.cssText = 'color: red; background-color: blue; font-size: 16px; padding: 10px;';

// Getting computed styles
const computedStyle = window.getComputedStyle(styledElement);
console.log(computedStyle.color); // "rgb(255, 0, 0)"
console.log(computedStyle.backgroundColor); // "rgb(0, 0, 255)"

// Example 26: Modifying data attributes
const dataElement = document.createElement('div');
dataElement.dataset.id = '123';
dataElement.dataset.category = 'product';
dataElement.dataset.price = '29.99';

console.log(dataElement.dataset.id); // "123"
console.log(dataElement.dataset.category); // "product"
console.log(dataElement.dataset.price); // "29.99"

// Modifying data attributes
dataElement.dataset.id = '456';
dataElement.dataset.category = 'service';
delete dataElement.dataset.price;

console.log(dataElement.dataset); // { id: "456", category: "service" }
```

```javascript
// Example 27: Adding event listeners
const button = document.createElement('button');
button.textContent = 'Click me';

// addEventListener() - modern way
button.addEventListener('click', function(event) {
    console.log('Button clicked!');
    console.log('Event:', event);
    console.log('Target:', event.target);
    console.log('Current target:', event.currentTarget);
});

// Adding multiple event listeners
button.addEventListener('mouseover', function() {
    console.log('Mouse over button');
});

button.addEventListener('mouseout', function() {
    console.log('Mouse out of button');
});

// Example 28: Event object properties
button.addEventListener('click', function(event) {
    console.log('Event type:', event.type);
    console.log('Event target:', event.target);
    console.log('Event current target:', event.currentTarget);
    console.log('Event bubbles:', event.bubbles);
    console.log('Event cancelable:', event.cancelable);
    console.log('Event default prevented:', event.defaultPrevented);
    console.log('Event timestamp:', event.timeStamp);
    console.log('Event phase:', event.eventPhase);
});

// Example 29: Preventing default behavior
const link = document.createElement('a');
link.href = 'https://example.com';
link.textContent = 'Click me';

link.addEventListener('click', function(event) {
    event.preventDefault(); // Prevents navigation
    console.log('Link clicked but navigation prevented');
});

// Example 30: Stopping event propagation
const container = document.createElement('div');
const button = document.createElement('button');
button.textContent = 'Click me';
container.appendChild(button);

container.addEventListener('click', function() {
    console.log('Container clicked');
});

button.addEventListener('click', function(event) {
    event.stopPropagation(); // Prevents event from bubbling up
    console.log('Button clicked');
});

// Example 31: Event delegation
const list = document.createElement('ul');
list.innerHTML = `
    <li>Item 1</li>
    <li>Item 2</li>
    <li>Item 3</li>
`;

// Instead of adding listeners to each li, add one to the ul
list.addEventListener('click', function(event) {
    if (event.target.tagName === 'LI') {
        console.log('List item clicked:', event.target.textContent);
    }
});

// Adding new items dynamically
const newItem = document.createElement('li');
newItem.textContent = 'Item 4';
list.appendChild(newItem); // This will also work with the delegated listener
```

```javascript
// Example 32: Custom events
const button = document.createElement('button');
button.textContent = 'Trigger custom event';

// Creating and dispatching custom events
button.addEventListener('click', function() {
    const customEvent = new CustomEvent('myCustomEvent', {
        detail: { message: 'Hello from custom event!' },
        bubbles: true,
        cancelable: true
    });
    
    this.dispatchEvent(customEvent);
});

// Listening for custom events
button.addEventListener('myCustomEvent', function(event) {
    console.log('Custom event received:', event.detail.message);
});

// Example 33: Event listener options
const button = document.createElement('button');
button.textContent = 'Click me';

// Using options object
button.addEventListener('click', function() {
    console.log('Button clicked');
}, {
    once: true,        // Listener will only fire once
    passive: true,     // Listener cannot call preventDefault()
    capture: false     // Listener will not be called during capture phase
});

// Example 34: Removing event listeners
const button = document.createElement('button');
button.textContent = 'Click me';

function handleClick() {
    console.log('Button clicked');
}

// Adding listener
button.addEventListener('click', handleClick);

// Removing listener (must be the same function reference)
button.removeEventListener('click', handleClick);

// Example 35: Event phases (capture, target, bubble)
const container = document.createElement('div');
const button = document.createElement('button');
button.textContent = 'Click me';
container.appendChild(button);

// Capture phase (event goes down the DOM tree)
container.addEventListener('click', function() {
    console.log('Container - capture phase');
}, true);

// Target phase (event reaches the target element)
button.addEventListener('click', function() {
    console.log('Button - target phase');
});

// Bubble phase (event bubbles up the DOM tree)
container.addEventListener('click', function() {
    console.log('Container - bubble phase');
}, false);

// Example 36: Keyboard events
const input = document.createElement('input');
input.type = 'text';
input.placeholder = 'Type something...';

input.addEventListener('keydown', function(event) {
    console.log('Key down:', event.key);
    console.log('Key code:', event.keyCode);
    console.log('Ctrl key:', event.ctrlKey);
    console.log('Shift key:', event.shiftKey);
    console.log('Alt key:', event.altKey);
});

input.addEventListener('keyup', function(event) {
    console.log('Key up:', event.key);
});

input.addEventListener('keypress', function(event) {
    console.log('Key press:', event.key);
});

// Example 37: Form events
const form = document.createElement('form');
const input = document.createElement('input');
input.type = 'text';
input.name = 'username';
input.required = true;

const submitButton = document.createElement('button');
submitButton.type = 'submit';
submitButton.textContent = 'Submit';

form.appendChild(input);
form.appendChild(submitButton);

form.addEventListener('submit', function(event) {
    event.preventDefault(); // Prevent form submission
    console.log('Form submitted');
    console.log('Username:', input.value);
});

input.addEventListener('input', function(event) {
    console.log('Input changed:', event.target.value);
});

input.addEventListener('focus', function() {
    console.log('Input focused');
});

input.addEventListener('blur', function() {
    console.log('Input blurred');
});
```

```javascript
// Example 38: Form data collection
const form = document.createElement('form');
form.innerHTML = `
    <input type="text" name="username" value="john" required>
    <input type="email" name="email" value="john@example.com" required>
    <input type="password" name="password" value="secret123" required>
    <select name="country">
        <option value="us">United States</option>
        <option value="ca">Canada</option>
        <option value="uk">United Kingdom</option>
    </select>
    <input type="checkbox" name="newsletter" checked>
    <input type="radio" name="gender" value="male" checked>
    <input type="radio" name="gender" value="female">
    <textarea name="comments">Hello world</textarea>
`;

// Using FormData
const formData = new FormData(form);
console.log(formData.get('username')); // "john"
console.log(formData.get('email'));    // "john@example.com"
console.log(formData.get('country'));  // "us"
console.log(formData.get('newsletter')); // "on"
console.log(formData.get('gender'));   // "male"
console.log(formData.get('comments')); // "Hello world"

// Iterating over form data
for (let [key, value] of formData.entries()) {
    console.log(`${key}: ${value}`);
}

// Example 39: Form validation
function validateForm(form) {
    const errors = [];
    
    // Required field validation
    const requiredFields = form.querySelectorAll('[required]');
    requiredFields.forEach(field => {
        if (!field.value.trim()) {
            errors.push(`${field.name} is required`);
        }
    });
    
    // Email validation
    const emailField = form.querySelector('input[type="email"]');
    if (emailField && emailField.value) {
        const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
        if (!emailRegex.test(emailField.value)) {
            errors.push('Invalid email format');
        }
    }
    
    // Password validation
    const passwordField = form.querySelector('input[type="password"]');
    if (passwordField && passwordField.value) {
        if (passwordField.value.length < 8) {
            errors.push('Password must be at least 8 characters long');
        }
    }
    
    return errors;
}

const errors = validateForm(form);
if (errors.length > 0) {
    console.error('Validation errors:', errors);
} else {
    console.log('Form is valid');
}

// Example 40: Form reset and clear
function resetForm(form) {
    form.reset(); // Resets to default values
}

function clearForm(form) {
    const inputs = form.querySelectorAll('input, textarea, select');
    inputs.forEach(input => {
        if (input.type === 'checkbox' || input.type === 'radio') {
            input.checked = false;
        } else {
            input.value = '';
        }
    });
}

// Example 41: Dynamic form generation
function createDynamicForm() {
    const form = document.createElement('form');
    form.id = 'dynamic-form';
    
    const fields = [
        { type: 'text', name: 'firstName', label: 'First Name', required: true },
        { type: 'text', name: 'lastName', label: 'Last Name', required: true },
        { type: 'email', name: 'email', label: 'Email', required: true },
        { type: 'tel', name: 'phone', label: 'Phone', required: false },
        { type: 'date', name: 'birthDate', label: 'Birth Date', required: false }
    ];
    
    fields.forEach(field => {
        const fieldContainer = document.createElement('div');
        fieldContainer.className = 'field-container';
        
        const label = document.createElement('label');
        label.textContent = field.label;
        label.setAttribute('for', field.name);
        
        const input = document.createElement('input');
        input.type = field.type;
        input.name = field.name;
        input.id = field.name;
        input.required = field.required;
        
        fieldContainer.appendChild(label);
        fieldContainer.appendChild(input);
        form.appendChild(fieldContainer);
    });
    
    const submitButton = document.createElement('button');
    submitButton.type = 'submit';
    submitButton.textContent = 'Submit';
    form.appendChild(submitButton);
    
    return form;
}

const dynamicForm = createDynamicForm();
console.log(dynamicForm);
```

```javascript
// Example 42: Creating dynamic tables
function createTable(data) {
    const table = document.createElement('table');
    table.className = 'data-table';
    
    // Create header
    const thead = document.createElement('thead');
    const headerRow = document.createElement('tr');
    
    if (data.length > 0) {
        Object.keys(data[0]).forEach(key => {
            const th = document.createElement('th');
            th.textContent = key.charAt(0).toUpperCase() + key.slice(1);
            headerRow.appendChild(th);
        });
    }
    
    thead.appendChild(headerRow);
    table.appendChild(thead);
    
    // Create body
    const tbody = document.createElement('tbody');
    data.forEach((row, index) => {
        const tr = document.createElement('tr');
        tr.setAttribute('data-index', index);
        
        Object.values(row).forEach(value => {
            const td = document.createElement('td');
            td.textContent = value;
            tr.appendChild(td);
        });
        
        tbody.appendChild(tr);
    });
    
    table.appendChild(tbody);
    return table;
}

const sampleData = [
    { name: 'John', age: 30, city: 'New York' },
    { name: 'Jane', age: 25, city: 'Los Angeles' },
    { name: 'Bob', age: 35, city: 'Chicago' }
];

const table = createTable(sampleData);
console.log(table);

// Example 43: Table sorting
function addTableSorting(table) {
    const headers = table.querySelectorAll('th');
    
    headers.forEach((header, index) => {
        header.style.cursor = 'pointer';
        header.addEventListener('click', () => {
            sortTable(table, index);
        });
    });
}

function sortTable(table, columnIndex) {
    const tbody = table.querySelector('tbody');
    const rows = Array.from(tbody.querySelectorAll('tr'));
    
    rows.sort((a, b) => {
        const aValue = a.cells[columnIndex].textContent;
        const bValue = b.cells[columnIndex].textContent;
        
        // Try to parse as numbers
        const aNum = parseFloat(aValue);
        const bNum = parseFloat(bValue);
        
        if (!isNaN(aNum) && !isNaN(bNum)) {
            return aNum - bNum;
        }
        
        // Sort as strings
        return aValue.localeCompare(bValue);
    });
    
    // Re-append sorted rows
    rows.forEach(row => tbody.appendChild(row));
}

addTableSorting(table);

// Example 44: Table filtering
function addTableFiltering(table) {
    const tbody = table.querySelector('tbody');
    const rows = tbody.querySelectorAll('tr');
    
    return function(filterText) {
        rows.forEach(row => {
            const text = row.textContent.toLowerCase();
            const matches = text.includes(filterText.toLowerCase());
            row.style.display = matches ? '' : 'none';
        });
    };
}

const filterTable = addTableFiltering(table);
filterTable('John'); // Show only rows containing 'John'
```

```javascript
const byId = document.getElementById('myId');
const bySelector = document.querySelector('#myId');
```

```javascript
element.innerHTML = '<strong>Bold</strong>'; // Renders as bold
element.textContent = '<strong>Bold</strong>'; // Shows as plain text
```

```javascript
parent.appendChild(newElement); // Adds to end
parent.insertBefore(newElement, existingElement); // Adds before existing
```

```javascript
// Example 1: Understanding DOM structure
// HTML:
// <html>
//   <head>
//     <title>My Page</title>
//   </head>
//   <body>
//     <div id="container">
//       <h1>Hello World</h1>
//       <p>This is a paragraph</p>
//     </div>
//   </body>
// </html>

// JavaScript can access and manipulate this structure
console.log(document.documentElement); // <html> element
console.log(document.head);            // <head> element
console.log(document.body);            // <body> element
console.log(document.title);           // "My Page"

// Example 2: DOM node types
function analyzeNode(node, depth = 0) {
    const indent = '  '.repeat(depth);
    const nodeType = node.nodeType;
    const nodeName = node.nodeName;
    const nodeValue = node.nodeValue;
    
    console.log(`${indent}Type: ${nodeType}, Name: ${nodeName}, Value: ${nodeValue}`);
    
    // Recursively analyze child nodes
    for (let child of node.childNodes) {
        analyzeNode(child, depth + 1);
    }
}

// analyzeNode(document.body); // This would show the entire DOM tree
```

```javascript
// Example 3: getElementById() - selects element by ID
const container = document.getElementById('container');
console.log(container); // <div id="container">...</div>

// Example 4: getElementsByClassName() - selects elements by class
const elements = document.getElementsByClassName('my-class');
console.log(elements); // HTMLCollection of elements with class 'my-class'

// Example 5: getElementsByTagName() - selects elements by tag name
const paragraphs = document.getElementsByTagName('p');
console.log(paragraphs); // HTMLCollection of all <p> elements

// Example 6: querySelector() - CSS selector syntax
const firstDiv = document.querySelector('div');
const firstParagraph = document.querySelector('p');
const elementById = document.querySelector('#container');
const elementByClass = document.querySelector('.my-class');
const complexSelector = document.querySelector('div.container > p:first-child');

console.log(firstDiv);
console.log(firstParagraph);
console.log(elementById);
console.log(elementByClass);
console.log(complexSelector);

// Example 7: querySelectorAll() - selects all matching elements
const allDivs = document.querySelectorAll('div');
const allParagraphs = document.querySelectorAll('p');
const allElementsWithClass = document.querySelectorAll('.my-class');

console.log(allDivs);        // NodeList of all <div> elements
console.log(allParagraphs);  // NodeList of all <p> elements
console.log(allElementsWithClass); // NodeList of all elements with class 'my-class'

// Example 8: Selecting by attributes
const elementsWithDataAttr = document.querySelectorAll('[data-id]');
const elementsWithSpecificDataAttr = document.querySelectorAll('[data-id="123"]');
const elementsWithClassContaining = document.querySelectorAll('[class*="container"]');

console.log(elementsWithDataAttr);
console.log(elementsWithSpecificDataAttr);
console.log(elementsWithClassContaining);
```

```javascript
// Example 9: Selecting within a specific container
const container = document.getElementById('container');
const paragraphsInContainer = container.querySelectorAll('p');
const firstParagraphInContainer = container.querySelector('p');

console.log(paragraphsInContainer);
console.log(firstParagraphInContainer);

// Example 10: Selecting parent, children, and siblings
const paragraph = document.querySelector('p');

// Parent
const parent = paragraph.parentElement;
console.log(parent);

// Children
const children = paragraph.children;
const firstChild = paragraph.firstElementChild;
const lastChild = paragraph.lastElementChild;

console.log(children);
console.log(firstChild);
console.log(lastChild);

// Siblings
const nextSibling = paragraph.nextElementSibling;
const previousSibling = paragraph.previousElementSibling;

console.log(nextSibling);
console.log(previousSibling);

// Example 11: Selecting by position
const firstElement = document.querySelector('div:first-child');
const lastElement = document.querySelector('div:last-child');
const nthElement = document.querySelector('div:nth-child(2)');
const oddElements = document.querySelectorAll('div:nth-child(odd)');
const evenElements = document.querySelectorAll('div:nth-child(even)');

console.log(firstElement);
console.log(lastElement);
console.log(nthElement);
console.log(oddElements);
console.log(evenElements);

// Example 12: Selecting by content
const elementsWithText = document.querySelectorAll('*:contains("Hello")');
const emptyElements = document.querySelectorAll('*:empty');
const elementsWithAttribute = document.querySelectorAll('*[title]');

console.log(elementsWithText);
console.log(emptyElements);
console.log(elementsWithAttribute);
```

```javascript
// Example 13: Creating elements
const div = document.createElement('div');
const paragraph = document.createElement('p');
const span = document.createElement('span');
const button = document.createElement('button');

console.log(div);     // <div></div>
console.log(paragraph); // <p></p>
console.log(span);    // <span></span>
console.log(button);  // <button></button>

// Example 14: Creating elements with attributes
const link = document.createElement('a');
link.href = 'https://example.com';
link.target = '_blank';
link.textContent = 'Visit Example';
link.className = 'external-link';
link.id = 'example-link';

console.log(link); // <a href="https://example.com" target="_blank" class="external-link" id="example-link">Visit Example</a>

// Example 15: Creating elements with data attributes
const card = document.createElement('div');
card.setAttribute('data-id', '123');
card.setAttribute('data-category', 'product');
card.setAttribute('data-price', '29.99');

console.log(card); // <div data-id="123" data-category="product" data-price="29.99"></div>

// Example 16: Creating elements with innerHTML
const container = document.createElement('div');
container.innerHTML = `
    <h2>Product Title</h2>
    <p>Product description</p>
    <button>Add to Cart</button>
`;

console.log(container);

// Example 17: Creating elements with DocumentFragment
const fragment = document.createDocumentFragment();
const items = ['Item 1', 'Item 2', 'Item 3'];

items.forEach(item => {
    const li = document.createElement('li');
    li.textContent = item;
    fragment.appendChild(li);
});

// Append all items at once (more efficient)
const ul = document.createElement('ul');
ul.appendChild(fragment);
console.log(ul);
```

```javascript
// Example 18: Adding elements to the DOM
const container = document.getElementById('container');
const newDiv = document.createElement('div');
newDiv.textContent = 'New div';
newDiv.className = 'new-element';

// appendChild() - adds to the end
container.appendChild(newDiv);

// insertBefore() - adds before a specific element
const existingElement = container.querySelector('p');
const newParagraph = document.createElement('p');
newParagraph.textContent = 'New paragraph';
container.insertBefore(newParagraph, existingElement);

// insertAdjacentElement() - more flexible positioning
const newSpan = document.createElement('span');
newSpan.textContent = 'New span';
existingElement.insertAdjacentElement('afterend', newSpan);

// Example 19: Removing elements
const elementToRemove = container.querySelector('.new-element');
container.removeChild(elementToRemove);

// Modern way to remove
const anotherElement = container.querySelector('span');
anotherElement.remove();

// Example 20: Replacing elements
const oldElement = container.querySelector('p');
const newElement = document.createElement('div');
newElement.textContent = 'Replaced element';
newElement.className = 'replaced';

container.replaceChild(newElement, oldElement);

// Modern way to replace
const anotherOldElement = container.querySelector('div');
const anotherNewElement = document.createElement('span');
anotherNewElement.textContent = 'Another replaced element';
anotherOldElement.replaceWith(anotherNewElement);

// Example 21: Cloning elements
const originalElement = container.querySelector('.replaced');
const clonedElement = originalElement.cloneNode(true); // true = deep clone
clonedElement.textContent = 'Cloned element';
container.appendChild(clonedElement);

// Shallow clone (only the element itself)
const shallowClone = originalElement.cloneNode(false);
console.log(shallowClone); // <div class="replaced"></div>
```

```javascript
// Example 22: Modifying text content
const paragraph = document.querySelector('p');

// textContent - gets/sets text content
paragraph.textContent = 'New text content';
console.log(paragraph.textContent); // "New text content"

// innerText - gets/sets visible text (respects CSS)
paragraph.innerText = 'New inner text';
console.log(paragraph.innerText); // "New inner text"

// innerHTML - gets/sets HTML content
paragraph.innerHTML = '<strong>Bold text</strong> and <em>italic text</em>';
console.log(paragraph.innerHTML); // "<strong>Bold text</strong> and <em>italic text</em>"

// Example 23: Modifying attributes
const link = document.createElement('a');
link.href = 'https://example.com';
link.target = '_blank';
link.className = 'external-link';

// Getting attributes
console.log(link.href);        // "https://example.com"
console.log(link.target);      // "_blank"
console.log(link.className);   // "external-link"

// Setting attributes
link.href = 'https://new-example.com';
link.target = '_self';
link.className = 'internal-link';

// Using setAttribute/getAttribute
link.setAttribute('data-id', '123');
link.setAttribute('aria-label', 'Visit new example');
console.log(link.getAttribute('data-id')); // "123"
console.log(link.getAttribute('aria-label')); // "Visit new example"

// Example 24: Modifying CSS classes
const element = document.createElement('div');

// Adding classes
element.classList.add('class1', 'class2');
element.classList.add('class3');

// Removing classes
element.classList.remove('class2');
element.classList.remove('class1', 'class3');

// Toggling classes
element.classList.toggle('active');
element.classList.toggle('active'); // Toggles off

// Checking if class exists
if (element.classList.contains('active')) {
    console.log('Element has active class');
}

// Replacing classes
element.classList.replace('class1', 'new-class');

// Example 25: Modifying styles
const styledElement = document.createElement('div');

// Setting individual styles
styledElement.style.color = 'red';
styledElement.style.backgroundColor = 'blue';
styledElement.style.fontSize = '16px';
styledElement.style.padding = '10px';

// Setting multiple styles at once
styledElement.style.cssText = 'color: red; background-color: blue; font-size: 16px; padding: 10px;';

// Getting computed styles
const computedStyle = window.getComputedStyle(styledElement);
console.log(computedStyle.color); // "rgb(255, 0, 0)"
console.log(computedStyle.backgroundColor); // "rgb(0, 0, 255)"

// Example 26: Modifying data attributes
const dataElement = document.createElement('div');
dataElement.dataset.id = '123';
dataElement.dataset.category = 'product';
dataElement.dataset.price = '29.99';

console.log(dataElement.dataset.id); // "123"
console.log(dataElement.dataset.category); // "product"
console.log(dataElement.dataset.price); // "29.99"

// Modifying data attributes
dataElement.dataset.id = '456';
dataElement.dataset.category = 'service';
delete dataElement.dataset.price;

console.log(dataElement.dataset); // { id: "456", category: "service" }
```

```javascript
// Example 27: Adding event listeners
const button = document.createElement('button');
button.textContent = 'Click me';

// addEventListener() - modern way
button.addEventListener('click', function(event) {
    console.log('Button clicked!');
    console.log('Event:', event);
    console.log('Target:', event.target);
    console.log('Current target:', event.currentTarget);
});

// Adding multiple event listeners
button.addEventListener('mouseover', function() {
    console.log('Mouse over button');
});

button.addEventListener('mouseout', function() {
    console.log('Mouse out of button');
});

// Example 28: Event object properties
button.addEventListener('click', function(event) {
    console.log('Event type:', event.type);
    console.log('Event target:', event.target);
    console.log('Event current target:', event.currentTarget);
    console.log('Event bubbles:', event.bubbles);
    console.log('Event cancelable:', event.cancelable);
    console.log('Event default prevented:', event.defaultPrevented);
    console.log('Event timestamp:', event.timeStamp);
    console.log('Event phase:', event.eventPhase);
});

// Example 29: Preventing default behavior
const link = document.createElement('a');
link.href = 'https://example.com';
link.textContent = 'Click me';

link.addEventListener('click', function(event) {
    event.preventDefault(); // Prevents navigation
    console.log('Link clicked but navigation prevented');
});

// Example 30: Stopping event propagation
const container = document.createElement('div');
const button = document.createElement('button');
button.textContent = 'Click me';
container.appendChild(button);

container.addEventListener('click', function() {
    console.log('Container clicked');
});

button.addEventListener('click', function(event) {
    event.stopPropagation(); // Prevents event from bubbling up
    console.log('Button clicked');
});

// Example 31: Event delegation
const list = document.createElement('ul');
list.innerHTML = `
    <li>Item 1</li>
    <li>Item 2</li>
    <li>Item 3</li>
`;

// Instead of adding listeners to each li, add one to the ul
list.addEventListener('click', function(event) {
    if (event.target.tagName === 'LI') {
        console.log('List item clicked:', event.target.textContent);
    }
});

// Adding new items dynamically
const newItem = document.createElement('li');
newItem.textContent = 'Item 4';
list.appendChild(newItem); // This will also work with the delegated listener
```

```javascript
// Example 32: Custom events
const button = document.createElement('button');
button.textContent = 'Trigger custom event';

// Creating and dispatching custom events
button.addEventListener('click', function() {
    const customEvent = new CustomEvent('myCustomEvent', {
        detail: { message: 'Hello from custom event!' },
        bubbles: true,
        cancelable: true
    });
    
    this.dispatchEvent(customEvent);
});

// Listening for custom events
button.addEventListener('myCustomEvent', function(event) {
    console.log('Custom event received:', event.detail.message);
});

// Example 33: Event listener options
const button = document.createElement('button');
button.textContent = 'Click me';

// Using options object
button.addEventListener('click', function() {
    console.log('Button clicked');
}, {
    once: true,        // Listener will only fire once
    passive: true,     // Listener cannot call preventDefault()
    capture: false     // Listener will not be called during capture phase
});

// Example 34: Removing event listeners
const button = document.createElement('button');
button.textContent = 'Click me';

function handleClick() {
    console.log('Button clicked');
}

// Adding listener
button.addEventListener('click', handleClick);

// Removing listener (must be the same function reference)
button.removeEventListener('click', handleClick);

// Example 35: Event phases (capture, target, bubble)
const container = document.createElement('div');
const button = document.createElement('button');
button.textContent = 'Click me';
container.appendChild(button);

// Capture phase (event goes down the DOM tree)
container.addEventListener('click', function() {
    console.log('Container - capture phase');
}, true);

// Target phase (event reaches the target element)
button.addEventListener('click', function() {
    console.log('Button - target phase');
});

// Bubble phase (event bubbles up the DOM tree)
container.addEventListener('click', function() {
    console.log('Container - bubble phase');
}, false);

// Example 36: Keyboard events
const input = document.createElement('input');
input.type = 'text';
input.placeholder = 'Type something...';

input.addEventListener('keydown', function(event) {
    console.log('Key down:', event.key);
    console.log('Key code:', event.keyCode);
    console.log('Ctrl key:', event.ctrlKey);
    console.log('Shift key:', event.shiftKey);
    console.log('Alt key:', event.altKey);
});

input.addEventListener('keyup', function(event) {
    console.log('Key up:', event.key);
});

input.addEventListener('keypress', function(event) {
    console.log('Key press:', event.key);
});

// Example 37: Form events
const form = document.createElement('form');
const input = document.createElement('input');
input.type = 'text';
input.name = 'username';
input.required = true;

const submitButton = document.createElement('button');
submitButton.type = 'submit';
submitButton.textContent = 'Submit';

form.appendChild(input);
form.appendChild(submitButton);

form.addEventListener('submit', function(event) {
    event.preventDefault(); // Prevent form submission
    console.log('Form submitted');
    console.log('Username:', input.value);
});

input.addEventListener('input', function(event) {
    console.log('Input changed:', event.target.value);
});

input.addEventListener('focus', function() {
    console.log('Input focused');
});

input.addEventListener('blur', function() {
    console.log('Input blurred');
});
```

```javascript
// Example 38: Form data collection
const form = document.createElement('form');
form.innerHTML = `
    <input type="text" name="username" value="john" required>
    <input type="email" name="email" value="john@example.com" required>
    <input type="password" name="password" value="secret123" required>
    <select name="country">
        <option value="us">United States</option>
        <option value="ca">Canada</option>
        <option value="uk">United Kingdom</option>
    </select>
    <input type="checkbox" name="newsletter" checked>
    <input type="radio" name="gender" value="male" checked>
    <input type="radio" name="gender" value="female">
    <textarea name="comments">Hello world</textarea>
`;

// Using FormData
const formData = new FormData(form);
console.log(formData.get('username')); // "john"
console.log(formData.get('email'));    // "john@example.com"
console.log(formData.get('country'));  // "us"
console.log(formData.get('newsletter')); // "on"
console.log(formData.get('gender'));   // "male"
console.log(formData.get('comments')); // "Hello world"

// Iterating over form data
for (let [key, value] of formData.entries()) {
    console.log(`${key}: ${value}`);
}

// Example 39: Form validation
function validateForm(form) {
    const errors = [];
    
    // Required field validation
    const requiredFields = form.querySelectorAll('[required]');
    requiredFields.forEach(field => {
        if (!field.value.trim()) {
            errors.push(`${field.name} is required`);
        }
    });
    
    // Email validation
    const emailField = form.querySelector('input[type="email"]');
    if (emailField && emailField.value) {
        const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
        if (!emailRegex.test(emailField.value)) {
            errors.push('Invalid email format');
        }
    }
    
    // Password validation
    const passwordField = form.querySelector('input[type="password"]');
    if (passwordField && passwordField.value) {
        if (passwordField.value.length < 8) {
            errors.push('Password must be at least 8 characters long');
        }
    }
    
    return errors;
}

const errors = validateForm(form);
if (errors.length > 0) {
    console.error('Validation errors:', errors);
} else {
    console.log('Form is valid');
}

// Example 40: Form reset and clear
function resetForm(form) {
    form.reset(); // Resets to default values
}

function clearForm(form) {
    const inputs = form.querySelectorAll('input, textarea, select');
    inputs.forEach(input => {
        if (input.type === 'checkbox' || input.type === 'radio') {
            input.checked = false;
        } else {
            input.value = '';
        }
    });
}

// Example 41: Dynamic form generation
function createDynamicForm() {
    const form = document.createElement('form');
    form.id = 'dynamic-form';
    
    const fields = [
        { type: 'text', name: 'firstName', label: 'First Name', required: true },
        { type: 'text', name: 'lastName', label: 'Last Name', required: true },
        { type: 'email', name: 'email', label: 'Email', required: true },
        { type: 'tel', name: 'phone', label: 'Phone', required: false },
        { type: 'date', name: 'birthDate', label: 'Birth Date', required: false }
    ];
    
    fields.forEach(field => {
        const fieldContainer = document.createElement('div');
        fieldContainer.className = 'field-container';
        
        const label = document.createElement('label');
        label.textContent = field.label;
        label.setAttribute('for', field.name);
        
        const input = document.createElement('input');
        input.type = field.type;
        input.name = field.name;
        input.id = field.name;
        input.required = field.required;
        
        fieldContainer.appendChild(label);
        fieldContainer.appendChild(input);
        form.appendChild(fieldContainer);
    });
    
    const submitButton = document.createElement('button');
    submitButton.type = 'submit';
    submitButton.textContent = 'Submit';
    form.appendChild(submitButton);
    
    return form;
}

const dynamicForm = createDynamicForm();
console.log(dynamicForm);
```

```javascript
// Example 42: Creating dynamic tables
function createTable(data) {
    const table = document.createElement('table');
    table.className = 'data-table';
    
    // Create header
    const thead = document.createElement('thead');
    const headerRow = document.createElement('tr');
    
    if (data.length > 0) {
        Object.keys(data[0]).forEach(key => {
            const th = document.createElement('th');
            th.textContent = key.charAt(0).toUpperCase() + key.slice(1);
            headerRow.appendChild(th);
        });
    }
    
    thead.appendChild(headerRow);
    table.appendChild(thead);
    
    // Create body
    const tbody = document.createElement('tbody');
    data.forEach((row, index) => {
        const tr = document.createElement('tr');
        tr.setAttribute('data-index', index);
        
        Object.values(row).forEach(value => {
            const td = document.createElement('td');
            td.textContent = value;
            tr.appendChild(td);
        });
        
        tbody.appendChild(tr);
    });
    
    table.appendChild(tbody);
    return table;
}

const sampleData = [
    { name: 'John', age: 30, city: 'New York' },
    { name: 'Jane', age: 25, city: 'Los Angeles' },
    { name: 'Bob', age: 35, city: 'Chicago' }
];

const table = createTable(sampleData);
console.log(table);

// Example 43: Table sorting
function addTableSorting(table) {
    const headers = table.querySelectorAll('th');
    
    headers.forEach((header, index) => {
        header.style.cursor = 'pointer';
        header.addEventListener('click', () => {
            sortTable(table, index);
        });
    });
}

function sortTable(table, columnIndex) {
    const tbody = table.querySelector('tbody');
    const rows = Array.from(tbody.querySelectorAll('tr'));
    
    rows.sort((a, b) => {
        const aValue = a.cells[columnIndex].textContent;
        const bValue = b.cells[columnIndex].textContent;
        
        // Try to parse as numbers
        const aNum = parseFloat(aValue);
        const bNum = parseFloat(bValue);
        
        if (!isNaN(aNum) && !isNaN(bNum)) {
            return aNum - bNum;
        }
        
        // Sort as strings
        return aValue.localeCompare(bValue);
    });
    
    // Re-append sorted rows
    rows.forEach(row => tbody.appendChild(row));
}

addTableSorting(table);

// Example 44: Table filtering
function addTableFiltering(table) {
    const tbody = table.querySelector('tbody');
    const rows = tbody.querySelectorAll('tr');
    
    return function(filterText) {
        rows.forEach(row => {
            const text = row.textContent.toLowerCase();
            const matches = text.includes(filterText.toLowerCase());
            row.style.display = matches ? '' : 'none';
        });
    };
}

const filterTable = addTableFiltering(table);
filterTable('John'); // Show only rows containing 'John'
```

```javascript
const byId = document.getElementById('myId');
const bySelector = document.querySelector('#myId');
```

```javascript
element.innerHTML = '<strong>Bold</strong>'; // Renders as bold
element.textContent = '<strong>Bold</strong>'; // Shows as plain text
```

```javascript
parent.appendChild(newElement); // Adds to end
parent.insertBefore(newElement, existingElement); // Adds before existing
```

# **TOPIC 10: MEMORY MANAGEMENT**

## **10.1 Understanding JavaScript Memory**

### **Memory Types in JavaScript**

```javascript
// Example 1: Stack vs Heap memory
function demonstrateMemoryTypes() {
    // Stack memory - primitive values
    let number = 42;
    let string = "Hello";
    let boolean = true;
    let nullValue = null;
    let undefinedValue = undefined;
    
    // Heap memory - reference types
    let object = { name: "John", age: 30 };
    let array = [1, 2, 3, 4, 5];
    let functionRef = function() { return "Hello"; };
    
    console.log("Primitive values (stack):", number, string, boolean);
    console.log("Reference values (heap):", object, array, functionRef);
    
    // When we assign primitive values, we copy the value
    let copiedNumber = number;
    copiedNumber = 100;
    console.log("Original number:", number); // 42 (unchanged)
    console.log("Copied number:", copiedNumber); // 100
    
    // When we assign reference values, we copy the reference
    let copiedObject = object;
    copiedObject.name = "Jane";
    console.log("Original object:", object); // { name: "Jane", age: 30 } (changed!)
    console.log("Copied object:", copiedObject); // { name: "Jane", age: 30 }
}

demonstrateMemoryTypes();

// Example 2: Memory allocation patterns
function memoryAllocationExample() {
    // Small objects - allocated in fast memory
    const smallObject = { id: 1, name: "Item" };
    
    // Large objects - allocated in slow memory
    const largeObject = {
        data: new Array(1000000).fill(0), // 1 million elements
        metadata: { created: new Date() }
    };
    
    // Nested objects - can create deep reference chains
    const nestedObject = {
        level1: {
            level2: {
                level3: {
                    data: "Deep nested data"
                }
            }
        }
    };
    
    console.log("Small object size:", JSON.stringify(smallObject).length);
    console.log("Large object size:", JSON.stringify(largeObject).length);
    console.log("Nested object depth:", getObjectDepth(nestedObject));
}

function getObjectDepth(obj, depth = 0) {
    if (typeof obj !== 'object' || obj === null) {
        return depth;
    }
    
    let maxDepth = depth;
    for (let key in obj) {
        if (obj.hasOwnProperty(key)) {
            maxDepth = Math.max(maxDepth, getObjectDepth(obj[key], depth + 1));
        }
    }
    
    return maxDepth;
}

memoryAllocationExample();
```

### **Garbage Collection Basics**

```javascript
// Example 3: Understanding garbage collection
function garbageCollectionExample() {
    let obj1 = { name: "Object 1" };
    let obj2 = { name: "Object 2" };
    
    // obj1 and obj2 are referenced, so they won't be garbage collected
    console.log("Objects created:", obj1, obj2);
    
    // Remove reference to obj1
    obj1 = null;
    console.log("obj1 set to null:", obj1);
    
    // obj1 is now eligible for garbage collection
    // obj2 is still referenced, so it won't be collected
    
    // Create a circular reference
    let obj3 = { name: "Object 3" };
    let obj4 = { name: "Object 4" };
    
    obj3.ref = obj4;
    obj4.ref = obj3;
    
    console.log("Circular reference created:", obj3, obj4);
    
    // Remove references to both objects
    obj3 = null;
    obj4 = null;
    
    // Even with circular references, modern garbage collectors can handle this
    console.log("Circular references removed");
}

garbageCollectionExample();

// Example 4: Memory leaks demonstration
function memoryLeakExample() {
    // Global variable holding reference to large object
    window.largeData = new Array(1000000).fill(0);
    
    // Event listener that creates closure over large object
    const button = document.createElement('button');
    button.addEventListener('click', function() {
        // This closure keeps reference to largeData
        console.log('Button clicked, data length:', window.largeData.length);
    });
    
    // Timer that keeps reference to large object
    const timer = setInterval(function() {
        console.log('Timer running, data length:', window.largeData.length);
    }, 1000);
    
    // These references prevent garbage collection
    console.log("Memory leak created - largeData, event listener, and timer");
    
    // To fix the memory leak, we need to:
    // 1. Remove the global reference
    // 2. Remove the event listener
    // 3. Clear the timer
    // 4. Set references to null
}

// memoryLeakExample(); // Uncomment to see memory leak
```

## **10.2 Memory Leaks and Prevention**

### **Common Memory Leak Patterns**

```javascript
// Example 5: Global variable memory leak
function globalVariableLeak() {
    // BAD: Global variable that grows indefinitely
    window.cache = window.cache || {};
    
    function addToCache(key, value) {
        window.cache[key] = value;
        // This cache never gets cleared, causing memory leak
    }
    
    // GOOD: Use a module pattern or clear cache periodically
    const cache = new Map();
    const MAX_CACHE_SIZE = 1000;
    
    function addToCacheSafe(key, value) {
        if (cache.size >= MAX_CACHE_SIZE) {
            // Remove oldest entries
            const firstKey = cache.keys().next().value;
            cache.delete(firstKey);
        }
        cache.set(key, value);
    }
    
    function clearCache() {
        cache.clear();
    }
    
    return { addToCacheSafe, clearCache };
}

// Example 6: Event listener memory leak
function eventListenerLeak() {
    const button = document.createElement('button');
    button.textContent = 'Click me';
    
    // BAD: Event listener that creates closure over large object
    const largeData = new Array(1000000).fill(0);
    button.addEventListener('click', function() {
        console.log('Data length:', largeData.length);
        // This closure keeps reference to largeData
    });
    
    // GOOD: Remove event listener when done
    function removeEventListener() {
        button.removeEventListener('click', arguments.callee);
        // Or use a named function
    }
    
    // BETTER: Use event delegation or weak references
    const weakMap = new WeakMap();
    weakMap.set(button, largeData);
    
    button.addEventListener('click', function() {
        const data = weakMap.get(this);
        if (data) {
            console.log('Data length:', data.length);
        }
    });
    
    return button;
}

// Example 7: Timer memory leak
function timerLeak() {
    // BAD: Timer that never gets cleared
    const timer = setInterval(function() {
        console.log('Timer running');
        // This timer runs forever, preventing garbage collection
    }, 1000);
    
    // GOOD: Clear timer when done
    function clearTimer() {
        clearInterval(timer);
    }
    
    // BETTER: Use setTimeout for one-time operations
    const timeout = setTimeout(function() {
        console.log('Timeout executed');
        // This automatically clears after execution
    }, 1000);
    
    return { clearTimer, timeout };
}

// Example 8: DOM reference memory leak
function domReferenceLeak() {
    // BAD: Keeping reference to DOM element that's removed
    const container = document.createElement('div');
    const button = document.createElement('button');
    button.textContent = 'Click me';
    container.appendChild(button);
    
    // Store reference to button
    const buttonRef = button;
    
    // Remove button from DOM
    container.removeChild(button);
    
    // buttonRef still holds reference to removed element
    console.log('Button reference:', buttonRef);
    
    // GOOD: Clear reference when element is removed
    function removeButton() {
        container.removeChild(button);
        // Clear the reference
        buttonRef = null;
    }
    
    return { container, removeButton };
}
```

### **Memory Leak Prevention Strategies**

```javascript
// Example 9: WeakMap for memory-safe references
function weakMapExample() {
    const weakMap = new WeakMap();
    
    function createObject() {
        const obj = { data: new Array(1000).fill(0) };
        weakMap.set(obj, { timestamp: Date.now() });
        return obj;
    }
    
    function processObject(obj) {
        const metadata = weakMap.get(obj);
        if (metadata) {
            console.log('Processing object created at:', metadata.timestamp);
        }
    }
    
    // Objects can be garbage collected even if they're in WeakMap
    const obj1 = createObject();
    const obj2 = createObject();
    
    processObject(obj1);
    processObject(obj2);
    
    // When obj1 and obj2 go out of scope, they can be garbage collected
    // WeakMap entries will be automatically removed
}

// Example 10: WeakSet for memory-safe collections
function weakSetExample() {
    const weakSet = new WeakSet();
    
    function addToSet(obj) {
        weakSet.add(obj);
    }
    
    function isInSet(obj) {
        return weakSet.has(obj);
    }
    
    // Objects can be garbage collected even if they're in WeakSet
    const obj1 = { id: 1 };
    const obj2 = { id: 2 };
    
    addToSet(obj1);
    addToSet(obj2);
    
    console.log('obj1 in set:', isInSet(obj1)); // true
    console.log('obj2 in set:', isInSet(obj2)); // true
    
    // When obj1 and obj2 go out of scope, they can be garbage collected
    // WeakSet entries will be automatically removed
}

// Example 11: Memory cleanup patterns
function memoryCleanupExample() {
    class ResourceManager {
        constructor() {
            this.resources = new Set();
            this.timers = new Set();
            this.eventListeners = new Map();
        }
        
        addResource(resource) {
            this.resources.add(resource);
        }
        
        addTimer(timer) {
            this.timers.add(timer);
        }
        
        addEventListener(element, event, handler) {
            element.addEventListener(event, handler);
            this.eventListeners.set(element, { event, handler });
        }
        
        cleanup() {
            // Clear all resources
            this.resources.clear();
            
            // Clear all timers
            this.timers.forEach(timer => clearInterval(timer));
            this.timers.clear();
            
            // Remove all event listeners
            this.eventListeners.forEach(({ event, handler }, element) => {
                element.removeEventListener(event, handler);
            });
            this.eventListeners.clear();
        }
    }
    
    const manager = new ResourceManager();
    
    // Add resources
    const resource1 = { data: new Array(1000).fill(0) };
    const resource2 = { data: new Array(1000).fill(0) };
    manager.addResource(resource1);
    manager.addResource(resource2);
    
    // Add timer
    const timer = setInterval(() => console.log('Timer'), 1000);
    manager.addTimer(timer);
    
    // Add event listener
    const button = document.createElement('button');
    manager.addEventListener(button, 'click', () => console.log('Clicked'));
    
    // Cleanup everything
    manager.cleanup();
}

// Example 12: Memory monitoring
function memoryMonitoringExample() {
    function getMemoryUsage() {
        if (performance.memory) {
            return {
                used: performance.memory.usedJSHeapSize,
                total: performance.memory.totalJSHeapSize,
                limit: performance.memory.jsHeapSizeLimit
            };
        }
        return null;
    }
    
    function logMemoryUsage() {
        const memory = getMemoryUsage();
        if (memory) {
            console.log('Memory usage:', {
                used: `${(memory.used / 1024 / 1024).toFixed(2)} MB`,
                total: `${(memory.total / 1024 / 1024).toFixed(2)} MB`,
                limit: `${(memory.limit / 1024 / 1024).toFixed(2)} MB`
            });
        }
    }
    
    // Monitor memory usage
    setInterval(logMemoryUsage, 5000);
    
    // Test memory allocation
    function allocateMemory() {
        const largeArray = new Array(1000000).fill(0);
        console.log('Memory allocated');
        
        // Clear reference after 3 seconds
        setTimeout(() => {
            largeArray.length = 0;
            console.log('Memory cleared');
        }, 3000);
    }
    
    // allocateMemory(); // Uncomment to test
}

memoryMonitoringExample();
```

## **10.3 Performance Optimization**

### **Memory-Efficient Data Structures**

```javascript
// Example 13: Typed arrays for memory efficiency
function typedArrayExample() {
    // Regular array - each element takes 8 bytes (64-bit)
    const regularArray = new Array(1000000).fill(0);
    console.log('Regular array length:', regularArray.length);
    
    // Typed array - each element takes 1 byte
    const typedArray = new Uint8Array(1000000);
    console.log('Typed array length:', typedArray.length);
    
    // Memory usage comparison
    console.log('Regular array memory:', regularArray.length * 8, 'bytes');
    console.log('Typed array memory:', typedArray.length * 1, 'bytes');
    
    // Performance comparison
    function benchmarkArray(array, name) {
        const start = performance.now();
        
        for (let i = 0; i < array.length; i++) {
            array[i] = i % 256;
        }
        
        const end = performance.now();
        console.log(`${name} time:`, end - start, 'ms');
    }
    
    benchmarkArray(regularArray, 'Regular array');
    benchmarkArray(typedArray, 'Typed array');
}

typedArrayExample();

// Example 14: Object pooling for memory efficiency
function objectPoolExample() {
    class ObjectPool {
        constructor(createFn, resetFn, initialSize = 10) {
            this.createFn = createFn;
            this.resetFn = resetFn;
            this.pool = [];
            
            // Pre-create objects
            for (let i = 0; i < initialSize; i++) {
                this.pool.push(this.createFn());
            }
        }
        
        acquire() {
            if (this.pool.length > 0) {
                return this.pool.pop();
            }
            return this.createFn();
        }
        
        release(obj) {
            this.resetFn(obj);
            this.pool.push(obj);
        }
    }
    
    // Create object pool for particles
    const particlePool = new ObjectPool(
        () => ({ x: 0, y: 0, vx: 0, vy: 0, life: 0 }),
        (particle) => {
            particle.x = 0;
            particle.y = 0;
            particle.vx = 0;
            particle.vy = 0;
            particle.life = 0;
        },
        100
    );
    
    // Use particles
    const particles = [];
    for (let i = 0; i < 50; i++) {
        const particle = particlePool.acquire();
        particle.x = Math.random() * 100;
        particle.y = Math.random() * 100;
        particle.vx = (Math.random() - 0.5) * 2;
        particle.vy = (Math.random() - 0.5) * 2;
        particle.life = 100;
        particles.push(particle);
    }
    
    // Release particles back to pool
    particles.forEach(particle => particlePool.release(particle));
    particles.length = 0;
    
    console.log('Object pool created with', particlePool.pool.length, 'objects');
}

objectPoolExample();

// Example 15: Lazy loading for memory efficiency
function lazyLoadingExample() {
    class LazyLoader {
        constructor() {
            this.cache = new Map();
            this.loading = new Set();
        }
        
        async load(key, loaderFn) {
            if (this.cache.has(key)) {
                return this.cache.get(key);
            }
            
            if (this.loading.has(key)) {
                // Wait for existing load to complete
                return new Promise((resolve) => {
                    const checkLoaded = () => {
                        if (this.cache.has(key)) {
                            resolve(this.cache.get(key));
                        } else {
                            setTimeout(checkLoaded, 10);
                        }
                    };
                    checkLoaded();
                });
            }
            
            this.loading.add(key);
            try {
                const result = await loaderFn();
                this.cache.set(key, result);
                return result;
            } finally {
                this.loading.delete(key);
            }
        }
        
        clear() {
            this.cache.clear();
            this.loading.clear();
        }
    }
    
    const loader = new LazyLoader();
    
    // Simulate loading data
    async function loadData(id) {
        console.log(`Loading data for id: ${id}`);
        await new Promise(resolve => setTimeout(resolve, 1000));
        return { id, data: `Data for ${id}` };
    }
    
    // Load data lazily
    loader.load('user1', () => loadData(1));
    loader.load('user2', () => loadData(2));
    loader.load('user1', () => loadData(1)); // This will use cached result
    
    console.log('Lazy loader created');
}

lazyLoadingExample();
```

### **Memory Profiling and Debugging**

```javascript
// Example 16: Memory profiling tools
function memoryProfilingExample() {
    // Check if memory API is available
    if (performance.memory) {
        console.log('Memory API available');
        
        // Get initial memory usage
        const initialMemory = performance.memory;
        console.log('Initial memory:', {
            used: `${(initialMemory.usedJSHeapSize / 1024 / 1024).toFixed(2)} MB`,
            total: `${(initialMemory.totalJSHeapSize / 1024 / 1024).toFixed(2)} MB`,
            limit: `${(initialMemory.jsHeapSizeLimit / 1024 / 1024).toFixed(2)} MB`
        });
        
        // Allocate memory
        const largeArray = new Array(1000000).fill(0);
        
        // Check memory after allocation
        const afterAllocation = performance.memory;
        console.log('After allocation:', {
            used: `${(afterAllocation.usedJSHeapSize / 1024 / 1024).toFixed(2)} MB`,
            total: `${(afterAllocation.totalJSHeapSize / 1024 / 1024).toFixed(2)} MB`
        });
        
        // Clear memory
        largeArray.length = 0;
        
        // Force garbage collection (if available)
        if (window.gc) {
            window.gc();
        }
        
        // Check memory after cleanup
        setTimeout(() => {
            const afterCleanup = performance.memory;
            console.log('After cleanup:', {
                used: `${(afterCleanup.usedJSHeapSize / 1024 / 1024).toFixed(2)} MB`,
                total: `${(afterCleanup.totalJSHeapSize / 1024 / 1024).toFixed(2)} MB`
            });
        }, 1000);
    } else {
        console.log('Memory API not available');
    }
}

memoryProfilingExample();

// Example 17: Memory leak detection
function memoryLeakDetection() {
    class MemoryLeakDetector {
        constructor() {
            this.snapshots = [];
            this.interval = null;
        }
        
        startMonitoring(intervalMs = 5000) {
            this.interval = setInterval(() => {
                this.takeSnapshot();
            }, intervalMs);
        }
        
        stopMonitoring() {
            if (this.interval) {
                clearInterval(this.interval);
                this.interval = null;
            }
        }
        
        takeSnapshot() {
            if (performance.memory) {
                const snapshot = {
                    timestamp: Date.now(),
                    used: performance.memory.usedJSHeapSize,
                    total: performance.memory.totalJSHeapSize
                };
                
                this.snapshots.push(snapshot);
                
                // Keep only last 10 snapshots
                if (this.snapshots.length > 10) {
                    this.snapshots.shift();
                }
                
                this.analyzeTrend();
            }
        }
        
        analyzeTrend() {
            if (this.snapshots.length < 3) return;
            
            const recent = this.snapshots.slice(-3);
            const trend = recent[2].used - recent[0].used;
            const trendPercent = (trend / recent[0].used) * 100;
            
            if (trendPercent > 10) {
                console.warn('Potential memory leak detected:', {
                    trend: `${(trend / 1024 / 1024).toFixed(2)} MB`,
                    trendPercent: `${trendPercent.toFixed(2)}%`
                });
            }
        }
        
        getReport() {
            return {
                snapshots: this.snapshots,
                averageGrowth: this.calculateAverageGrowth(),
                maxUsage: Math.max(...this.snapshots.map(s => s.used)),
                minUsage: Math.min(...this.snapshots.map(s => s.used))
            };
        }
        
        calculateAverageGrowth() {
            if (this.snapshots.length < 2) return 0;
            
            const totalGrowth = this.snapshots[this.snapshots.length - 1].used - this.snapshots[0].used;
            return totalGrowth / (this.snapshots.length - 1);
        }
    }
    
    const detector = new MemoryLeakDetector();
    detector.startMonitoring(2000);
    
    // Test memory allocation
    setTimeout(() => {
        const largeArray = new Array(1000000).fill(0);
        console.log('Memory allocated for testing');
        
        setTimeout(() => {
            largeArray.length = 0;
            console.log('Memory cleared');
            
            setTimeout(() => {
                const report = detector.getReport();
                console.log('Memory report:', report);
                detector.stopMonitoring();
            }, 5000);
        }, 3000);
    }, 1000);
}

// memoryLeakDetection(); // Uncomment to test
```

## **Follow-up Questions for Topic 10:**

### **Question 1:** "What's the difference between stack and heap memory in JavaScript?"

**Answer:** 
- **Stack memory**: Stores primitive values (numbers, strings, booleans, null, undefined). Fast access, limited size.
- **Heap memory**: Stores reference types (objects, arrays, functions). Slower access, larger size, managed by garbage collector.

### **Question 2:** "What are common causes of memory leaks in JavaScript?"

**Answer:** 
- Global variables that grow indefinitely
- Event listeners that aren't removed
- Timers that aren't cleared
- DOM references to removed elements
- Closures that hold references to large objects
- Circular references (though modern GCs handle this)

### **Question 3:** "How can you prevent memory leaks?"

**Answer:** 
- Use WeakMap and WeakSet for weak references
- Remove event listeners when done
- Clear timers and intervals
- Set references to null when done
- Use object pooling for frequently created objects
- Implement proper cleanup methods
- Monitor memory usage with performance.memory

### **Question 4:** "What's the difference between WeakMap and Map for memory management?"

**Answer:** 
- **Map**: Holds strong references to keys, preventing garbage collection
- **WeakMap**: Holds weak references to keys, allowing garbage collection when key is no longer referenced elsewhere

**Example:**
```javascript
const map = new Map();
const weakMap = new WeakMap();

let obj = { data: 'large' };
map.set(obj, 'value'); // obj cannot be garbage collected
weakMap.set(obj, 'value'); // obj can be garbage collected
```

---

This completes **Topic 10: Memory Management**. The explanations cover all aspects of memory management in JavaScript, from basic concepts to advanced optimization techniques, with practical examples and best practices.

Would you like me to continue with **Topic 11: Common Interview Questions** next?


```javascript
// Example 1: Stack vs Heap memory
function demonstrateMemoryTypes() {
    // Stack memory - primitive values
    let number = 42;
    let string = "Hello";
    let boolean = true;
    let nullValue = null;
    let undefinedValue = undefined;
    
    // Heap memory - reference types
    let object = { name: "John", age: 30 };
    let array = [1, 2, 3, 4, 5];
    let functionRef = function() { return "Hello"; };
    
    console.log("Primitive values (stack):", number, string, boolean);
    console.log("Reference values (heap):", object, array, functionRef);
    
    // When we assign primitive values, we copy the value
    let copiedNumber = number;
    copiedNumber = 100;
    console.log("Original number:", number); // 42 (unchanged)
    console.log("Copied number:", copiedNumber); // 100
    
    // When we assign reference values, we copy the reference
    let copiedObject = object;
    copiedObject.name = "Jane";
    console.log("Original object:", object); // { name: "Jane", age: 30 } (changed!)
    console.log("Copied object:", copiedObject); // { name: "Jane", age: 30 }
}

demonstrateMemoryTypes();

// Example 2: Memory allocation patterns
function memoryAllocationExample() {
    // Small objects - allocated in fast memory
    const smallObject = { id: 1, name: "Item" };
    
    // Large objects - allocated in slow memory
    const largeObject = {
        data: new Array(1000000).fill(0), // 1 million elements
        metadata: { created: new Date() }
    };
    
    // Nested objects - can create deep reference chains
    const nestedObject = {
        level1: {
            level2: {
                level3: {
                    data: "Deep nested data"
                }
            }
        }
    };
    
    console.log("Small object size:", JSON.stringify(smallObject).length);
    console.log("Large object size:", JSON.stringify(largeObject).length);
    console.log("Nested object depth:", getObjectDepth(nestedObject));
}

function getObjectDepth(obj, depth = 0) {
    if (typeof obj !== 'object' || obj === null) {
        return depth;
    }
    
    let maxDepth = depth;
    for (let key in obj) {
        if (obj.hasOwnProperty(key)) {
            maxDepth = Math.max(maxDepth, getObjectDepth(obj[key], depth + 1));
        }
    }
    
    return maxDepth;
}

memoryAllocationExample();
```

```javascript
// Example 3: Understanding garbage collection
function garbageCollectionExample() {
    let obj1 = { name: "Object 1" };
    let obj2 = { name: "Object 2" };
    
    // obj1 and obj2 are referenced, so they won't be garbage collected
    console.log("Objects created:", obj1, obj2);
    
    // Remove reference to obj1
    obj1 = null;
    console.log("obj1 set to null:", obj1);
    
    // obj1 is now eligible for garbage collection
    // obj2 is still referenced, so it won't be collected
    
    // Create a circular reference
    let obj3 = { name: "Object 3" };
    let obj4 = { name: "Object 4" };
    
    obj3.ref = obj4;
    obj4.ref = obj3;
    
    console.log("Circular reference created:", obj3, obj4);
    
    // Remove references to both objects
    obj3 = null;
    obj4 = null;
    
    // Even with circular references, modern garbage collectors can handle this
    console.log("Circular references removed");
}

garbageCollectionExample();

// Example 4: Memory leaks demonstration
function memoryLeakExample() {
    // Global variable holding reference to large object
    window.largeData = new Array(1000000).fill(0);
    
    // Event listener that creates closure over large object
    const button = document.createElement('button');
    button.addEventListener('click', function() {
        // This closure keeps reference to largeData
        console.log('Button clicked, data length:', window.largeData.length);
    });
    
    // Timer that keeps reference to large object
    const timer = setInterval(function() {
        console.log('Timer running, data length:', window.largeData.length);
    }, 1000);
    
    // These references prevent garbage collection
    console.log("Memory leak created - largeData, event listener, and timer");
    
    // To fix the memory leak, we need to:
    // 1. Remove the global reference
    // 2. Remove the event listener
    // 3. Clear the timer
    // 4. Set references to null
}

// memoryLeakExample(); // Uncomment to see memory leak
```

```javascript
// Example 5: Global variable memory leak
function globalVariableLeak() {
    // BAD: Global variable that grows indefinitely
    window.cache = window.cache || {};
    
    function addToCache(key, value) {
        window.cache[key] = value;
        // This cache never gets cleared, causing memory leak
    }
    
    // GOOD: Use a module pattern or clear cache periodically
    const cache = new Map();
    const MAX_CACHE_SIZE = 1000;
    
    function addToCacheSafe(key, value) {
        if (cache.size >= MAX_CACHE_SIZE) {
            // Remove oldest entries
            const firstKey = cache.keys().next().value;
            cache.delete(firstKey);
        }
        cache.set(key, value);
    }
    
    function clearCache() {
        cache.clear();
    }
    
    return { addToCacheSafe, clearCache };
}

// Example 6: Event listener memory leak
function eventListenerLeak() {
    const button = document.createElement('button');
    button.textContent = 'Click me';
    
    // BAD: Event listener that creates closure over large object
    const largeData = new Array(1000000).fill(0);
    button.addEventListener('click', function() {
        console.log('Data length:', largeData.length);
        // This closure keeps reference to largeData
    });
    
    // GOOD: Remove event listener when done
    function removeEventListener() {
        button.removeEventListener('click', arguments.callee);
        // Or use a named function
    }
    
    // BETTER: Use event delegation or weak references
    const weakMap = new WeakMap();
    weakMap.set(button, largeData);
    
    button.addEventListener('click', function() {
        const data = weakMap.get(this);
        if (data) {
            console.log('Data length:', data.length);
        }
    });
    
    return button;
}

// Example 7: Timer memory leak
function timerLeak() {
    // BAD: Timer that never gets cleared
    const timer = setInterval(function() {
        console.log('Timer running');
        // This timer runs forever, preventing garbage collection
    }, 1000);
    
    // GOOD: Clear timer when done
    function clearTimer() {
        clearInterval(timer);
    }
    
    // BETTER: Use setTimeout for one-time operations
    const timeout = setTimeout(function() {
        console.log('Timeout executed');
        // This automatically clears after execution
    }, 1000);
    
    return { clearTimer, timeout };
}

// Example 8: DOM reference memory leak
function domReferenceLeak() {
    // BAD: Keeping reference to DOM element that's removed
    const container = document.createElement('div');
    const button = document.createElement('button');
    button.textContent = 'Click me';
    container.appendChild(button);
    
    // Store reference to button
    const buttonRef = button;
    
    // Remove button from DOM
    container.removeChild(button);
    
    // buttonRef still holds reference to removed element
    console.log('Button reference:', buttonRef);
    
    // GOOD: Clear reference when element is removed
    function removeButton() {
        container.removeChild(button);
        // Clear the reference
        buttonRef = null;
    }
    
    return { container, removeButton };
}
```

```javascript
// Example 9: WeakMap for memory-safe references
function weakMapExample() {
    const weakMap = new WeakMap();
    
    function createObject() {
        const obj = { data: new Array(1000).fill(0) };
        weakMap.set(obj, { timestamp: Date.now() });
        return obj;
    }
    
    function processObject(obj) {
        const metadata = weakMap.get(obj);
        if (metadata) {
            console.log('Processing object created at:', metadata.timestamp);
        }
    }
    
    // Objects can be garbage collected even if they're in WeakMap
    const obj1 = createObject();
    const obj2 = createObject();
    
    processObject(obj1);
    processObject(obj2);
    
    // When obj1 and obj2 go out of scope, they can be garbage collected
    // WeakMap entries will be automatically removed
}

// Example 10: WeakSet for memory-safe collections
function weakSetExample() {
    const weakSet = new WeakSet();
    
    function addToSet(obj) {
        weakSet.add(obj);
    }
    
    function isInSet(obj) {
        return weakSet.has(obj);
    }
    
    // Objects can be garbage collected even if they're in WeakSet
    const obj1 = { id: 1 };
    const obj2 = { id: 2 };
    
    addToSet(obj1);
    addToSet(obj2);
    
    console.log('obj1 in set:', isInSet(obj1)); // true
    console.log('obj2 in set:', isInSet(obj2)); // true
    
    // When obj1 and obj2 go out of scope, they can be garbage collected
    // WeakSet entries will be automatically removed
}

// Example 11: Memory cleanup patterns
function memoryCleanupExample() {
    class ResourceManager {
        constructor() {
            this.resources = new Set();
            this.timers = new Set();
            this.eventListeners = new Map();
        }
        
        addResource(resource) {
            this.resources.add(resource);
        }
        
        addTimer(timer) {
            this.timers.add(timer);
        }
        
        addEventListener(element, event, handler) {
            element.addEventListener(event, handler);
            this.eventListeners.set(element, { event, handler });
        }
        
        cleanup() {
            // Clear all resources
            this.resources.clear();
            
            // Clear all timers
            this.timers.forEach(timer => clearInterval(timer));
            this.timers.clear();
            
            // Remove all event listeners
            this.eventListeners.forEach(({ event, handler }, element) => {
                element.removeEventListener(event, handler);
            });
            this.eventListeners.clear();
        }
    }
    
    const manager = new ResourceManager();
    
    // Add resources
    const resource1 = { data: new Array(1000).fill(0) };
    const resource2 = { data: new Array(1000).fill(0) };
    manager.addResource(resource1);
    manager.addResource(resource2);
    
    // Add timer
    const timer = setInterval(() => console.log('Timer'), 1000);
    manager.addTimer(timer);
    
    // Add event listener
    const button = document.createElement('button');
    manager.addEventListener(button, 'click', () => console.log('Clicked'));
    
    // Cleanup everything
    manager.cleanup();
}

// Example 12: Memory monitoring
function memoryMonitoringExample() {
    function getMemoryUsage() {
        if (performance.memory) {
            return {
                used: performance.memory.usedJSHeapSize,
                total: performance.memory.totalJSHeapSize,
                limit: performance.memory.jsHeapSizeLimit
            };
        }
        return null;
    }
    
    function logMemoryUsage() {
        const memory = getMemoryUsage();
        if (memory) {
            console.log('Memory usage:', {
                used: `${(memory.used / 1024 / 1024).toFixed(2)} MB`,
                total: `${(memory.total / 1024 / 1024).toFixed(2)} MB`,
                limit: `${(memory.limit / 1024 / 1024).toFixed(2)} MB`
            });
        }
    }
    
    // Monitor memory usage
    setInterval(logMemoryUsage, 5000);
    
    // Test memory allocation
    function allocateMemory() {
        const largeArray = new Array(1000000).fill(0);
        console.log('Memory allocated');
        
        // Clear reference after 3 seconds
        setTimeout(() => {
            largeArray.length = 0;
            console.log('Memory cleared');
        }, 3000);
    }
    
    // allocateMemory(); // Uncomment to test
}

memoryMonitoringExample();
```

```javascript
// Example 13: Typed arrays for memory efficiency
function typedArrayExample() {
    // Regular array - each element takes 8 bytes (64-bit)
    const regularArray = new Array(1000000).fill(0);
    console.log('Regular array length:', regularArray.length);
    
    // Typed array - each element takes 1 byte
    const typedArray = new Uint8Array(1000000);
    console.log('Typed array length:', typedArray.length);
    
    // Memory usage comparison
    console.log('Regular array memory:', regularArray.length * 8, 'bytes');
    console.log('Typed array memory:', typedArray.length * 1, 'bytes');
    
    // Performance comparison
    function benchmarkArray(array, name) {
        const start = performance.now();
        
        for (let i = 0; i < array.length; i++) {
            array[i] = i % 256;
        }
        
        const end = performance.now();
        console.log(`${name} time:`, end - start, 'ms');
    }
    
    benchmarkArray(regularArray, 'Regular array');
    benchmarkArray(typedArray, 'Typed array');
}

typedArrayExample();

// Example 14: Object pooling for memory efficiency
function objectPoolExample() {
    class ObjectPool {
        constructor(createFn, resetFn, initialSize = 10) {
            this.createFn = createFn;
            this.resetFn = resetFn;
            this.pool = [];
            
            // Pre-create objects
            for (let i = 0; i < initialSize; i++) {
                this.pool.push(this.createFn());
            }
        }
        
        acquire() {
            if (this.pool.length > 0) {
                return this.pool.pop();
            }
            return this.createFn();
        }
        
        release(obj) {
            this.resetFn(obj);
            this.pool.push(obj);
        }
    }
    
    // Create object pool for particles
    const particlePool = new ObjectPool(
        () => ({ x: 0, y: 0, vx: 0, vy: 0, life: 0 }),
        (particle) => {
            particle.x = 0;
            particle.y = 0;
            particle.vx = 0;
            particle.vy = 0;
            particle.life = 0;
        },
        100
    );
    
    // Use particles
    const particles = [];
    for (let i = 0; i < 50; i++) {
        const particle = particlePool.acquire();
        particle.x = Math.random() * 100;
        particle.y = Math.random() * 100;
        particle.vx = (Math.random() - 0.5) * 2;
        particle.vy = (Math.random() - 0.5) * 2;
        particle.life = 100;
        particles.push(particle);
    }
    
    // Release particles back to pool
    particles.forEach(particle => particlePool.release(particle));
    particles.length = 0;
    
    console.log('Object pool created with', particlePool.pool.length, 'objects');
}

objectPoolExample();

// Example 15: Lazy loading for memory efficiency
function lazyLoadingExample() {
    class LazyLoader {
        constructor() {
            this.cache = new Map();
            this.loading = new Set();
        }
        
        async load(key, loaderFn) {
            if (this.cache.has(key)) {
                return this.cache.get(key);
            }
            
            if (this.loading.has(key)) {
                // Wait for existing load to complete
                return new Promise((resolve) => {
                    const checkLoaded = () => {
                        if (this.cache.has(key)) {
                            resolve(this.cache.get(key));
                        } else {
                            setTimeout(checkLoaded, 10);
                        }
                    };
                    checkLoaded();
                });
            }
            
            this.loading.add(key);
            try {
                const result = await loaderFn();
                this.cache.set(key, result);
                return result;
            } finally {
                this.loading.delete(key);
            }
        }
        
        clear() {
            this.cache.clear();
            this.loading.clear();
        }
    }
    
    const loader = new LazyLoader();
    
    // Simulate loading data
    async function loadData(id) {
        console.log(`Loading data for id: ${id}`);
        await new Promise(resolve => setTimeout(resolve, 1000));
        return { id, data: `Data for ${id}` };
    }
    
    // Load data lazily
    loader.load('user1', () => loadData(1));
    loader.load('user2', () => loadData(2));
    loader.load('user1', () => loadData(1)); // This will use cached result
    
    console.log('Lazy loader created');
}

lazyLoadingExample();
```

```javascript
// Example 16: Memory profiling tools
function memoryProfilingExample() {
    // Check if memory API is available
    if (performance.memory) {
        console.log('Memory API available');
        
        // Get initial memory usage
        const initialMemory = performance.memory;
        console.log('Initial memory:', {
            used: `${(initialMemory.usedJSHeapSize / 1024 / 1024).toFixed(2)} MB`,
            total: `${(initialMemory.totalJSHeapSize / 1024 / 1024).toFixed(2)} MB`,
            limit: `${(initialMemory.jsHeapSizeLimit / 1024 / 1024).toFixed(2)} MB`
        });
        
        // Allocate memory
        const largeArray = new Array(1000000).fill(0);
        
        // Check memory after allocation
        const afterAllocation = performance.memory;
        console.log('After allocation:', {
            used: `${(afterAllocation.usedJSHeapSize / 1024 / 1024).toFixed(2)} MB`,
            total: `${(afterAllocation.totalJSHeapSize / 1024 / 1024).toFixed(2)} MB`
        });
        
        // Clear memory
        largeArray.length = 0;
        
        // Force garbage collection (if available)
        if (window.gc) {
            window.gc();
        }
        
        // Check memory after cleanup
        setTimeout(() => {
            const afterCleanup = performance.memory;
            console.log('After cleanup:', {
                used: `${(afterCleanup.usedJSHeapSize / 1024 / 1024).toFixed(2)} MB`,
                total: `${(afterCleanup.totalJSHeapSize / 1024 / 1024).toFixed(2)} MB`
            });
        }, 1000);
    } else {
        console.log('Memory API not available');
    }
}

memoryProfilingExample();

// Example 17: Memory leak detection
function memoryLeakDetection() {
    class MemoryLeakDetector {
        constructor() {
            this.snapshots = [];
            this.interval = null;
        }
        
        startMonitoring(intervalMs = 5000) {
            this.interval = setInterval(() => {
                this.takeSnapshot();
            }, intervalMs);
        }
        
        stopMonitoring() {
            if (this.interval) {
                clearInterval(this.interval);
                this.interval = null;
            }
        }
        
        takeSnapshot() {
            if (performance.memory) {
                const snapshot = {
                    timestamp: Date.now(),
                    used: performance.memory.usedJSHeapSize,
                    total: performance.memory.totalJSHeapSize
                };
                
                this.snapshots.push(snapshot);
                
                // Keep only last 10 snapshots
                if (this.snapshots.length > 10) {
                    this.snapshots.shift();
                }
                
                this.analyzeTrend();
            }
        }
        
        analyzeTrend() {
            if (this.snapshots.length < 3) return;
            
            const recent = this.snapshots.slice(-3);
            const trend = recent[2].used - recent[0].used;
            const trendPercent = (trend / recent[0].used) * 100;
            
            if (trendPercent > 10) {
                console.warn('Potential memory leak detected:', {
                    trend: `${(trend / 1024 / 1024).toFixed(2)} MB`,
                    trendPercent: `${trendPercent.toFixed(2)}%`
                });
            }
        }
        
        getReport() {
            return {
                snapshots: this.snapshots,
                averageGrowth: this.calculateAverageGrowth(),
                maxUsage: Math.max(...this.snapshots.map(s => s.used)),
                minUsage: Math.min(...this.snapshots.map(s => s.used))
            };
        }
        
        calculateAverageGrowth() {
            if (this.snapshots.length < 2) return 0;
            
            const totalGrowth = this.snapshots[this.snapshots.length - 1].used - this.snapshots[0].used;
            return totalGrowth / (this.snapshots.length - 1);
        }
    }
    
    const detector = new MemoryLeakDetector();
    detector.startMonitoring(2000);
    
    // Test memory allocation
    setTimeout(() => {
        const largeArray = new Array(1000000).fill(0);
        console.log('Memory allocated for testing');
        
        setTimeout(() => {
            largeArray.length = 0;
            console.log('Memory cleared');
            
            setTimeout(() => {
                const report = detector.getReport();
                console.log('Memory report:', report);
                detector.stopMonitoring();
            }, 5000);
        }, 3000);
    }, 1000);
}

// memoryLeakDetection(); // Uncomment to test
```

```javascript
const map = new Map();
const weakMap = new WeakMap();

let obj = { data: 'large' };
map.set(obj, 'value'); // obj cannot be garbage collected
weakMap.set(obj, 'value'); // obj can be garbage collected
```

```javascript
// Example 1: Stack vs Heap memory
function demonstrateMemoryTypes() {
    // Stack memory - primitive values
    let number = 42;
    let string = "Hello";
    let boolean = true;
    let nullValue = null;
    let undefinedValue = undefined;
    
    // Heap memory - reference types
    let object = { name: "John", age: 30 };
    let array = [1, 2, 3, 4, 5];
    let functionRef = function() { return "Hello"; };
    
    console.log("Primitive values (stack):", number, string, boolean);
    console.log("Reference values (heap):", object, array, functionRef);
    
    // When we assign primitive values, we copy the value
    let copiedNumber = number;
    copiedNumber = 100;
    console.log("Original number:", number); // 42 (unchanged)
    console.log("Copied number:", copiedNumber); // 100
    
    // When we assign reference values, we copy the reference
    let copiedObject = object;
    copiedObject.name = "Jane";
    console.log("Original object:", object); // { name: "Jane", age: 30 } (changed!)
    console.log("Copied object:", copiedObject); // { name: "Jane", age: 30 }
}

demonstrateMemoryTypes();

// Example 2: Memory allocation patterns
function memoryAllocationExample() {
    // Small objects - allocated in fast memory
    const smallObject = { id: 1, name: "Item" };
    
    // Large objects - allocated in slow memory
    const largeObject = {
        data: new Array(1000000).fill(0), // 1 million elements
        metadata: { created: new Date() }
    };
    
    // Nested objects - can create deep reference chains
    const nestedObject = {
        level1: {
            level2: {
                level3: {
                    data: "Deep nested data"
                }
            }
        }
    };
    
    console.log("Small object size:", JSON.stringify(smallObject).length);
    console.log("Large object size:", JSON.stringify(largeObject).length);
    console.log("Nested object depth:", getObjectDepth(nestedObject));
}

function getObjectDepth(obj, depth = 0) {
    if (typeof obj !== 'object' || obj === null) {
        return depth;
    }
    
    let maxDepth = depth;
    for (let key in obj) {
        if (obj.hasOwnProperty(key)) {
            maxDepth = Math.max(maxDepth, getObjectDepth(obj[key], depth + 1));
        }
    }
    
    return maxDepth;
}

memoryAllocationExample();
```

```javascript
// Example 3: Understanding garbage collection
function garbageCollectionExample() {
    let obj1 = { name: "Object 1" };
    let obj2 = { name: "Object 2" };
    
    // obj1 and obj2 are referenced, so they won't be garbage collected
    console.log("Objects created:", obj1, obj2);
    
    // Remove reference to obj1
    obj1 = null;
    console.log("obj1 set to null:", obj1);
    
    // obj1 is now eligible for garbage collection
    // obj2 is still referenced, so it won't be collected
    
    // Create a circular reference
    let obj3 = { name: "Object 3" };
    let obj4 = { name: "Object 4" };
    
    obj3.ref = obj4;
    obj4.ref = obj3;
    
    console.log("Circular reference created:", obj3, obj4);
    
    // Remove references to both objects
    obj3 = null;
    obj4 = null;
    
    // Even with circular references, modern garbage collectors can handle this
    console.log("Circular references removed");
}

garbageCollectionExample();

// Example 4: Memory leaks demonstration
function memoryLeakExample() {
    // Global variable holding reference to large object
    window.largeData = new Array(1000000).fill(0);
    
    // Event listener that creates closure over large object
    const button = document.createElement('button');
    button.addEventListener('click', function() {
        // This closure keeps reference to largeData
        console.log('Button clicked, data length:', window.largeData.length);
    });
    
    // Timer that keeps reference to large object
    const timer = setInterval(function() {
        console.log('Timer running, data length:', window.largeData.length);
    }, 1000);
    
    // These references prevent garbage collection
    console.log("Memory leak created - largeData, event listener, and timer");
    
    // To fix the memory leak, we need to:
    // 1. Remove the global reference
    // 2. Remove the event listener
    // 3. Clear the timer
    // 4. Set references to null
}

// memoryLeakExample(); // Uncomment to see memory leak
```

```javascript
// Example 5: Global variable memory leak
function globalVariableLeak() {
    // BAD: Global variable that grows indefinitely
    window.cache = window.cache || {};
    
    function addToCache(key, value) {
        window.cache[key] = value;
        // This cache never gets cleared, causing memory leak
    }
    
    // GOOD: Use a module pattern or clear cache periodically
    const cache = new Map();
    const MAX_CACHE_SIZE = 1000;
    
    function addToCacheSafe(key, value) {
        if (cache.size >= MAX_CACHE_SIZE) {
            // Remove oldest entries
            const firstKey = cache.keys().next().value;
            cache.delete(firstKey);
        }
        cache.set(key, value);
    }
    
    function clearCache() {
        cache.clear();
    }
    
    return { addToCacheSafe, clearCache };
}

// Example 6: Event listener memory leak
function eventListenerLeak() {
    const button = document.createElement('button');
    button.textContent = 'Click me';
    
    // BAD: Event listener that creates closure over large object
    const largeData = new Array(1000000).fill(0);
    button.addEventListener('click', function() {
        console.log('Data length:', largeData.length);
        // This closure keeps reference to largeData
    });
    
    // GOOD: Remove event listener when done
    function removeEventListener() {
        button.removeEventListener('click', arguments.callee);
        // Or use a named function
    }
    
    // BETTER: Use event delegation or weak references
    const weakMap = new WeakMap();
    weakMap.set(button, largeData);
    
    button.addEventListener('click', function() {
        const data = weakMap.get(this);
        if (data) {
            console.log('Data length:', data.length);
        }
    });
    
    return button;
}

// Example 7: Timer memory leak
function timerLeak() {
    // BAD: Timer that never gets cleared
    const timer = setInterval(function() {
        console.log('Timer running');
        // This timer runs forever, preventing garbage collection
    }, 1000);
    
    // GOOD: Clear timer when done
    function clearTimer() {
        clearInterval(timer);
    }
    
    // BETTER: Use setTimeout for one-time operations
    const timeout = setTimeout(function() {
        console.log('Timeout executed');
        // This automatically clears after execution
    }, 1000);
    
    return { clearTimer, timeout };
}

// Example 8: DOM reference memory leak
function domReferenceLeak() {
    // BAD: Keeping reference to DOM element that's removed
    const container = document.createElement('div');
    const button = document.createElement('button');
    button.textContent = 'Click me';
    container.appendChild(button);
    
    // Store reference to button
    const buttonRef = button;
    
    // Remove button from DOM
    container.removeChild(button);
    
    // buttonRef still holds reference to removed element
    console.log('Button reference:', buttonRef);
    
    // GOOD: Clear reference when element is removed
    function removeButton() {
        container.removeChild(button);
        // Clear the reference
        buttonRef = null;
    }
    
    return { container, removeButton };
}
```

```javascript
// Example 9: WeakMap for memory-safe references
function weakMapExample() {
    const weakMap = new WeakMap();
    
    function createObject() {
        const obj = { data: new Array(1000).fill(0) };
        weakMap.set(obj, { timestamp: Date.now() });
        return obj;
    }
    
    function processObject(obj) {
        const metadata = weakMap.get(obj);
        if (metadata) {
            console.log('Processing object created at:', metadata.timestamp);
        }
    }
    
    // Objects can be garbage collected even if they're in WeakMap
    const obj1 = createObject();
    const obj2 = createObject();
    
    processObject(obj1);
    processObject(obj2);
    
    // When obj1 and obj2 go out of scope, they can be garbage collected
    // WeakMap entries will be automatically removed
}

// Example 10: WeakSet for memory-safe collections
function weakSetExample() {
    const weakSet = new WeakSet();
    
    function addToSet(obj) {
        weakSet.add(obj);
    }
    
    function isInSet(obj) {
        return weakSet.has(obj);
    }
    
    // Objects can be garbage collected even if they're in WeakSet
    const obj1 = { id: 1 };
    const obj2 = { id: 2 };
    
    addToSet(obj1);
    addToSet(obj2);
    
    console.log('obj1 in set:', isInSet(obj1)); // true
    console.log('obj2 in set:', isInSet(obj2)); // true
    
    // When obj1 and obj2 go out of scope, they can be garbage collected
    // WeakSet entries will be automatically removed
}

// Example 11: Memory cleanup patterns
function memoryCleanupExample() {
    class ResourceManager {
        constructor() {
            this.resources = new Set();
            this.timers = new Set();
            this.eventListeners = new Map();
        }
        
        addResource(resource) {
            this.resources.add(resource);
        }
        
        addTimer(timer) {
            this.timers.add(timer);
        }
        
        addEventListener(element, event, handler) {
            element.addEventListener(event, handler);
            this.eventListeners.set(element, { event, handler });
        }
        
        cleanup() {
            // Clear all resources
            this.resources.clear();
            
            // Clear all timers
            this.timers.forEach(timer => clearInterval(timer));
            this.timers.clear();
            
            // Remove all event listeners
            this.eventListeners.forEach(({ event, handler }, element) => {
                element.removeEventListener(event, handler);
            });
            this.eventListeners.clear();
        }
    }
    
    const manager = new ResourceManager();
    
    // Add resources
    const resource1 = { data: new Array(1000).fill(0) };
    const resource2 = { data: new Array(1000).fill(0) };
    manager.addResource(resource1);
    manager.addResource(resource2);
    
    // Add timer
    const timer = setInterval(() => console.log('Timer'), 1000);
    manager.addTimer(timer);
    
    // Add event listener
    const button = document.createElement('button');
    manager.addEventListener(button, 'click', () => console.log('Clicked'));
    
    // Cleanup everything
    manager.cleanup();
}

// Example 12: Memory monitoring
function memoryMonitoringExample() {
    function getMemoryUsage() {
        if (performance.memory) {
            return {
                used: performance.memory.usedJSHeapSize,
                total: performance.memory.totalJSHeapSize,
                limit: performance.memory.jsHeapSizeLimit
            };
        }
        return null;
    }
    
    function logMemoryUsage() {
        const memory = getMemoryUsage();
        if (memory) {
            console.log('Memory usage:', {
                used: `${(memory.used / 1024 / 1024).toFixed(2)} MB`,
                total: `${(memory.total / 1024 / 1024).toFixed(2)} MB`,
                limit: `${(memory.limit / 1024 / 1024).toFixed(2)} MB`
            });
        }
    }
    
    // Monitor memory usage
    setInterval(logMemoryUsage, 5000);
    
    // Test memory allocation
    function allocateMemory() {
        const largeArray = new Array(1000000).fill(0);
        console.log('Memory allocated');
        
        // Clear reference after 3 seconds
        setTimeout(() => {
            largeArray.length = 0;
            console.log('Memory cleared');
        }, 3000);
    }
    
    // allocateMemory(); // Uncomment to test
}

memoryMonitoringExample();
```

```javascript
// Example 13: Typed arrays for memory efficiency
function typedArrayExample() {
    // Regular array - each element takes 8 bytes (64-bit)
    const regularArray = new Array(1000000).fill(0);
    console.log('Regular array length:', regularArray.length);
    
    // Typed array - each element takes 1 byte
    const typedArray = new Uint8Array(1000000);
    console.log('Typed array length:', typedArray.length);
    
    // Memory usage comparison
    console.log('Regular array memory:', regularArray.length * 8, 'bytes');
    console.log('Typed array memory:', typedArray.length * 1, 'bytes');
    
    // Performance comparison
    function benchmarkArray(array, name) {
        const start = performance.now();
        
        for (let i = 0; i < array.length; i++) {
            array[i] = i % 256;
        }
        
        const end = performance.now();
        console.log(`${name} time:`, end - start, 'ms');
    }
    
    benchmarkArray(regularArray, 'Regular array');
    benchmarkArray(typedArray, 'Typed array');
}

typedArrayExample();

// Example 14: Object pooling for memory efficiency
function objectPoolExample() {
    class ObjectPool {
        constructor(createFn, resetFn, initialSize = 10) {
            this.createFn = createFn;
            this.resetFn = resetFn;
            this.pool = [];
            
            // Pre-create objects
            for (let i = 0; i < initialSize; i++) {
                this.pool.push(this.createFn());
            }
        }
        
        acquire() {
            if (this.pool.length > 0) {
                return this.pool.pop();
            }
            return this.createFn();
        }
        
        release(obj) {
            this.resetFn(obj);
            this.pool.push(obj);
        }
    }
    
    // Create object pool for particles
    const particlePool = new ObjectPool(
        () => ({ x: 0, y: 0, vx: 0, vy: 0, life: 0 }),
        (particle) => {
            particle.x = 0;
            particle.y = 0;
            particle.vx = 0;
            particle.vy = 0;
            particle.life = 0;
        },
        100
    );
    
    // Use particles
    const particles = [];
    for (let i = 0; i < 50; i++) {
        const particle = particlePool.acquire();
        particle.x = Math.random() * 100;
        particle.y = Math.random() * 100;
        particle.vx = (Math.random() - 0.5) * 2;
        particle.vy = (Math.random() - 0.5) * 2;
        particle.life = 100;
        particles.push(particle);
    }
    
    // Release particles back to pool
    particles.forEach(particle => particlePool.release(particle));
    particles.length = 0;
    
    console.log('Object pool created with', particlePool.pool.length, 'objects');
}

objectPoolExample();

// Example 15: Lazy loading for memory efficiency
function lazyLoadingExample() {
    class LazyLoader {
        constructor() {
            this.cache = new Map();
            this.loading = new Set();
        }
        
        async load(key, loaderFn) {
            if (this.cache.has(key)) {
                return this.cache.get(key);
            }
            
            if (this.loading.has(key)) {
                // Wait for existing load to complete
                return new Promise((resolve) => {
                    const checkLoaded = () => {
                        if (this.cache.has(key)) {
                            resolve(this.cache.get(key));
                        } else {
                            setTimeout(checkLoaded, 10);
                        }
                    };
                    checkLoaded();
                });
            }
            
            this.loading.add(key);
            try {
                const result = await loaderFn();
                this.cache.set(key, result);
                return result;
            } finally {
                this.loading.delete(key);
            }
        }
        
        clear() {
            this.cache.clear();
            this.loading.clear();
        }
    }
    
    const loader = new LazyLoader();
    
    // Simulate loading data
    async function loadData(id) {
        console.log(`Loading data for id: ${id}`);
        await new Promise(resolve => setTimeout(resolve, 1000));
        return { id, data: `Data for ${id}` };
    }
    
    // Load data lazily
    loader.load('user1', () => loadData(1));
    loader.load('user2', () => loadData(2));
    loader.load('user1', () => loadData(1)); // This will use cached result
    
    console.log('Lazy loader created');
}

lazyLoadingExample();
```

```javascript
// Example 16: Memory profiling tools
function memoryProfilingExample() {
    // Check if memory API is available
    if (performance.memory) {
        console.log('Memory API available');
        
        // Get initial memory usage
        const initialMemory = performance.memory;
        console.log('Initial memory:', {
            used: `${(initialMemory.usedJSHeapSize / 1024 / 1024).toFixed(2)} MB`,
            total: `${(initialMemory.totalJSHeapSize / 1024 / 1024).toFixed(2)} MB`,
            limit: `${(initialMemory.jsHeapSizeLimit / 1024 / 1024).toFixed(2)} MB`
        });
        
        // Allocate memory
        const largeArray = new Array(1000000).fill(0);
        
        // Check memory after allocation
        const afterAllocation = performance.memory;
        console.log('After allocation:', {
            used: `${(afterAllocation.usedJSHeapSize / 1024 / 1024).toFixed(2)} MB`,
            total: `${(afterAllocation.totalJSHeapSize / 1024 / 1024).toFixed(2)} MB`
        });
        
        // Clear memory
        largeArray.length = 0;
        
        // Force garbage collection (if available)
        if (window.gc) {
            window.gc();
        }
        
        // Check memory after cleanup
        setTimeout(() => {
            const afterCleanup = performance.memory;
            console.log('After cleanup:', {
                used: `${(afterCleanup.usedJSHeapSize / 1024 / 1024).toFixed(2)} MB`,
                total: `${(afterCleanup.totalJSHeapSize / 1024 / 1024).toFixed(2)} MB`
            });
        }, 1000);
    } else {
        console.log('Memory API not available');
    }
}

memoryProfilingExample();

// Example 17: Memory leak detection
function memoryLeakDetection() {
    class MemoryLeakDetector {
        constructor() {
            this.snapshots = [];
            this.interval = null;
        }
        
        startMonitoring(intervalMs = 5000) {
            this.interval = setInterval(() => {
                this.takeSnapshot();
            }, intervalMs);
        }
        
        stopMonitoring() {
            if (this.interval) {
                clearInterval(this.interval);
                this.interval = null;
            }
        }
        
        takeSnapshot() {
            if (performance.memory) {
                const snapshot = {
                    timestamp: Date.now(),
                    used: performance.memory.usedJSHeapSize,
                    total: performance.memory.totalJSHeapSize
                };
                
                this.snapshots.push(snapshot);
                
                // Keep only last 10 snapshots
                if (this.snapshots.length > 10) {
                    this.snapshots.shift();
                }
                
                this.analyzeTrend();
            }
        }
        
        analyzeTrend() {
            if (this.snapshots.length < 3) return;
            
            const recent = this.snapshots.slice(-3);
            const trend = recent[2].used - recent[0].used;
            const trendPercent = (trend / recent[0].used) * 100;
            
            if (trendPercent > 10) {
                console.warn('Potential memory leak detected:', {
                    trend: `${(trend / 1024 / 1024).toFixed(2)} MB`,
                    trendPercent: `${trendPercent.toFixed(2)}%`
                });
            }
        }
        
        getReport() {
            return {
                snapshots: this.snapshots,
                averageGrowth: this.calculateAverageGrowth(),
                maxUsage: Math.max(...this.snapshots.map(s => s.used)),
                minUsage: Math.min(...this.snapshots.map(s => s.used))
            };
        }
        
        calculateAverageGrowth() {
            if (this.snapshots.length < 2) return 0;
            
            const totalGrowth = this.snapshots[this.snapshots.length - 1].used - this.snapshots[0].used;
            return totalGrowth / (this.snapshots.length - 1);
        }
    }
    
    const detector = new MemoryLeakDetector();
    detector.startMonitoring(2000);
    
    // Test memory allocation
    setTimeout(() => {
        const largeArray = new Array(1000000).fill(0);
        console.log('Memory allocated for testing');
        
        setTimeout(() => {
            largeArray.length = 0;
            console.log('Memory cleared');
            
            setTimeout(() => {
                const report = detector.getReport();
                console.log('Memory report:', report);
                detector.stopMonitoring();
            }, 5000);
        }, 3000);
    }, 1000);
}

// memoryLeakDetection(); // Uncomment to test
```

```javascript
const map = new Map();
const weakMap = new WeakMap();

let obj = { data: 'large' };
map.set(obj, 'value'); // obj cannot be garbage collected
weakMap.set(obj, 'value'); // obj can be garbage collected
```

# **TOPIC 11: COMMON INTERVIEW QUESTIONS**

## **11.1 Fundamental Concepts Questions**

### **Question 1: "What's the difference between `var`, `let`, and `const`?"**

**Answer:**
```javascript
// var - Function scoped, hoisted, can be redeclared
function varExample() {
    console.log(x); // undefined (hoisted)
    var x = 5;
    console.log(x); // 5
    
    var x = 10; // Can be redeclared
    console.log(x); // 10
}

// let - Block scoped, hoisted but in temporal dead zone, cannot be redeclared
function letExample() {
    // console.log(y); // ReferenceError: Cannot access 'y' before initialization
    let y = 5;
    console.log(y); // 5
    
    // let y = 10; // SyntaxError: Identifier 'y' has already been declared
}

// const - Block scoped, hoisted but in temporal dead zone, cannot be redeclared or reassigned
function constExample() {
    // console.log(z); // ReferenceError: Cannot access 'z' before initialization
    const z = 5;
    console.log(z); // 5
    
    // z = 10; // TypeError: Assignment to constant variable
    // const z = 10; // SyntaxError: Identifier 'z' has already been declared
}

// Best practice: Use const by default, let when reassignment is needed, avoid var
```

### **Question 2: "Explain the difference between `==` and `===`"**

**Answer:**
```javascript
// == (loose equality) - performs type coercion
console.log(5 == "5");     // true (string "5" coerced to number 5)
console.log(0 == false);   // true (both coerced to 0)
console.log(null == undefined); // true (special case)
console.log("" == 0);      // true (empty string coerced to 0)

// === (strict equality) - no type coercion
console.log(5 === "5");    // false (different types)
console.log(0 === false);  // false (different types)
console.log(null === undefined); // false (different types)
console.log("" === 0);     // false (different types)

// Best practice: Always use === unless you specifically need type coercion
```

### **Question 3: "What are closures and why are they useful?"**

**Answer:**
```javascript
// Closure - function that has access to variables in its outer scope
function outerFunction(x) {
    // This variable is "closed over" by the inner function
    const outerVariable = x;
    
    return function innerFunction(y) {
        return outerVariable + y; // Can access outerVariable
    };
}

const addFive = outerFunction(5);
console.log(addFive(3)); // 8 (5 + 3)

// Practical uses of closures:

// 1. Module pattern - private variables
const counter = (function() {
    let count = 0; // Private variable
    
    return {
        increment: function() {
            count++;
            return count;
        },
        decrement: function() {
            count--;
            return count;
        },
        getCount: function() {
            return count;
        }
    };
})();

console.log(counter.increment()); // 1
console.log(counter.getCount());  // 1
// count is not accessible from outside

// 2. Event handlers with preserved context
function createButtonHandlers() {
    const buttons = document.querySelectorAll('.button');
    
    buttons.forEach((button, index) => {
        // Each button gets its own closure with its own index
        button.addEventListener('click', function() {
            console.log(`Button ${index} was clicked!`);
        });
    });
}

// 3. Currying and partial application
function multiply(a) {
    return function(b) {
        return a * b;
    };
}

const double = multiply(2);
console.log(double(5)); // 10
```

### **Question 4: "Explain the `this` keyword in JavaScript"**

**Answer:**
```javascript
// 'this' refers to the object that is currently executing the function
// The value of 'this' is determined by how a function is called

// 1. Default binding - global object (or undefined in strict mode)
function sayHello() {
    console.log(this); // Window object (or undefined in strict mode)
}

// 2. Implicit binding - object method
const person = {
    name: 'John',
    greet: function() {
        console.log(`Hello, I'm ${this.name}`); // 'this' refers to person
    }
};

person.greet(); // "Hello, I'm John"

// 3. Explicit binding - call, apply, bind
function introduce(greeting) {
    console.log(`${greeting}, I'm ${this.name}`);
}

const person1 = { name: 'John' };
const person2 = { name: 'Jane' };

introduce.call(person1, 'Hello');    // "Hello, I'm John"
introduce.apply(person2, ['Hi']);    // "Hi, I'm Jane"

const boundIntroduce = introduce.bind(person1);
boundIntroduce('Hey'); // "Hey, I'm John"

// 4. New binding - constructor function
function Person(name) {
    this.name = name;
    this.greet = function() {
        console.log(`Hello, I'm ${this.name}`);
    };
}

const john = new Person('John');
john.greet(); // "Hello, I'm John"

// 5. Arrow functions - lexical 'this'
const obj = {
    name: 'Object',
    regularMethod: function() {
        console.log(this.name); // 'Object'
        
        const innerFunction = () => {
            console.log(this.name); // 'Object' (lexical this)
        };
        innerFunction();
    }
};

obj.regularMethod();
```

## **11.2 Asynchronous JavaScript Questions**

### **Question 5: "What's the difference between callbacks, promises, and async/await?"**

**Answer:**
```javascript
// Callbacks - functions passed as arguments
function fetchData(callback) {
    setTimeout(() => {
        callback(null, { data: 'Hello' });
    }, 1000);
}

fetchData((error, data) => {
    if (error) {
        console.error('Error:', error);
    } else {
        console.log('Data:', data);
    }
});

// Promises - objects representing eventual completion/failure
function fetchDataPromise() {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            resolve({ data: 'Hello' });
        }, 1000);
    });
}

fetchDataPromise()
    .then(data => console.log('Data:', data))
    .catch(error => console.error('Error:', error));

// Async/await - syntactic sugar over promises
async function fetchDataAsync() {
    try {
        const data = await fetchDataPromise();
        console.log('Data:', data);
    } catch (error) {
        console.error('Error:', error);
    }
}

fetchDataAsync();

// Comparison:
// Callbacks: Can lead to callback hell, harder to read
// Promises: Better error handling, chaining, but still can be complex
// Async/await: Most readable, looks synchronous, easier to debug
```

### **Question 6: "Explain the event loop in JavaScript"**

**Answer:**
```javascript
// The event loop is JavaScript's mechanism for handling asynchronous operations
// It has several phases: Call Stack, Microtask Queue, Macrotask Queue

console.log('1. Start');

setTimeout(() => {
    console.log('2. setTimeout (macrotask)');
}, 0);

Promise.resolve().then(() => {
    console.log('3. Promise (microtask)');
});

console.log('4. End');

// Output order:
// 1. Start
// 4. End
// 3. Promise (microtask)
// 2. setTimeout (macrotask)

// Explanation:
// 1. Synchronous code executes first
// 2. Microtasks (promises) execute before macrotasks
// 3. Macrotasks (setTimeout, setInterval) execute last

// Event loop phases:
// 1. Call Stack - executes synchronous code
// 2. Microtask Queue - processes promises and other microtasks
// 3. Macrotask Queue - processes setTimeout, setInterval, and other macrotasks
// 4. I/O Phase - handles I/O operations
```

### **Question 7: "What's the difference between `Promise.all()` and `Promise.allSettled()`?"**

**Answer:**
```javascript
// Promise.all() - fails if any promise rejects
const promise1 = Promise.resolve('First');
const promise2 = Promise.reject('Second failed');
const promise3 = Promise.resolve('Third');

Promise.all([promise1, promise2, promise3])
    .then(results => {
        console.log('All resolved:', results);
    })
    .catch(error => {
        console.error('One failed:', error); // "One failed: Second failed"
    });

// Promise.allSettled() - waits for all promises to settle
Promise.allSettled([promise1, promise2, promise3])
    .then(results => {
        results.forEach((result, index) => {
            if (result.status === 'fulfilled') {
                console.log(`Promise ${index + 1}:`, result.value);
            } else {
                console.log(`Promise ${index + 1} failed:`, result.reason);
            }
        });
    });

// Output:
// Promise 1: First
// Promise 2 failed: Second failed
// Promise 3: Third

// When to use:
// Promise.all() - when you need all promises to succeed
// Promise.allSettled() - when you want to handle all results regardless of success/failure
```

## **11.3 Array and Object Questions**

### **Question 8: "What's the difference between `map()`, `filter()`, and `reduce()`?"**

**Answer:**
```javascript
const numbers = [1, 2, 3, 4, 5];

// map() - transforms each element, returns new array
const doubled = numbers.map(num => num * 2);
console.log(doubled); // [2, 4, 6, 8, 10]

// filter() - selects elements that pass test, returns new array
const evens = numbers.filter(num => num % 2 === 0);
console.log(evens); // [2, 4]

// reduce() - reduces array to single value
const sum = numbers.reduce((acc, num) => acc + num, 0);
console.log(sum); // 15

// Chaining example
const result = numbers
    .filter(num => num % 2 === 0)  // [2, 4]
    .map(num => num * 2)           // [4, 8]
    .reduce((acc, num) => acc + num, 0); // 12

console.log(result); // 12

// When to use:
// map() - when you need to transform each element
// filter() - when you need to select certain elements
// reduce() - when you need to accumulate values or create a single result
```

### **Question 9: "How do you deep clone an object?"**

**Answer:**
```javascript
// Shallow clone (only first level)
const original = { name: 'John', age: 30, address: { city: 'New York' } };
const shallowClone = { ...original };
shallowClone.address.city = 'Boston';
console.log(original.address.city); // 'Boston' (changed!)

// Deep clone methods:

// 1. JSON.parse(JSON.stringify()) - simple but limited
const deepClone1 = JSON.parse(JSON.stringify(original));
deepClone1.address.city = 'Los Angeles';
console.log(original.address.city); // 'New York' (unchanged)

// Limitations of JSON method:
// - Doesn't handle functions, undefined, symbols
// - Doesn't handle Date objects (converts to string)
// - Doesn't handle RegExp objects
// - Doesn't handle circular references

// 2. Custom deep clone function
function deepClone(obj) {
    if (obj === null || typeof obj !== 'object') {
        return obj;
    }
    
    if (obj instanceof Date) {
        return new Date(obj);
    }
    
    if (obj instanceof Array) {
        return obj.map(item => deepClone(item));
    }
    
    if (typeof obj === 'object') {
        const cloned = {};
        for (let key in obj) {
            if (obj.hasOwnProperty(key)) {
                cloned[key] = deepClone(obj[key]);
            }
        }
        return cloned;
    }
}

const deepClone2 = deepClone(original);
deepClone2.address.city = 'Chicago';
console.log(original.address.city); // 'New York' (unchanged)

// 3. Using structuredClone() (modern browsers)
if (typeof structuredClone !== 'undefined') {
    const deepClone3 = structuredClone(original);
    deepClone3.address.city = 'Miami';
    console.log(original.address.city); // 'New York' (unchanged)
}
```

### **Question 10: "What's the difference between `forEach()` and `map()`?"**

**Answer:**
```javascript
const numbers = [1, 2, 3, 4, 5];

// forEach() - executes function for each element, returns undefined
const forEachResult = numbers.forEach(num => {
    console.log(num * 2);
});
console.log(forEachResult); // undefined

// map() - transforms each element, returns new array
const mapResult = numbers.map(num => num * 2);
console.log(mapResult); // [2, 4, 6, 8, 10]

// Key differences:
// 1. Return value
// forEach() - returns undefined
// map() - returns new array

// 2. Purpose
// forEach() - for side effects (logging, DOM manipulation)
// map() - for data transformation

// 3. Chaining
// forEach() - cannot be chained
// map() - can be chained with other array methods

// 4. Performance
// forEach() - slightly faster for simple operations
// map() - creates new array, so uses more memory

// When to use:
// Use forEach() when you need to perform side effects
// Use map() when you need to transform data and create a new array
```

## **11.4 Advanced Concepts Questions**

### **Question 11: "Explain prototypal inheritance in JavaScript"**

**Answer:**
```javascript
// JavaScript uses prototypal inheritance - objects inherit from other objects

// 1. Constructor function approach
function Person(name, age) {
    this.name = name;
    this.age = age;
}

Person.prototype.greet = function() {
    return `Hello, I'm ${this.name}`;
};

const john = new Person('John', 30);
console.log(john.greet()); // "Hello, I'm John"

// 2. ES6 class syntax (syntactic sugar)
class Person {
    constructor(name, age) {
        this.name = name;
        this.age = age;
    }
    
    greet() {
        return `Hello, I'm ${this.name}`;
    }
}

// 3. Object.create() approach
const personPrototype = {
    greet: function() {
        return `Hello, I'm ${this.name}`;
    }
};

const jane = Object.create(personPrototype);
jane.name = 'Jane';
jane.age = 25;
console.log(jane.greet()); // "Hello, I'm Jane"

// 4. Inheritance
class Student extends Person {
    constructor(name, age, grade) {
        super(name, age); // Call parent constructor
        this.grade = grade;
    }
    
    study() {
        return `${this.name} is studying`;
    }
}

const student = new Student('Alice', 20, 'A');
console.log(student.greet()); // "Hello, I'm Alice" (inherited)
console.log(student.study()); // "Alice is studying"

// 5. Prototype chain
console.log(student.__proto__ === Student.prototype); // true
console.log(Student.prototype.__proto__ === Person.prototype); // true
console.log(Person.prototype.__proto__ === Object.prototype); // true
console.log(Object.prototype.__proto__ === null); // true
```

### **Question 12: "What are the different ways to create objects in JavaScript?"**

**Answer:**
```javascript
// 1. Object literal
const obj1 = {
    name: 'John',
    age: 30,
    greet: function() {
        return `Hello, I'm ${this.name}`;
    }
};

// 2. Constructor function
function Person(name, age) {
    this.name = name;
    this.age = age;
    this.greet = function() {
        return `Hello, I'm ${this.name}`;
    };
}

const obj2 = new Person('John', 30);

// 3. Object.create()
const personPrototype = {
    greet: function() {
        return `Hello, I'm ${this.name}`;
    }
};

const obj3 = Object.create(personPrototype);
obj3.name = 'John';
obj3.age = 30;

// 4. ES6 class
class Person {
    constructor(name, age) {
        this.name = name;
        this.age = age;
    }
    
    greet() {
        return `Hello, I'm ${this.name}`;
    }
}

const obj4 = new Person('John', 30);

// 5. Factory function
function createPerson(name, age) {
    return {
        name,
        age,
        greet: function() {
            return `Hello, I'm ${this.name}`;
        }
    };
}

const obj5 = createPerson('John', 30);

// 6. Object.assign()
const obj6 = Object.assign({}, { name: 'John', age: 30 }, {
    greet: function() {
        return `Hello, I'm ${this.name}`;
    }
});

// 7. Spread operator
const obj7 = {
    ...{ name: 'John', age: 30 },
    greet: function() {
        return `Hello, I'm ${this.name}`;
    }
};
```

## **11.5 Practical Coding Questions**

### **Question 13: "Implement a debounce function"**

**Answer:**
```javascript
// Debounce - delays execution until after delay has passed since last call
function debounce(func, delay) {
    let timeoutId;
    
    return function(...args) {
        clearTimeout(timeoutId);
        timeoutId = setTimeout(() => func.apply(this, args), delay);
    };
}

// Usage example
const debouncedSearch = debounce(function(query) {
    console.log('Searching for:', query);
}, 300);

// Only executes after 300ms of no calls
debouncedSearch('a');
debouncedSearch('ab');
debouncedSearch('abc'); // Only this will execute

// Advanced debounce with immediate option
function advancedDebounce(func, delay, immediate = false) {
    let timeoutId;
    
    return function(...args) {
        const callNow = immediate && !timeoutId;
        
        clearTimeout(timeoutId);
        timeoutId = setTimeout(() => {
            timeoutId = null;
            if (!immediate) func.apply(this, args);
        }, delay);
        
        if (callNow) func.apply(this, args);
    };
}

// Throttle - limits execution to once per delay period
function throttle(func, delay) {
    let lastCall = 0;
    
    return function(...args) {
        const now = Date.now();
        if (now - lastCall >= delay) {
            lastCall = now;
            func.apply(this, args);
        }
    };
}
```

### **Question 14: "Implement a simple Promise"**

**Answer:**
```javascript
class SimplePromise {
    constructor(executor) {
        this.state = 'pending';
        this.value = undefined;
        this.reason = undefined;
        this.onFulfilledCallbacks = [];
        this.onRejectedCallbacks = [];
        
        const resolve = (value) => {
            if (this.state === 'pending') {
                this.state = 'fulfilled';
                this.value = value;
                this.onFulfilledCallbacks.forEach(callback => callback(value));
            }
        };
        
        const reject = (reason) => {
            if (this.state === 'pending') {
                this.state = 'rejected';
                this.reason = reason;
                this.onRejectedCallbacks.forEach(callback => callback(reason));
            }
        };
        
        try {
            executor(resolve, reject);
        } catch (error) {
            reject(error);
        }
    }
    
    then(onFulfilled, onRejected) {
        return new SimplePromise((resolve, reject) => {
            if (this.state === 'fulfilled') {
                try {
                    const result = onFulfilled ? onFulfilled(this.value) : this.value;
                    resolve(result);
                } catch (error) {
                    reject(error);
                }
            } else if (this.state === 'rejected') {
                try {
                    const result = onRejected ? onRejected(this.reason) : this.reason;
                    resolve(result);
                } catch (error) {
                    reject(error);
                }
            } else {
                this.onFulfilledCallbacks.push((value) => {
                    try {
                        const result = onFulfilled ? onFulfilled(value) : value;
                        resolve(result);
                    } catch (error) {
                        reject(error);
                    }
                });
                
                this.onRejectedCallbacks.push((reason) => {
                    try {
                        const result = onRejected ? onRejected(reason) : reason;
                        resolve(result);
                    } catch (error) {
                        reject(error);
                    }
                });
            }
        });
    }
    
    catch(onRejected) {
        return this.then(null, onRejected);
    }
}

// Usage
const promise = new SimplePromise((resolve, reject) => {
    setTimeout(() => {
        resolve('Success!');
    }, 1000);
});

promise
    .then(result => {
        console.log(result); // "Success!"
        return result.toUpperCase();
    })
    .then(result => {
        console.log(result); // "SUCCESS!"
    })
    .catch(error => {
        console.error(error);
    });
```

### **Question 15: "Implement a memoization function"**

**Answer:**
```javascript
// Basic memoization
function memoize(fn) {
    const cache = new Map();
    
    return function(...args) {
        const key = JSON.stringify(args);
        
        if (cache.has(key)) {
            console.log('Cache hit!');
            return cache.get(key);
        }
        
        console.log('Cache miss!');
        const result = fn.apply(this, args);
        cache.set(key, result);
        return result;
    };
}

// Usage
const expensiveFunction = memoize(function(n) {
    console.log('Computing...');
    let result = 0;
    for (let i = 0; i < n; i++) {
        result += i;
    }
    return result;
});

console.log(expensiveFunction(1000000)); // Computing... (cache miss)
console.log(expensiveFunction(1000000)); // Cache hit!

// Advanced memoization with cache size limit
function advancedMemoize(fn, maxSize = 100) {
    const cache = new Map();
    
    return function(...args) {
        const key = JSON.stringify(args);
        
        if (cache.has(key)) {
            // Move to end (most recently used)
            const value = cache.get(key);
            cache.delete(key);
            cache.set(key, value);
            return value;
        }
        
        const result = fn.apply(this, args);
        
        // Remove oldest entry if cache is full
        if (cache.size >= maxSize) {
            const firstKey = cache.keys().next().value;
            cache.delete(firstKey);
        }
        
        cache.set(key, result);
        return result;
    };
}

// Memoization with WeakMap for object keys
function weakMemoize(fn) {
    const cache = new WeakMap();
    
    return function(obj) {
        if (cache.has(obj)) {
            return cache.get(obj);
        }
        
        const result = fn(obj);
        cache.set(obj, result);
        return result;
    };
}
```

## **Follow-up Questions for Topic 11:**

### **Question 1:** "What's the difference between `null` and `undefined`?"

**Answer:** 
- **`null`**: Intentional absence of value, must be explicitly set
- **`undefined`**: Variable declared but not assigned, function parameter not provided, missing object property

**Example:**
```javascript
let a; // undefined
let b = null; // null
console.log(typeof a); // "undefined"
console.log(typeof b); // "object"
```

### **Question 2:** "What's the difference between `call()`, `apply()`, and `bind()`?"

**Answer:** 
- **`call()`**: Calls function with specific `this` and arguments provided individually
- **`apply()`**: Calls function with specific `this` and arguments provided as array
- **`bind()`**: Returns new function with specific `this` and pre-filled arguments

### **Question 3:** "What's the difference between `forEach()` and `for...of` loop?"

**Answer:** 
- **`forEach()`**: Array method, cannot break/continue, slower for large arrays
- **`for...of`**: Loop statement, can break/continue, faster, works with any iterable

### **Question 4:** "What's the difference between `Object.keys()` and `Object.getOwnPropertyNames()`?"

**Answer:** 
- **`Object.keys()`**: Returns enumerable own property names
- **`Object.getOwnPropertyNames()`**: Returns all own property names (enumerable and non-enumerable)

---

This completes **Topic 11: Common Interview Questions**. The explanations cover the most frequently asked JavaScript interview questions with detailed answers, code examples, and follow-up questions.

Would you like me to continue with **Topic 12: Advanced Topics for Senior Level** next?


```javascript
// var - Function scoped, hoisted, can be redeclared
function varExample() {
    console.log(x); // undefined (hoisted)
    var x = 5;
    console.log(x); // 5
    
    var x = 10; // Can be redeclared
    console.log(x); // 10
}

// let - Block scoped, hoisted but in temporal dead zone, cannot be redeclared
function letExample() {
    // console.log(y); // ReferenceError: Cannot access 'y' before initialization
    let y = 5;
    console.log(y); // 5
    
    // let y = 10; // SyntaxError: Identifier 'y' has already been declared
}

// const - Block scoped, hoisted but in temporal dead zone, cannot be redeclared or reassigned
function constExample() {
    // console.log(z); // ReferenceError: Cannot access 'z' before initialization
    const z = 5;
    console.log(z); // 5
    
    // z = 10; // TypeError: Assignment to constant variable
    // const z = 10; // SyntaxError: Identifier 'z' has already been declared
}

// Best practice: Use const by default, let when reassignment is needed, avoid var
```

```javascript
// == (loose equality) - performs type coercion
console.log(5 == "5");     // true (string "5" coerced to number 5)
console.log(0 == false);   // true (both coerced to 0)
console.log(null == undefined); // true (special case)
console.log("" == 0);      // true (empty string coerced to 0)

// === (strict equality) - no type coercion
console.log(5 === "5");    // false (different types)
console.log(0 === false);  // false (different types)
console.log(null === undefined); // false (different types)
console.log("" === 0);     // false (different types)

// Best practice: Always use === unless you specifically need type coercion
```

```javascript
// Closure - function that has access to variables in its outer scope
function outerFunction(x) {
    // This variable is "closed over" by the inner function
    const outerVariable = x;
    
    return function innerFunction(y) {
        return outerVariable + y; // Can access outerVariable
    };
}

const addFive = outerFunction(5);
console.log(addFive(3)); // 8 (5 + 3)

// Practical uses of closures:

// 1. Module pattern - private variables
const counter = (function() {
    let count = 0; // Private variable
    
    return {
        increment: function() {
            count++;
            return count;
        },
        decrement: function() {
            count--;
            return count;
        },
        getCount: function() {
            return count;
        }
    };
})();

console.log(counter.increment()); // 1
console.log(counter.getCount());  // 1
// count is not accessible from outside

// 2. Event handlers with preserved context
function createButtonHandlers() {
    const buttons = document.querySelectorAll('.button');
    
    buttons.forEach((button, index) => {
        // Each button gets its own closure with its own index
        button.addEventListener('click', function() {
            console.log(`Button ${index} was clicked!`);
        });
    });
}

// 3. Currying and partial application
function multiply(a) {
    return function(b) {
        return a * b;
    };
}

const double = multiply(2);
console.log(double(5)); // 10
```

```javascript
// 'this' refers to the object that is currently executing the function
// The value of 'this' is determined by how a function is called

// 1. Default binding - global object (or undefined in strict mode)
function sayHello() {
    console.log(this); // Window object (or undefined in strict mode)
}

// 2. Implicit binding - object method
const person = {
    name: 'John',
    greet: function() {
        console.log(`Hello, I'm ${this.name}`); // 'this' refers to person
    }
};

person.greet(); // "Hello, I'm John"

// 3. Explicit binding - call, apply, bind
function introduce(greeting) {
    console.log(`${greeting}, I'm ${this.name}`);
}

const person1 = { name: 'John' };
const person2 = { name: 'Jane' };

introduce.call(person1, 'Hello');    // "Hello, I'm John"
introduce.apply(person2, ['Hi']);    // "Hi, I'm Jane"

const boundIntroduce = introduce.bind(person1);
boundIntroduce('Hey'); // "Hey, I'm John"

// 4. New binding - constructor function
function Person(name) {
    this.name = name;
    this.greet = function() {
        console.log(`Hello, I'm ${this.name}`);
    };
}

const john = new Person('John');
john.greet(); // "Hello, I'm John"

// 5. Arrow functions - lexical 'this'
const obj = {
    name: 'Object',
    regularMethod: function() {
        console.log(this.name); // 'Object'
        
        const innerFunction = () => {
            console.log(this.name); // 'Object' (lexical this)
        };
        innerFunction();
    }
};

obj.regularMethod();
```

```javascript
// Callbacks - functions passed as arguments
function fetchData(callback) {
    setTimeout(() => {
        callback(null, { data: 'Hello' });
    }, 1000);
}

fetchData((error, data) => {
    if (error) {
        console.error('Error:', error);
    } else {
        console.log('Data:', data);
    }
});

// Promises - objects representing eventual completion/failure
function fetchDataPromise() {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            resolve({ data: 'Hello' });
        }, 1000);
    });
}

fetchDataPromise()
    .then(data => console.log('Data:', data))
    .catch(error => console.error('Error:', error));

// Async/await - syntactic sugar over promises
async function fetchDataAsync() {
    try {
        const data = await fetchDataPromise();
        console.log('Data:', data);
    } catch (error) {
        console.error('Error:', error);
    }
}

fetchDataAsync();

// Comparison:
// Callbacks: Can lead to callback hell, harder to read
// Promises: Better error handling, chaining, but still can be complex
// Async/await: Most readable, looks synchronous, easier to debug
```

```javascript
// The event loop is JavaScript's mechanism for handling asynchronous operations
// It has several phases: Call Stack, Microtask Queue, Macrotask Queue

console.log('1. Start');

setTimeout(() => {
    console.log('2. setTimeout (macrotask)');
}, 0);

Promise.resolve().then(() => {
    console.log('3. Promise (microtask)');
});

console.log('4. End');

// Output order:
// 1. Start
// 4. End
// 3. Promise (microtask)
// 2. setTimeout (macrotask)

// Explanation:
// 1. Synchronous code executes first
// 2. Microtasks (promises) execute before macrotasks
// 3. Macrotasks (setTimeout, setInterval) execute last

// Event loop phases:
// 1. Call Stack - executes synchronous code
// 2. Microtask Queue - processes promises and other microtasks
// 3. Macrotask Queue - processes setTimeout, setInterval, and other macrotasks
// 4. I/O Phase - handles I/O operations
```

```javascript
// Promise.all() - fails if any promise rejects
const promise1 = Promise.resolve('First');
const promise2 = Promise.reject('Second failed');
const promise3 = Promise.resolve('Third');

Promise.all([promise1, promise2, promise3])
    .then(results => {
        console.log('All resolved:', results);
    })
    .catch(error => {
        console.error('One failed:', error); // "One failed: Second failed"
    });

// Promise.allSettled() - waits for all promises to settle
Promise.allSettled([promise1, promise2, promise3])
    .then(results => {
        results.forEach((result, index) => {
            if (result.status === 'fulfilled') {
                console.log(`Promise ${index + 1}:`, result.value);
            } else {
                console.log(`Promise ${index + 1} failed:`, result.reason);
            }
        });
    });

// Output:
// Promise 1: First
// Promise 2 failed: Second failed
// Promise 3: Third

// When to use:
// Promise.all() - when you need all promises to succeed
// Promise.allSettled() - when you want to handle all results regardless of success/failure
```

```javascript
const numbers = [1, 2, 3, 4, 5];

// map() - transforms each element, returns new array
const doubled = numbers.map(num => num * 2);
console.log(doubled); // [2, 4, 6, 8, 10]

// filter() - selects elements that pass test, returns new array
const evens = numbers.filter(num => num % 2 === 0);
console.log(evens); // [2, 4]

// reduce() - reduces array to single value
const sum = numbers.reduce((acc, num) => acc + num, 0);
console.log(sum); // 15

// Chaining example
const result = numbers
    .filter(num => num % 2 === 0)  // [2, 4]
    .map(num => num * 2)           // [4, 8]
    .reduce((acc, num) => acc + num, 0); // 12

console.log(result); // 12

// When to use:
// map() - when you need to transform each element
// filter() - when you need to select certain elements
// reduce() - when you need to accumulate values or create a single result
```

```javascript
// Shallow clone (only first level)
const original = { name: 'John', age: 30, address: { city: 'New York' } };
const shallowClone = { ...original };
shallowClone.address.city = 'Boston';
console.log(original.address.city); // 'Boston' (changed!)

// Deep clone methods:

// 1. JSON.parse(JSON.stringify()) - simple but limited
const deepClone1 = JSON.parse(JSON.stringify(original));
deepClone1.address.city = 'Los Angeles';
console.log(original.address.city); // 'New York' (unchanged)

// Limitations of JSON method:
// - Doesn't handle functions, undefined, symbols
// - Doesn't handle Date objects (converts to string)
// - Doesn't handle RegExp objects
// - Doesn't handle circular references

// 2. Custom deep clone function
function deepClone(obj) {
    if (obj === null || typeof obj !== 'object') {
        return obj;
    }
    
    if (obj instanceof Date) {
        return new Date(obj);
    }
    
    if (obj instanceof Array) {
        return obj.map(item => deepClone(item));
    }
    
    if (typeof obj === 'object') {
        const cloned = {};
        for (let key in obj) {
            if (obj.hasOwnProperty(key)) {
                cloned[key] = deepClone(obj[key]);
            }
        }
        return cloned;
    }
}

const deepClone2 = deepClone(original);
deepClone2.address.city = 'Chicago';
console.log(original.address.city); // 'New York' (unchanged)

// 3. Using structuredClone() (modern browsers)
if (typeof structuredClone !== 'undefined') {
    const deepClone3 = structuredClone(original);
    deepClone3.address.city = 'Miami';
    console.log(original.address.city); // 'New York' (unchanged)
}
```

```javascript
const numbers = [1, 2, 3, 4, 5];

// forEach() - executes function for each element, returns undefined
const forEachResult = numbers.forEach(num => {
    console.log(num * 2);
});
console.log(forEachResult); // undefined

// map() - transforms each element, returns new array
const mapResult = numbers.map(num => num * 2);
console.log(mapResult); // [2, 4, 6, 8, 10]

// Key differences:
// 1. Return value
// forEach() - returns undefined
// map() - returns new array

// 2. Purpose
// forEach() - for side effects (logging, DOM manipulation)
// map() - for data transformation

// 3. Chaining
// forEach() - cannot be chained
// map() - can be chained with other array methods

// 4. Performance
// forEach() - slightly faster for simple operations
// map() - creates new array, so uses more memory

// When to use:
// Use forEach() when you need to perform side effects
// Use map() when you need to transform data and create a new array
```

```javascript
// JavaScript uses prototypal inheritance - objects inherit from other objects

// 1. Constructor function approach
function Person(name, age) {
    this.name = name;
    this.age = age;
}

Person.prototype.greet = function() {
    return `Hello, I'm ${this.name}`;
};

const john = new Person('John', 30);
console.log(john.greet()); // "Hello, I'm John"

// 2. ES6 class syntax (syntactic sugar)
class Person {
    constructor(name, age) {
        this.name = name;
        this.age = age;
    }
    
    greet() {
        return `Hello, I'm ${this.name}`;
    }
}

// 3. Object.create() approach
const personPrototype = {
    greet: function() {
        return `Hello, I'm ${this.name}`;
    }
};

const jane = Object.create(personPrototype);
jane.name = 'Jane';
jane.age = 25;
console.log(jane.greet()); // "Hello, I'm Jane"

// 4. Inheritance
class Student extends Person {
    constructor(name, age, grade) {
        super(name, age); // Call parent constructor
        this.grade = grade;
    }
    
    study() {
        return `${this.name} is studying`;
    }
}

const student = new Student('Alice', 20, 'A');
console.log(student.greet()); // "Hello, I'm Alice" (inherited)
console.log(student.study()); // "Alice is studying"

// 5. Prototype chain
console.log(student.__proto__ === Student.prototype); // true
console.log(Student.prototype.__proto__ === Person.prototype); // true
console.log(Person.prototype.__proto__ === Object.prototype); // true
console.log(Object.prototype.__proto__ === null); // true
```

```javascript
// 1. Object literal
const obj1 = {
    name: 'John',
    age: 30,
    greet: function() {
        return `Hello, I'm ${this.name}`;
    }
};

// 2. Constructor function
function Person(name, age) {
    this.name = name;
    this.age = age;
    this.greet = function() {
        return `Hello, I'm ${this.name}`;
    };
}

const obj2 = new Person('John', 30);

// 3. Object.create()
const personPrototype = {
    greet: function() {
        return `Hello, I'm ${this.name}`;
    }
};

const obj3 = Object.create(personPrototype);
obj3.name = 'John';
obj3.age = 30;

// 4. ES6 class
class Person {
    constructor(name, age) {
        this.name = name;
        this.age = age;
    }
    
    greet() {
        return `Hello, I'm ${this.name}`;
    }
}

const obj4 = new Person('John', 30);

// 5. Factory function
function createPerson(name, age) {
    return {
        name,
        age,
        greet: function() {
            return `Hello, I'm ${this.name}`;
        }
    };
}

const obj5 = createPerson('John', 30);

// 6. Object.assign()
const obj6 = Object.assign({}, { name: 'John', age: 30 }, {
    greet: function() {
        return `Hello, I'm ${this.name}`;
    }
});

// 7. Spread operator
const obj7 = {
    ...{ name: 'John', age: 30 },
    greet: function() {
        return `Hello, I'm ${this.name}`;
    }
};
```

```javascript
// Debounce - delays execution until after delay has passed since last call
function debounce(func, delay) {
    let timeoutId;
    
    return function(...args) {
        clearTimeout(timeoutId);
        timeoutId = setTimeout(() => func.apply(this, args), delay);
    };
}

// Usage example
const debouncedSearch = debounce(function(query) {
    console.log('Searching for:', query);
}, 300);

// Only executes after 300ms of no calls
debouncedSearch('a');
debouncedSearch('ab');
debouncedSearch('abc'); // Only this will execute

// Advanced debounce with immediate option
function advancedDebounce(func, delay, immediate = false) {
    let timeoutId;
    
    return function(...args) {
        const callNow = immediate && !timeoutId;
        
        clearTimeout(timeoutId);
        timeoutId = setTimeout(() => {
            timeoutId = null;
            if (!immediate) func.apply(this, args);
        }, delay);
        
        if (callNow) func.apply(this, args);
    };
}

// Throttle - limits execution to once per delay period
function throttle(func, delay) {
    let lastCall = 0;
    
    return function(...args) {
        const now = Date.now();
        if (now - lastCall >= delay) {
            lastCall = now;
            func.apply(this, args);
        }
    };
}
```

```javascript
class SimplePromise {
    constructor(executor) {
        this.state = 'pending';
        this.value = undefined;
        this.reason = undefined;
        this.onFulfilledCallbacks = [];
        this.onRejectedCallbacks = [];
        
        const resolve = (value) => {
            if (this.state === 'pending') {
                this.state = 'fulfilled';
                this.value = value;
                this.onFulfilledCallbacks.forEach(callback => callback(value));
            }
        };
        
        const reject = (reason) => {
            if (this.state === 'pending') {
                this.state = 'rejected';
                this.reason = reason;
                this.onRejectedCallbacks.forEach(callback => callback(reason));
            }
        };
        
        try {
            executor(resolve, reject);
        } catch (error) {
            reject(error);
        }
    }
    
    then(onFulfilled, onRejected) {
        return new SimplePromise((resolve, reject) => {
            if (this.state === 'fulfilled') {
                try {
                    const result = onFulfilled ? onFulfilled(this.value) : this.value;
                    resolve(result);
                } catch (error) {
                    reject(error);
                }
            } else if (this.state === 'rejected') {
                try {
                    const result = onRejected ? onRejected(this.reason) : this.reason;
                    resolve(result);
                } catch (error) {
                    reject(error);
                }
            } else {
                this.onFulfilledCallbacks.push((value) => {
                    try {
                        const result = onFulfilled ? onFulfilled(value) : value;
                        resolve(result);
                    } catch (error) {
                        reject(error);
                    }
                });
                
                this.onRejectedCallbacks.push((reason) => {
                    try {
                        const result = onRejected ? onRejected(reason) : reason;
                        resolve(result);
                    } catch (error) {
                        reject(error);
                    }
                });
            }
        });
    }
    
    catch(onRejected) {
        return this.then(null, onRejected);
    }
}

// Usage
const promise = new SimplePromise((resolve, reject) => {
    setTimeout(() => {
        resolve('Success!');
    }, 1000);
});

promise
    .then(result => {
        console.log(result); // "Success!"
        return result.toUpperCase();
    })
    .then(result => {
        console.log(result); // "SUCCESS!"
    })
    .catch(error => {
        console.error(error);
    });
```

```javascript
// Basic memoization
function memoize(fn) {
    const cache = new Map();
    
    return function(...args) {
        const key = JSON.stringify(args);
        
        if (cache.has(key)) {
            console.log('Cache hit!');
            return cache.get(key);
        }
        
        console.log('Cache miss!');
        const result = fn.apply(this, args);
        cache.set(key, result);
        return result;
    };
}

// Usage
const expensiveFunction = memoize(function(n) {
    console.log('Computing...');
    let result = 0;
    for (let i = 0; i < n; i++) {
        result += i;
    }
    return result;
});

console.log(expensiveFunction(1000000)); // Computing... (cache miss)
console.log(expensiveFunction(1000000)); // Cache hit!

// Advanced memoization with cache size limit
function advancedMemoize(fn, maxSize = 100) {
    const cache = new Map();
    
    return function(...args) {
        const key = JSON.stringify(args);
        
        if (cache.has(key)) {
            // Move to end (most recently used)
            const value = cache.get(key);
            cache.delete(key);
            cache.set(key, value);
            return value;
        }
        
        const result = fn.apply(this, args);
        
        // Remove oldest entry if cache is full
        if (cache.size >= maxSize) {
            const firstKey = cache.keys().next().value;
            cache.delete(firstKey);
        }
        
        cache.set(key, result);
        return result;
    };
}

// Memoization with WeakMap for object keys
function weakMemoize(fn) {
    const cache = new WeakMap();
    
    return function(obj) {
        if (cache.has(obj)) {
            return cache.get(obj);
        }
        
        const result = fn(obj);
        cache.set(obj, result);
        return result;
    };
}
```

```javascript
let a; // undefined
let b = null; // null
console.log(typeof a); // "undefined"
console.log(typeof b); // "object"
```

```javascript
// var - Function scoped, hoisted, can be redeclared
function varExample() {
    console.log(x); // undefined (hoisted)
    var x = 5;
    console.log(x); // 5
    
    var x = 10; // Can be redeclared
    console.log(x); // 10
}

// let - Block scoped, hoisted but in temporal dead zone, cannot be redeclared
function letExample() {
    // console.log(y); // ReferenceError: Cannot access 'y' before initialization
    let y = 5;
    console.log(y); // 5
    
    // let y = 10; // SyntaxError: Identifier 'y' has already been declared
}

// const - Block scoped, hoisted but in temporal dead zone, cannot be redeclared or reassigned
function constExample() {
    // console.log(z); // ReferenceError: Cannot access 'z' before initialization
    const z = 5;
    console.log(z); // 5
    
    // z = 10; // TypeError: Assignment to constant variable
    // const z = 10; // SyntaxError: Identifier 'z' has already been declared
}

// Best practice: Use const by default, let when reassignment is needed, avoid var
```

```javascript
// == (loose equality) - performs type coercion
console.log(5 == "5");     // true (string "5" coerced to number 5)
console.log(0 == false);   // true (both coerced to 0)
console.log(null == undefined); // true (special case)
console.log("" == 0);      // true (empty string coerced to 0)

// === (strict equality) - no type coercion
console.log(5 === "5");    // false (different types)
console.log(0 === false);  // false (different types)
console.log(null === undefined); // false (different types)
console.log("" === 0);     // false (different types)

// Best practice: Always use === unless you specifically need type coercion
```

```javascript
// Closure - function that has access to variables in its outer scope
function outerFunction(x) {
    // This variable is "closed over" by the inner function
    const outerVariable = x;
    
    return function innerFunction(y) {
        return outerVariable + y; // Can access outerVariable
    };
}

const addFive = outerFunction(5);
console.log(addFive(3)); // 8 (5 + 3)

// Practical uses of closures:

// 1. Module pattern - private variables
const counter = (function() {
    let count = 0; // Private variable
    
    return {
        increment: function() {
            count++;
            return count;
        },
        decrement: function() {
            count--;
            return count;
        },
        getCount: function() {
            return count;
        }
    };
})();

console.log(counter.increment()); // 1
console.log(counter.getCount());  // 1
// count is not accessible from outside

// 2. Event handlers with preserved context
function createButtonHandlers() {
    const buttons = document.querySelectorAll('.button');
    
    buttons.forEach((button, index) => {
        // Each button gets its own closure with its own index
        button.addEventListener('click', function() {
            console.log(`Button ${index} was clicked!`);
        });
    });
}

// 3. Currying and partial application
function multiply(a) {
    return function(b) {
        return a * b;
    };
}

const double = multiply(2);
console.log(double(5)); // 10
```

```javascript
// 'this' refers to the object that is currently executing the function
// The value of 'this' is determined by how a function is called

// 1. Default binding - global object (or undefined in strict mode)
function sayHello() {
    console.log(this); // Window object (or undefined in strict mode)
}

// 2. Implicit binding - object method
const person = {
    name: 'John',
    greet: function() {
        console.log(`Hello, I'm ${this.name}`); // 'this' refers to person
    }
};

person.greet(); // "Hello, I'm John"

// 3. Explicit binding - call, apply, bind
function introduce(greeting) {
    console.log(`${greeting}, I'm ${this.name}`);
}

const person1 = { name: 'John' };
const person2 = { name: 'Jane' };

introduce.call(person1, 'Hello');    // "Hello, I'm John"
introduce.apply(person2, ['Hi']);    // "Hi, I'm Jane"

const boundIntroduce = introduce.bind(person1);
boundIntroduce('Hey'); // "Hey, I'm John"

// 4. New binding - constructor function
function Person(name) {
    this.name = name;
    this.greet = function() {
        console.log(`Hello, I'm ${this.name}`);
    };
}

const john = new Person('John');
john.greet(); // "Hello, I'm John"

// 5. Arrow functions - lexical 'this'
const obj = {
    name: 'Object',
    regularMethod: function() {
        console.log(this.name); // 'Object'
        
        const innerFunction = () => {
            console.log(this.name); // 'Object' (lexical this)
        };
        innerFunction();
    }
};

obj.regularMethod();
```

```javascript
// Callbacks - functions passed as arguments
function fetchData(callback) {
    setTimeout(() => {
        callback(null, { data: 'Hello' });
    }, 1000);
}

fetchData((error, data) => {
    if (error) {
        console.error('Error:', error);
    } else {
        console.log('Data:', data);
    }
});

// Promises - objects representing eventual completion/failure
function fetchDataPromise() {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            resolve({ data: 'Hello' });
        }, 1000);
    });
}

fetchDataPromise()
    .then(data => console.log('Data:', data))
    .catch(error => console.error('Error:', error));

// Async/await - syntactic sugar over promises
async function fetchDataAsync() {
    try {
        const data = await fetchDataPromise();
        console.log('Data:', data);
    } catch (error) {
        console.error('Error:', error);
    }
}

fetchDataAsync();

// Comparison:
// Callbacks: Can lead to callback hell, harder to read
// Promises: Better error handling, chaining, but still can be complex
// Async/await: Most readable, looks synchronous, easier to debug
```

```javascript
// The event loop is JavaScript's mechanism for handling asynchronous operations
// It has several phases: Call Stack, Microtask Queue, Macrotask Queue

console.log('1. Start');

setTimeout(() => {
    console.log('2. setTimeout (macrotask)');
}, 0);

Promise.resolve().then(() => {
    console.log('3. Promise (microtask)');
});

console.log('4. End');

// Output order:
// 1. Start
// 4. End
// 3. Promise (microtask)
// 2. setTimeout (macrotask)

// Explanation:
// 1. Synchronous code executes first
// 2. Microtasks (promises) execute before macrotasks
// 3. Macrotasks (setTimeout, setInterval) execute last

// Event loop phases:
// 1. Call Stack - executes synchronous code
// 2. Microtask Queue - processes promises and other microtasks
// 3. Macrotask Queue - processes setTimeout, setInterval, and other macrotasks
// 4. I/O Phase - handles I/O operations
```

```javascript
// Promise.all() - fails if any promise rejects
const promise1 = Promise.resolve('First');
const promise2 = Promise.reject('Second failed');
const promise3 = Promise.resolve('Third');

Promise.all([promise1, promise2, promise3])
    .then(results => {
        console.log('All resolved:', results);
    })
    .catch(error => {
        console.error('One failed:', error); // "One failed: Second failed"
    });

// Promise.allSettled() - waits for all promises to settle
Promise.allSettled([promise1, promise2, promise3])
    .then(results => {
        results.forEach((result, index) => {
            if (result.status === 'fulfilled') {
                console.log(`Promise ${index + 1}:`, result.value);
            } else {
                console.log(`Promise ${index + 1} failed:`, result.reason);
            }
        });
    });

// Output:
// Promise 1: First
// Promise 2 failed: Second failed
// Promise 3: Third

// When to use:
// Promise.all() - when you need all promises to succeed
// Promise.allSettled() - when you want to handle all results regardless of success/failure
```

```javascript
const numbers = [1, 2, 3, 4, 5];

// map() - transforms each element, returns new array
const doubled = numbers.map(num => num * 2);
console.log(doubled); // [2, 4, 6, 8, 10]

// filter() - selects elements that pass test, returns new array
const evens = numbers.filter(num => num % 2 === 0);
console.log(evens); // [2, 4]

// reduce() - reduces array to single value
const sum = numbers.reduce((acc, num) => acc + num, 0);
console.log(sum); // 15

// Chaining example
const result = numbers
    .filter(num => num % 2 === 0)  // [2, 4]
    .map(num => num * 2)           // [4, 8]
    .reduce((acc, num) => acc + num, 0); // 12

console.log(result); // 12

// When to use:
// map() - when you need to transform each element
// filter() - when you need to select certain elements
// reduce() - when you need to accumulate values or create a single result
```

```javascript
// Shallow clone (only first level)
const original = { name: 'John', age: 30, address: { city: 'New York' } };
const shallowClone = { ...original };
shallowClone.address.city = 'Boston';
console.log(original.address.city); // 'Boston' (changed!)

// Deep clone methods:

// 1. JSON.parse(JSON.stringify()) - simple but limited
const deepClone1 = JSON.parse(JSON.stringify(original));
deepClone1.address.city = 'Los Angeles';
console.log(original.address.city); // 'New York' (unchanged)

// Limitations of JSON method:
// - Doesn't handle functions, undefined, symbols
// - Doesn't handle Date objects (converts to string)
// - Doesn't handle RegExp objects
// - Doesn't handle circular references

// 2. Custom deep clone function
function deepClone(obj) {
    if (obj === null || typeof obj !== 'object') {
        return obj;
    }
    
    if (obj instanceof Date) {
        return new Date(obj);
    }
    
    if (obj instanceof Array) {
        return obj.map(item => deepClone(item));
    }
    
    if (typeof obj === 'object') {
        const cloned = {};
        for (let key in obj) {
            if (obj.hasOwnProperty(key)) {
                cloned[key] = deepClone(obj[key]);
            }
        }
        return cloned;
    }
}

const deepClone2 = deepClone(original);
deepClone2.address.city = 'Chicago';
console.log(original.address.city); // 'New York' (unchanged)

// 3. Using structuredClone() (modern browsers)
if (typeof structuredClone !== 'undefined') {
    const deepClone3 = structuredClone(original);
    deepClone3.address.city = 'Miami';
    console.log(original.address.city); // 'New York' (unchanged)
}
```

```javascript
const numbers = [1, 2, 3, 4, 5];

// forEach() - executes function for each element, returns undefined
const forEachResult = numbers.forEach(num => {
    console.log(num * 2);
});
console.log(forEachResult); // undefined

// map() - transforms each element, returns new array
const mapResult = numbers.map(num => num * 2);
console.log(mapResult); // [2, 4, 6, 8, 10]

// Key differences:
// 1. Return value
// forEach() - returns undefined
// map() - returns new array

// 2. Purpose
// forEach() - for side effects (logging, DOM manipulation)
// map() - for data transformation

// 3. Chaining
// forEach() - cannot be chained
// map() - can be chained with other array methods

// 4. Performance
// forEach() - slightly faster for simple operations
// map() - creates new array, so uses more memory

// When to use:
// Use forEach() when you need to perform side effects
// Use map() when you need to transform data and create a new array
```

```javascript
// JavaScript uses prototypal inheritance - objects inherit from other objects

// 1. Constructor function approach
function Person(name, age) {
    this.name = name;
    this.age = age;
}

Person.prototype.greet = function() {
    return `Hello, I'm ${this.name}`;
};

const john = new Person('John', 30);
console.log(john.greet()); // "Hello, I'm John"

// 2. ES6 class syntax (syntactic sugar)
class Person {
    constructor(name, age) {
        this.name = name;
        this.age = age;
    }
    
    greet() {
        return `Hello, I'm ${this.name}`;
    }
}

// 3. Object.create() approach
const personPrototype = {
    greet: function() {
        return `Hello, I'm ${this.name}`;
    }
};

const jane = Object.create(personPrototype);
jane.name = 'Jane';
jane.age = 25;
console.log(jane.greet()); // "Hello, I'm Jane"

// 4. Inheritance
class Student extends Person {
    constructor(name, age, grade) {
        super(name, age); // Call parent constructor
        this.grade = grade;
    }
    
    study() {
        return `${this.name} is studying`;
    }
}

const student = new Student('Alice', 20, 'A');
console.log(student.greet()); // "Hello, I'm Alice" (inherited)
console.log(student.study()); // "Alice is studying"

// 5. Prototype chain
console.log(student.__proto__ === Student.prototype); // true
console.log(Student.prototype.__proto__ === Person.prototype); // true
console.log(Person.prototype.__proto__ === Object.prototype); // true
console.log(Object.prototype.__proto__ === null); // true
```

```javascript
// 1. Object literal
const obj1 = {
    name: 'John',
    age: 30,
    greet: function() {
        return `Hello, I'm ${this.name}`;
    }
};

// 2. Constructor function
function Person(name, age) {
    this.name = name;
    this.age = age;
    this.greet = function() {
        return `Hello, I'm ${this.name}`;
    };
}

const obj2 = new Person('John', 30);

// 3. Object.create()
const personPrototype = {
    greet: function() {
        return `Hello, I'm ${this.name}`;
    }
};

const obj3 = Object.create(personPrototype);
obj3.name = 'John';
obj3.age = 30;

// 4. ES6 class
class Person {
    constructor(name, age) {
        this.name = name;
        this.age = age;
    }
    
    greet() {
        return `Hello, I'm ${this.name}`;
    }
}

const obj4 = new Person('John', 30);

// 5. Factory function
function createPerson(name, age) {
    return {
        name,
        age,
        greet: function() {
            return `Hello, I'm ${this.name}`;
        }
    };
}

const obj5 = createPerson('John', 30);

// 6. Object.assign()
const obj6 = Object.assign({}, { name: 'John', age: 30 }, {
    greet: function() {
        return `Hello, I'm ${this.name}`;
    }
});

// 7. Spread operator
const obj7 = {
    ...{ name: 'John', age: 30 },
    greet: function() {
        return `Hello, I'm ${this.name}`;
    }
};
```

```javascript
// Debounce - delays execution until after delay has passed since last call
function debounce(func, delay) {
    let timeoutId;
    
    return function(...args) {
        clearTimeout(timeoutId);
        timeoutId = setTimeout(() => func.apply(this, args), delay);
    };
}

// Usage example
const debouncedSearch = debounce(function(query) {
    console.log('Searching for:', query);
}, 300);

// Only executes after 300ms of no calls
debouncedSearch('a');
debouncedSearch('ab');
debouncedSearch('abc'); // Only this will execute

// Advanced debounce with immediate option
function advancedDebounce(func, delay, immediate = false) {
    let timeoutId;
    
    return function(...args) {
        const callNow = immediate && !timeoutId;
        
        clearTimeout(timeoutId);
        timeoutId = setTimeout(() => {
            timeoutId = null;
            if (!immediate) func.apply(this, args);
        }, delay);
        
        if (callNow) func.apply(this, args);
    };
}

// Throttle - limits execution to once per delay period
function throttle(func, delay) {
    let lastCall = 0;
    
    return function(...args) {
        const now = Date.now();
        if (now - lastCall >= delay) {
            lastCall = now;
            func.apply(this, args);
        }
    };
}
```

```javascript
class SimplePromise {
    constructor(executor) {
        this.state = 'pending';
        this.value = undefined;
        this.reason = undefined;
        this.onFulfilledCallbacks = [];
        this.onRejectedCallbacks = [];
        
        const resolve = (value) => {
            if (this.state === 'pending') {
                this.state = 'fulfilled';
                this.value = value;
                this.onFulfilledCallbacks.forEach(callback => callback(value));
            }
        };
        
        const reject = (reason) => {
            if (this.state === 'pending') {
                this.state = 'rejected';
                this.reason = reason;
                this.onRejectedCallbacks.forEach(callback => callback(reason));
            }
        };
        
        try {
            executor(resolve, reject);
        } catch (error) {
            reject(error);
        }
    }
    
    then(onFulfilled, onRejected) {
        return new SimplePromise((resolve, reject) => {
            if (this.state === 'fulfilled') {
                try {
                    const result = onFulfilled ? onFulfilled(this.value) : this.value;
                    resolve(result);
                } catch (error) {
                    reject(error);
                }
            } else if (this.state === 'rejected') {
                try {
                    const result = onRejected ? onRejected(this.reason) : this.reason;
                    resolve(result);
                } catch (error) {
                    reject(error);
                }
            } else {
                this.onFulfilledCallbacks.push((value) => {
                    try {
                        const result = onFulfilled ? onFulfilled(value) : value;
                        resolve(result);
                    } catch (error) {
                        reject(error);
                    }
                });
                
                this.onRejectedCallbacks.push((reason) => {
                    try {
                        const result = onRejected ? onRejected(reason) : reason;
                        resolve(result);
                    } catch (error) {
                        reject(error);
                    }
                });
            }
        });
    }
    
    catch(onRejected) {
        return this.then(null, onRejected);
    }
}

// Usage
const promise = new SimplePromise((resolve, reject) => {
    setTimeout(() => {
        resolve('Success!');
    }, 1000);
});

promise
    .then(result => {
        console.log(result); // "Success!"
        return result.toUpperCase();
    })
    .then(result => {
        console.log(result); // "SUCCESS!"
    })
    .catch(error => {
        console.error(error);
    });
```

```javascript
// Basic memoization
function memoize(fn) {
    const cache = new Map();
    
    return function(...args) {
        const key = JSON.stringify(args);
        
        if (cache.has(key)) {
            console.log('Cache hit!');
            return cache.get(key);
        }
        
        console.log('Cache miss!');
        const result = fn.apply(this, args);
        cache.set(key, result);
        return result;
    };
}

// Usage
const expensiveFunction = memoize(function(n) {
    console.log('Computing...');
    let result = 0;
    for (let i = 0; i < n; i++) {
        result += i;
    }
    return result;
});

console.log(expensiveFunction(1000000)); // Computing... (cache miss)
console.log(expensiveFunction(1000000)); // Cache hit!

// Advanced memoization with cache size limit
function advancedMemoize(fn, maxSize = 100) {
    const cache = new Map();
    
    return function(...args) {
        const key = JSON.stringify(args);
        
        if (cache.has(key)) {
            // Move to end (most recently used)
            const value = cache.get(key);
            cache.delete(key);
            cache.set(key, value);
            return value;
        }
        
        const result = fn.apply(this, args);
        
        // Remove oldest entry if cache is full
        if (cache.size >= maxSize) {
            const firstKey = cache.keys().next().value;
            cache.delete(firstKey);
        }
        
        cache.set(key, result);
        return result;
    };
}

// Memoization with WeakMap for object keys
function weakMemoize(fn) {
    const cache = new WeakMap();
    
    return function(obj) {
        if (cache.has(obj)) {
            return cache.get(obj);
        }
        
        const result = fn(obj);
        cache.set(obj, result);
        return result;
    };
}
```

```javascript
let a; // undefined
let b = null; // null
console.log(typeof a); // "undefined"
console.log(typeof b); // "object"
```

# **TOPIC 12: ADVANCED TOPICS FOR SENIOR LEVEL**

## **12.1 Design Patterns in JavaScript**

### **Module Pattern**

```javascript
// Example 1: Basic Module Pattern
const Calculator = (function() {
    // Private variables
    let result = 0;
    let history = [];
    
    // Private functions
    function addToHistory(operation, value) {
        history.push({ operation, value, timestamp: Date.now() });
    }
    
    function validateNumber(num) {
        return typeof num === 'number' && !isNaN(num);
    }
    
    // Public API
    return {
        add: function(num) {
            if (validateNumber(num)) {
                result += num;
                addToHistory('add', num);
            }
            return this;
        },
        
        subtract: function(num) {
            if (validateNumber(num)) {
                result -= num;
                addToHistory('subtract', num);
            }
            return this;
        },
        
        multiply: function(num) {
            if (validateNumber(num)) {
                result *= num;
                addToHistory('multiply', num);
            }
            return this;
        },
        
        divide: function(num) {
            if (validateNumber(num) && num !== 0) {
                result /= num;
                addToHistory('divide', num);
            }
            return this;
        },
        
        getResult: function() {
            return result;
        },
        
        getHistory: function() {
            return [...history]; // Return copy to prevent external modification
        },
        
        clear: function() {
            result = 0;
            history = [];
            return this;
        }
    };
})();

// Usage
Calculator.add(5).multiply(2).subtract(3).getResult(); // 7
console.log(Calculator.getHistory());

// Example 2: Revealing Module Pattern
const DataManager = (function() {
    let data = [];
    let listeners = [];
    
    function notifyListeners(event, payload) {
        listeners.forEach(listener => {
            if (listener.event === event) {
                listener.callback(payload);
            }
        });
    }
    
    function addItem(item) {
        data.push({ ...item, id: Date.now() });
        notifyListeners('itemAdded', item);
    }
    
    function removeItem(id) {
        const index = data.findIndex(item => item.id === id);
        if (index !== -1) {
            const removedItem = data.splice(index, 1)[0];
            notifyListeners('itemRemoved', removedItem);
        }
    }
    
    function getItems() {
        return [...data];
    }
    
    function subscribe(event, callback) {
        listeners.push({ event, callback });
        return function unsubscribe() {
            listeners = listeners.filter(listener => listener.callback !== callback);
        };
    }
    
    return {
        addItem,
        removeItem,
        getItems,
        subscribe
    };
})();

// Usage
const unsubscribe = DataManager.subscribe('itemAdded', (item) => {
    console.log('Item added:', item);
});

DataManager.addItem({ name: 'Item 1', value: 100 });
DataManager.addItem({ name: 'Item 2', value: 200 });
```

### **Observer Pattern**

```javascript
// Example 3: Observer Pattern Implementation
class EventEmitter {
    constructor() {
        this.events = {};
    }
    
    on(event, listener) {
        if (!this.events[event]) {
            this.events[event] = [];
        }
        this.events[event].push(listener);
        return this;
    }
    
    off(event, listener) {
        if (!this.events[event]) return this;
        
        if (listener) {
            this.events[event] = this.events[event].filter(l => l !== listener);
        } else {
            this.events[event] = [];
        }
        return this;
    }
    
    emit(event, ...args) {
        if (!this.events[event]) return this;
        
        this.events[event].forEach(listener => {
            try {
                listener.apply(this, args);
            } catch (error) {
                console.error('Error in event listener:', error);
            }
        });
        return this;
    }
    
    once(event, listener) {
        const onceWrapper = (...args) => {
            listener.apply(this, args);
            this.off(event, onceWrapper);
        };
        return this.on(event, onceWrapper);
    }
}

// Usage
const emitter = new EventEmitter();

emitter.on('userLogin', (user) => {
    console.log('User logged in:', user.name);
});

emitter.on('userLogin', (user) => {
    console.log('Sending welcome email to:', user.email);
});

emitter.emit('userLogin', { name: 'John', email: 'john@example.com' });

// Example 4: Subject-Observer Pattern
class Subject {
    constructor() {
        this.observers = [];
    }
    
    subscribe(observer) {
        this.observers.push(observer);
        return () => this.unsubscribe(observer);
    }
    
    unsubscribe(observer) {
        this.observers = this.observers.filter(obs => obs !== observer);
    }
    
    notify(data) {
        this.observers.forEach(observer => observer.update(data));
    }
}

class Observer {
    constructor(name) {
        this.name = name;
    }
    
    update(data) {
        console.log(`${this.name} received:`, data);
    }
}

// Usage
const subject = new Subject();
const observer1 = new Observer('Observer 1');
const observer2 = new Observer('Observer 2');

subject.subscribe(observer1);
subject.subscribe(observer2);

subject.notify('Hello World!');
```

### **Factory Pattern**

```javascript
// Example 5: Simple Factory Pattern
class VehicleFactory {
    static createVehicle(type, options) {
        switch (type) {
            case 'car':
                return new Car(options);
            case 'truck':
                return new Truck(options);
            case 'motorcycle':
                return new Motorcycle(options);
            default:
                throw new Error(`Unknown vehicle type: ${type}`);
        }
    }
}

class Vehicle {
    constructor(options) {
        this.make = options.make;
        this.model = options.model;
        this.year = options.year;
    }
    
    start() {
        console.log(`${this.make} ${this.model} started`);
    }
}

class Car extends Vehicle {
    constructor(options) {
        super(options);
        this.doors = options.doors || 4;
    }
    
    drive() {
        console.log(`Driving ${this.make} ${this.model} with ${this.doors} doors`);
    }
}

class Truck extends Vehicle {
    constructor(options) {
        super(options);
        this.payload = options.payload || 1000;
    }
    
    haul() {
        console.log(`Hauling ${this.payload} lbs with ${this.make} ${this.model}`);
    }
}

class Motorcycle extends Vehicle {
    constructor(options) {
        super(options);
        this.engineSize = options.engineSize || 600;
    }
    
    ride() {
        console.log(`Riding ${this.make} ${this.model} with ${this.engineSize}cc engine`);
    }
}

// Usage
const car = VehicleFactory.createVehicle('car', {
    make: 'Toyota',
    model: 'Camry',
    year: 2023,
    doors: 4
});

const truck = VehicleFactory.createVehicle('truck', {
    make: 'Ford',
    model: 'F-150',
    year: 2023,
    payload: 2000
});

// Example 6: Abstract Factory Pattern
class AbstractFactory {
    createButton() {
        throw new Error('createButton method must be implemented');
    }
    
    createInput() {
        throw new Error('createInput method must be implemented');
    }
}

class MaterialUIFactory extends AbstractFactory {
    createButton(text) {
        return new MaterialUIButton(text);
    }
    
    createInput(placeholder) {
        return new MaterialUIInput(placeholder);
    }
}

class BootstrapFactory extends AbstractFactory {
    createButton(text) {
        return new BootstrapButton(text);
    }
    
    createInput(placeholder) {
        return new BootstrapInput(placeholder);
    }
}

class MaterialUIButton {
    constructor(text) {
        this.text = text;
        this.style = 'material-ui';
    }
    
    render() {
        return `<button class="mui-button">${this.text}</button>`;
    }
}

class BootstrapButton {
    constructor(text) {
        this.text = text;
        this.style = 'bootstrap';
    }
    
    render() {
        return `<button class="btn btn-primary">${this.text}</button>`;
    }
}

// Usage
const materialFactory = new MaterialUIFactory();
const bootstrapFactory = new BootstrapFactory();

const materialButton = materialFactory.createButton('Click me');
const bootstrapButton = bootstrapFactory.createButton('Click me');

console.log(materialButton.render());
console.log(bootstrapButton.render());
```

## **12.2 Advanced Functional Programming**

### **Monads and Functors**

```javascript
// Example 7: Maybe Monad
class Maybe {
    constructor(value) {
        this.value = value;
    }
    
    static of(value) {
        return new Maybe(value);
    }
    
    static none() {
        return new Maybe(null);
    }
    
    map(fn) {
        return this.value === null || this.value === undefined
            ? Maybe.none()
            : Maybe.of(fn(this.value));
    }
    
    flatMap(fn) {
        return this.value === null || this.value === undefined
            ? Maybe.none()
            : fn(this.value);
    }
    
    getOrElse(defaultValue) {
        return this.value === null || this.value === undefined
            ? defaultValue
            : this.value;
    }
    
    isSome() {
        return this.value !== null && this.value !== undefined;
    }
    
    isNone() {
        return this.value === null || this.value === undefined;
    }
}

// Usage
const user = { name: 'John', address: { street: '123 Main St' } };

const street = Maybe.of(user)
    .map(u => u.address)
    .map(addr => addr.street)
    .getOrElse('No street');

console.log(street); // "123 Main St"

const userWithoutAddress = { name: 'Jane' };

const street2 = Maybe.of(userWithoutAddress)
    .map(u => u.address)
    .map(addr => addr.street)
    .getOrElse('No street');

console.log(street2); // "No street"

// Example 8: Either Monad
class Either {
    constructor(value, isLeft = false) {
        this.value = value;
        this.isLeft = isLeft;
    }
    
    static left(value) {
        return new Either(value, true);
    }
    
    static right(value) {
        return new Either(value, false);
    }
    
    map(fn) {
        return this.isLeft
            ? this
            : Either.right(fn(this.value));
    }
    
    flatMap(fn) {
        return this.isLeft
            ? this
            : fn(this.value);
    }
    
    fold(leftFn, rightFn) {
        return this.isLeft
            ? leftFn(this.value)
            : rightFn(this.value);
    }
    
    isLeft() {
        return this.isLeft;
    }
    
    isRight() {
        return !this.isLeft;
    }
}

// Usage
function divide(a, b) {
    return b === 0
        ? Either.left('Division by zero')
        : Either.right(a / b);
}

const result = divide(10, 2)
    .map(x => x * 2)
    .fold(
        error => `Error: ${error}`,
        value => `Result: ${value}`
    );

console.log(result); // "Result: 10"

// Example 9: Functor Laws
class Functor {
    constructor(value) {
        this.value = value;
    }
    
    map(fn) {
        return new Functor(fn(this.value));
    }
    
    // Functor Law 1: Identity
    // f.map(x => x) === f
    static identityLaw(f) {
        return f.map(x => x).value === f.value;
    }
    
    // Functor Law 2: Composition
    // f.map(x => g(h(x))) === f.map(h).map(g)
    static compositionLaw(f, g, h) {
        const left = f.map(x => g(h(x)));
        const right = f.map(h).map(g);
        return left.value === right.value;
    }
}

// Test functor laws
const functor = new Functor(5);
const g = x => x * 2;
const h = x => x + 1;

console.log('Identity law:', Functor.identityLaw(functor)); // true
console.log('Composition law:', Functor.compositionLaw(functor, g, h)); // true
```

### **Advanced Currying and Partial Application**

```javascript
// Example 10: Advanced Currying
function curry(fn) {
    return function curried(...args) {
        if (args.length >= fn.length) {
            return fn.apply(this, args);
        } else {
            return function(...nextArgs) {
                return curried.apply(this, args.concat(nextArgs));
            };
        }
    };
}

// Usage
function add(a, b, c) {
    return a + b + c;
}

const curriedAdd = curry(add);

console.log(curriedAdd(1)(2)(3)); // 6
console.log(curriedAdd(1, 2)(3)); // 6
console.log(curriedAdd(1)(2, 3)); // 6

// Example 11: Partial Application
function partial(fn, ...presetArgs) {
    return function(...laterArgs) {
        return fn(...presetArgs, ...laterArgs);
    };
}

function greet(greeting, name, punctuation) {
    return `${greeting} ${name}${punctuation}`;
}

const sayHello = partial(greet, 'Hello');
const sayHelloToJohn = partial(greet, 'Hello', 'John');

console.log(sayHello('Jane', '!')); // "Hello Jane!"
console.log(sayHelloToJohn('?')); // "Hello John?"

// Example 12: Function Composition
function compose(...fns) {
    return function(value) {
        return fns.reduceRight((acc, fn) => fn(acc), value);
    };
}

function pipe(...fns) {
    return function(value) {
        return fns.reduce((acc, fn) => fn(acc), value);
    };
}

const addOne = x => x + 1;
const multiplyByTwo = x => x * 2;
const square = x => x * x;

const composed = compose(square, multiplyByTwo, addOne);
const piped = pipe(addOne, multiplyByTwo, square);

console.log(composed(5)); // ((5 + 1) * 2)² = 144
console.log(piped(5)); // ((5 + 1) * 2)² = 144

// Example 13: Point-free Programming
const users = [
    { name: 'John', age: 30, active: true },
    { name: 'Jane', age: 25, active: false },
    { name: 'Bob', age: 35, active: true }
];

// Traditional approach
const activeUsers = users.filter(user => user.active);
const activeUserNames = activeUsers.map(user => user.name);
const upperCaseNames = activeUserNames.map(name => name.toUpperCase());

// Point-free approach
const isActive = user => user.active;
const getName = user => user.name;
const toUpperCase = str => str.toUpperCase();

const getActiveUserNames = compose(
    toUpperCase,
    getName,
    isActive
);

const activeNames = users
    .filter(isActive)
    .map(getName)
    .map(toUpperCase);

console.log(activeNames); // ["JOHN", "BOB"]
```

## **12.3 Performance Optimization**

### **Advanced Caching Strategies**

```javascript
// Example 14: LRU Cache Implementation
class LRUCache {
    constructor(capacity) {
        this.capacity = capacity;
        this.cache = new Map();
    }
    
    get(key) {
        if (this.cache.has(key)) {
            // Move to end (most recently used)
            const value = this.cache.get(key);
            this.cache.delete(key);
            this.cache.set(key, value);
            return value;
        }
        return undefined;
    }
    
    set(key, value) {
        if (this.cache.has(key)) {
            // Update existing key
            this.cache.delete(key);
        } else if (this.cache.size >= this.capacity) {
            // Remove least recently used
            const firstKey = this.cache.keys().next().value;
            this.cache.delete(firstKey);
        }
        
        this.cache.set(key, value);
    }
    
    has(key) {
        return this.cache.has(key);
    }
    
    clear() {
        this.cache.clear();
    }
    
    size() {
        return this.cache.size;
    }
}

// Usage
const cache = new LRUCache(3);

cache.set('a', 1);
cache.set('b', 2);
cache.set('c', 3);

console.log(cache.get('a')); // 1
cache.set('d', 4); // Removes 'b' (least recently used)
console.log(cache.get('b')); // undefined

// Example 15: Memoization with Cache Invalidation
class MemoizedFunction {
    constructor(fn, options = {}) {
        this.fn = fn;
        this.cache = new Map();
        this.maxSize = options.maxSize || 100;
        this.ttl = options.ttl || 0; // Time to live in milliseconds
        this.hits = 0;
        this.misses = 0;
    }
    
    call(...args) {
        const key = JSON.stringify(args);
        const now = Date.now();
        
        if (this.cache.has(key)) {
            const { value, timestamp } = this.cache.get(key);
            
            // Check TTL
            if (this.ttl === 0 || now - timestamp < this.ttl) {
                this.hits++;
                return value;
            } else {
                this.cache.delete(key);
            }
        }
        
        this.misses++;
        const result = this.fn.apply(this, args);
        
        // Remove oldest entries if cache is full
        if (this.cache.size >= this.maxSize) {
            const firstKey = this.cache.keys().next().value;
            this.cache.delete(firstKey);
        }
        
        this.cache.set(key, { value: result, timestamp: now });
        return result;
    }
    
    clear() {
        this.cache.clear();
        this.hits = 0;
        this.misses = 0;
    }
    
    getStats() {
        const total = this.hits + this.misses;
        return {
            hits: this.hits,
            misses: this.misses,
            hitRate: total > 0 ? this.hits / total : 0,
            size: this.cache.size
        };
    }
}

// Usage
const expensiveFunction = new MemoizedFunction(
    function(n) {
        console.log('Computing...');
        let result = 0;
        for (let i = 0; i < n; i++) {
            result += i;
        }
        return result;
    },
    { maxSize: 10, ttl: 5000 }
);

console.log(expensiveFunction.call(1000000)); // Computing...
console.log(expensiveFunction.call(1000000)); // Cached
console.log(expensiveFunction.getStats()); // { hits: 1, misses: 1, hitRate: 0.5, size: 1 }
```

### **Web Workers for Performance**

```javascript
// Example 16: Web Worker for Heavy Computation
// main.js
class WorkerManager {
    constructor() {
        this.workers = new Map();
        this.taskId = 0;
        this.pendingTasks = new Map();
    }
    
    createWorker(workerScript) {
        const worker = new Worker(workerScript);
        const id = `worker_${Date.now()}`;
        
        worker.onmessage = (event) => {
            const { taskId, result, error } = event.data;
            const task = this.pendingTasks.get(taskId);
            
            if (task) {
                if (error) {
                    task.reject(new Error(error));
                } else {
                    task.resolve(result);
                }
                this.pendingTasks.delete(taskId);
            }
        };
        
        worker.onerror = (error) => {
            console.error('Worker error:', error);
        };
        
        this.workers.set(id, worker);
        return id;
    }
    
    executeTask(workerId, task, data) {
        return new Promise((resolve, reject) => {
            const taskId = ++this.taskId;
            this.pendingTasks.set(taskId, { resolve, reject });
            
            const worker = this.workers.get(workerId);
            if (worker) {
                worker.postMessage({ taskId, task, data });
            } else {
                reject(new Error('Worker not found'));
            }
        });
    }
    
    terminateWorker(workerId) {
        const worker = this.workers.get(workerId);
        if (worker) {
            worker.terminate();
            this.workers.delete(workerId);
        }
    }
    
    terminateAll() {
        this.workers.forEach(worker => worker.terminate());
        this.workers.clear();
        this.pendingTasks.clear();
    }
}

// Usage
const workerManager = new WorkerManager();
const workerId = workerManager.createWorker('worker.js');

// Execute heavy computation
workerManager.executeTask(workerId, 'fibonacci', { n: 40 })
    .then(result => {
        console.log('Fibonacci result:', result);
    })
    .catch(error => {
        console.error('Task failed:', error);
    });

// worker.js
self.onmessage = function(event) {
    const { taskId, task, data } = event.data;
    
    try {
        let result;
        
        switch (task) {
            case 'fibonacci':
                result = fibonacci(data.n);
                break;
            case 'prime':
                result = findPrimes(data.n);
                break;
            default:
                throw new Error(`Unknown task: ${task}`);
        }
        
        self.postMessage({ taskId, result });
    } catch (error) {
        self.postMessage({ taskId, error: error.message });
    }
};

function fibonacci(n) {
    if (n <= 1) return n;
    return fibonacci(n - 1) + fibonacci(n - 2);
}

function findPrimes(n) {
    const primes = [];
    for (let i = 2; i <= n; i++) {
        if (isPrime(i)) {
            primes.push(i);
        }
    }
    return primes;
}

function isPrime(num) {
    for (let i = 2; i <= Math.sqrt(num); i++) {
        if (num % i === 0) return false;
    }
    return num > 1;
}
```

## **12.4 Advanced Testing Patterns**

### **Mocking and Stubbing**

```javascript
// Example 17: Advanced Mocking System
class MockSystem {
    constructor() {
        this.mocks = new Map();
        this.originalMethods = new Map();
    }
    
    mock(object, method, implementation) {
        const key = `${object.constructor.name}.${method}`;
        
        // Store original method
        if (!this.originalMethods.has(key)) {
            this.originalMethods.set(key, object[method]);
        }
        
        // Store mock implementation
        this.mocks.set(key, implementation);
        
        // Replace method
        object[method] = implementation;
    }
    
    restore(object, method) {
        const key = `${object.constructor.name}.${method}`;
        const original = this.originalMethods.get(key);
        
        if (original) {
            object[method] = original;
            this.originalMethods.delete(key);
            this.mocks.delete(key);
        }
    }
    
    restoreAll() {
        this.originalMethods.forEach((original, key) => {
            const [className, method] = key.split('.');
            // Note: This is simplified - in real implementation,
            // you'd need to track object instances
        });
        this.originalMethods.clear();
        this.mocks.clear();
    }
    
    getMock(object, method) {
        const key = `${object.constructor.name}.${method}`;
        return this.mocks.get(key);
    }
}

// Usage
const mockSystem = new MockSystem();

class UserService {
    async getUser(id) {
        // Simulate API call
        return { id, name: 'John Doe' };
    }
    
    async updateUser(id, data) {
        // Simulate API call
        return { id, ...data };
    }
}

const userService = new UserService();

// Mock the getUser method
mockSystem.mock(userService, 'getUser', async (id) => {
    return { id, name: 'Mocked User' };
});

// Test
userService.getUser(1).then(user => {
    console.log(user); // { id: 1, name: 'Mocked User' }
});

// Restore original method
mockSystem.restore(userService, 'getUser');

// Example 18: Spy Functions
class Spy {
    constructor(fn) {
        this.fn = fn;
        this.calls = [];
        this.returnValues = [];
        this.throwValues = [];
    }
    
    call(...args) {
        this.calls.push({
            args,
            timestamp: Date.now(),
            returnValue: undefined,
            threw: false
        });
        
        try {
            const result = this.fn ? this.fn(...args) : undefined;
            this.calls[this.calls.length - 1].returnValue = result;
            return result;
        } catch (error) {
            this.calls[this.calls.length - 1].threw = true;
            this.calls[this.calls.length - 1].error = error;
            throw error;
        }
    }
    
    getCallCount() {
        return this.calls.length;
    }
    
    getCalls() {
        return [...this.calls];
    }
    
    getLastCall() {
        return this.calls[this.calls.length - 1];
    }
    
    wasCalledWith(...args) {
        return this.calls.some(call => 
            call.args.length === args.length &&
            call.args.every((arg, index) => arg === args[index])
        );
    }
    
    reset() {
        this.calls = [];
        this.returnValues = [];
        this.throwValues = [];
    }
}

// Usage
const originalFn = (a, b) => a + b;
const spy = new Spy(originalFn);

spy.call(1, 2); // 3
spy.call(3, 4); // 7

console.log(spy.getCallCount()); // 2
console.log(spy.wasCalledWith(1, 2)); // true
console.log(spy.getLastCall()); // { args: [3, 4], timestamp: ..., returnValue: 7, threw: false }
```

## **Follow-up Questions for Topic 12:**

### **Question 1:** "What are the benefits of using design patterns in JavaScript?"

**Answer:** 
- **Code reusability**: Patterns provide proven solutions to common problems
- **Maintainability**: Patterns make code easier to understand and modify
- **Scalability**: Patterns help structure code for growth
- **Team collaboration**: Patterns provide common vocabulary and approaches
- **Best practices**: Patterns encapsulate industry best practices

### **Question 2:** "When would you use a monad in JavaScript?"

**Answer:** 
Use monads when you need to:
- Handle null/undefined values safely (Maybe monad)
- Handle errors without try/catch (Either monad)
- Chain operations that might fail
- Avoid callback hell in functional programming
- Create composable error handling

### **Question 3:** "How do you optimize JavaScript performance for large applications?"

**Answer:** 
- **Code splitting**: Load only necessary code
- **Lazy loading**: Load resources on demand
- **Caching**: Use appropriate caching strategies
- **Web Workers**: Move heavy computation off main thread
- **Debouncing/Throttling**: Limit function execution frequency
- **Memory management**: Avoid memory leaks, use object pooling
- **Bundle optimization**: Minimize and compress code

### **Question 4:** "What's the difference between unit testing and integration testing?"

**Answer:** 
- **Unit testing**: Tests individual functions/components in isolation
- **Integration testing**: Tests how multiple components work together
- **Unit tests**: Fast, isolated, easy to debug
- **Integration tests**: Slower, test real interactions, catch integration issues

---

This completes **Topic 12: Advanced Topics for Senior Level**. The explanations cover advanced JavaScript concepts including design patterns, functional programming, performance optimization, and testing strategies that are essential for senior-level JavaScript developers.

## **🎉 COMPLETE JAVASCRIPT INTERVIEW PREPARATION GUIDE**

Congratulations! You now have a comprehensive understanding of all 12 major JavaScript topics that are commonly covered in interviews:

1. ✅ **Core JavaScript Fundamentals** - Variables, data types, functions, closures
2. ✅ **Scope and Hoisting** - Lexical scoping, hoisting behavior, temporal dead zone
3. ✅ **`this` Keyword and Context** - Four binding rules, arrow functions, context
4. ✅ **Prototypes and Inheritance** - Prototype chain, ES6 classes, inheritance patterns
5. ✅ **Asynchronous JavaScript** - Callbacks, promises, async/await, event loop
6. ✅ **ES6+ Features** - Destructuring, template literals, modules, arrow functions
7. ✅ **Array Methods and Functional Programming** - Map, filter, reduce, pure functions
8. ✅ **Error Handling** - Try-catch, promises, custom errors, error patterns
9. ✅ **DOM Manipulation** - Element selection, creation, events, advanced patterns
10. ✅ **Memory Management** - Garbage collection, memory leaks, optimization
11. ✅ **Common Interview Questions** - Frequently asked questions with detailed answers
12. ✅ **Advanced Topics** - Design patterns, functional programming, performance

Each topic includes:
- **Detailed explanations** with multiple examples
- **Code demonstrations** showing practical usage
- **Best practices** and common pitfalls
- **Follow-up questions** with comprehensive answers
- **Real-world applications** and use cases

You're now well-prepared for JavaScript interviews at any level! Remember to practice coding these examples and understand the underlying concepts thoroughly. Good luck with your interviews! 🚀


```javascript
// Example 1: Basic Module Pattern
const Calculator = (function() {
    // Private variables
    let result = 0;
    let history = [];
    
    // Private functions
    function addToHistory(operation, value) {
        history.push({ operation, value, timestamp: Date.now() });
    }
    
    function validateNumber(num) {
        return typeof num === 'number' && !isNaN(num);
    }
    
    // Public API
    return {
        add: function(num) {
            if (validateNumber(num)) {
                result += num;
                addToHistory('add', num);
            }
            return this;
        },
        
        subtract: function(num) {
            if (validateNumber(num)) {
                result -= num;
                addToHistory('subtract', num);
            }
            return this;
        },
        
        multiply: function(num) {
            if (validateNumber(num)) {
                result *= num;
                addToHistory('multiply', num);
            }
            return this;
        },
        
        divide: function(num) {
            if (validateNumber(num) && num !== 0) {
                result /= num;
                addToHistory('divide', num);
            }
            return this;
        },
        
        getResult: function() {
            return result;
        },
        
        getHistory: function() {
            return [...history]; // Return copy to prevent external modification
        },
        
        clear: function() {
            result = 0;
            history = [];
            return this;
        }
    };
})();

// Usage
Calculator.add(5).multiply(2).subtract(3).getResult(); // 7
console.log(Calculator.getHistory());

// Example 2: Revealing Module Pattern
const DataManager = (function() {
    let data = [];
    let listeners = [];
    
    function notifyListeners(event, payload) {
        listeners.forEach(listener => {
            if (listener.event === event) {
                listener.callback(payload);
            }
        });
    }
    
    function addItem(item) {
        data.push({ ...item, id: Date.now() });
        notifyListeners('itemAdded', item);
    }
    
    function removeItem(id) {
        const index = data.findIndex(item => item.id === id);
        if (index !== -1) {
            const removedItem = data.splice(index, 1)[0];
            notifyListeners('itemRemoved', removedItem);
        }
    }
    
    function getItems() {
        return [...data];
    }
    
    function subscribe(event, callback) {
        listeners.push({ event, callback });
        return function unsubscribe() {
            listeners = listeners.filter(listener => listener.callback !== callback);
        };
    }
    
    return {
        addItem,
        removeItem,
        getItems,
        subscribe
    };
})();

// Usage
const unsubscribe = DataManager.subscribe('itemAdded', (item) => {
    console.log('Item added:', item);
});

DataManager.addItem({ name: 'Item 1', value: 100 });
DataManager.addItem({ name: 'Item 2', value: 200 });
```

```javascript
// Example 3: Observer Pattern Implementation
class EventEmitter {
    constructor() {
        this.events = {};
    }
    
    on(event, listener) {
        if (!this.events[event]) {
            this.events[event] = [];
        }
        this.events[event].push(listener);
        return this;
    }
    
    off(event, listener) {
        if (!this.events[event]) return this;
        
        if (listener) {
            this.events[event] = this.events[event].filter(l => l !== listener);
        } else {
            this.events[event] = [];
        }
        return this;
    }
    
    emit(event, ...args) {
        if (!this.events[event]) return this;
        
        this.events[event].forEach(listener => {
            try {
                listener.apply(this, args);
            } catch (error) {
                console.error('Error in event listener:', error);
            }
        });
        return this;
    }
    
    once(event, listener) {
        const onceWrapper = (...args) => {
            listener.apply(this, args);
            this.off(event, onceWrapper);
        };
        return this.on(event, onceWrapper);
    }
}

// Usage
const emitter = new EventEmitter();

emitter.on('userLogin', (user) => {
    console.log('User logged in:', user.name);
});

emitter.on('userLogin', (user) => {
    console.log('Sending welcome email to:', user.email);
});

emitter.emit('userLogin', { name: 'John', email: 'john@example.com' });

// Example 4: Subject-Observer Pattern
class Subject {
    constructor() {
        this.observers = [];
    }
    
    subscribe(observer) {
        this.observers.push(observer);
        return () => this.unsubscribe(observer);
    }
    
    unsubscribe(observer) {
        this.observers = this.observers.filter(obs => obs !== observer);
    }
    
    notify(data) {
        this.observers.forEach(observer => observer.update(data));
    }
}

class Observer {
    constructor(name) {
        this.name = name;
    }
    
    update(data) {
        console.log(`${this.name} received:`, data);
    }
}

// Usage
const subject = new Subject();
const observer1 = new Observer('Observer 1');
const observer2 = new Observer('Observer 2');

subject.subscribe(observer1);
subject.subscribe(observer2);

subject.notify('Hello World!');
```

```javascript
// Example 5: Simple Factory Pattern
class VehicleFactory {
    static createVehicle(type, options) {
        switch (type) {
            case 'car':
                return new Car(options);
            case 'truck':
                return new Truck(options);
            case 'motorcycle':
                return new Motorcycle(options);
            default:
                throw new Error(`Unknown vehicle type: ${type}`);
        }
    }
}

class Vehicle {
    constructor(options) {
        this.make = options.make;
        this.model = options.model;
        this.year = options.year;
    }
    
    start() {
        console.log(`${this.make} ${this.model} started`);
    }
}

class Car extends Vehicle {
    constructor(options) {
        super(options);
        this.doors = options.doors || 4;
    }
    
    drive() {
        console.log(`Driving ${this.make} ${this.model} with ${this.doors} doors`);
    }
}

class Truck extends Vehicle {
    constructor(options) {
        super(options);
        this.payload = options.payload || 1000;
    }
    
    haul() {
        console.log(`Hauling ${this.payload} lbs with ${this.make} ${this.model}`);
    }
}

class Motorcycle extends Vehicle {
    constructor(options) {
        super(options);
        this.engineSize = options.engineSize || 600;
    }
    
    ride() {
        console.log(`Riding ${this.make} ${this.model} with ${this.engineSize}cc engine`);
    }
}

// Usage
const car = VehicleFactory.createVehicle('car', {
    make: 'Toyota',
    model: 'Camry',
    year: 2023,
    doors: 4
});

const truck = VehicleFactory.createVehicle('truck', {
    make: 'Ford',
    model: 'F-150',
    year: 2023,
    payload: 2000
});

// Example 6: Abstract Factory Pattern
class AbstractFactory {
    createButton() {
        throw new Error('createButton method must be implemented');
    }
    
    createInput() {
        throw new Error('createInput method must be implemented');
    }
}

class MaterialUIFactory extends AbstractFactory {
    createButton(text) {
        return new MaterialUIButton(text);
    }
    
    createInput(placeholder) {
        return new MaterialUIInput(placeholder);
    }
}

class BootstrapFactory extends AbstractFactory {
    createButton(text) {
        return new BootstrapButton(text);
    }
    
    createInput(placeholder) {
        return new BootstrapInput(placeholder);
    }
}

class MaterialUIButton {
    constructor(text) {
        this.text = text;
        this.style = 'material-ui';
    }
    
    render() {
        return `<button class="mui-button">${this.text}</button>`;
    }
}

class BootstrapButton {
    constructor(text) {
        this.text = text;
        this.style = 'bootstrap';
    }
    
    render() {
        return `<button class="btn btn-primary">${this.text}</button>`;
    }
}

// Usage
const materialFactory = new MaterialUIFactory();
const bootstrapFactory = new BootstrapFactory();

const materialButton = materialFactory.createButton('Click me');
const bootstrapButton = bootstrapFactory.createButton('Click me');

console.log(materialButton.render());
console.log(bootstrapButton.render());
```

```javascript
// Example 7: Maybe Monad
class Maybe {
    constructor(value) {
        this.value = value;
    }
    
    static of(value) {
        return new Maybe(value);
    }
    
    static none() {
        return new Maybe(null);
    }
    
    map(fn) {
        return this.value === null || this.value === undefined
            ? Maybe.none()
            : Maybe.of(fn(this.value));
    }
    
    flatMap(fn) {
        return this.value === null || this.value === undefined
            ? Maybe.none()
            : fn(this.value);
    }
    
    getOrElse(defaultValue) {
        return this.value === null || this.value === undefined
            ? defaultValue
            : this.value;
    }
    
    isSome() {
        return this.value !== null && this.value !== undefined;
    }
    
    isNone() {
        return this.value === null || this.value === undefined;
    }
}

// Usage
const user = { name: 'John', address: { street: '123 Main St' } };

const street = Maybe.of(user)
    .map(u => u.address)
    .map(addr => addr.street)
    .getOrElse('No street');

console.log(street); // "123 Main St"

const userWithoutAddress = { name: 'Jane' };

const street2 = Maybe.of(userWithoutAddress)
    .map(u => u.address)
    .map(addr => addr.street)
    .getOrElse('No street');

console.log(street2); // "No street"

// Example 8: Either Monad
class Either {
    constructor(value, isLeft = false) {
        this.value = value;
        this.isLeft = isLeft;
    }
    
    static left(value) {
        return new Either(value, true);
    }
    
    static right(value) {
        return new Either(value, false);
    }
    
    map(fn) {
        return this.isLeft
            ? this
            : Either.right(fn(this.value));
    }
    
    flatMap(fn) {
        return this.isLeft
            ? this
            : fn(this.value);
    }
    
    fold(leftFn, rightFn) {
        return this.isLeft
            ? leftFn(this.value)
            : rightFn(this.value);
    }
    
    isLeft() {
        return this.isLeft;
    }
    
    isRight() {
        return !this.isLeft;
    }
}

// Usage
function divide(a, b) {
    return b === 0
        ? Either.left('Division by zero')
        : Either.right(a / b);
}

const result = divide(10, 2)
    .map(x => x * 2)
    .fold(
        error => `Error: ${error}`,
        value => `Result: ${value}`
    );

console.log(result); // "Result: 10"

// Example 9: Functor Laws
class Functor {
    constructor(value) {
        this.value = value;
    }
    
    map(fn) {
        return new Functor(fn(this.value));
    }
    
    // Functor Law 1: Identity
    // f.map(x => x) === f
    static identityLaw(f) {
        return f.map(x => x).value === f.value;
    }
    
    // Functor Law 2: Composition
    // f.map(x => g(h(x))) === f.map(h).map(g)
    static compositionLaw(f, g, h) {
        const left = f.map(x => g(h(x)));
        const right = f.map(h).map(g);
        return left.value === right.value;
    }
}

// Test functor laws
const functor = new Functor(5);
const g = x => x * 2;
const h = x => x + 1;

console.log('Identity law:', Functor.identityLaw(functor)); // true
console.log('Composition law:', Functor.compositionLaw(functor, g, h)); // true
```

```javascript
// Example 10: Advanced Currying
function curry(fn) {
    return function curried(...args) {
        if (args.length >= fn.length) {
            return fn.apply(this, args);
        } else {
            return function(...nextArgs) {
                return curried.apply(this, args.concat(nextArgs));
            };
        }
    };
}

// Usage
function add(a, b, c) {
    return a + b + c;
}

const curriedAdd = curry(add);

console.log(curriedAdd(1)(2)(3)); // 6
console.log(curriedAdd(1, 2)(3)); // 6
console.log(curriedAdd(1)(2, 3)); // 6

// Example 11: Partial Application
function partial(fn, ...presetArgs) {
    return function(...laterArgs) {
        return fn(...presetArgs, ...laterArgs);
    };
}

function greet(greeting, name, punctuation) {
    return `${greeting} ${name}${punctuation}`;
}

const sayHello = partial(greet, 'Hello');
const sayHelloToJohn = partial(greet, 'Hello', 'John');

console.log(sayHello('Jane', '!')); // "Hello Jane!"
console.log(sayHelloToJohn('?')); // "Hello John?"

// Example 12: Function Composition
function compose(...fns) {
    return function(value) {
        return fns.reduceRight((acc, fn) => fn(acc), value);
    };
}

function pipe(...fns) {
    return function(value) {
        return fns.reduce((acc, fn) => fn(acc), value);
    };
}

const addOne = x => x + 1;
const multiplyByTwo = x => x * 2;
const square = x => x * x;

const composed = compose(square, multiplyByTwo, addOne);
const piped = pipe(addOne, multiplyByTwo, square);

console.log(composed(5)); // ((5 + 1) * 2)² = 144
console.log(piped(5)); // ((5 + 1) * 2)² = 144

// Example 13: Point-free Programming
const users = [
    { name: 'John', age: 30, active: true },
    { name: 'Jane', age: 25, active: false },
    { name: 'Bob', age: 35, active: true }
];

// Traditional approach
const activeUsers = users.filter(user => user.active);
const activeUserNames = activeUsers.map(user => user.name);
const upperCaseNames = activeUserNames.map(name => name.toUpperCase());

// Point-free approach
const isActive = user => user.active;
const getName = user => user.name;
const toUpperCase = str => str.toUpperCase();

const getActiveUserNames = compose(
    toUpperCase,
    getName,
    isActive
);

const activeNames = users
    .filter(isActive)
    .map(getName)
    .map(toUpperCase);

console.log(activeNames); // ["JOHN", "BOB"]
```

```javascript
// Example 14: LRU Cache Implementation
class LRUCache {
    constructor(capacity) {
        this.capacity = capacity;
        this.cache = new Map();
    }
    
    get(key) {
        if (this.cache.has(key)) {
            // Move to end (most recently used)
            const value = this.cache.get(key);
            this.cache.delete(key);
            this.cache.set(key, value);
            return value;
        }
        return undefined;
    }
    
    set(key, value) {
        if (this.cache.has(key)) {
            // Update existing key
            this.cache.delete(key);
        } else if (this.cache.size >= this.capacity) {
            // Remove least recently used
            const firstKey = this.cache.keys().next().value;
            this.cache.delete(firstKey);
        }
        
        this.cache.set(key, value);
    }
    
    has(key) {
        return this.cache.has(key);
    }
    
    clear() {
        this.cache.clear();
    }
    
    size() {
        return this.cache.size;
    }
}

// Usage
const cache = new LRUCache(3);

cache.set('a', 1);
cache.set('b', 2);
cache.set('c', 3);

console.log(cache.get('a')); // 1
cache.set('d', 4); // Removes 'b' (least recently used)
console.log(cache.get('b')); // undefined

// Example 15: Memoization with Cache Invalidation
class MemoizedFunction {
    constructor(fn, options = {}) {
        this.fn = fn;
        this.cache = new Map();
        this.maxSize = options.maxSize || 100;
        this.ttl = options.ttl || 0; // Time to live in milliseconds
        this.hits = 0;
        this.misses = 0;
    }
    
    call(...args) {
        const key = JSON.stringify(args);
        const now = Date.now();
        
        if (this.cache.has(key)) {
            const { value, timestamp } = this.cache.get(key);
            
            // Check TTL
            if (this.ttl === 0 || now - timestamp < this.ttl) {
                this.hits++;
                return value;
            } else {
                this.cache.delete(key);
            }
        }
        
        this.misses++;
        const result = this.fn.apply(this, args);
        
        // Remove oldest entries if cache is full
        if (this.cache.size >= this.maxSize) {
            const firstKey = this.cache.keys().next().value;
            this.cache.delete(firstKey);
        }
        
        this.cache.set(key, { value: result, timestamp: now });
        return result;
    }
    
    clear() {
        this.cache.clear();
        this.hits = 0;
        this.misses = 0;
    }
    
    getStats() {
        const total = this.hits + this.misses;
        return {
            hits: this.hits,
            misses: this.misses,
            hitRate: total > 0 ? this.hits / total : 0,
            size: this.cache.size
        };
    }
}

// Usage
const expensiveFunction = new MemoizedFunction(
    function(n) {
        console.log('Computing...');
        let result = 0;
        for (let i = 0; i < n; i++) {
            result += i;
        }
        return result;
    },
    { maxSize: 10, ttl: 5000 }
);

console.log(expensiveFunction.call(1000000)); // Computing...
console.log(expensiveFunction.call(1000000)); // Cached
console.log(expensiveFunction.getStats()); // { hits: 1, misses: 1, hitRate: 0.5, size: 1 }
```

```javascript
// Example 16: Web Worker for Heavy Computation
// main.js
class WorkerManager {
    constructor() {
        this.workers = new Map();
        this.taskId = 0;
        this.pendingTasks = new Map();
    }
    
    createWorker(workerScript) {
        const worker = new Worker(workerScript);
        const id = `worker_${Date.now()}`;
        
        worker.onmessage = (event) => {
            const { taskId, result, error } = event.data;
            const task = this.pendingTasks.get(taskId);
            
            if (task) {
                if (error) {
                    task.reject(new Error(error));
                } else {
                    task.resolve(result);
                }
                this.pendingTasks.delete(taskId);
            }
        };
        
        worker.onerror = (error) => {
            console.error('Worker error:', error);
        };
        
        this.workers.set(id, worker);
        return id;
    }
    
    executeTask(workerId, task, data) {
        return new Promise((resolve, reject) => {
            const taskId = ++this.taskId;
            this.pendingTasks.set(taskId, { resolve, reject });
            
            const worker = this.workers.get(workerId);
            if (worker) {
                worker.postMessage({ taskId, task, data });
            } else {
                reject(new Error('Worker not found'));
            }
        });
    }
    
    terminateWorker(workerId) {
        const worker = this.workers.get(workerId);
        if (worker) {
            worker.terminate();
            this.workers.delete(workerId);
        }
    }
    
    terminateAll() {
        this.workers.forEach(worker => worker.terminate());
        this.workers.clear();
        this.pendingTasks.clear();
    }
}

// Usage
const workerManager = new WorkerManager();
const workerId = workerManager.createWorker('worker.js');

// Execute heavy computation
workerManager.executeTask(workerId, 'fibonacci', { n: 40 })
    .then(result => {
        console.log('Fibonacci result:', result);
    })
    .catch(error => {
        console.error('Task failed:', error);
    });

// worker.js
self.onmessage = function(event) {
    const { taskId, task, data } = event.data;
    
    try {
        let result;
        
        switch (task) {
            case 'fibonacci':
                result = fibonacci(data.n);
                break;
            case 'prime':
                result = findPrimes(data.n);
                break;
            default:
                throw new Error(`Unknown task: ${task}`);
        }
        
        self.postMessage({ taskId, result });
    } catch (error) {
        self.postMessage({ taskId, error: error.message });
    }
};

function fibonacci(n) {
    if (n <= 1) return n;
    return fibonacci(n - 1) + fibonacci(n - 2);
}

function findPrimes(n) {
    const primes = [];
    for (let i = 2; i <= n; i++) {
        if (isPrime(i)) {
            primes.push(i);
        }
    }
    return primes;
}

function isPrime(num) {
    for (let i = 2; i <= Math.sqrt(num); i++) {
        if (num % i === 0) return false;
    }
    return num > 1;
}
```

```javascript
// Example 17: Advanced Mocking System
class MockSystem {
    constructor() {
        this.mocks = new Map();
        this.originalMethods = new Map();
    }
    
    mock(object, method, implementation) {
        const key = `${object.constructor.name}.${method}`;
        
        // Store original method
        if (!this.originalMethods.has(key)) {
            this.originalMethods.set(key, object[method]);
        }
        
        // Store mock implementation
        this.mocks.set(key, implementation);
        
        // Replace method
        object[method] = implementation;
    }
    
    restore(object, method) {
        const key = `${object.constructor.name}.${method}`;
        const original = this.originalMethods.get(key);
        
        if (original) {
            object[method] = original;
            this.originalMethods.delete(key);
            this.mocks.delete(key);
        }
    }
    
    restoreAll() {
        this.originalMethods.forEach((original, key) => {
            const [className, method] = key.split('.');
            // Note: This is simplified - in real implementation,
            // you'd need to track object instances
        });
        this.originalMethods.clear();
        this.mocks.clear();
    }
    
    getMock(object, method) {
        const key = `${object.constructor.name}.${method}`;
        return this.mocks.get(key);
    }
}

// Usage
const mockSystem = new MockSystem();

class UserService {
    async getUser(id) {
        // Simulate API call
        return { id, name: 'John Doe' };
    }
    
    async updateUser(id, data) {
        // Simulate API call
        return { id, ...data };
    }
}

const userService = new UserService();

// Mock the getUser method
mockSystem.mock(userService, 'getUser', async (id) => {
    return { id, name: 'Mocked User' };
});

// Test
userService.getUser(1).then(user => {
    console.log(user); // { id: 1, name: 'Mocked User' }
});

// Restore original method
mockSystem.restore(userService, 'getUser');

// Example 18: Spy Functions
class Spy {
    constructor(fn) {
        this.fn = fn;
        this.calls = [];
        this.returnValues = [];
        this.throwValues = [];
    }
    
    call(...args) {
        this.calls.push({
            args,
            timestamp: Date.now(),
            returnValue: undefined,
            threw: false
        });
        
        try {
            const result = this.fn ? this.fn(...args) : undefined;
            this.calls[this.calls.length - 1].returnValue = result;
            return result;
        } catch (error) {
            this.calls[this.calls.length - 1].threw = true;
            this.calls[this.calls.length - 1].error = error;
            throw error;
        }
    }
    
    getCallCount() {
        return this.calls.length;
    }
    
    getCalls() {
        return [...this.calls];
    }
    
    getLastCall() {
        return this.calls[this.calls.length - 1];
    }
    
    wasCalledWith(...args) {
        return this.calls.some(call => 
            call.args.length === args.length &&
            call.args.every((arg, index) => arg === args[index])
        );
    }
    
    reset() {
        this.calls = [];
        this.returnValues = [];
        this.throwValues = [];
    }
}

// Usage
const originalFn = (a, b) => a + b;
const spy = new Spy(originalFn);

spy.call(1, 2); // 3
spy.call(3, 4); // 7

console.log(spy.getCallCount()); // 2
console.log(spy.wasCalledWith(1, 2)); // true
console.log(spy.getLastCall()); // { args: [3, 4], timestamp: ..., returnValue: 7, threw: false }
```

```javascript
// Example 1: Basic Module Pattern
const Calculator = (function() {
    // Private variables
    let result = 0;
    let history = [];
    
    // Private functions
    function addToHistory(operation, value) {
        history.push({ operation, value, timestamp: Date.now() });
    }
    
    function validateNumber(num) {
        return typeof num === 'number' && !isNaN(num);
    }
    
    // Public API
    return {
        add: function(num) {
            if (validateNumber(num)) {
                result += num;
                addToHistory('add', num);
            }
            return this;
        },
        
        subtract: function(num) {
            if (validateNumber(num)) {
                result -= num;
                addToHistory('subtract', num);
            }
            return this;
        },
        
        multiply: function(num) {
            if (validateNumber(num)) {
                result *= num;
                addToHistory('multiply', num);
            }
            return this;
        },
        
        divide: function(num) {
            if (validateNumber(num) && num !== 0) {
                result /= num;
                addToHistory('divide', num);
            }
            return this;
        },
        
        getResult: function() {
            return result;
        },
        
        getHistory: function() {
            return [...history]; // Return copy to prevent external modification
        },
        
        clear: function() {
            result = 0;
            history = [];
            return this;
        }
    };
})();

// Usage
Calculator.add(5).multiply(2).subtract(3).getResult(); // 7
console.log(Calculator.getHistory());

// Example 2: Revealing Module Pattern
const DataManager = (function() {
    let data = [];
    let listeners = [];
    
    function notifyListeners(event, payload) {
        listeners.forEach(listener => {
            if (listener.event === event) {
                listener.callback(payload);
            }
        });
    }
    
    function addItem(item) {
        data.push({ ...item, id: Date.now() });
        notifyListeners('itemAdded', item);
    }
    
    function removeItem(id) {
        const index = data.findIndex(item => item.id === id);
        if (index !== -1) {
            const removedItem = data.splice(index, 1)[0];
            notifyListeners('itemRemoved', removedItem);
        }
    }
    
    function getItems() {
        return [...data];
    }
    
    function subscribe(event, callback) {
        listeners.push({ event, callback });
        return function unsubscribe() {
            listeners = listeners.filter(listener => listener.callback !== callback);
        };
    }
    
    return {
        addItem,
        removeItem,
        getItems,
        subscribe
    };
})();

// Usage
const unsubscribe = DataManager.subscribe('itemAdded', (item) => {
    console.log('Item added:', item);
});

DataManager.addItem({ name: 'Item 1', value: 100 });
DataManager.addItem({ name: 'Item 2', value: 200 });
```

```javascript
// Example 3: Observer Pattern Implementation
class EventEmitter {
    constructor() {
        this.events = {};
    }
    
    on(event, listener) {
        if (!this.events[event]) {
            this.events[event] = [];
        }
        this.events[event].push(listener);
        return this;
    }
    
    off(event, listener) {
        if (!this.events[event]) return this;
        
        if (listener) {
            this.events[event] = this.events[event].filter(l => l !== listener);
        } else {
            this.events[event] = [];
        }
        return this;
    }
    
    emit(event, ...args) {
        if (!this.events[event]) return this;
        
        this.events[event].forEach(listener => {
            try {
                listener.apply(this, args);
            } catch (error) {
                console.error('Error in event listener:', error);
            }
        });
        return this;
    }
    
    once(event, listener) {
        const onceWrapper = (...args) => {
            listener.apply(this, args);
            this.off(event, onceWrapper);
        };
        return this.on(event, onceWrapper);
    }
}

// Usage
const emitter = new EventEmitter();

emitter.on('userLogin', (user) => {
    console.log('User logged in:', user.name);
});

emitter.on('userLogin', (user) => {
    console.log('Sending welcome email to:', user.email);
});

emitter.emit('userLogin', { name: 'John', email: 'john@example.com' });

// Example 4: Subject-Observer Pattern
class Subject {
    constructor() {
        this.observers = [];
    }
    
    subscribe(observer) {
        this.observers.push(observer);
        return () => this.unsubscribe(observer);
    }
    
    unsubscribe(observer) {
        this.observers = this.observers.filter(obs => obs !== observer);
    }
    
    notify(data) {
        this.observers.forEach(observer => observer.update(data));
    }
}

class Observer {
    constructor(name) {
        this.name = name;
    }
    
    update(data) {
        console.log(`${this.name} received:`, data);
    }
}

// Usage
const subject = new Subject();
const observer1 = new Observer('Observer 1');
const observer2 = new Observer('Observer 2');

subject.subscribe(observer1);
subject.subscribe(observer2);

subject.notify('Hello World!');
```

```javascript
// Example 5: Simple Factory Pattern
class VehicleFactory {
    static createVehicle(type, options) {
        switch (type) {
            case 'car':
                return new Car(options);
            case 'truck':
                return new Truck(options);
            case 'motorcycle':
                return new Motorcycle(options);
            default:
                throw new Error(`Unknown vehicle type: ${type}`);
        }
    }
}

class Vehicle {
    constructor(options) {
        this.make = options.make;
        this.model = options.model;
        this.year = options.year;
    }
    
    start() {
        console.log(`${this.make} ${this.model} started`);
    }
}

class Car extends Vehicle {
    constructor(options) {
        super(options);
        this.doors = options.doors || 4;
    }
    
    drive() {
        console.log(`Driving ${this.make} ${this.model} with ${this.doors} doors`);
    }
}

class Truck extends Vehicle {
    constructor(options) {
        super(options);
        this.payload = options.payload || 1000;
    }
    
    haul() {
        console.log(`Hauling ${this.payload} lbs with ${this.make} ${this.model}`);
    }
}

class Motorcycle extends Vehicle {
    constructor(options) {
        super(options);
        this.engineSize = options.engineSize || 600;
    }
    
    ride() {
        console.log(`Riding ${this.make} ${this.model} with ${this.engineSize}cc engine`);
    }
}

// Usage
const car = VehicleFactory.createVehicle('car', {
    make: 'Toyota',
    model: 'Camry',
    year: 2023,
    doors: 4
});

const truck = VehicleFactory.createVehicle('truck', {
    make: 'Ford',
    model: 'F-150',
    year: 2023,
    payload: 2000
});

// Example 6: Abstract Factory Pattern
class AbstractFactory {
    createButton() {
        throw new Error('createButton method must be implemented');
    }
    
    createInput() {
        throw new Error('createInput method must be implemented');
    }
}

class MaterialUIFactory extends AbstractFactory {
    createButton(text) {
        return new MaterialUIButton(text);
    }
    
    createInput(placeholder) {
        return new MaterialUIInput(placeholder);
    }
}

class BootstrapFactory extends AbstractFactory {
    createButton(text) {
        return new BootstrapButton(text);
    }
    
    createInput(placeholder) {
        return new BootstrapInput(placeholder);
    }
}

class MaterialUIButton {
    constructor(text) {
        this.text = text;
        this.style = 'material-ui';
    }
    
    render() {
        return `<button class="mui-button">${this.text}</button>`;
    }
}

class BootstrapButton {
    constructor(text) {
        this.text = text;
        this.style = 'bootstrap';
    }
    
    render() {
        return `<button class="btn btn-primary">${this.text}</button>`;
    }
}

// Usage
const materialFactory = new MaterialUIFactory();
const bootstrapFactory = new BootstrapFactory();

const materialButton = materialFactory.createButton('Click me');
const bootstrapButton = bootstrapFactory.createButton('Click me');

console.log(materialButton.render());
console.log(bootstrapButton.render());
```

```javascript
// Example 7: Maybe Monad
class Maybe {
    constructor(value) {
        this.value = value;
    }
    
    static of(value) {
        return new Maybe(value);
    }
    
    static none() {
        return new Maybe(null);
    }
    
    map(fn) {
        return this.value === null || this.value === undefined
            ? Maybe.none()
            : Maybe.of(fn(this.value));
    }
    
    flatMap(fn) {
        return this.value === null || this.value === undefined
            ? Maybe.none()
            : fn(this.value);
    }
    
    getOrElse(defaultValue) {
        return this.value === null || this.value === undefined
            ? defaultValue
            : this.value;
    }
    
    isSome() {
        return this.value !== null && this.value !== undefined;
    }
    
    isNone() {
        return this.value === null || this.value === undefined;
    }
}

// Usage
const user = { name: 'John', address: { street: '123 Main St' } };

const street = Maybe.of(user)
    .map(u => u.address)
    .map(addr => addr.street)
    .getOrElse('No street');

console.log(street); // "123 Main St"

const userWithoutAddress = { name: 'Jane' };

const street2 = Maybe.of(userWithoutAddress)
    .map(u => u.address)
    .map(addr => addr.street)
    .getOrElse('No street');

console.log(street2); // "No street"

// Example 8: Either Monad
class Either {
    constructor(value, isLeft = false) {
        this.value = value;
        this.isLeft = isLeft;
    }
    
    static left(value) {
        return new Either(value, true);
    }
    
    static right(value) {
        return new Either(value, false);
    }
    
    map(fn) {
        return this.isLeft
            ? this
            : Either.right(fn(this.value));
    }
    
    flatMap(fn) {
        return this.isLeft
            ? this
            : fn(this.value);
    }
    
    fold(leftFn, rightFn) {
        return this.isLeft
            ? leftFn(this.value)
            : rightFn(this.value);
    }
    
    isLeft() {
        return this.isLeft;
    }
    
    isRight() {
        return !this.isLeft;
    }
}

// Usage
function divide(a, b) {
    return b === 0
        ? Either.left('Division by zero')
        : Either.right(a / b);
}

const result = divide(10, 2)
    .map(x => x * 2)
    .fold(
        error => `Error: ${error}`,
        value => `Result: ${value}`
    );

console.log(result); // "Result: 10"

// Example 9: Functor Laws
class Functor {
    constructor(value) {
        this.value = value;
    }
    
    map(fn) {
        return new Functor(fn(this.value));
    }
    
    // Functor Law 1: Identity
    // f.map(x => x) === f
    static identityLaw(f) {
        return f.map(x => x).value === f.value;
    }
    
    // Functor Law 2: Composition
    // f.map(x => g(h(x))) === f.map(h).map(g)
    static compositionLaw(f, g, h) {
        const left = f.map(x => g(h(x)));
        const right = f.map(h).map(g);
        return left.value === right.value;
    }
}

// Test functor laws
const functor = new Functor(5);
const g = x => x * 2;
const h = x => x + 1;

console.log('Identity law:', Functor.identityLaw(functor)); // true
console.log('Composition law:', Functor.compositionLaw(functor, g, h)); // true
```

```javascript
// Example 10: Advanced Currying
function curry(fn) {
    return function curried(...args) {
        if (args.length >= fn.length) {
            return fn.apply(this, args);
        } else {
            return function(...nextArgs) {
                return curried.apply(this, args.concat(nextArgs));
            };
        }
    };
}

// Usage
function add(a, b, c) {
    return a + b + c;
}

const curriedAdd = curry(add);

console.log(curriedAdd(1)(2)(3)); // 6
console.log(curriedAdd(1, 2)(3)); // 6
console.log(curriedAdd(1)(2, 3)); // 6

// Example 11: Partial Application
function partial(fn, ...presetArgs) {
    return function(...laterArgs) {
        return fn(...presetArgs, ...laterArgs);
    };
}

function greet(greeting, name, punctuation) {
    return `${greeting} ${name}${punctuation}`;
}

const sayHello = partial(greet, 'Hello');
const sayHelloToJohn = partial(greet, 'Hello', 'John');

console.log(sayHello('Jane', '!')); // "Hello Jane!"
console.log(sayHelloToJohn('?')); // "Hello John?"

// Example 12: Function Composition
function compose(...fns) {
    return function(value) {
        return fns.reduceRight((acc, fn) => fn(acc), value);
    };
}

function pipe(...fns) {
    return function(value) {
        return fns.reduce((acc, fn) => fn(acc), value);
    };
}

const addOne = x => x + 1;
const multiplyByTwo = x => x * 2;
const square = x => x * x;

const composed = compose(square, multiplyByTwo, addOne);
const piped = pipe(addOne, multiplyByTwo, square);

console.log(composed(5)); // ((5 + 1) * 2)² = 144
console.log(piped(5)); // ((5 + 1) * 2)² = 144

// Example 13: Point-free Programming
const users = [
    { name: 'John', age: 30, active: true },
    { name: 'Jane', age: 25, active: false },
    { name: 'Bob', age: 35, active: true }
];

// Traditional approach
const activeUsers = users.filter(user => user.active);
const activeUserNames = activeUsers.map(user => user.name);
const upperCaseNames = activeUserNames.map(name => name.toUpperCase());

// Point-free approach
const isActive = user => user.active;
const getName = user => user.name;
const toUpperCase = str => str.toUpperCase();

const getActiveUserNames = compose(
    toUpperCase,
    getName,
    isActive
);

const activeNames = users
    .filter(isActive)
    .map(getName)
    .map(toUpperCase);

console.log(activeNames); // ["JOHN", "BOB"]
```

```javascript
// Example 14: LRU Cache Implementation
class LRUCache {
    constructor(capacity) {
        this.capacity = capacity;
        this.cache = new Map();
    }
    
    get(key) {
        if (this.cache.has(key)) {
            // Move to end (most recently used)
            const value = this.cache.get(key);
            this.cache.delete(key);
            this.cache.set(key, value);
            return value;
        }
        return undefined;
    }
    
    set(key, value) {
        if (this.cache.has(key)) {
            // Update existing key
            this.cache.delete(key);
        } else if (this.cache.size >= this.capacity) {
            // Remove least recently used
            const firstKey = this.cache.keys().next().value;
            this.cache.delete(firstKey);
        }
        
        this.cache.set(key, value);
    }
    
    has(key) {
        return this.cache.has(key);
    }
    
    clear() {
        this.cache.clear();
    }
    
    size() {
        return this.cache.size;
    }
}

// Usage
const cache = new LRUCache(3);

cache.set('a', 1);
cache.set('b', 2);
cache.set('c', 3);

console.log(cache.get('a')); // 1
cache.set('d', 4); // Removes 'b' (least recently used)
console.log(cache.get('b')); // undefined

// Example 15: Memoization with Cache Invalidation
class MemoizedFunction {
    constructor(fn, options = {}) {
        this.fn = fn;
        this.cache = new Map();
        this.maxSize = options.maxSize || 100;
        this.ttl = options.ttl || 0; // Time to live in milliseconds
        this.hits = 0;
        this.misses = 0;
    }
    
    call(...args) {
        const key = JSON.stringify(args);
        const now = Date.now();
        
        if (this.cache.has(key)) {
            const { value, timestamp } = this.cache.get(key);
            
            // Check TTL
            if (this.ttl === 0 || now - timestamp < this.ttl) {
                this.hits++;
                return value;
            } else {
                this.cache.delete(key);
            }
        }
        
        this.misses++;
        const result = this.fn.apply(this, args);
        
        // Remove oldest entries if cache is full
        if (this.cache.size >= this.maxSize) {
            const firstKey = this.cache.keys().next().value;
            this.cache.delete(firstKey);
        }
        
        this.cache.set(key, { value: result, timestamp: now });
        return result;
    }
    
    clear() {
        this.cache.clear();
        this.hits = 0;
        this.misses = 0;
    }
    
    getStats() {
        const total = this.hits + this.misses;
        return {
            hits: this.hits,
            misses: this.misses,
            hitRate: total > 0 ? this.hits / total : 0,
            size: this.cache.size
        };
    }
}

// Usage
const expensiveFunction = new MemoizedFunction(
    function(n) {
        console.log('Computing...');
        let result = 0;
        for (let i = 0; i < n; i++) {
            result += i;
        }
        return result;
    },
    { maxSize: 10, ttl: 5000 }
);

console.log(expensiveFunction.call(1000000)); // Computing...
console.log(expensiveFunction.call(1000000)); // Cached
console.log(expensiveFunction.getStats()); // { hits: 1, misses: 1, hitRate: 0.5, size: 1 }
```

```javascript
// Example 16: Web Worker for Heavy Computation
// main.js
class WorkerManager {
    constructor() {
        this.workers = new Map();
        this.taskId = 0;
        this.pendingTasks = new Map();
    }
    
    createWorker(workerScript) {
        const worker = new Worker(workerScript);
        const id = `worker_${Date.now()}`;
        
        worker.onmessage = (event) => {
            const { taskId, result, error } = event.data;
            const task = this.pendingTasks.get(taskId);
            
            if (task) {
                if (error) {
                    task.reject(new Error(error));
                } else {
                    task.resolve(result);
                }
                this.pendingTasks.delete(taskId);
            }
        };
        
        worker.onerror = (error) => {
            console.error('Worker error:', error);
        };
        
        this.workers.set(id, worker);
        return id;
    }
    
    executeTask(workerId, task, data) {
        return new Promise((resolve, reject) => {
            const taskId = ++this.taskId;
            this.pendingTasks.set(taskId, { resolve, reject });
            
            const worker = this.workers.get(workerId);
            if (worker) {
                worker.postMessage({ taskId, task, data });
            } else {
                reject(new Error('Worker not found'));
            }
        });
    }
    
    terminateWorker(workerId) {
        const worker = this.workers.get(workerId);
        if (worker) {
            worker.terminate();
            this.workers.delete(workerId);
        }
    }
    
    terminateAll() {
        this.workers.forEach(worker => worker.terminate());
        this.workers.clear();
        this.pendingTasks.clear();
    }
}

// Usage
const workerManager = new WorkerManager();
const workerId = workerManager.createWorker('worker.js');

// Execute heavy computation
workerManager.executeTask(workerId, 'fibonacci', { n: 40 })
    .then(result => {
        console.log('Fibonacci result:', result);
    })
    .catch(error => {
        console.error('Task failed:', error);
    });

// worker.js
self.onmessage = function(event) {
    const { taskId, task, data } = event.data;
    
    try {
        let result;
        
        switch (task) {
            case 'fibonacci':
                result = fibonacci(data.n);
                break;
            case 'prime':
                result = findPrimes(data.n);
                break;
            default:
                throw new Error(`Unknown task: ${task}`);
        }
        
        self.postMessage({ taskId, result });
    } catch (error) {
        self.postMessage({ taskId, error: error.message });
    }
};

function fibonacci(n) {
    if (n <= 1) return n;
    return fibonacci(n - 1) + fibonacci(n - 2);
}

function findPrimes(n) {
    const primes = [];
    for (let i = 2; i <= n; i++) {
        if (isPrime(i)) {
            primes.push(i);
        }
    }
    return primes;
}

function isPrime(num) {
    for (let i = 2; i <= Math.sqrt(num); i++) {
        if (num % i === 0) return false;
    }
    return num > 1;
}
```

```javascript
// Example 17: Advanced Mocking System
class MockSystem {
    constructor() {
        this.mocks = new Map();
        this.originalMethods = new Map();
    }
    
    mock(object, method, implementation) {
        const key = `${object.constructor.name}.${method}`;
        
        // Store original method
        if (!this.originalMethods.has(key)) {
            this.originalMethods.set(key, object[method]);
        }
        
        // Store mock implementation
        this.mocks.set(key, implementation);
        
        // Replace method
        object[method] = implementation;
    }
    
    restore(object, method) {
        const key = `${object.constructor.name}.${method}`;
        const original = this.originalMethods.get(key);
        
        if (original) {
            object[method] = original;
            this.originalMethods.delete(key);
            this.mocks.delete(key);
        }
    }
    
    restoreAll() {
        this.originalMethods.forEach((original, key) => {
            const [className, method] = key.split('.');
            // Note: This is simplified - in real implementation,
            // you'd need to track object instances
        });
        this.originalMethods.clear();
        this.mocks.clear();
    }
    
    getMock(object, method) {
        const key = `${object.constructor.name}.${method}`;
        return this.mocks.get(key);
    }
}

// Usage
const mockSystem = new MockSystem();

class UserService {
    async getUser(id) {
        // Simulate API call
        return { id, name: 'John Doe' };
    }
    
    async updateUser(id, data) {
        // Simulate API call
        return { id, ...data };
    }
}

const userService = new UserService();

// Mock the getUser method
mockSystem.mock(userService, 'getUser', async (id) => {
    return { id, name: 'Mocked User' };
});

// Test
userService.getUser(1).then(user => {
    console.log(user); // { id: 1, name: 'Mocked User' }
});

// Restore original method
mockSystem.restore(userService, 'getUser');

// Example 18: Spy Functions
class Spy {
    constructor(fn) {
        this.fn = fn;
        this.calls = [];
        this.returnValues = [];
        this.throwValues = [];
    }
    
    call(...args) {
        this.calls.push({
            args,
            timestamp: Date.now(),
            returnValue: undefined,
            threw: false
        });
        
        try {
            const result = this.fn ? this.fn(...args) : undefined;
            this.calls[this.calls.length - 1].returnValue = result;
            return result;
        } catch (error) {
            this.calls[this.calls.length - 1].threw = true;
            this.calls[this.calls.length - 1].error = error;
            throw error;
        }
    }
    
    getCallCount() {
        return this.calls.length;
    }
    
    getCalls() {
        return [...this.calls];
    }
    
    getLastCall() {
        return this.calls[this.calls.length - 1];
    }
    
    wasCalledWith(...args) {
        return this.calls.some(call => 
            call.args.length === args.length &&
            call.args.every((arg, index) => arg === args[index])
        );
    }
    
    reset() {
        this.calls = [];
        this.returnValues = [];
        this.throwValues = [];
    }
}

// Usage
const originalFn = (a, b) => a + b;
const spy = new Spy(originalFn);

spy.call(1, 2); // 3
spy.call(3, 4); // 7

console.log(spy.getCallCount()); // 2
console.log(spy.wasCalledWith(1, 2)); // true
console.log(spy.getLastCall()); // { args: [3, 4], timestamp: ..., returnValue: 7, threw: false }
```

