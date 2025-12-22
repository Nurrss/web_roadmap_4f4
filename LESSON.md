# Lesson 1: HTML Basics + CSS Styling + Git Fundamentals

**Duration**: 3 hours
**Difficulty**: Beginner

## Learning Objectives

By the end of this lesson, you will:
- [ ] Understand HTML document structure
- [ ] Create headings, paragraphs, and basic text elements
- [ ] Link CSS to HTML
- [ ] Apply colors, fonts, and basic styling
- [ ] Initialize a Git repository
- [ ] Make your first commit
- [ ] See your styled page in a browser

## Why This Matters

You're building a **real portfolio website** that you'll publish to the internet by Lesson 8. This lesson creates the foundation - your homepage header with your name and tagline, styled beautifully.

---

## Part 1: Theory (45 minutes)

### HTML Document Structure

Every HTML page needs this basic structure:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My Portfolio</title>
  <link rel="stylesheet" href="css/style.css">
</head>
<body>
  <!-- Your content goes here -->
</body>
</html>
```

**What each part does**:
- `<!DOCTYPE html>` - Tells browser this is HTML5
- `<html lang="en">` - Root element, language is English
- `<head>` - Metadata (info about the page, not visible)
- `<meta charset="UTF-8">` - Character encoding (supports all languages)
- `<meta name="viewport"...>` - Makes site work on mobile
- `<title>` - Shows in browser tab
- `<link rel="stylesheet">` - Connects CSS file
- `<body>` - All visible content goes here

### HTML Text Elements

```html
<h1>Main Heading</h1>          <!-- Biggest heading, use once per page -->
<h2>Subheading</h2>             <!-- Second level heading -->
<p>This is a paragraph.</p>     <!-- Regular text -->
<strong>Bold text</strong>      <!-- Important text (bold) -->
<em>Italic text</em>            <!-- Emphasized text (italic) -->
```

**Heading hierarchy**: Always start with `<h1>` and go in order: h1 → h2 → h3. Never skip levels!

### CSS Basics

CSS (Cascading Style Sheets) makes your page look good.

**Syntax**:
```css
selector {
  property: value;
  property: value;
}
```

**Example**:
```css
body {
  background-color: #f0f0f0;
  font-family: Arial, sans-serif;
}

h1 {
  color: #2c3e50;
  font-size: 48px;
}
```

**Colors**: You can use names (`red`, `blue`) or hex codes (`#ff0000`, `#0000ff`).
**Fonts**: Always provide fallbacks: `font-family: 'Helvetica', Arial, sans-serif;`

### Git Basics

Git tracks changes to your code over time.

```bash
git init                    # Start tracking this folder
git status                  # See what changed
git add .                   # Stage all changes
git commit -m "message"     # Save snapshot with description
```

**Why use Git?**
- Undo mistakes easily
- See history of all changes
- Collaborate with others
- Required for deploying to GitHub Pages

---

## Part 2: Practice (2 hours)

### Task 1: Set Up Your Project (15 min)

**Goal**: Create the basic file structure.

1. Open your text editor (VS Code)
2. Create these files and folders:

```
my-portfolio/
├── index.html
├── css/
│   └── style.css
└── images/
```

3. Open `index.html` and type (don't copy-paste! typing helps you learn):

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My Portfolio</title>
  <link rel="stylesheet" href="css/style.css">
</head>
<body>

</body>
</html>
```

4. Save the file
5. Open `index.html` in your browser (double-click or right-click → Open With → Browser)

**Checkpoint**: You should see a blank white page. Check the browser tab - it should say "My Portfolio".

---

### Task 2: Add Your Homepage Header (20 min)

**Goal**: Add your name, title, and a short description.

1. Inside `<body>`, add:

```html
<body>
  <h1>Your Name</h1>
  <p>Web Developer | Designer | Creative Thinker</p>
  <p>I build beautiful websites and solve problems with code.</p>
</body>
```

**Replace "Your Name" with your actual name!**

2. Refresh your browser

**Checkpoint**: You should see your text, but it looks plain and boring. Let's fix that with CSS!

---

### Task 3: Style Your Header (30 min)

**Goal**: Make it look professional with colors and fonts.

1. Open `css/style.css`
2. Add this CSS (read the comments!):

```css
/* Reset default browser styles */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

/* Style the body */
body {
  background-color: #0f172a;  /* Dark blue background */
  color: #e2e8f0;             /* Light gray text */
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  padding: 40px;
  line-height: 1.6;
}

/* Style the main heading */
h1 {
  color: #38bdf8;             /* Bright blue */
  font-size: 48px;
  margin-bottom: 16px;
  font-weight: 700;
}

/* Style paragraphs */
p {
  font-size: 20px;
  margin-bottom: 12px;
  color: #94a3b8;             /* Muted gray */
}
```

3. Save and refresh your browser

**Checkpoint**: Your page should now have:
- Dark blue background
- Bright blue heading
- Gray text for paragraphs
- Better spacing

---

### Task 4: Customize Your Design (25 min)

**Goal**: Make it your own! Experiment with different styles.

**Try these experiments** (change one at a time and see what happens):

1. **Change colors**:
   ```css
   h1 {
     color: #f97316;  /* Orange */
   }
   ```

2. **Change background**:
   ```css
   body {
     background-color: #1e1e1e;  /* Darker */
   }
   ```

3. **Change font size**:
   ```css
   h1 {
     font-size: 64px;  /* Bigger! */
   }
   ```

4. **Add text shadow**:
   ```css
   h1 {
     text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);
   }
   ```

5. **Center everything**:
   ```css
   body {
     text-align: center;
   }
   ```

**Your challenge**: Create a unique color scheme that represents you!

**Color palette ideas**:
- Professional: `#2c3e50` (dark blue) + `#ecf0f1` (light gray)
- Vibrant: `#e74c3c` (red) + `#3498db` (blue) + `#f39c12` (orange)
- Minimal: `#000000` (black) + `#ffffff` (white)
- Nature: `#27ae60` (green) + `#f39c12` (orange)

