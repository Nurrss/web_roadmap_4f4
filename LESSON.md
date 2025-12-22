# Lesson 4: Flexbox Part 1 + Navigation

**Duration**: 3 hours
**Difficulty**: Intermediate

## Learning Objectives
- [ ] Understand Flexbox fundamentals (flex container and items)
- [ ] Build a horizontal navigation bar with Flexbox
- [ ] Create card layouts using Flexbox
- [ ] Use justify-content and align-items properties
- [ ] Build a responsive navigation header

## Part 1: Theory (30 minutes)

### What is Flexbox?
Flexbox (Flexible Box Layout) is a CSS layout model designed for one-dimensional layouts. It makes it easy to align items horizontally or vertically.

### Key Concepts
```css
/* Make an element a flex container */
.container {
  display: flex;
}
```

**Main Axis vs Cross Axis**:
- Main axis: horizontal by default (can be changed with flex-direction)
- Cross axis: perpendicular to main axis

### Essential Flexbox Properties

**Container properties**:
```css
.flex-container {
  display: flex;
  flex-direction: row;        /* row | column | row-reverse | column-reverse */
  justify-content: center;    /* flex-start | flex-end | center | space-between | space-around */
  align-items: center;        /* flex-start | flex-end | center | stretch | baseline */
  gap: 20px;                  /* Space between flex items */
}
```

**Item properties**:
```css
.flex-item {
  flex: 1;                    /* Shorthand for flex-grow, flex-shrink, flex-basis */
  align-self: flex-start;     /* Override align-items for this item */
}
```

### Practical Example: Navigation Bar
```html
<nav class="navbar">
  <div class="logo">Logo</div>
  <ul class="nav-links">
    <li><a href="#about">About</a></li>
    <li><a href="#projects">Projects</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
</nav>
```

```css
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px;
}

.nav-links {
  display: flex;
  gap: 30px;
  list-style: none;
}
```

## Part 2: Practice (2 hours)

### Task 1: Create Flexbox Navigation (45 min)
Refactor your existing navigation to use Flexbox:

```html
<header>
  <nav class="navbar">
    <div class="logo">
      <h1>John Doe</h1>
    </div>
    <ul class="nav-links">
      <li><a href="#about">About</a></li>
      <li><a href="#skills">Skills</a></li>
      <li><a href="#projects">Projects</a></li>
      <li><a href="#contact">Contact</a></li>
    </ul>
  </nav>
  <div class="hero">
    <h2>Web Developer | Designer | Creative Thinker</h2>
  </div>
</header>
```

Style the navigation:
```css
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px 40px;
  background-color: #1e293b;
}

.nav-links {
  display: flex;
  gap: 30px;
  list-style: none;
  margin: 0;
  padding: 0;
}

.nav-links a {
  color: #94a3b8;
  text-decoration: none;
  padding: 10px 20px;
  border-radius: 6px;
  transition: all 0.3s ease;
}

.nav-links a:hover {
  background-color: #334155;
  color: #38bdf8;
}
```

### Task 2: Create Project Cards with Flexbox (45 min)
Add a projects section with card layout:

```html
<section id="projects">
  <h2>My Projects</h2>
  <div class="project-cards">
    <div class="card">
      <h3>Portfolio Website</h3>
      <p>A responsive portfolio built with HTML and CSS</p>
      <div class="tags">
        <span>HTML</span>
        <span>CSS</span>
        <span>Flexbox</span>
      </div>
    </div>
    <div class="card">
      <h3>Landing Page</h3>
      <p>Modern landing page with smooth animations</p>
      <div class="tags">
        <span>HTML</span>
        <span>CSS</span>
      </div>
    </div>
    <div class="card">
      <h3>Blog Design</h3>
      <p>Clean blog layout with typography focus</p>
      <div class="tags">
        <span>HTML</span>
        <span>CSS</span>
      </div>
    </div>
  </div>
</section>
```

Style the cards:
```css
.project-cards {
  display: flex;
  gap: 24px;
  margin-top: 30px;
}

.card {
  flex: 1;
  background-color: #334155;
  padding: 30px;
  border-radius: 12px;
  border: 1px solid #475569;
  transition: transform 0.3s ease;
}

.card:hover {
  transform: translateY(-5px);
  border-color: #38bdf8;
}

.card h3 {
  color: #38bdf8;
  margin-bottom: 12px;
}

.tags {
  display: flex;
  gap: 10px;
  margin-top: 16px;
}

.tags span {
  background-color: #475569;
  padding: 6px 12px;
  border-radius: 4px;
  font-size: 12px;
  color: #cbd5e1;
}
```

### Task 3: Experiment with Flexbox Properties (30 min)
Try different combinations:
1. Change `flex-direction` to `column` on `.project-cards`
2. Try `justify-content: space-between` vs `space-around`
3. Add `align-items: stretch` to make cards equal height
4. Use `gap` property instead of margins

## Review Checklist
- [ ] Navigation uses Flexbox for horizontal layout
- [ ] Navigation items are properly spaced
- [ ] Project cards are displayed in a row
- [ ] Cards have equal width (flex: 1)
- [ ] Hover effects work on cards and navigation
- [ ] All items are properly aligned

## Next Lesson Preview
**Lesson 5**: Advanced Flexbox (wrap, grow/shrink) and image gallery

```bash
git checkout lesson-05
```
