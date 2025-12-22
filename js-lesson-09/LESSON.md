# JS Lesson 9: Array Methods + Dynamic Rendering

**Duration:** 90 minutes
**Difficulty:** Intermediate
**Prerequisites:** JS Lessons 1-8 (All fundamentals, DOM, Events)

## Learning Objectives

By the end of this lesson, you will be able to:
- [ ] Use forEach to loop through arrays
- [ ] Use map to transform arrays
- [ ] Use filter to find matching items
- [ ] Use find to locate single items
- [ ] Dynamically render HTML from data arrays
- [ ] Build filterable product catalogs

---

## Theory

### Why Array Methods?

Modern JavaScript provides powerful methods to work with arrays more elegantly than traditional for loops. These methods make code cleaner, more readable, and easier to maintain.

### forEach - Loop Through Arrays

Execute a function for each array item:

**Traditional for loop:**
```javascript
const fruits = ["apple", "banana", "orange"];

for (let i = 0; i < fruits.length; i++) {
    console.log(fruits[i]);
}
```

**With forEach:**
```javascript
const fruits = ["apple", "banana", "orange"];

fruits.forEach((fruit) => {
    console.log(fruit);
});
```

**With index:**
```javascript
fruits.forEach((fruit, index) => {
    console.log(`${index + 1}. ${fruit}`);
});
```

### map - Transform Arrays

Create a new array by transforming each element:

```javascript
const numbers = [1, 2, 3, 4, 5];

const doubled = numbers.map((num) => num * 2);
console.log(doubled); // [2, 4, 6, 8, 10]
```

**With objects:**
```javascript
const students = [
    { name: "Alice", grade: 85 },
    { name: "Bob", grade: 92 }
];

const names = students.map((student) => student.name);
console.log(names); // ["Alice", "Bob"]
```

### filter - Find Matching Items

Create a new array with items that pass a test:

```javascript
const numbers = [5, 12, 8, 130, 44];

const large = numbers.filter((num) => num > 10);
console.log(large); // [12, 130, 44]
```

**Filter objects:**
```javascript
const students = [
    { name: "Alice", age: 15 },
    { name: "Bob", age: 17 },
    { name: "Charlie", age: 16 }
];

const olderStudents = students.filter((student) => student.age >= 16);
console.log(olderStudents);
// [{ name: "Bob", age: 17 }, { name: "Charlie", age: 16 }]
```

### find - Locate Single Item

Find the first item that matches a condition:

```javascript
const numbers = [5, 12, 8, 130, 44];

const found = numbers.find((num) => num > 10);
console.log(found); // 12 (first match)
```

**Find object:**
```javascript
const students = [
    { id: 1, name: "Alice" },
    { id: 2, name: "Bob" },
    { id: 3, name: "Charlie" }
];

const student = students.find((s) => s.id === 2);
console.log(student); // { id: 2, name: "Bob" }
```

### Dynamic Rendering

Combine array methods with DOM manipulation to display data:

**Basic example:**
```javascript
const fruits = ["apple", "banana", "orange"];
const list = document.querySelector("#list");

let html = "";
fruits.forEach((fruit) => {
    html += `<li>${fruit}</li>`;
});

list.innerHTML = html;
```

**With map (cleaner):**
```javascript
const fruits = ["apple", "banana", "orange"];
const list = document.querySelector("#list");

const html = fruits.map((fruit) => `<li>${fruit}</li>`).join("");
list.innerHTML = html;
```

### Rendering Objects as Cards

```javascript
const products = [
    { name: "Laptop", price: 999, category: "Electronics" },
    { name: "Shirt", price: 29, category: "Clothing" },
    { name: "Book", price: 15, category: "Books" }
];

const container = document.querySelector("#products");

const html = products.map((product) => `
    <div class="product-card">
        <h3>${product.name}</h3>
        <p>Price: $${product.price}</p>
        <p>Category: ${product.category}</p>
    </div>
`).join("");

container.innerHTML = html;
```

---

## Practice

### Exercise 1: forEach Basics (15 minutes)

**Step 1:** Loop through simple array
```javascript
const colors = ["red", "green", "blue", "yellow"];

colors.forEach((color) => {
    console.log(color);
});
```

**Step 2:** Use index
```javascript
const fruits = ["apple", "banana", "orange"];

fruits.forEach((fruit, index) => {
    console.log(`${index + 1}. ${fruit}`);
});
```

**Step 3:** Loop through objects
```javascript
const students = [
    { name: "Alice", grade: 85 },
    { name: "Bob", grade: 92 },
    { name: "Charlie", grade: 78 }
];

students.forEach((student) => {
    console.log(`${student.name}: ${student.grade}%`);
});
```

**Checkpoint:** All items are logged correctly.

