# JS Lesson 5: Loops

**Duration:** 90 minutes
**Difficulty:** Beginner
**Prerequisites:** JS Lessons 1-4 (Variables, Functions, Conditionals, Arrays)

## Learning Objectives

By the end of this lesson, you will be able to:
- [ ] Use for loops to repeat code
- [ ] Use while loops for conditional repetition
- [ ] Loop through arrays efficiently
- [ ] Use break and continue statements
- [ ] Build practical applications with loops

---

## Theory

### What are Loops?

Loops allow you to repeat code multiple times without writing it over and over. They're essential for working with arrays and performing repetitive tasks.

Think of loops like doing laps around a track - you repeat the same path multiple times.

### For Loop

The most common type of loop with three parts: initialization, condition, and increment.

**Basic syntax:**
```javascript
for (let i = 0; i < 5; i++) {
    console.log(i);
}
// Output: 0, 1, 2, 3, 4
```

**Breaking down the for loop:**
- `let i = 0` - Start (initialization)
- `i < 5` - Continue while this is true (condition)
- `i++` - After each loop, add 1 (increment)

**Counting by different amounts:**
```javascript
// Count by 2s
for (let i = 0; i < 10; i += 2) {
    console.log(i);
}
// Output: 0, 2, 4, 6, 8

// Count backwards
for (let i = 10; i > 0; i--) {
    console.log(i);
}
// Output: 10, 9, 8, 7, 6, 5, 4, 3, 2, 1
```

### Looping Through Arrays

For loops are perfect for arrays:

```javascript
const fruits = ["apple", "banana", "orange"];

for (let i = 0; i < fruits.length; i++) {
    console.log(fruits[i]);
}
// Output: apple, banana, orange
```

**With index numbers:**
```javascript
const colors = ["red", "green", "blue"];

for (let i = 0; i < colors.length; i++) {
    console.log(`Color ${i + 1}: ${colors[i]}`);
}
// Output:
// Color 1: red
// Color 2: green
// Color 3: blue
```

### While Loop

Repeats while a condition is true:

```javascript
let count = 0;

while (count < 5) {
    console.log(count);
    count++;
}
// Output: 0, 1, 2, 3, 4
```

**Important:** Make sure the condition eventually becomes false, or you'll create an infinite loop!

```javascript
// DANGER: Infinite loop!
// let count = 0;
// while (count < 5) {
//     console.log(count);
//     // Forgot to increment count!
// }
```

### Break and Continue

**break** - Exit the loop immediately:
```javascript
for (let i = 0; i < 10; i++) {
    if (i === 5) {
        break; // Stop the loop
    }
    console.log(i);
}
// Output: 0, 1, 2, 3, 4
```

**continue** - Skip to the next iteration:
```javascript
for (let i = 0; i < 5; i++) {
    if (i === 2) {
        continue; // Skip this iteration
    }
    console.log(i);
}
// Output: 0, 1, 3, 4 (skips 2)
```

### Nested Loops

Loops inside loops:

```javascript
for (let i = 1; i <= 3; i++) {
    for (let j = 1; j <= 3; j++) {
        console.log(`i: ${i}, j: ${j}`);
    }
}
// Output:
// i: 1, j: 1
// i: 1, j: 2
// i: 1, j: 3
// i: 2, j: 1
// ... etc
```

---

## Practice

### Exercise 1: Basic For Loops (15 minutes)

**Step 1:** Count from 0 to 9
```javascript
for (let i = 0; i < 10; i++) {
    console.log(i);
}
```

**Step 2:** Count from 1 to 10
```javascript
for (let i = 1; i <= 10; i++) {
    console.log(i);
}
```

**Step 3:** Count even numbers
```javascript
for (let i = 0; i <= 20; i += 2) {
    console.log(i);
}
```

**Step 4:** Count backwards
```javascript
for (let i = 10; i >= 1; i--) {
    console.log(i);
}
console.log("Blast off!");
```

**Checkpoint:** All loops produce the expected output.

### Exercise 2: Looping Through Arrays (15 minutes)

