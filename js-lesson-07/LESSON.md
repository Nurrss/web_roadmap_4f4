# JS Lesson 7: DOM Introduction

**Duration:** 90 minutes
**Difficulty:** Beginner
**Prerequisites:** JS Lessons 1-6 (All fundamentals)

## Learning Objectives

By the end of this lesson, you will be able to:
- [ ] Understand what the DOM (Document Object Model) is
- [ ] Select HTML elements using querySelector and getElementById
- [ ] Change text content with textContent
- [ ] Change HTML with innerHTML
- [ ] Modify CSS styles with JavaScript
- [ ] Create interactive color changers

---

## Theory

### What is the DOM?

The DOM (Document Object Model) is JavaScript's way of accessing and manipulating HTML elements. It represents your HTML page as a tree of objects that JavaScript can modify.

Think of it like this:
- HTML creates the structure
- CSS styles it
- JavaScript makes it interactive through the DOM

### Selecting Elements

Before you can change an element, you need to select it.

**querySelector** - Select by CSS selector (most flexible):
```javascript
const heading = document.querySelector("h1");
const box = document.querySelector(".box");
const button = document.querySelector("#myButton");
```

**getElementById** - Select by ID:
```javascript
const element = document.getElementById("myDiv");
// Note: No # symbol needed!
```

**querySelectorAll** - Select multiple elements:
```javascript
const allParagraphs = document.querySelectorAll("p");
const allBoxes = document.querySelectorAll(".box");
```

### Changing Text Content

**textContent** - Change plain text only:
```javascript
const heading = document.querySelector("h1");
heading.textContent = "New Title!";
```

**Example:**
```html
<h1 id="title">Old Title</h1>

<script>
    const title = document.getElementById("title");
    title.textContent = "New Title!";
    // Result: <h1 id="title">New Title!</h1>
</script>
```

### Changing HTML Content

**innerHTML** - Change HTML (including tags):
```javascript
const container = document.querySelector(".container");
container.innerHTML = "<p>This is <strong>bold</strong> text!</p>";
```

**Difference between textContent and innerHTML:**
```javascript
const box = document.querySelector(".box");

// textContent - treats everything as plain text
box.textContent = "<strong>Bold</strong>";
// Shows: <strong>Bold</strong> (literally)

// innerHTML - interprets HTML
box.innerHTML = "<strong>Bold</strong>";
// Shows: Bold (in bold formatting)
```

### Changing CSS Styles

Modify styles using the `style` property:

```javascript
const box = document.querySelector(".box");

box.style.backgroundColor = "blue";
box.style.color = "white";
box.style.padding = "20px";
box.style.borderRadius = "10px";
```

**Important:** CSS properties with hyphens become camelCase:
- `background-color` → `backgroundColor`
- `font-size` → `fontSize`
- `border-radius` → `borderRadius`

### Adding/Removing Classes

**classList** - Manage CSS classes:
```javascript
const element = document.querySelector(".box");

element.classList.add("active");      // Add a class
element.classList.remove("hidden");   // Remove a class
element.classList.toggle("dark");     // Toggle on/off
element.classList.contains("active"); // Check if has class
```

### Getting and Setting Attributes

```javascript
const img = document.querySelector("img");

// Get attribute
const source = img.getAttribute("src");

// Set attribute
img.setAttribute("src", "new-image.jpg");
img.setAttribute("alt", "New description");
```

---

## Practice

### Exercise 1: Selecting Elements (10 minutes)

Create an HTML file with:
```html
<h1 id="mainTitle">Welcome</h1>
<p class="description">This is a paragraph</p>
<div id="box">Content here</div>
```

**Step 1:** Select elements
```javascript
const title = document.getElementById("mainTitle");
const description = document.querySelector(".description");
const box = document.querySelector("#box");

console.log(title);
console.log(description);
console.log(box);
```

**Checkpoint:** Console shows the three elements.

### Exercise 2: Changing Text Content (15 minutes)

**Step 1:** Change heading text
```javascript
const heading = document.querySelector("h1");
heading.textContent = "JavaScript is Awesome!";
```

**Step 2:** Change multiple elements
```javascript
const title = document.getElementById("title");
const subtitle = document.querySelector(".subtitle");

title.textContent = "New Title";
subtitle.textContent = "Updated subtitle text";
```

**Step 3:** Use template literals
```javascript
const userName = "Sarah";
const greeting = document.querySelector("#greeting");
greeting.textContent = `Hello, ${userName}! Welcome back.`;
```

