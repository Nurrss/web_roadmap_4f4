# Lesson 6: CSS Grid + Advanced Layouts

**Duration**: 3 hours
**Difficulty**: Intermediate

## Learning Objectives
- [ ] Understand CSS Grid fundamentals
- [ ] Create two-dimensional layouts with Grid
- [ ] Use grid-template-columns and grid-template-rows
- [ ] Master grid-area for named layout areas
- [ ] Build complex page layouts combining Grid and Flexbox

## Part 1: Theory (30 minutes)

### What is CSS Grid?
CSS Grid is a two-dimensional layout system for the web. Unlike Flexbox (one-dimensional), Grid lets you control both rows and columns simultaneously.

### Grid Basics
```css
.container {
  display: grid;
  grid-template-columns: 200px 200px 200px;  /* 3 columns, 200px each */
  grid-template-rows: 100px 100px;           /* 2 rows, 100px each */
  gap: 20px;                                  /* Space between items */
}
```

### Grid Template Columns/Rows
**Flexible units**:
```css
.grid {
  /* Fraction units (fr) - distributes available space */
  grid-template-columns: 1fr 2fr 1fr;  /* Middle column is 2x wider */

  /* Repeat function */
  grid-template-columns: repeat(3, 1fr);  /* 3 equal columns */

  /* Mix units */
  grid-template-columns: 200px 1fr 1fr;   /* Fixed first, flexible rest */

  /* Auto-fit with minmax */
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
}
```

### Grid Lines and Placement
```css
.item {
  /* Place item by line numbers */
  grid-column: 1 / 3;      /* Span from line 1 to 3 */
  grid-row: 1 / 2;         /* First row */

  /* Shorthand spanning */
  grid-column: span 2;     /* Span 2 columns */
}
```

### Named Grid Areas
Define layout templates with names:
```css
.container {
  display: grid;
  grid-template-areas:
    "header header header"
    "sidebar main main"
    "footer footer footer";
  grid-template-columns: 200px 1fr 1fr;
  grid-template-rows: 80px 1fr 60px;
}

.header { grid-area: header; }
.sidebar { grid-area: sidebar; }
.main { grid-area: main; }
.footer { grid-area: footer; }
```

### Grid vs Flexbox
- **Use Grid**: Two-dimensional layouts, page structure, complex grids
- **Use Flexbox**: One-dimensional layouts, navigation, card rows
- **Use Both**: Grid for page layout, Flexbox for components within

## Part 2: Practice (2 hours)

### Task 1: Create Grid-Based Page Layout (60 min)
Restructure your entire page with CSS Grid:

```html
<body class="grid-layout">
  <header class="header">
    <!-- Navigation stays same -->
  </header>

  <aside class="sidebar">
    <h3>Quick Links</h3>
    <ul>
      <li><a href="#about">About</a></li>
      <li><a href="#skills">Skills</a></li>
      <li><a href="#gallery">Gallery</a></li>
      <li><a href="#contact">Contact</a></li>
    </ul>
  </aside>

  <main class="main-content">
    <!-- All sections here -->
  </main>

  <footer class="footer">
    <p>&copy; 2024 John Doe. All rights reserved.</p>
  </footer>
</body>
```

```css
.grid-layout {
  display: grid;
  grid-template-areas:
    "header header"
    "sidebar main"
    "footer footer";
  grid-template-columns: 250px 1fr;
  grid-template-rows: auto 1fr auto;
  min-height: 100vh;
}

.header {
  grid-area: header;
}

.sidebar {
  grid-area: sidebar;
  background-color: #1e293b;
  padding: 30px 20px;
  border-right: 1px solid #334155;
}

.main-content {
  grid-area: main;
}

.footer {
  grid-area: footer;
}
```

### Task 2: Create Auto-Responsive Grid Gallery (30 min)
Replace your Flexbox gallery with CSS Grid:

```css
.gallery-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 20px;
  margin-top: 30px;
}

.gallery-item {
  aspect-ratio: 4/3;
  position: relative;
  overflow: hidden;
  border-radius: 8px;
}
```

### Task 3: Advanced Grid Card Layout (30 min)
Create a mixed-size card layout:

```html
<div class="advanced-grid">
  <div class="card featured">Featured Project</div>
  <div class="card">Project 1</div>
  <div class="card">Project 2</div>
  <div class="card">Project 3</div>
  <div class="card wide">Wide Project</div>
  <div class="card">Project 4</div>
</div>
```

```css
.advanced-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  grid-auto-rows: 200px;
  gap: 20px;
}

.featured {
  grid-column: span 2;
  grid-row: span 2;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

.wide {
  grid-column: span 2;
}
```

## Review Checklist
- [ ] Page uses CSS Grid for overall layout
- [ ] Sidebar and main content are properly placed
- [ ] Gallery uses grid with auto-fit/minmax
- [ ] Understand grid-template-areas
- [ ] Can place items using grid-column/grid-row
- [ ] Know when to use Grid vs Flexbox

## Next Lesson Preview
**Lesson 7**: Responsive design with media queries and mobile-first approach

```bash
git checkout lesson-07
```
