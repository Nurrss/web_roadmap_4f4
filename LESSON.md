# Lesson 2: Semantic HTML + Box Model + Git Branching

**Duration**: 3 hours
**Difficulty**: Beginner

## Learning Objectives

By the end of this lesson, you will:
- [ ] Use semantic HTML5 elements (header, nav, main, section, footer)
- [ ] Understand the CSS box model (margin, padding, border)
- [ ] Control spacing and layout with box model properties
- [ ] Create and merge Git branches
- [ ] Build a multi-section page structure

## Why This Matters

Your portfolio is growing! Today you'll add proper structure with navigation and footer sections. You'll also learn the box model - the most important concept in CSS layout.

---

## Part 1: Theory (45 minutes)

### Semantic HTML5 Elements

Instead of using `<div>` everywhere, HTML5 gives us meaningful tags:

```html
<header>   <!-- Top of page: logo, navigation -->
<nav>      <!-- Navigation links -->
<main>     <!-- Main content of page -->
<section>  <!-- Thematic grouping of content -->
<article>  <!-- Self-contained content (blog post, news article) -->
<aside>    <!-- Side content (sidebar) -->
<footer>   <!-- Bottom of page: copyright, links -->
```

**Why use semantic HTML?**
- **Accessibility**: Screen readers understand page structure
- **SEO**: Search engines know what content is important
- **Readability**: Other developers understand your code
- **Best practice**: Industry standard

**Basic page structure**:
```html
<body>
  <header>
    <nav>
      <!-- Navigation links -->
    </nav>
  </header>

  <main>
    <section>
      <!-- Content section 1 -->
    </section>
    <section>
      <!-- Content section 2 -->
    </section>
  </main>

  <footer>
    <!-- Footer content -->
  </footer>
</body>
```

### The CSS Box Model

**Every element is a box** with 4 parts:

```
┌─────────────────────────────────────┐
│           MARGIN (transparent)      │
│   ┌─────────────────────────────┐   │
│   │     BORDER                  │   │
│   │   ┌─────────────────────┐   │   │
│   │   │   PADDING           │   │   │
│   │   │  ┌──────────────┐   │   │   │
│   │   │  │   CONTENT    │   │   │   │
│   │   │  │   (width ×   │   │   │   │
│   │   │  │    height)   │   │   │   │
│   │   │  └──────────────┘   │   │   │
│   │   └─────────────────────┘   │   │
│   └─────────────────────────────┘   │
└─────────────────────────────────────┘
```

**Content**: The actual text/image
**Padding**: Space inside the element (between content and border)
**Border**: Line around the element
**Margin**: Space outside the element (between this and other elements)

**CSS syntax**:
```css
.box {
  /* Content size */
  width: 300px;
  height: 200px;

  /* Padding (inside) */
  padding: 20px;              /* All sides */
  padding: 10px 20px;         /* Top/bottom, left/right */
  padding: 10px 20px 15px 25px; /* Top, right, bottom, left */

  /* Border */
  border: 2px solid #333;     /* Width, style, color */
  border-radius: 8px;         /* Rounded corners */

  /* Margin (outside) */
  margin: 20px;               /* All sides */
  margin-bottom: 40px;        /* Just bottom */
}
```

**Important**: By default, `width` doesn't include padding/border. To fix this:
```css
* {
  box-sizing: border-box;  /* Width includes padding and border */
}
```

### Git Branching

Branches let you work on features without affecting the main code.

```bash
git branch                    # List all branches
git branch feature-name       # Create new branch
git checkout feature-name     # Switch to branch
git checkout -b feature-name  # Create and switch (shortcut!)

# After making changes
git add .
git commit -m "message"

# Merge back to main
git checkout main
git merge feature-name
```

**Workflow**:
1. Create branch for new feature
2. Make changes and commit
3. Switch back to main
4. Merge the feature branch

---

## Part 2: Practice (1 hour 45 minutes)

### Task 1: Add Semantic Structure (30 min)

**Goal**: Wrap existing content in semantic HTML tags.

