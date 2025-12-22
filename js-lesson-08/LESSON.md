# JS Lesson 8: Events

**Duration:** 90 minutes
**Difficulty:** Beginner
**Prerequisites:** JS Lessons 1-7 (Fundamentals + DOM)

## Learning Objectives

By the end of this lesson, you will be able to:
- [ ] Use addEventListener to respond to user actions
- [ ] Handle click events on buttons and elements
- [ ] Capture input events from text fields
- [ ] Prevent default form submission
- [ ] Access event object properties
- [ ] Create interactive counter apps

---

## Theory

### What are Events?

Events are actions that happen on a webpage:
- User clicks a button
- User types in a text field
- User submits a form
- User moves the mouse
- Page finishes loading

JavaScript can "listen" for these events and respond to them.

### addEventListener

The modern way to handle events:

**Basic syntax:**
```javascript
element.addEventListener('eventType', function);
```

**Example:**
```javascript
const button = document.querySelector("button");

button.addEventListener("click", () => {
    console.log("Button was clicked!");
});
```

### Click Events

Respond when users click elements:

```javascript
const button = document.getElementById("myButton");

button.addEventListener("click", () => {
    alert("You clicked the button!");
});
```

**With a named function:**
```javascript
const handleClick = () => {
    console.log("Button clicked!");
};

button.addEventListener("click", handleClick);
```

### Input Events

Respond when users type in text fields:

```javascript
const input = document.querySelector("#nameInput");

input.addEventListener("input", () => {
    console.log("User is typing:", input.value);
});
```

**Live text display:**
```javascript
const input = document.querySelector("#nameInput");
const display = document.querySelector("#nameDisplay");

input.addEventListener("input", () => {
    display.textContent = input.value;
});
```

### Form Submit Events

Handle form submissions:

```javascript
const form = document.querySelector("form");

form.addEventListener("submit", (event) => {
    event.preventDefault(); // Stop page reload
    console.log("Form submitted!");
});
```

**Important:** Always use `event.preventDefault()` to stop the default form submission behavior (which reloads the page).

### The Event Object

Event listeners receive an event object with useful information:

```javascript
button.addEventListener("click", (event) => {
    console.log(event);           // The event object
    console.log(event.target);    // The clicked element
    console.log(event.type);      // "click"
});
```

**Getting input values:**
```javascript
input.addEventListener("input", (event) => {
    console.log(event.target.value); // Current input value
});
```

### Common Event Types

**Mouse Events:**
- `click` - User clicks
- `dblclick` - User double-clicks
- `mouseenter` - Mouse enters element
- `mouseleave` - Mouse leaves element

**Keyboard Events:**
- `keydown` - User presses a key
- `keyup` - User releases a key

**Form Events:**
- `submit` - Form is submitted
- `input` - Input value changes
- `change` - Input value changes and loses focus

### Practical Example: Counter

```javascript
let count = 0;

const display = document.querySelector("#count");
const increaseBtn = document.querySelector("#increase");
const decreaseBtn = document.querySelector("#decrease");

increaseBtn.addEventListener("click", () => {
    count++;
    display.textContent = count;
});

decreaseBtn.addEventListener("click", () => {
    count--;
    display.textContent = count;
});
```

---

## Practice

### Exercise 1: Basic Click Events (15 minutes)

**Step 1:** Single button click
```javascript
const button = document.querySelector("#myButton");

button.addEventListener("click", () => {
    console.log("Button clicked!");
});
```

**Step 2:** Change text on click
```javascript
const button = document.querySelector("#changeBtn");
const heading = document.querySelector("h1");

button.addEventListener("click", () => {
    heading.textContent = "Text Changed!";
});
```

**Step 3:** Toggle visibility
```javascript
const toggleBtn = document.querySelector("#toggleBtn");
const box = document.querySelector(".box");

toggleBtn.addEventListener("click", () => {
    box.classList.toggle("hidden");
});
```

**Checkpoint:** Clicks trigger the expected actions.

### Exercise 2: Multiple Buttons (15 minutes)

