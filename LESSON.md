# Lesson 7: Responsive Design + Mobile-first

**Duration**: 3 hours
**Difficulty**: Intermediate

## Learning Objectives
- [ ] Understand responsive design principles
- [ ] Master CSS media queries
- [ ] Implement mobile-first design approach
- [ ] Use responsive units (rem, em, %, vw, vh)
- [ ] Make navigation responsive with hamburger menu concept
- [ ] Test across different screen sizes

## Part 1: Theory (30 minutes)

### What is Responsive Design?
Responsive design ensures your website looks good and functions well on all devices - from phones to tablets to desktops.

### Mobile-First Approach
Start with mobile styles as the base, then add complexity for larger screens:

```css
/* Mobile styles (base) - NO media query needed */
.container {
  padding: 20px;
  width: 100%;
}

/* Tablet and up */
@media (min-width: 768px) {
  .container {
    padding: 40px;
    max-width: 720px;
  }
}

/* Desktop and up */
@media (min-width: 1024px) {
  .container {
    max-width: 960px;
  }
}
```

### Common Breakpoints
```css
/* Mobile: default (no media query) */
/* Tablet: 768px and up */
/* Desktop: 1024px and up */
/* Large Desktop: 1280px and up */

@media (min-width: 768px) { /* Tablet */ }
@media (min-width: 1024px) { /* Desktop */ }
@media (min-width: 1280px) { /* Large Desktop */ }
```

### Responsive Units
```css
/* Relative to font size */
.element {
  padding: 1rem;     /* Relative to root font-size (usually 16px) */
  margin: 2em;       /* Relative to element's font-size */
}

/* Relative to viewport */
.hero {
  height: 100vh;     /* 100% of viewport height */
  width: 100vw;      /* 100% of viewport width */
  font-size: 5vw;    /* 5% of viewport width */
}

/* Percentage */
.column {
  width: 50%;        /* 50% of parent width */
}
```

### Media Query Syntax
```css
/* Min-width (mobile-first) */
@media (min-width: 768px) {
  /* Styles for screens 768px and wider */
}

/* Max-width (desktop-first) */
@media (max-width: 767px) {
  /* Styles for screens up to 767px */
}

/* Range */
@media (min-width: 768px) and (max-width: 1023px) {
  /* Styles for tablet only */
}
```

## Part 2: Practice (2 hours)

### Task 1: Make Grid Layout Responsive (45 min)
Update your CSS Grid layout to work on mobile:

```css
/* Mobile-first: single column by default */
.grid-layout {
  display: grid;
  grid-template-areas:
    "header"
    "main"
    "sidebar"
    "footer";
  grid-template-columns: 1fr;
  min-height: 100vh;
}

/* Tablet and up: show sidebar */
@media (min-width: 768px) {
  .grid-layout {
    grid-template-areas:
      "header header"
      "sidebar main"
      "footer footer";
    grid-template-columns: 250px 1fr;
  }
}
```

### Task 2: Responsive Navigation (45 min)
Make navigation stack on mobile:

```css
/* Mobile: stacked navigation */
.navbar {
  flex-direction: column;
  padding: 20px;
}

.nav-links {
  flex-direction: column;
  gap: 10px;
  width: 100%;
}

.nav-links a {
  width: 100%;
  text-align: center;
}

/* Desktop: horizontal navigation */
@media (min-width: 768px) {
  .navbar {
    flex-direction: row;
    justify-content: space-between;
    padding: 20px 40px;
  }

  .nav-links {
    flex-direction: row;
    gap: 30px;
    width: auto;
  }

  .nav-links a {
    width: auto;
  }
}
```

### Task 3: Responsive Typography (30 min)
Use fluid typography with clamp():

```css
/* Mobile base */
body {
  font-size: 16px;
}

h1 {
  font-size: clamp(24px, 5vw, 48px);
  /* min: 24px, preferred: 5vw, max: 48px */
}

h2 {
  font-size: clamp(20px, 4vw, 32px);
}

p {
  font-size: clamp(16px, 2vw, 18px);
}
```

### Task 4: Responsive Images and Gallery (30 min)
Ensure images scale properly:

```css
/* Images responsive by default */
img {
  max-width: 100%;
  height: auto;
}

/* Gallery: 1 column mobile, 2 tablet, 3 desktop */
.gallery-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 20px;
}

@media (min-width: 768px) {
  .gallery-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (min-width: 1024px) {
  .gallery-grid {
    grid-template-columns: repeat(3, 1fr);
  }
}
```

### Task 5: Hide Sidebar on Mobile (15 min)
```css
/* Hide sidebar on mobile */
.sidebar {
  display: none;
}

@media (min-width: 768px) {
  .sidebar {
    display: block;
  }
}
```

### Task 6: Test Responsiveness
1. Open DevTools (F12)
2. Click device toolbar icon
3. Test on different device sizes:
   - iPhone SE (375px)
   - iPad (768px)
   - Desktop (1024px+)
4. Check that:
   - Layout doesn't break
   - Text is readable
   - Navigation is usable
   - Images don't overflow

## Review Checklist
- [ ] Layout adapts to mobile, tablet, and desktop
- [ ] Navigation is usable on all screen sizes
- [ ] Typography scales appropriately
- [ ] Images are responsive
- [ ] Sidebar hidden on mobile, visible on desktop
- [ ] No horizontal scrolling on mobile
- [ ] Tested in browser DevTools at multiple sizes

## Next Lesson Preview
**Lesson 8**: Polish with transitions, shadows, and deploying to GitHub Pages

```bash
git checkout lesson-08
```