1. Open `starter/index.html`
2. Update the `<body>` structure:

```html
<body>
  <header>
    <nav>
      <!-- We'll add links here in a moment -->
    </nav>

    <h1>John Doe</h1>
    <p>Web Developer | Designer | Creative Thinker</p>
  </header>

  <main>
    <section>
      <p>I build beautiful websites and solve problems with code.</p>
    </section>
  </main>

  <footer>
    <p>&copy; 2024 John Doe. All rights reserved.</p>
  </footer>
</body>
```

**Replace "John Doe" with your name!**

3. Add navigation links inside `<nav>`:

```html
<nav>
  <a href="#about">About</a>
  <a href="#projects">Projects</a>
  <a href="#contact">Contact</a>
</nav>
```

4. Save and check in browser

**Checkpoint**: Page structure is there, but spacing looks wrong. Let's fix it with CSS!

---

### Task 2: Style with Box Model (45 min)

**Goal**: Add spacing, borders, and proper layout.

1. Open `starter/css/style.css`
2. Update your CSS:

```css
/* Reset and base styles */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  background-color: #0f172a;
  color: #e2e8f0;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  line-height: 1.6;
  min-height: 100vh;
}

/* Header section */
header {
  background-color: #1e293b;
  padding: 40px 20px;
  text-align: center;
  border-bottom: 3px solid #38bdf8;
}

/* Navigation */
nav {
  margin-bottom: 30px;
  padding: 15px;
  background-color: #334155;
  border-radius: 8px;
}

nav a {
  color: #94a3b8;
  text-decoration: none;
  margin: 0 15px;
  font-size: 18px;
  padding: 8px 16px;
  border-radius: 4px;
  transition: all 0.3s ease;
}

nav a:hover {
  color: #38bdf8;
  background-color: #475569;
}

/* Heading */
h1 {
  color: #38bdf8;
  font-size: 48px;
  margin-bottom: 16px;
  font-weight: 700;
}

header p {
  font-size: 20px;
  color: #cbd5e1;
}

/* Main content */
main {
  padding: 60px 20px;
  max-width: 1200px;
  margin: 0 auto;
}

section {
  background-color: #1e293b;
  padding: 40px;
  margin-bottom: 30px;
  border-radius: 12px;
  border: 1px solid #334155;
}

section p {
  font-size: 18px;
  color: #94a3b8;
  line-height: 1.8;
}

/* Footer */
footer {
  background-color: #1e293b;
  padding: 30px 20px;
  text-align: center;
  border-top: 3px solid #38bdf8;
  margin-top: 60px;
}

footer p {
  color: #64748b;
  font-size: 14px;
}
```

3. Save and refresh browser

**Checkpoint**: You should see:
- Styled navigation with hover effects
- Proper spacing around all sections
- Rounded corners on sections
- Clear visual hierarchy

---

### Task 3: Experiment with Box Model (20 min)

**Goal**: Understand how padding, margin, and border work.

**Try these experiments** (one at a time):

1. **Increase padding**:
   ```css
   section {
     padding: 60px;  /* More inner space */
   }
   ```
   What happens? The section gets bigger inside.

2. **Add visible border**:
   ```css
   section {
     border: 3px solid #38bdf8;
   }
   ```
   What happens? Blue border appears around section.

3. **Change margin**:
   ```css
   section {
     margin-bottom: 60px;  /* More space between sections */
   }
   ```
   What happens? Sections move further apart.

4. **Use DevTools** to inspect box model:
   - Press F12 in browser
   - Click the selector tool (arrow icon)
   - Click any element
   - See the box model diagram in bottom right!

**Your challenge**: Add another section with different padding/margin values.

---

### Task 4: Git Branch Workflow (30 min)

**Goal**: Learn to work with branches.

1. **Check current status**:
   ```bash
   git status
   ```

2. **Create a feature branch**:
   ```bash
   git checkout -b feature/add-navigation
   ```

   You're now on the `feature/add-navigation` branch!

3. **Make a small change** (add a comment in CSS):
   ```css
   /* Navigation styles - updated with hover effects */
   ```

