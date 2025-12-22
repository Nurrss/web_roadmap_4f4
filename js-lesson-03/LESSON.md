# JS Lesson 3: Conditionals

**Duration:** 90 minutes
**Difficulty:** Beginner
**Prerequisites:** JS Lessons 1-2 (Variables, Functions)

## Learning Objectives

By the end of this lesson, you will be able to:
- [ ] Use if/else/else if statements to make decisions
- [ ] Use comparison operators (===, !==, >, <, >=, <=)
- [ ] Combine conditions with logical operators (&&, ||, !)
- [ ] Create ternary operators for simple conditions
- [ ] Build interactive apps with conditional logic

---

## Theory

### What are Conditionals?

Conditionals let your code make decisions based on conditions. They control which code runs depending on whether something is true or false.

Think of it like: "IF it's raining, bring an umbrella, ELSE wear sunglasses."

### If Statement

The most basic conditional:

```javascript
const age = 16;

if (age >= 18) {
    console.log("You can vote!");
}
```

### If...Else Statement

Provide an alternative when the condition is false:

```javascript
const age = 16;

if (age >= 18) {
    console.log("You can vote!");
} else {
    console.log("You cannot vote yet.");
}
```

### If...Else If...Else Statement

Check multiple conditions:

```javascript
const score = 85;

if (score >= 90) {
    console.log("Grade: A");
} else if (score >= 80) {
    console.log("Grade: B");
} else if (score >= 70) {
    console.log("Grade: C");
} else {
    console.log("Grade: F");
}
```

### Comparison Operators

Used to compare values:

```javascript
const age = 16;

age === 16  // true  (equal to)
age !== 18  // true  (not equal to)
age > 15    // true  (greater than)
age < 20    // true  (less than)
age >= 16   // true  (greater than or equal)
age <= 18   // true  (less than or equal)
```

**Important:** Use `===` (strict equality), not `==`

```javascript
5 === "5"   // false (different types)
5 == "5"    // true  (converts types - avoid this!)
```

### Logical Operators

Combine multiple conditions:

**AND (&&)** - Both must be true:
```javascript
const age = 16;
const hasLicense = true;

if (age >= 16 && hasLicense) {
    console.log("You can drive!");
}
```

**OR (||)** - At least one must be true:
```javascript
const day = "Saturday";

if (day === "Saturday" || day === "Sunday") {
    console.log("It's the weekend!");
}
```

**NOT (!)** - Inverts the condition:
```javascript
const isRaining = false;

if (!isRaining) {
    console.log("Go outside!");
}
```

### Ternary Operator

Short way to write simple if/else:

```javascript
// Traditional if/else
let message;
if (age >= 18) {
    message = "Adult";
} else {
    message = "Minor";
}

// Ternary operator (shorter)
const message = age >= 18 ? "Adult" : "Minor";
```

**Syntax:** `condition ? valueIfTrue : valueIfFalse`

---

## Practice

### Exercise 1: Basic If Statements (10 minutes)

**Step 1:** Check if a number is positive
```javascript
const num = 10;

if (num > 0) {
    console.log("The number is positive!");
}
```

**Step 2:** Check temperature
```javascript
const temperature = 25;

if (temperature > 30) {
    console.log("It's hot outside!");
}

if (temperature < 15) {
    console.log("It's cold outside!");
}
```

**Checkpoint:** Console shows appropriate messages based on values.

### Exercise 2: If...Else Statements (15 minutes)

**Step 1:** Check voting eligibility
```javascript
const age = 16;

if (age >= 18) {
    console.log("You can vote!");
} else {
    console.log("You cannot vote yet. Wait " + (18 - age) + " more years.");
}
```

**Step 2:** Check password strength
```javascript
const password = "hello";

if (password.length >= 8) {
    console.log("Strong password!");
} else {
    console.log("Weak password. Use at least 8 characters.");
}
```

**Checkpoint:** Messages change based on age and password length.

### Exercise 3: Multiple Conditions with Else If (15 minutes)

**Step 1:** Grade calculator
```javascript
const score = 85;

if (score >= 90) {
    console.log("Grade: A - Excellent!");
} else if (score >= 80) {
    console.log("Grade: B - Good job!");
} else if (score >= 70) {
    console.log("Grade: C - Fair");
} else if (score >= 60) {
    console.log("Grade: D - Needs improvement");
} else {
    console.log("Grade: F - Failed");
}
```

**Step 2:** Movie rating system
```javascript
const age = 15;

if (age >= 18) {
    console.log("You can watch: G, PG, PG-13, R");
} else if (age >= 13) {
    console.log("You can watch: G, PG, PG-13");
} else if (age >= 7) {
    console.log("You can watch: G, PG");
} else {
    console.log("You can watch: G only");
}
```

**Checkpoint:** Different outputs based on score and age.

### Exercise 4: Logical Operators (20 minutes)

**Step 1:** AND operator (&&)
```javascript
const age = 16;
const hasPermission = true;

if (age >= 16 && hasPermission) {
    console.log("You can go to the concert!");
} else {
    console.log("Sorry, you cannot go.");
}
```

**Step 2:** OR operator (||)
```javascript
const day = "Saturday";

if (day === "Saturday" || day === "Sunday") {
    console.log("It's the weekend! Time to relax.");
} else {
    console.log("It's a weekday. Time for school!");
}
```

**Step 3:** NOT operator (!)
```javascript
const isRaining = false;

if (!isRaining) {
    console.log("Perfect weather for a walk!");
} else {
    console.log("Stay inside, it's raining!");
}
```

**Step 4:** Complex conditions
```javascript
const age = 16;
const hasTicket = true;
const hasParent = true;

if ((age >= 18 || hasParent) && hasTicket) {
    console.log("Welcome to the movie!");
} else {
    console.log("Sorry, you cannot enter.");
}
```

**Checkpoint:** All conditions evaluate correctly.

### Exercise 5: Ternary Operators (15 minutes)

**Step 1:** Simple ternary
```javascript
const age = 20;
const status = age >= 18 ? "Adult" : "Minor";
console.log(status);
```

**Step 2:** Use in template literals
```javascript
const score = 85;
const message = `You ${score >= 60 ? "passed" : "failed"} the exam!`;
console.log(message);
```

**Step 3:** Set values conditionally
```javascript
const temperature = 28;
const outfit = temperature > 25 ? "T-shirt" : "Jacket";
console.log(`Wear a ${outfit} today.`);
```

**Checkpoint:** Ternary operators produce correct results.

### Mini Project: Age Checker App (30 minutes)

Create an interactive age validation app!

Open `starter/age-checker.html` and follow the instructions to build:
- Age input validation
- Different messages based on age ranges
- Permission checks for various activities
- Display results on the webpage

**Instructions are in the HTML file comments.**

---

## Review Checklist

Before moving to the next lesson, make sure you can:
- [ ] Write if/else/else if statements
- [ ] Use comparison operators correctly
- [ ] Combine conditions with &&, ||, and !
- [ ] Write ternary operators for simple conditions
- [ ] Understand when code executes based on conditions
- [ ] Complete the age checker project

---

## Next Lesson Preview

In **Lesson 4: Arrays**, you'll learn how to:
- Store multiple values in arrays
- Access and modify array items
- Use array methods (push, pop, shift, unshift)
- Get array length
- Build a simple todo list

Excellent work mastering conditionals!
