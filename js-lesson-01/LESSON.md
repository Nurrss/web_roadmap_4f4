# JS Lesson 1: Variables + Data Types

**Duration:** 90 minutes
**Difficulty:** Beginner
**Prerequisites:** HTML/CSS basics

## Learning Objectives

By the end of this lesson, you will be able to:
- [ ] Declare variables using `let` and `const`
- [ ] Understand and use different data types (strings, numbers, booleans)
- [ ] Use `console.log()` to display output
- [ ] Perform basic operations with operators (+, -, *, /, %)
- [ ] Concatenate strings and use template literals

---

## Theory

### What is JavaScript?

JavaScript is a programming language that makes websites interactive. While HTML creates structure and CSS adds styling, JavaScript adds behavior and functionality.

### Variables: Storing Data

Variables are containers that store data. Think of them as labeled boxes where you can put information.

**Using `let`:**
```javascript
let age = 16;
let name = "Sarah";
age = 17; // Can be changed
```

**Using `const`:**
```javascript
const birthYear = 2009;
const schoolName = "Tech Academy";
// birthYear = 2010; // ERROR! Cannot be changed
```

**Rule:** Use `const` by default. Only use `let` if the value will change.

### Data Types

JavaScript has different types of data:

**1. String** - Text in quotes
```javascript
const firstName = "John";
const lastName = 'Doe';
const greeting = `Hello, World!`; // Template literal
```

**2. Number** - Numbers without quotes
```javascript
const age = 16;
const temperature = -5;
const price = 19.99;
```

**3. Boolean** - True or false
```javascript
const isStudent = true;
const hasLicense = false;
```

### Console.log()

To see output in the browser console:
```javascript
console.log("Hello, World!");
console.log(age);
console.log(isStudent);
```

### Operators

**Arithmetic Operators:**
```javascript
const sum = 10 + 5;        // 15
const difference = 10 - 5;  // 5
const product = 10 * 5;     // 50
const quotient = 10 / 5;    // 2
const remainder = 10 % 3;   // 1
```

**String Concatenation:**
```javascript
const firstName = "John";
const lastName = "Doe";
const fullName = firstName + " " + lastName; // "John Doe"
```

**Template Literals (Better Way):**
```javascript
const age = 16;
const message = `I am ${age} years old`; // "I am 16 years old"
```

---

## Practice

### Exercise 1: Your First Variables (10 minutes)

Open the `starter/experiment.html` file in your browser. Open the browser console (F12 or Right-click > Inspect > Console).

**Step 1:** Declare variables about yourself
```javascript
const myName = "Your Name";
const myAge = 16;
const myCity = "Your City";
const iLikeJavaScript = true;
```

**Step 2:** Display them in the console
```javascript
console.log(myName);
console.log(myAge);
console.log(myCity);
console.log(iLikeJavaScript);
```

**Checkpoint:** You should see all four values printed in the console.

### Exercise 2: Working with Numbers (10 minutes)

**Step 1:** Create number variables
```javascript
const num1 = 25;
const num2 = 8;
```

**Step 2:** Perform calculations
```javascript
const sum = num1 + num2;
const difference = num1 - num2;
const product = num1 * num2;
const quotient = num1 / num2;

console.log("Sum:", sum);
console.log("Difference:", difference);
console.log("Product:", product);
console.log("Quotient:", quotient);
```

**Checkpoint:** Console shows: Sum: 33, Difference: 17, Product: 200, Quotient: 3.125

### Exercise 3: String Manipulation (15 minutes)

**Step 1:** Create string variables
```javascript
const firstName = "Alex";
const lastName = "Johnson";
const hobby = "coding";
```

**Step 2:** Combine strings with concatenation
```javascript
const fullName = firstName + " " + lastName;
console.log(fullName);
```

**Step 3:** Use template literals (modern way)
```javascript
const introduction = `My name is ${firstName} ${lastName} and I love ${hobby}!`;
console.log(introduction);
```

**Checkpoint:** Console shows: "My name is Alex Johnson and I love coding!"

### Exercise 4: Let vs Const (10 minutes)

**Step 1:** Try changing a const variable
```javascript
const pi = 3.14159;
// pi = 3.14; // Uncomment this - it will cause an error!
console.log(pi);
```

**Step 2:** Change a let variable
```javascript
let score = 0;
console.log("Initial score:", score);
score = 10;
console.log("New score:", score);
score = score + 5;
console.log("Updated score:", score);
```

**Checkpoint:** Score changes from 0 to 10 to 15 without errors.

### Exercise 5: Build a Profile (15 minutes)

Create variables for a student profile and display it nicely:

```javascript
const studentName = "Emma Wilson";
const studentAge = 15;
const studentGrade = 10;
const studentSchool = "Lincoln High";
const favoriteSubject = "Mathematics";
const gpa = 3.8;

const profile = `
========== STUDENT PROFILE ==========
Name: ${studentName}
Age: ${studentAge}
Grade: ${studentGrade}
School: ${studentSchool}
Favorite Subject: ${favoriteSubject}
GPA: ${gpa}
=====================================
`;

console.log(profile);
```

**Checkpoint:** Console displays a nicely formatted student profile.

### Mini Project: Simple Calculator (30 minutes)

Now let's apply everything in a real webpage! Open `starter/calculator.html` and follow the instructions.

You'll create a calculator that:
- Takes two numbers
- Shows results of all operations (+, -, *, /, %)
- Displays results on the webpage

**Instructions are in the HTML file comments.**

---

## Review Checklist

Before moving to the next lesson, make sure you can:
- [ ] Explain the difference between `let` and `const`
- [ ] Create variables with strings, numbers, and booleans
- [ ] Use `console.log()` to debug and display values
- [ ] Perform arithmetic operations
- [ ] Concatenate strings with `+` and template literals
- [ ] Complete the mini calculator project

---

## Next Lesson Preview

In **Lesson 2: Functions**, you'll learn how to:
- Create reusable blocks of code
- Pass data to functions with parameters
- Return values from functions
- Use arrow functions (modern syntax)

Great job completing your first JavaScript lesson!