**Checkpoint:** All text changes appear on the page.

### Exercise 3: Changing HTML with innerHTML (15 minutes)

**Step 1:** Add formatted content
```javascript
const container = document.querySelector(".container");
container.innerHTML = `
    <h2>My List</h2>
    <ul>
        <li>Item 1</li>
        <li>Item 2</li>
        <li>Item 3</li>
    </ul>
`;
```

**Step 2:** Create a card with innerHTML
```javascript
const card = document.querySelector("#card");
card.innerHTML = `
    <div class="card-header">
        <h3>Product Name</h3>
    </div>
    <div class="card-body">
        <p>Price: $29.99</p>
        <button>Buy Now</button>
    </div>
`;
```

**Checkpoint:** HTML structure is created correctly.

### Exercise 4: Changing Styles (20 minutes)

**Step 1:** Change individual styles
```javascript
const box = document.querySelector(".box");

box.style.backgroundColor = "lightblue";
box.style.color = "darkblue";
box.style.padding = "20px";
box.style.borderRadius = "10px";
box.style.fontSize = "18px";
```

**Step 2:** Create a style changer
```javascript
const heading = document.querySelector("h1");

heading.style.color = "purple";
heading.style.textAlign = "center";
heading.style.fontSize = "48px";
heading.style.fontFamily = "Arial, sans-serif";
```

**Step 3:** Change styles based on conditions
```javascript
const score = 85;
const scoreDisplay = document.querySelector("#score");

scoreDisplay.textContent = `Score: ${score}`;

if (score >= 80) {
    scoreDisplay.style.color = "green";
    scoreDisplay.style.fontWeight = "bold";
} else {
    scoreDisplay.style.color = "red";
}
```

**Checkpoint:** Styles are applied correctly.

### Exercise 5: Working with Classes (15 minutes)

First, add CSS:
```css
.hidden { display: none; }
.active { background-color: yellow; }
.highlight { border: 3px solid red; }
```

**Step 1:** Add and remove classes
```javascript
const element = document.querySelector(".box");

element.classList.add("active");
element.classList.remove("hidden");
```

**Step 2:** Toggle classes
```javascript
const box = document.querySelector("#box");
box.classList.toggle("highlight"); // Adds if not present
box.classList.toggle("highlight"); // Removes if present
```

**Step 3:** Check for classes
```javascript
const element = document.querySelector(".item");

if (element.classList.contains("active")) {
    console.log("Element is active!");
}
```

**Checkpoint:** Classes are manipulated correctly.

### Exercise 6: Combining Everything (20 minutes)

Create a dynamic profile card:

```javascript
const name = "Sarah Johnson";
const age = 16;
const grade = 11;
const gpa = 3.8;

const profileCard = document.querySelector("#profile");

// Create HTML structure
profileCard.innerHTML = `
    <h2>${name}</h2>
    <p>Age: ${age}</p>
    <p>Grade: ${grade}</p>
    <p id="gpaDisplay">GPA: ${gpa}</p>
`;

// Style the card
profileCard.style.backgroundColor = "#f0f7ff";
profileCard.style.padding = "30px";
profileCard.style.borderRadius = "15px";
profileCard.style.boxShadow = "0 4px 6px rgba(0,0,0,0.1)";

// Style GPA based on value
const gpaDisplay = document.querySelector("#gpaDisplay");
if (gpa >= 3.5) {
    gpaDisplay.style.color = "green";
    gpaDisplay.style.fontWeight = "bold";
} else {
    gpaDisplay.style.color = "orange";
}
```

**Checkpoint:** Profile card displays with correct styling.

### Mini Project: Color Changer (30 minutes)

Build an interactive page that changes colors with buttons!

Open `starter/color-changer.html` and create:
- Buttons to change background color
- Text color changers
- Size adjusters
- Theme toggles

**Instructions are in the HTML file comments.**

---

## Review Checklist

Before moving to the next lesson, make sure you can:
- [ ] Select elements using querySelector and getElementById
- [ ] Change text with textContent
- [ ] Change HTML with innerHTML
- [ ] Modify CSS styles with JavaScript
- [ ] Add/remove CSS classes
- [ ] Complete the color changer project

---

## Next Lesson Preview

In **Lesson 8: Events**, you'll learn how to:
- Respond to user clicks
- Listen for keyboard input
- Handle form submissions
- Create interactive counters and buttons
- Make your websites truly interactive!

This is where JavaScript becomes really fun!