**Step 1:** Print all array items
```javascript
const fruits = ["apple", "banana", "orange", "grape", "mango"];

for (let i = 0; i < fruits.length; i++) {
    console.log(fruits[i]);
}
```

**Step 2:** Print with index numbers
```javascript
const students = ["Alice", "Bob", "Charlie", "Diana"];

for (let i = 0; i < students.length; i++) {
    console.log(`Student ${i + 1}: ${students[i]}`);
}
```

**Step 3:** Sum array numbers
```javascript
const numbers = [10, 20, 30, 40, 50];
let sum = 0;

for (let i = 0; i < numbers.length; i++) {
    sum += numbers[i];
}

console.log("Total:", sum); // 150
```

**Checkpoint:** Arrays are processed correctly.

### Exercise 3: While Loops (15 minutes)

**Step 1:** Basic while loop
```javascript
let count = 0;

while (count < 5) {
    console.log("Count:", count);
    count++;
}
```

**Step 2:** User points system
```javascript
let points = 0;
const target = 100;

while (points < target) {
    points += 10;
    console.log(`Points: ${points}`);
}

console.log("Target reached!");
```

**Step 3:** Remove items with while
```javascript
const tasks = ["task1", "task2", "task3", "task4"];

while (tasks.length > 0) {
    const completed = tasks.pop();
    console.log(`Completed: ${completed}`);
}

console.log("All tasks done!");
```

**Checkpoint:** While loops terminate correctly.

### Exercise 4: Break and Continue (15 minutes)

**Step 1:** Using break
```javascript
const numbers = [5, 10, 15, 20, 25, 30];

for (let i = 0; i < numbers.length; i++) {
    if (numbers[i] > 20) {
        console.log("Found number greater than 20:", numbers[i]);
        break; // Stop searching
    }
}
```

**Step 2:** Using continue
```javascript
const scores = [45, 78, 92, 55, 88, 62];

console.log("Scores above 70:");
for (let i = 0; i < scores.length; i++) {
    if (scores[i] <= 70) {
        continue; // Skip low scores
    }
    console.log(scores[i]);
}
```

**Checkpoint:** Break and continue work as expected.

### Exercise 5: Practical Loop Examples (20 minutes)

**Step 1:** Find maximum value
```javascript
const numbers = [23, 45, 12, 67, 34, 89, 15];
let max = numbers[0];

for (let i = 1; i < numbers.length; i++) {
    if (numbers[i] > max) {
        max = numbers[i];
    }
}

console.log("Maximum value:", max);
```

**Step 2:** Create a new array with modifications
```javascript
const prices = [10, 20, 30, 40, 50];
const discountedPrices = [];

for (let i = 0; i < prices.length; i++) {
    const discounted = prices[i] * 0.8; // 20% off
    discountedPrices.push(discounted);
}

console.log("Original prices:", prices);
console.log("Discounted prices:", discountedPrices);
```

**Step 3:** Reverse an array
```javascript
const original = ["a", "b", "c", "d", "e"];
const reversed = [];

for (let i = original.length - 1; i >= 0; i--) {
    reversed.push(original[i]);
}

console.log("Original:", original);
console.log("Reversed:", reversed);
```

**Checkpoint:** Advanced loop patterns work correctly.

### Mini Project: Multiplication Table Generator (30 minutes)

Build a multiplication table generator!

Open `starter/multiplication-table.html` and create:
- Generate multiplication tables for any number
- Display results in a formatted table
- Allow different ranges
- Use nested loops

**Instructions are in the HTML file comments.**

---

## Review Checklist

Before moving to the next lesson, make sure you can:
- [ ] Write for loops with initialization, condition, and increment
- [ ] Loop through arrays using array.length
- [ ] Use while loops for conditional repetition
- [ ] Apply break to exit loops early
- [ ] Apply continue to skip iterations
- [ ] Complete the multiplication table project

---

## Next Lesson Preview

In **Lesson 6: Objects**, you'll learn how to:
- Create objects with properties
- Access object data with dot notation
- Create arrays of objects
- Build a student management system
- Organize complex data structures

Great job mastering loops!