```javascript
const redBtn = document.querySelector("#redBtn");
const blueBtn = document.querySelector("#blueBtn");
const greenBtn = document.querySelector("#greenBtn");
const box = document.querySelector(".color-box");

redBtn.addEventListener("click", () => {
    box.style.backgroundColor = "red";
});

blueBtn.addEventListener("click", () => {
    box.style.backgroundColor = "blue";
});

greenBtn.addEventListener("click", () => {
    box.style.backgroundColor = "green";
});
```

**Checkpoint:** Each button changes the color correctly.

### Exercise 3: Input Events (20 minutes)

**Step 1:** Display input value
```javascript
const input = document.querySelector("#nameInput");
const display = document.querySelector("#nameDisplay");

input.addEventListener("input", () => {
    display.textContent = `Hello, ${input.value}!`;
});
```

**Step 2:** Character counter
```javascript
const textarea = document.querySelector("#message");
const counter = document.querySelector("#charCount");

textarea.addEventListener("input", () => {
    const length = textarea.value.length;
    counter.textContent = `${length} characters`;
});
```

**Step 3:** Live validation
```javascript
const emailInput = document.querySelector("#email");
const feedback = document.querySelector("#feedback");

emailInput.addEventListener("input", () => {
    if (emailInput.value.includes("@")) {
        feedback.textContent = "Valid email!";
        feedback.style.color = "green";
    } else {
        feedback.textContent = "Add @ symbol";
        feedback.style.color = "red";
    }
});
```

**Checkpoint:** Input updates display in real-time.

### Exercise 4: Form Events (20 minutes)

**Step 1:** Basic form handling
```javascript
const form = document.querySelector("#myForm");

form.addEventListener("submit", (event) => {
    event.preventDefault();
    console.log("Form submitted!");
});
```

**Step 2:** Get form values
```javascript
const form = document.querySelector("#registrationForm");

form.addEventListener("submit", (event) => {
    event.preventDefault();

    const nameInput = document.querySelector("#name");
    const ageInput = document.querySelector("#age");

    const name = nameInput.value;
    const age = ageInput.value;

    console.log(`Name: ${name}, Age: ${age}`);
});
```

**Step 3:** Display form data
```javascript
const form = document.querySelector("#userForm");
const result = document.querySelector("#result");

form.addEventListener("submit", (event) => {
    event.preventDefault();

    const username = document.querySelector("#username").value;
    const email = document.querySelector("#email").value;

    result.innerHTML = `
        <h3>Registration Complete!</h3>
        <p>Username: ${username}</p>
        <p>Email: ${email}</p>
    `;
});
```

**Checkpoint:** Form data is captured and displayed.

### Exercise 5: Counter App (20 minutes)

Build a complete counter:

```javascript
let count = 0;

const display = document.querySelector("#countDisplay");
const increaseBtn = document.querySelector("#increase");
const decreaseBtn = document.querySelector("#decrease");
const resetBtn = document.querySelector("#reset");

const updateDisplay = () => {
    display.textContent = count;

    // Change color based on value
    if (count > 0) {
        display.style.color = "green";
    } else if (count < 0) {
        display.style.color = "red";
    } else {
        display.style.color = "black";
    }
};

increaseBtn.addEventListener("click", () => {
    count++;
    updateDisplay();
});

decreaseBtn.addEventListener("click", () => {
    count--;
    updateDisplay();
});

resetBtn.addEventListener("click", () => {
    count = 0;
    updateDisplay();
});

// Initialize
updateDisplay();
```

**Checkpoint:** Counter works with all buttons.

### Mini Project: Interactive Counter App (30 minutes)

Build a full-featured counter app!

Open `starter/counter-app.html` and create:
- Increase/decrease/reset buttons
- Custom increment values
- Color changes based on value
- Min/max limits
- Display statistics

**Instructions are in the HTML file comments.**

---

## Review Checklist

Before moving to the next lesson, make sure you can:
- [ ] Add event listeners to elements
- [ ] Handle click events
- [ ] Capture input from text fields
- [ ] Prevent default form behavior
- [ ] Access event object properties
- [ ] Complete the counter app project

---

## Next Lesson Preview

In **Lesson 9: Array Methods + Dynamic Rendering**, you'll learn how to:
- Use forEach, map, filter, and find
- Loop through arrays more elegantly
- Dynamically render lists from data
- Build filterable product catalogs
- Combine arrays with DOM manipulation

This will level up your data handling skills!
