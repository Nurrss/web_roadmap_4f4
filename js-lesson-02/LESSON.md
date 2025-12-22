# JS Lesson 2: Functions

**Duration:** 90 minutes
**Difficulty:** Beginner
**Prerequisites:** JS Lesson 1 (Variables + Data Types)

## Learning Objectives

By the end of this lesson, you will be able to:
- [ ] Create and call functions
- [ ] Pass parameters to functions
- [ ] Return values from functions
- [ ] Use arrow functions (modern ES6 syntax)
- [ ] Understand function scope

---

## Theory

### What are Functions?

Functions are reusable blocks of code that perform specific tasks. Instead of writing the same code multiple times, you write it once in a function and call it whenever needed.

Think of functions as recipes: you write the recipe once, then follow it anytime you want to make that dish.

### Function Declaration

**Basic syntax:**
```javascript
function greet() {
    console.log("Hello!");
}

// Call the function
greet(); // Output: Hello!
```

### Functions with Parameters

Parameters let you pass data into functions:

```javascript
function greet(name) {
    console.log(`Hello, ${name}!`);
}

greet("Sarah"); // Output: Hello, Sarah!
greet("John");  // Output: Hello, John!
```

**Multiple parameters:**
```javascript
function introduce(name, age) {
    console.log(`My name is ${name} and I am ${age} years old.`);
}

introduce("Emma", 16); // Output: My name is Emma and I am 16 years old.
```

### Return Values

Functions can return values using the `return` keyword:

```javascript
function add(a, b) {
    return a + b;
}

const result = add(5, 3);
console.log(result); // Output: 8
```

**Important:** Code after `return` doesn't run!
```javascript
function example() {
    return "Done!";
    console.log("This never runs"); // This line is unreachable
}
```

### Arrow Functions (Modern Syntax)

Arrow functions are a shorter way to write functions:

**Traditional function:**
```javascript
function double(num) {
    return num * 2;
}
```

**Arrow function:**
```javascript
const double = (num) => {
    return num * 2;
};
```

**Short arrow function (one line):**
```javascript
const double = (num) => num * 2;
```

**Arrow function with multiple parameters:**
```javascript
const multiply = (a, b) => a * b;
console.log(multiply(4, 5)); // Output: 20
```

**Arrow function with no parameters:**
```javascript
const sayHello = () => console.log("Hello!");
sayHello(); // Output: Hello!
```

### Function Scope

Variables declared inside a function are local to that function:

```javascript
function testScope() {
    const message = "I'm inside the function";
    console.log(message); // Works!
}

testScope();
// console.log(message); // ERROR! message is not defined outside the function
```

---

## Practice

### Exercise 1: Your First Function (10 minutes)

**Step 1:** Create a simple greeting function
```javascript
function sayHello() {
    console.log("Hello, World!");
}

// Call the function 3 times
sayHello();
sayHello();
sayHello();
```

**Checkpoint:** Console shows "Hello, World!" three times.

**Step 2:** Create a function with a parameter
```javascript
function greetPerson(name) {
    console.log(`Hello, ${name}! Welcome to JavaScript!`);
}

greetPerson("Alex");
greetPerson("Maria");
greetPerson("Chen");
```

**Checkpoint:** Console shows personalized greetings for all three names.

### Exercise 2: Functions with Multiple Parameters (15 minutes)

**Step 1:** Create a function that takes two numbers and returns their sum
```javascript
function addNumbers(num1, num2) {
    const sum = num1 + num2;
    return sum;
}

const result1 = addNumbers(10, 5);
const result2 = addNumbers(100, 50);
console.log("Result 1:", result1);
console.log("Result 2:", result2);
```

**Step 2:** Create more math functions
```javascript
function subtract(a, b) {
    return a - b;
}

function multiply(a, b) {
    return a * b;
}

function divide(a, b) {
    return a / b;
}

// Test your functions
console.log("20 - 8 =", subtract(20, 8));
console.log("6 * 7 =", multiply(6, 7));
console.log("50 / 5 =", divide(50, 5));
```

**Checkpoint:** All calculations display correctly in the console.

### Exercise 3: Arrow Functions (15 minutes)

**Step 1:** Convert traditional functions to arrow functions
```javascript
// Traditional
function square(num) {
    return num * num;
}

// Arrow function (long form)
const squareArrow = (num) => {
    return num * num;
};

// Arrow function (short form)
const squareShort = (num) => num * num;

console.log(square(5));
console.log(squareArrow(5));
console.log(squareShort(5));
```

**Step 2:** Practice with different arrow functions
```javascript
const getFullName = (firstName, lastName) => `${firstName} ${lastName}`;
const isAdult = (age) => age >= 18;
const greet = (name) => `Hello, ${name}!`;

console.log(getFullName("John", "Doe"));
console.log(isAdult(16)); // false
console.log(isAdult(20)); // true
console.log(greet("Emma"));
```

**Checkpoint:** All functions work the same way, just written differently.

### Exercise 4: Building a Calculator with Functions (20 minutes)

Create a set of calculator functions:

```javascript
const add = (a, b) => a + b;
const subtract = (a, b) => a - b;
const multiply = (a, b) => a * b;
const divide = (a, b) => a / b;

// Use the functions
const num1 = 50;
const num2 = 10;

console.log(`${num1} + ${num2} = ${add(num1, num2)}`);
console.log(`${num1} - ${num2} = ${subtract(num1, num2)}`);
console.log(`${num1} * ${num2} = ${multiply(num1, num2)}`);
console.log(`${num1} / ${num2} = ${divide(num1, num2)}`);
```

**Checkpoint:** Console shows all four calculations correctly.

### Exercise 5: Real-World Functions (15 minutes)

Create useful functions:

```javascript
// Calculate percentage
const calculatePercentage = (value, total) => (value / total) * 100;

// Convert Celsius to Fahrenheit
const celsiusToFahrenheit = (celsius) => (celsius * 9/5) + 32;

// Calculate area of rectangle
const calculateArea = (width, height) => width * height;

// Get age from birth year
const calculateAge = (birthYear) => 2025 - birthYear;

// Test the functions
console.log("75 out of 100 is:", calculatePercentage(75, 100) + "%");
console.log("25°C in Fahrenheit:", celsiusToFahrenheit(25) + "°F");
console.log("Area of 5x3 rectangle:", calculateArea(5, 3));
console.log("Born in 2009, age is:", calculateAge(2009));
```

**Checkpoint:** All calculations work correctly.

### Mini Project: Greeting Generator (30 minutes)

Create a webpage that generates personalized greetings using functions!

Open `starter/greetings.html` and follow the instructions to build:
- Functions for different greeting styles
- Random greeting selector
- Display greetings on the webpage

**Instructions are in the HTML file comments.**

---

## Review Checklist

Before moving to the next lesson, make sure you can:
- [ ] Write function declarations with the `function` keyword
- [ ] Pass parameters to functions
- [ ] Return values from functions using `return`
- [ ] Write arrow functions using `=>`
- [ ] Understand when to use arrow functions vs traditional functions
- [ ] Complete the greeting generator project

---

## Next Lesson Preview

In **Lesson 3: Conditionals**, you'll learn how to:
- Make decisions in your code with if/else
- Use comparison operators (>, <, ===, !==)
- Combine conditions with logical operators (&&, ||)
- Create age validators and interactive decision-making apps

Great job mastering functions!
