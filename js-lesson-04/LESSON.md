# JS Lesson 4: Arrays

**Duration:** 90 minutes
**Difficulty:** Beginner
**Prerequisites:** JS Lessons 1-3 (Variables, Functions, Conditionals)

## Learning Objectives

By the end of this lesson, you will be able to:
- [ ] Create and initialize arrays
- [ ] Access array items using index numbers
- [ ] Add items to arrays (push, unshift)
- [ ] Remove items from arrays (pop, shift)
- [ ] Get array length
- [ ] Use array indexing to build dynamic lists

---

## Theory

### What are Arrays?

Arrays are special variables that can hold multiple values in a single container. Instead of creating separate variables for each item, you can store them all in one array.

Think of an array as a shopping list - one list with many items.

### Creating Arrays

**Empty array:**
```javascript
const items = [];
```

**Array with values:**
```javascript
const fruits = ["apple", "banana", "orange"];
const numbers = [1, 2, 3, 4, 5];
const mixed = ["text", 42, true]; // Arrays can hold different types
```

### Accessing Array Items

Arrays use zero-based indexing (counting starts at 0):

```javascript
const fruits = ["apple", "banana", "orange"];

console.log(fruits[0]); // "apple" (first item)
console.log(fruits[1]); // "banana" (second item)
console.log(fruits[2]); // "orange" (third item)
```

**Visual representation:**
```
Index:  0        1         2
Value: "apple" "banana" "orange"
```

### Array Length

Get the number of items in an array:

```javascript
const fruits = ["apple", "banana", "orange"];
console.log(fruits.length); // 3
```

### Adding Items to Arrays

**push()** - Add to the end:
```javascript
const fruits = ["apple", "banana"];
fruits.push("orange");
console.log(fruits); // ["apple", "banana", "orange"]
```

**unshift()** - Add to the beginning:
```javascript
const fruits = ["apple", "banana"];
fruits.unshift("mango");
console.log(fruits); // ["mango", "apple", "banana"]
```

### Removing Items from Arrays

**pop()** - Remove from the end:
```javascript
const fruits = ["apple", "banana", "orange"];
const removed = fruits.pop();
console.log(removed); // "orange"
console.log(fruits);  // ["apple", "banana"]
```

**shift()** - Remove from the beginning:
```javascript
const fruits = ["apple", "banana", "orange"];
const removed = fruits.shift();
console.log(removed); // "apple"
console.log(fruits);  // ["banana", "orange"]
```

### Modifying Array Items

Change an item by accessing its index:

```javascript
const fruits = ["apple", "banana", "orange"];
fruits[1] = "grape";
console.log(fruits); // ["apple", "grape", "orange"]
```

### Checking if Item Exists

Use `includes()` to check if an array contains a value:

```javascript
const fruits = ["apple", "banana", "orange"];
console.log(fruits.includes("banana")); // true
console.log(fruits.includes("grape"));  // false
```

### Finding Item Index

Use `indexOf()` to find the position of an item:

```javascript
const fruits = ["apple", "banana", "orange"];
console.log(fruits.indexOf("banana")); // 1
console.log(fruits.indexOf("grape"));  // -1 (not found)
```

---

## Practice

### Exercise 1: Creating and Accessing Arrays (10 minutes)

**Step 1:** Create arrays
```javascript
const colors = ["red", "green", "blue"];
const ages = [15, 16, 17, 18];
const studentNames = ["Alice", "Bob", "Charlie"];
```

**Step 2:** Access items
```javascript
console.log("First color:", colors[0]);
console.log("Second color:", colors[1]);
console.log("Third color:", colors[2]);

console.log("First student:", studentNames[0]);
console.log("Last student:", studentNames[studentNames.length - 1]);
```

**Checkpoint:** Console shows the correct items from each array.

### Exercise 2: Array Length (10 minutes)

