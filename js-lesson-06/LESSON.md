# JS Lesson 6: Objects

**Duration:** 90 minutes
**Difficulty:** Beginner
**Prerequisites:** JS Lessons 1-5 (Variables, Functions, Conditionals, Arrays, Loops)

## Learning Objectives

By the end of this lesson, you will be able to:
- [ ] Create objects with properties
- [ ] Access object properties with dot notation
- [ ] Modify object properties
- [ ] Create arrays of objects
- [ ] Loop through arrays of objects
- [ ] Build a student management system

---

## Theory

### What are Objects?

Objects are containers that store related data and functionality together. While arrays store lists of items, objects store properties (characteristics) about a single thing.

Think of an object like a student ID card - it has multiple pieces of information (name, age, grade, etc.) all about one student.

### Creating Objects

**Object literal syntax:**
```javascript
const student = {
    name: "Sarah",
    age: 16,
    grade: 11,
    school: "Lincoln High"
};
```

**Empty object:**
```javascript
const person = {};
```

### Object Properties

Properties are key-value pairs:
- **Key** (property name): name, age, grade
- **Value**: the data stored ("Sarah", 16, 11)

**Syntax:**
```javascript
const book = {
    title: "JavaScript Guide",
    author: "John Doe",
    pages: 350,
    isAvailable: true
};
```

### Accessing Properties (Dot Notation)

Use a dot (.) to access property values:

```javascript
const student = {
    name: "Sarah",
    age: 16,
    grade: 11
};

console.log(student.name);  // "Sarah"
console.log(student.age);   // 16
console.log(student.grade); // 11
```

### Modifying Properties

Change property values after creation:

```javascript
const student = {
    name: "Sarah",
    grade: 10
};

console.log(student.grade); // 10

student.grade = 11; // Update the grade
console.log(student.grade); // 11
```

### Adding New Properties

Add properties to existing objects:

```javascript
const student = {
    name: "Sarah"
};

student.age = 16;
student.school = "Lincoln High";

console.log(student);
// { name: "Sarah", age: 16, school: "Lincoln High" }
```

### Objects in Template Literals

Use object properties in strings:

```javascript
const student = {
    name: "Sarah",
    age: 16,
    grade: 11
};

const message = `${student.name} is ${student.age} years old and in grade ${student.grade}.`;
console.log(message);
// Output: Sarah is 16 years old and in grade 11.
```

### Arrays of Objects

Combine objects and arrays to store multiple items with properties:

```javascript
const students = [
    { name: "Alice", age: 15, grade: 10 },
    { name: "Bob", age: 16, grade: 11 },
    { name: "Charlie", age: 15, grade: 10 }
];

console.log(students[0].name); // "Alice"
console.log(students[1].age);  // 16
```

### Looping Through Arrays of Objects

Process multiple objects:

```javascript
const students = [
    { name: "Alice", grade: 85 },
    { name: "Bob", grade: 92 },
    { name: "Charlie", grade: 78 }
];

for (let i = 0; i < students.length; i++) {
    console.log(`${students[i].name}: ${students[i].grade}%`);
}
// Output:
// Alice: 85%
// Bob: 92%
// Charlie: 78%
```

### Object Methods

Objects can contain functions (called methods):

```javascript
const calculator = {
    add: (a, b) => a + b,
    subtract: (a, b) => a - b
};

console.log(calculator.add(5, 3));      // 8
console.log(calculator.subtract(10, 4)); // 6
```

---

## Practice

### Exercise 1: Creating and Using Objects (15 minutes)

**Step 1:** Create a person object
```javascript
const person = {
    firstName: "John",
    lastName: "Doe",
    age: 25,
    city: "New York",
    isStudent: false
};

console.log(person.firstName);
console.log(person.age);
console.log(person.city);
```

**Step 2:** Access all properties
```javascript
const profile = `
Name: ${person.firstName} ${person.lastName}
Age: ${person.age}
City: ${person.city}
Student: ${person.isStudent}
`;

console.log(profile);
```

**Checkpoint:** Object properties are accessed correctly.

### Exercise 2: Modifying Objects (15 minutes)

**Step 1:** Update existing properties
```javascript
const student = {
    name: "Emma",
    grade: 10,
    gpa: 3.5
};

console.log("Before:", student);

student.grade = 11;
student.gpa = 3.8;

console.log("After:", student);
```