### Exercise 2: map - Transform Data (15 minutes)

**Step 1:** Double numbers
```javascript
const numbers = [1, 2, 3, 4, 5];
const doubled = numbers.map((num) => num * 2);
console.log(doubled);
```

**Step 2:** Extract names
```javascript
const users = [
    { name: "Alice", age: 25 },
    { name: "Bob", age: 30 },
    { name: "Charlie", age: 22 }
];

const names = users.map((user) => user.name);
console.log(names);
```

**Step 3:** Create HTML strings
```javascript
const items = ["apple", "banana", "orange"];

const listItems = items.map((item) => `<li>${item}</li>`);
console.log(listItems);

const html = listItems.join("");
console.log(html);
```

**Checkpoint:** New arrays are created with transformed data.

### Exercise 3: filter - Find Matches (20 minutes)

**Step 1:** Filter numbers
```javascript
const numbers = [5, 12, 8, 130, 44, 3, 67];

const evenNumbers = numbers.filter((num) => num % 2 === 0);
const largeNumbers = numbers.filter((num) => num > 20);

console.log("Even:", evenNumbers);
console.log("Large:", largeNumbers);
```

**Step 2:** Filter objects
```javascript
const products = [
    { name: "Laptop", price: 999 },
    { name: "Mouse", price: 25 },
    { name: "Keyboard", price: 75 },
    { name: "Monitor", price: 300 }
];

const affordable = products.filter((product) => product.price < 100);
console.log("Affordable products:", affordable);
```

**Step 3:** Filter by multiple criteria
```javascript
const students = [
    { name: "Alice", grade: 85, age: 15 },
    { name: "Bob", grade: 92, age: 17 },
    { name: "Charlie", grade: 78, age: 16 },
    { name: "Diana", grade: 88, age: 15 }
];

const topYoungStudents = students.filter((s) => s.grade >= 85 && s.age <= 16);
console.log(topYoungStudents);
```

**Checkpoint:** Filters return correct subsets.

### Exercise 4: find - Locate Items (15 minutes)

**Step 1:** Find first match
```javascript
const numbers = [5, 12, 8, 130, 44];

const firstLarge = numbers.find((num) => num > 10);
console.log(firstLarge); // 12
```

**Step 2:** Find by ID
```javascript
const users = [
    { id: 1, name: "Alice", email: "alice@example.com" },
    { id: 2, name: "Bob", email: "bob@example.com" },
    { id: 3, name: "Charlie", email: "charlie@example.com" }
];

const user = users.find((u) => u.id === 2);
console.log(user);
```

**Step 3:** Handle not found
```javascript
const products = [
    { id: 1, name: "Laptop" },
    { id: 2, name: "Mouse" }
];

const found = products.find((p) => p.id === 5);
console.log(found); // undefined

if (found) {
    console.log("Product found:", found.name);
} else {
    console.log("Product not found");
}
```

**Checkpoint:** find returns correct item or undefined.

### Exercise 5: Dynamic Rendering (25 minutes)

**Step 1:** Render simple list
```javascript
const fruits = ["apple", "banana", "orange", "grape"];
const listElement = document.querySelector("#fruitList");

const html = fruits.map((fruit) => `
    <li>${fruit}</li>
`).join("");

listElement.innerHTML = html;
```

**Step 2:** Render product cards
```javascript
const products = [
    { name: "Laptop", price: 999, rating: 4.5 },
    { name: "Mouse", price: 25, rating: 4.2 },
    { name: "Keyboard", price: 75, rating: 4.7 }
];

const container = document.querySelector("#products");

const html = products.map((product) => `
    <div class="card">
        <h3>${product.name}</h3>
        <p>Price: $${product.price}</p>
        <p>Rating: ${product.rating} ⭐</p>
    </div>
`).join("");

container.innerHTML = html;
```

**Checkpoint:** Data renders correctly on the page.

### Mini Project: Filterable Product Catalog (30 minutes)

Build a product catalog with filters!

Open `starter/product-list.html` and create:
- Display all products as cards
- Filter by category
- Filter by price range
- Search by name
- Show total count

**Instructions are in the HTML file comments.**

---

## Review Checklist

Before moving to the next lesson, make sure you can:
- [ ] Use forEach to loop through arrays
- [ ] Use map to transform data
- [ ] Use filter to find matching items
- [ ] Use find to locate single items
- [ ] Combine array methods with DOM rendering
- [ ] Complete the product catalog project

---

## Next Lesson Preview

In **Lesson 10: Project - Todo List**, you'll build a complete todo application using:
- CRUD operations (Create, Read, Update, Delete)
- Array methods for data management
- DOM manipulation for display
- Event handling for interactivity
- Everything you've learned so far!

This is where it all comes together!