**Step 1:** Check array lengths
```javascript
const fruits = ["apple", "banana", "orange", "grape"];
console.log("Number of fruits:", fruits.length);

const emptyArray = [];
console.log("Empty array length:", emptyArray.length);
```

**Step 2:** Use length in messages
```javascript
const todos = ["Buy milk", "Clean room", "Study JavaScript"];
console.log(`You have ${todos.length} tasks to complete.`);
```

**Checkpoint:** Lengths are calculated correctly.

### Exercise 3: Adding Items (15 minutes)

**Step 1:** Use push() to add to the end
```javascript
const shoppingList = ["milk", "bread"];
console.log("Before:", shoppingList);

shoppingList.push("eggs");
console.log("After adding eggs:", shoppingList);

shoppingList.push("cheese");
shoppingList.push("butter");
console.log("After adding more items:", shoppingList);
```

**Step 2:** Use unshift() to add to the beginning
```javascript
const priorities = ["homework", "dinner"];
console.log("Before:", priorities);

priorities.unshift("wake up");
console.log("After unshift:", priorities);
```

**Checkpoint:** Items are added to the correct positions.

### Exercise 4: Removing Items (15 minutes)

**Step 1:** Use pop() to remove from the end
```javascript
const tasks = ["task1", "task2", "task3"];
console.log("Before:", tasks);

const completed = tasks.pop();
console.log("Completed:", completed);
console.log("Remaining:", tasks);
```

**Step 2:** Use shift() to remove from the beginning
```javascript
const queue = ["first", "second", "third"];
console.log("Before:", queue);

const served = queue.shift();
console.log("Served:", served);
console.log("Still waiting:", queue);
```

**Checkpoint:** Items are removed from the correct positions.

### Exercise 5: Modifying and Searching (15 minutes)

**Step 1:** Modify array items
```javascript
const grades = [85, 90, 78];
console.log("Before:", grades);

grades[1] = 95; // Change second grade
console.log("After update:", grades);
```

**Step 2:** Search in arrays
```javascript
const fruits = ["apple", "banana", "orange"];

console.log("Has banana?", fruits.includes("banana"));
console.log("Has grape?", fruits.includes("grape"));

console.log("Index of orange:", fruits.indexOf("orange"));
console.log("Index of grape:", fruits.indexOf("grape"));
```

**Checkpoint:** Items are modified and search works correctly.

### Exercise 6: Building a Simple List (20 minutes)

Practice combining everything:

```javascript
// Start with empty list
const myTasks = [];

// Add some tasks
myTasks.push("Learn JavaScript");
myTasks.push("Build a project");
myTasks.push("Practice coding");

console.log(`I have ${myTasks.length} tasks:`);
console.log(myTasks);

// Complete first task
const completed = myTasks.shift();
console.log(`Completed: ${completed}`);
console.log(`Remaining: ${myTasks.length} tasks`);

// Add urgent task at the beginning
myTasks.unshift("Fix bug");
console.log("Updated tasks:", myTasks);

// Check if specific task exists
if (myTasks.includes("Build a project")) {
    console.log("Don't forget to build a project!");
}
```

**Checkpoint:** All array operations work together correctly.

### Mini Project: Simple Todo List (30 minutes)

Build a basic todo list app!

Open `starter/todo-simple.html` and follow the instructions to create:
- Add new todos to a list
- Display all todos
- Remove completed todos
- Show total count

**Instructions are in the HTML file comments.**

---

## Review Checklist

Before moving to the next lesson, make sure you can:
- [ ] Create arrays with initial values
- [ ] Access items using index numbers
- [ ] Use push() and unshift() to add items
- [ ] Use pop() and shift() to remove items
- [ ] Get array length with .length
- [ ] Use includes() and indexOf() to search arrays
- [ ] Complete the simple todo list project

---

## Next Lesson Preview

In **Lesson 5: Loops**, you'll learn how to:
- Repeat code with for loops
- Use while loops
- Loop through arrays automatically
- Build a multiplication table generator
- Process arrays efficiently

Excellent progress with arrays!