**Step 2:** Add new properties
```javascript
const car = {
    brand: "Toyota",
    model: "Camry"
};

console.log("Before:", car);

car.year = 2022;
car.color = "blue";
car.isElectric = false;

console.log("After:", car);
```

**Checkpoint:** Properties are modified and added correctly.

### Exercise 3: Arrays of Objects (20 minutes)

**Step 1:** Create an array of books
```javascript
const books = [
    { title: "1984", author: "George Orwell", pages: 328 },
    { title: "To Kill a Mockingbird", author: "Harper Lee", pages: 281 },
    { title: "The Great Gatsby", author: "F. Scott Fitzgerald", pages: 180 }
];

console.log("First book:", books[0].title);
console.log("Second author:", books[1].author);
console.log("Third book pages:", books[2].pages);
```

**Step 2:** Loop through the array
```javascript
for (let i = 0; i < books.length; i++) {
    console.log(`"${books[i].title}" by ${books[i].author} (${books[i].pages} pages)`);
}
```

**Checkpoint:** Array of objects is created and accessed correctly.

### Exercise 4: Working with Student Data (20 minutes)

**Step 1:** Create students array
```javascript
const students = [
    { name: "Alice", age: 15, grade: 10, gpa: 3.8 },
    { name: "Bob", age: 16, grade: 11, gpa: 3.5 },
    { name: "Charlie", age: 15, grade: 10, gpa: 3.9 },
    { name: "Diana", age: 17, grade: 12, gpa: 4.0 }
];
```

**Step 2:** Display all students
```javascript
console.log("=== STUDENT ROSTER ===");
for (let i = 0; i < students.length; i++) {
    const s = students[i];
    console.log(`${s.name} - Age: ${s.age}, Grade: ${s.grade}, GPA: ${s.gpa}`);
}
```

**Step 3:** Calculate average GPA
```javascript
let totalGPA = 0;

for (let i = 0; i < students.length; i++) {
    totalGPA += students[i].gpa;
}

const averageGPA = totalGPA / students.length;
console.log(`Average GPA: ${averageGPA.toFixed(2)}`);
```

**Step 4:** Find honor students (GPA >= 3.8)
```javascript
console.log("=== HONOR STUDENTS ===");
for (let i = 0; i < students.length; i++) {
    if (students[i].gpa >= 3.8) {
        console.log(`${students[i].name}: ${students[i].gpa}`);
    }
}
```

**Checkpoint:** All student operations work correctly.

### Exercise 5: Creating a Product Catalog (20 minutes)

```javascript
const products = [
    { id: 1, name: "Laptop", price: 999, inStock: true },
    { id: 2, name: "Mouse", price: 25, inStock: true },
    { id: 3, name: "Keyboard", price: 75, inStock: false },
    { id: 4, name: "Monitor", price: 300, inStock: true }
];

// Display all products
console.log("=== PRODUCT CATALOG ===");
for (let i = 0; i < products.length; i++) {
    const p = products[i];
    const status = p.inStock ? "In Stock" : "Out of Stock";
    console.log(`${p.name} - $${p.price} - ${status}`);
}

// Calculate total inventory value
let totalValue = 0;
for (let i = 0; i < products.length; i++) {
    if (products[i].inStock) {
        totalValue += products[i].price;
    }
}
console.log(`Total inventory value: $${totalValue}`);

// Find products under $100
console.log("=== PRODUCTS UNDER $100 ===");
for (let i = 0; i < products.length; i++) {
    if (products[i].price < 100) {
        console.log(`${products[i].name}: $${products[i].price}`);
    }
}
```

**Checkpoint:** Product catalog operations work correctly.

### Mini Project: Student Grades Management System (30 minutes)

Build a complete student management system!

Open `starter/student-grades.html` and create:
- Display all students in a table
- Calculate class statistics (average, highest, lowest)
- Filter students by grade level
- Show honor roll

**Instructions are in the HTML file comments.**

---

## Review Checklist

Before moving to the next lesson, make sure you can:
- [ ] Create objects with multiple properties
- [ ] Access object properties using dot notation
- [ ] Modify and add properties to objects
- [ ] Create and work with arrays of objects
- [ ] Loop through arrays of objects
- [ ] Complete the student grades project

---

## Next Lesson Preview

In **Lesson 7: DOM Introduction**, you'll learn how to:
- Select HTML elements with JavaScript
- Change text content and HTML
- Modify CSS styles dynamically
- Create interactive color changers
- Connect JavaScript to the webpage

This is where JavaScript gets visual and interactive!
