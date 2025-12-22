# Lesson 5: Flexbox Part 2 + Gallery

**Duration**: 3 hours
**Difficulty**: Intermediate

## Learning Objectives
- [ ] Master flex-wrap for multi-line layouts
- [ ] Understand flex-grow, flex-shrink, and flex-basis
- [ ] Create responsive image galleries with Flexbox
- [ ] Use order property to reorder flex items
- [ ] Build complex layouts with nested Flexbox

## Part 1: Theory (30 minutes)

### Flex Wrap
By default, flex items try to fit on one line. `flex-wrap` allows items to wrap to multiple lines:

```css
.container {
  display: flex;
  flex-wrap: wrap;        /* nowrap | wrap | wrap-reverse */
}
```

### Flex Item Sizing (The Flex Property)
The `flex` property is shorthand for three properties:

```css
.item {
  flex: 1 1 200px;
  /* flex-grow | flex-shrink | flex-basis */
}
```

**Breaking it down**:
- `flex-grow`: How much the item should grow relative to others (default: 0)
- `flex-shrink`: How much the item should shrink (default: 1)
- `flex-basis`: Initial size before growing/shrinking (default: auto)

**Common patterns**:
```css
.equal-width {
  flex: 1;              /* Grow equally, basis auto */
}

.fixed-width {
  flex: 0 0 300px;      /* Don't grow or shrink, fixed 300px */
}

.flexible {
  flex: 1 1 200px;      /* Grow and shrink, start at 200px */
}
```

### The Order Property
Control the visual order of flex items without changing HTML:

```css
.first {
  order: -1;            /* Appears first */
}

.last {
  order: 1;             /* Appears last */
}
```

### Nested Flexbox
Flex items can also be flex containers:

```css
.outer {
  display: flex;
  gap: 20px;
}

.inner {
  display: flex;
  flex-direction: column;
}
```

## Part 2: Practice (2 hours)

### Task 1: Create Image Gallery (60 min)
Build a responsive image gallery that wraps to multiple rows:

```html
<section id="gallery">
  <h2>Project Gallery</h2>
  <div class="gallery-grid">
    <div class="gallery-item">
      <img src="images/project1.jpg" alt="Project 1">
      <div class="overlay">
        <h3>E-commerce Site</h3>
        <p>Modern shopping experience</p>
      </div>
    </div>
    <div class="gallery-item">
      <img src="images/project2.jpg" alt="Project 2">
      <div class="overlay">
        <h3>Dashboard UI</h3>
        <p>Data visualization</p>
      </div>
    </div>
    <div class="gallery-item">
      <img src="images/project3.jpg" alt="Project 3">
      <div class="overlay">
        <h3>Mobile App</h3>
        <p>iOS & Android design</p>
      </div>
    </div>
    <div class="gallery-item">
      <img src="images/project4.jpg" alt="Project 4">
      <div class="overlay">
        <h3>Blog Platform</h3>
        <p>Content management</p>
      </div>
    </div>
    <div class="gallery-item">
      <img src="images/project5.jpg" alt="Project 5">
      <div class="overlay">
        <h3>Social Network</h3>
        <p>Community platform</p>
      </div>
    </div>
    <div class="gallery-item">
      <img src="images/project6.jpg" alt="Project 6">
      <div class="overlay">
        <h3>Portfolio Site</h3>
        <p>Creative showcase</p>
      </div>
    </div>
  </div>
</section>
```

Style the gallery:
```css
.gallery-grid {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
  margin-top: 30px;
}

.gallery-item {
  flex: 1 1 calc(33.333% - 20px);
  min-width: 250px;
  position: relative;
  overflow: hidden;
  border-radius: 8px;
  aspect-ratio: 4/3;
}

.gallery-item img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.3s ease;
}

.gallery-item:hover img {
  transform: scale(1.1);
}

.overlay {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  background: linear-gradient(to top, rgba(15, 23, 42, 0.9), transparent);
  padding: 20px;
  transform: translateY(100%);
  transition: transform 0.3s ease;
}

.gallery-item:hover .overlay {
  transform: translateY(0);
}

.overlay h3 {
  color: #38bdf8;
  font-size: 18px;
  margin-bottom: 4px;
}

.overlay p {
  color: #cbd5e1;
  font-size: 14px;
}
```

### Task 2: Flexible Card Grid (30 min)
Update your project cards to wrap on smaller screens:

```css
.project-cards {
  display: flex;
  flex-wrap: wrap;
  gap: 24px;
  margin-top: 30px;
}

.card {
  flex: 1 1 300px;      /* Grow, shrink, min-width 300px */
  background-color: #334155;
  padding: 30px;
  border-radius: 12px;
}
```

### Task 3: Experiment with Flex Properties (30 min)
Create a test section to experiment:

```html
<section id="flex-demo">
  <h2>Flex Demo</h2>
  <div class="flex-container">
    <div class="flex-item grow-2">Grow: 2</div>
    <div class="flex-item grow-1">Grow: 1</div>
    <div class="flex-item grow-1">Grow: 1</div>
  </div>
</section>
```

```css
.flex-container {
  display: flex;
  gap: 16px;
  background-color: #334155;
  padding: 20px;
  border-radius: 8px;
}

.flex-item {
  background-color: #475569;
  padding: 20px;
  border-radius: 6px;
  text-align: center;
}

.grow-2 {
  flex: 2 1 0;          /* Takes 2x space */
}

.grow-1 {
  flex: 1 1 0;          /* Takes 1x space */
}
```

### Task 4: Reorder Elements (Optional Challenge)
Use the `order` property to display your navigation in a different order on certain conditions.

## Review Checklist
- [ ] Gallery wraps properly to multiple rows
- [ ] Gallery items maintain aspect ratio
- [ ] Hover effects show overlay information
- [ ] Cards wrap on smaller viewport widths
- [ ] Understand flex-grow, flex-shrink, flex-basis
- [ ] Experimented with different flex values

## Next Lesson Preview
**Lesson 6**: CSS Grid for two-dimensional layouts and advanced page structures

```bash
git checkout lesson-06
```
