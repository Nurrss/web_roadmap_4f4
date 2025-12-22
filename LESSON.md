# Lesson 3: Images, Typography & Lists

**Duration**: 3 hours
**Difficulty**: Beginner

## Learning Objectives
- [ ] Add and optimize images with proper HTML
- [ ] Use web fonts (Google Fonts)
- [ ] Create and style lists (ordered/unordered)
- [ ] Build an "About Me" section with profile photo
- [ ] Handle Git merge conflicts

## Part 1: Theory (40 minutes)

### Images in HTML
```html
<img src="images/photo.jpg" alt="Description of image" width="300">
<figure>
  <img src="images/photo.jpg" alt="Description">
  <figcaption>Caption text here</figcaption>
</figure>
```

**Best practices**:
- Always include `alt` text for accessibility
- Use relative paths: `images/photo.jpg`
- Optimize images (< 200KB for web)
- Use figure/figcaption for images with captions

### Web Fonts (Google Fonts)
```html
<!-- In <head> -->
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
```

```css
body {
  font-family: 'Inter', sans-serif;
}
```

### Lists
```html
<!-- Unordered list (bullets) -->
<ul>
  <li>Item 1</li>
  <li>Item 2</li>
</ul>

<!-- Ordered list (numbers) -->
<ol>
  <li>First step</li>
  <li>Second step</li>
</ol>
```

## Part 2: Practice (2 hours)

### Task 1: Add Profile Image (30 min)
1. Create a placeholder profile image or use your own
2. Save it in `images/profile.jpg`
3. Update the About section:

```html
<section id="about">
  <h2>About Me</h2>
  <figure>
    <img src="images/profile.jpg" alt="Your Name - Profile Photo" width="300">
  </figure>
  <p>I build beautiful websites and solve problems with code.</p>
</section>
```

4. Style the image:
```css
figure {
  text-align: center;
  margin-bottom: 20px;
}

figure img {
  border-radius: 50%;  /* Circular image */
  border: 4px solid #38bdf8;
  max-width: 200px;
  height: auto;
}
```

### Task 2: Add Google Font (20 min)
1. Visit [Google Fonts](https://fonts.google.com/)
2. Choose a font (recommended: Inter, Poppins, or Roboto)
3. Add the link to your HTML `<head>`
4. Update CSS:
```css
body {
  font-family: 'Inter', sans-serif;
}
```

### Task 3: Create Skills List (30 min)
```html
<section id="skills">
  <h2>My Skills</h2>
  <ul>
    <li>HTML5 - Semantic markup</li>
    <li>CSS3 - Styling and layouts</li>
    <li>Git - Version control</li>
    <li>Problem solving</li>
  </ul>
</section>
```

Style the list:
```css
section ul {
  list-style: none;
  padding: 0;
}

section li {
  background-color: #334155;
  padding: 15px 20px;
  margin-bottom: 10px;
  border-radius: 8px;
  border-left: 4px solid #38bdf8;
}
```

### Task 4: Practice Git Merge (30 min)
Create a feature branch, make changes, and practice merging:

```bash
git checkout -b feature/add-profile-image
# Make changes...
git add .
git commit -m "feat: add profile image and about section"

git checkout -b feature/add-skills-list
# Make changes...
git add .
git commit -m "feat: add skills list with custom styling"

git checkout main
git merge feature/add-profile-image
git merge feature/add-skills-list
```

## Review Checklist
- [ ] Profile image displays correctly
- [ ] Image is styled (circular with border)
- [ ] Web font is loaded and applied
- [ ] Skills list is styled with custom bullets
- [ ] Practiced Git branching and merging

## Next Lesson Preview
**Lesson 4**: Flexbox layouts and navigation design

```bash
git checkout lesson-04
```