**Find colors**: Use [Coolors.co](https://coolors.co) or [ColorHunt.co](https://colorhunt.co)

**Checkpoint**: Your page should look unique and reflect your personality!

---

### Task 5: Learn Git (30 min)

**Goal**: Save your work with Git.

1. Open your terminal/command prompt
2. Navigate to your project folder:
   ```bash
   cd path/to/my-portfolio
   ```

3. Initialize Git:
   ```bash
   git init
   ```

4. Check status (see what files are untracked):
   ```bash
   git status
   ```
   You should see `index.html`, `css/style.css` in red (untracked).

5. Add files to staging:
   ```bash
   git add .
   ```

6. Check status again:
   ```bash
   git status
   ```
   Now files should be green (staged).

7. Commit with a message:
   ```bash
   git commit -m "feat: create homepage header with styling"
   ```

8. See your commit history:
   ```bash
   git log
   ```

**Checkpoint**: You should see your commit with the message!

---

## Part 3: Debugging Challenge (20 min)

**Your turn to fix broken code!**

This HTML has 5 errors. Can you find and fix them?

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>My Portfolio
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <h1>Welcome to My Portfolio
  <p>I am a web developer.</p>
  <h3>My Skills</h3>
</body>
```

**Hints**:
- Missing closing tag?
- Wrong file path?
- Skipped heading level?
- Missing lang attribute?

<details>
<summary>Click to see answers</summary>

**Errors**:
1. Missing `lang="en"` in `<html>` tag
2. Missing closing `</title>` tag
3. Wrong CSS path (should be `css/style.css`)
4. Missing closing `</h1>` tag
5. Heading hierarchy broken (h1 → h3, should be h1 → h2)

**Fixed code**:
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>My Portfolio</title>
  <link rel="stylesheet" href="css/style.css">
</head>
<body>
  <h1>Welcome to My Portfolio</h1>
  <p>I am a web developer.</p>
  <h2>My Skills</h2>
</body>
```
</details>

---

## Review Checklist

Before moving to Lesson 2, verify:

- [ ] `index.html` has proper DOCTYPE and structure
- [ ] CSS file is linked correctly (`css/style.css`)
- [ ] Page has at least one `<h1>` and two `<p>` tags
- [ ] Colors and fonts are customized
- [ ] Page displays correctly in browser
- [ ] Git repository initialized
- [ ] First commit made with good message
- [ ] You understand what each line of code does

---

## Common Mistakes to Avoid

1. **Forgetting closing tags**: Every `<tag>` needs `</tag>`
2. **Wrong file paths**: CSS in `css/` folder, so use `css/style.css`
3. **Multiple h1 tags**: Only use one `<h1>` per page
4. **Not saving files**: Always save before refreshing browser
5. **Vague commit messages**: "Update" is bad, "Add homepage header" is good

---

## Homework (Optional)

1. **Add more content**: Add 2-3 more paragraphs about yourself
2. **Experiment with fonts**: Try Google Fonts (we'll learn this in Lesson 3)
3. **Show someone**: Share your page with a friend or family member
4. **Make 3 more commits**: Practice Git workflow

---

## Next Lesson Preview

In **Lesson 2**, you'll learn:
- Semantic HTML (header, nav, main, footer)
- Box model (margin, padding, border)
- Git branching and merging
- Create a multi-section page structure

---

## Need Help?

- **VS Code not working?** Try restarting it
- **CSS not loading?** Check file path: `href="css/style.css"`
- **Git errors?** Make sure you're in the right folder
- **Questions?** Ask your teacher or classmates!

---

## Resources

- [MDN HTML Basics](https://developer.mozilla.org/en-US/docs/Learn/Getting_started_with_the_web/HTML_basics)
- [MDN CSS Basics](https://developer.mozilla.org/en-US/docs/Learn/Getting_started_with_the_web/CSS_basics)
- [Git Handbook](https://guides.github.com/introduction/git-handbook/)
- [HTML Color Codes](https://htmlcolorcodes.com/)

---

**Congratulations! You just built your first styled web page and learned Git basics!** 🎉

Save this file and move to Lesson 2 when ready:
```bash
git checkout lesson-02
```