4. **Commit this change**:
   ```bash
   git add .
   git commit -m "feat: add navigation bar with hover effects"
   ```

5. **Add footer styles** (add a comment):
   ```css
   /* Footer styles - copyright section */
   ```

6. **Commit again**:
   ```bash
   git add .
   git commit -m "feat: add footer section with styling"
   ```

7. **View commit history**:
   ```bash
   git log --oneline
   ```
   You should see your 2 new commits!

8. **Switch back to main**:
   ```bash
   git checkout main
   ```

   Open your files - the changes are gone! (They're safe in the branch)

9. **Merge your feature branch**:
   ```bash
   git merge feature/add-navigation
   ```

   Now your changes are in main!

10. **See all branches**:
    ```bash
    git branch
    ```
    The `*` shows your current branch.

**Checkpoint**: You understand how to create branches and merge them!

---

## Part 3: Debugging Challenge (20 min)

**Fix this broken CSS!** The box model is all wrong.

```css
.box {
  width: 300px;
  padding: 50px;
  border: 10px solid black;
  margin: 20px;
}
```

**Questions**:
1. What is the total width of this box on screen? (Hint: It's NOT 300px!)
2. How do you make the width exactly 300px including padding and border?
3. If you want 20px space between this and the next element, which property do you use?

<details>
<summary>Click to see answers</summary>

**Answers**:

1. **Total width = 420px**
   - Content: 300px
   - Padding: 50px × 2 = 100px
   - Border: 10px × 2 = 20px
   - Total: 300 + 100 + 20 = 420px
   - (Margin doesn't count in total width)

2. **Add box-sizing**:
   ```css
   .box {
     box-sizing: border-box;  /* Now width includes padding and border */
     width: 300px;  /* Total width is exactly 300px */
     padding: 50px;
     border: 10px solid black;
     margin: 20px;
   }
   ```

3. **Use margin** (not padding). Margin is space outside the element.

**Pro tip**: Always use `box-sizing: border-box` on all elements:
```css
* {
  box-sizing: border-box;
}
```
</details>

---

## Review Checklist

Before moving to Lesson 3, verify:

- [ ] Page uses semantic HTML (header, nav, main, section, footer)
- [ ] Navigation has at least 3 links
- [ ] Footer shows copyright text
- [ ] Proper spacing with padding and margin
- [ ] Borders and rounded corners applied
- [ ] Created and merged a Git branch
- [ ] At least 2 commits in feature branch
- [ ] Understand difference between padding and margin

---

## Common Mistakes to Avoid

1. **Using `<div>` instead of semantic tags**: Use `<header>`, not `<div class="header">`
2. **Confusing padding and margin**: Padding = inside, Margin = outside
3. **Forgetting box-sizing**: Add `box-sizing: border-box` to `*`
4. **Not committing often enough**: Commit after each small feature
5. **Vague branch names**: `feature/add-navigation` is better than `updates`

---

## Homework (Optional)

1. **Add more sections**: Create "About", "Skills", "Projects" sections
2. **Experiment with borders**: Try different styles (dotted, dashed, double)
3. **Create another branch**: Practice the git workflow again
4. **Add hover effects**: Make sections change color on hover

---

## Next Lesson Preview

In **Lesson 3**, you'll learn:
- Adding images and multimedia
- Advanced typography and web fonts
- Creating an "About Me" section with profile photo
- Handling merge conflicts in Git

---

## Resources

- [MDN Semantic HTML](https://developer.mozilla.org/en-US/docs/Glossary/Semantics#semantics_in_html)
- [MDN Box Model](https://developer.mozilla.org/en-US/docs/Learn/CSS/Building_blocks/The_box_model)
- [Git Branching Tutorial](https://learngitbranching.js.org/)
- [CSS Tricks: Box Model](https://css-tricks.com/the-css-box-model/)

---

**Great work! You now understand page structure and layout fundamentals!** 🎉

Ready for Lesson 3?
```bash
git checkout lesson-03
```
