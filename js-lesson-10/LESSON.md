# JS Lesson 10: Project - Todo List

**Duration:** 120 minutes
**Difficulty:** Intermediate
**Prerequisites:** JS Lessons 1-9 (All concepts)

## Learning Objectives

By the end of this lesson, you will be able to:
- [ ] Build a complete CRUD (Create, Read, Update, Delete) application
- [ ] Manage todo items in an array
- [ ] Add new todos with form submission
- [ ] Delete todos from the list
- [ ] Mark todos as complete/incomplete
- [ ] Filter todos (all, active, completed)

---

## Theory

### CRUD Operations

CRUD stands for Create, Read, Update, Delete - the four basic operations for managing data:

- **Create**: Add new todos
- **Read**: Display all todos
- **Update**: Mark as complete/incomplete
- **Delete**: Remove todos

### Todo Data Structure

Each todo is an object:
```javascript
{
    id: 1,
    text: "Learn JavaScript",
    completed: false
}
```

### Project Architecture

1. **Data**: Array of todo objects
2. **Functions**: Add, delete, toggle, filter, render
3. **Events**: Form submit, button clicks
4. **DOM**: Dynamic rendering of todo list

---

## Project Requirements

### Features to Implement:

1. **Add Todo**: Form with input field
2. **Display Todos**: Render all todos dynamically
3. **Delete Todo**: Remove button for each todo
4. **Toggle Complete**: Mark/unmark as done
5. **Filter**: Show all/active/completed
6. **Count**: Display total and remaining todos

### Project Structure:

```javascript
// Data
let todos = [];
let nextId = 1;

// Functions
const addTodo = (text) => { };
const deleteTodo = (id) => { };
const toggleTodo = (id) => { };
const renderTodos = (filter) => { };

// Event Listeners
// Form submit, button clicks, etc.
```

---

## Implementation Guide

Open `starter/todo-app.html` and follow these steps:

### Step 1: Set Up Data and Variables
### Step 2: Create addTodo Function
### Step 3: Create deleteTodo Function
### Step 4: Create toggleTodo Function
### Step 5: Create renderTodos Function
### Step 6: Add Event Listeners
### Step 7: Implement Filters
### Step 8: Add Statistics

Complete instructions are in the starter file!

---

## Review Checklist

- [ ] Can add new todos
- [ ] Can delete todos
- [ ] Can toggle complete status
- [ ] Can filter by status
- [ ] Displays accurate counts
- [ ] Clean, organized code

---

## Next Lesson Preview

In **Lesson 11: Project - Calculator**, you'll build a working calculator with all operations, using everything you've learned about events, functions, and DOM manipulation.
