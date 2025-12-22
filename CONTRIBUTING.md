# Contributing to Web Roadmap 4F4

Thank you for your interest in improving this course! This guide will help teachers and developers contribute effectively.

## How to Contribute

### Reporting Issues
- Found a bug in lesson code? Open an issue
- Spotted a typo? Open an issue or submit a PR
- Have a suggestion? Open an issue for discussion

### Improving Lessons

1. **Fork the repository**
2. **Create a feature branch** from the lesson you want to improve:
   ```bash
   git checkout lesson-03
   git checkout -b improve-lesson-03
   ```
3. **Make your changes**
4. **Test thoroughly** - Make sure code works in latest browsers
5. **Submit a pull request** targeting the specific lesson branch

### Adding New Lessons

If you want to add an advanced lesson (e.g., Lesson 11 - JavaScript Basics):

1. Create a new branch from main: `git checkout -b lesson-11`
2. Follow the lesson structure (see below)
3. Update main README with new lesson info
4. Submit PR for review

## Lesson Structure Standards

Each lesson branch must contain:

```
lesson-XX/
├── LESSON.md              # Main lesson content
├── starter/               # Starting point for students
│   ├── index.html
│   ├── css/
│   │   └── style.css
│   └── images/
├── solution/              # Complete reference solution
│   ├── index.html
│   ├── css/
│   │   └── style.css
│   └── images/
└── assets/                # Teaching resources
    ├── examples/
    └── screenshots/
```

### LESSON.md Format

```markdown
# Lesson X: [Title]

## Learning Objectives
- [ ] Objective 1
- [ ] Objective 2

## Theory (20-30% of lesson)
[Explanation with code examples]

## Practice Tasks (70-80% of lesson)
### Task 1: [Name]
**Goal**: [What students will build]

**Instructions**:
1. Step 1
2. Step 2

**Checkpoint**: [What to verify]

## Debugging Challenge
[Broken code for students to fix]

## Review Checklist
- [ ] Code works in Chrome/Firefox
- [ ] No console errors
- [ ] Meets accessibility basics
- [ ] Follows lesson requirements

## Additional Resources
- [Link 1]
- [Link 2]
```

## Code Quality Standards

### HTML
- Use semantic elements (header, nav, main, section, article, footer)
- Include proper DOCTYPE and meta tags
- Alt text for all images
- Proper heading hierarchy (h1 → h2 → h3)
- Indentation: 2 spaces

### CSS
- Mobile-first approach
- Use CSS custom properties for colors/spacing
- Consistent naming (BEM recommended but not required)
- Comments for complex sections
- Indentation: 2 spaces

### Git Commit Messages
Use conventional commits format:
- `feat: add lesson 5 flexbox exercises`
- `fix: correct typo in lesson 3 instructions`
- `docs: update README with new resources`
- `chore: update .gitignore`

## Testing Checklist

Before submitting a PR:
- [ ] Code runs without errors in Chrome
- [ ] Code runs without errors in Firefox
- [ ] Responsive design works on mobile (use DevTools)
- [ ] All images load correctly
- [ ] Instructions are clear and step-by-step
- [ ] Solution code matches instructions
- [ ] No spelling errors in markdown files

## Review Process

1. Submit PR with clear description
2. Maintainer reviews within 1 week
3. Address feedback if any
4. Merge when approved

## Questions?

Open an issue with the label `question` and we'll help!

## Code of Conduct

- Be respectful and constructive
- Focus on helping students learn
- Keep lessons age-appropriate (15-16 years)
- Avoid overly complex examples

---

Thank you for helping make this course better!
