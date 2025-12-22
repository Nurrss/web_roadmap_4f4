# Web Development Roadmap - HTML & CSS Course

A comprehensive, project-based HTML and CSS curriculum for students aged 15-16. Students build a real portfolio website progressively over 10 lessons.

## Course Philosophy

- **Immediate Visual Results**: Students see styled pages from Day 1
- **One Cohesive Project**: Build a complete portfolio website that grows each lesson
- **Real Git Workflow**: Learn proper version control with branches, commits, and merges
- **Modern Best Practices**: Semantic HTML, Flexbox, CSS Grid, mobile-first responsive design
- **Live Deployment**: Students publish their work to the real internet
- **Hands-On Learning**: 70% practice, 30% theory

## Prerequisites

- Text editor (VS Code recommended)
- Modern web browser (Chrome/Firefox with DevTools)
- Git installed
- GitHub account
- Basic computer literacy

## Course Structure

### 10 Progressive Lessons

| Lesson | Topics | Duration | Outcome |
|--------|--------|----------|---------|
| 1 | HTML basics + CSS styling + Git init | 3h | Styled homepage header |
| 2 | Semantic HTML + Box model + Git branching | 3h | Multi-section page structure |
| 3 | Content & images + Typography + Git merging | 3h | About section with profile |
| 4 | Flexbox Part 1 + Navigation + DevTools | 3-4h | Professional navbar + cards |
| 5 | Flexbox Part 2 + Gallery layouts | 3-4h | Responsive project gallery |
| 6 | CSS Grid + Advanced layouts | 3-4h | Complex magazine-style layouts |
| 7 | Responsive design + Mobile-first | 4h | Fully responsive website |
| 8 | Polish + Deployment | 3-4h | Live website on internet |
| 9 | Forms + Interactivity | 3-4h | Working contact form |
| 10 | Best practices + Final polish | 4-5h | Professional portfolio |

**Total Time**: 32-38 hours (8-10 weeks at 4h/week)

## Getting Started

### For Students

1. **Clone this repository**:
   ```bash
   git clone git@github.com:Nurrss/web_roadmap_4f4.git
   cd web_roadmap_4f4
   ```

2. **Start with Lesson 1**:
   ```bash
   git checkout lesson-01
   ```

3. **Read the instructions**:
   Open `LESSON.md` in your lesson branch

4. **Complete the practice exercises**:
   Follow step-by-step instructions

5. **Move to next lesson**:
   ```bash
   git checkout lesson-02
   ```

### For Teachers

1. **Review each lesson branch** before class
2. **Check `LESSON.md`** for teaching notes and common mistakes
3. **Use `solution/`** folder as reference for code review
4. **Encourage peer code review** between students
5. **Track progress** using Git commits

## Git Workflow

Students learn proper version control:

```bash
# Starting a new feature
git checkout -b feature/add-navigation

# Making changes and committing
git add .
git commit -m "Add navigation bar with logo"

# Merging back to main
git checkout main
git merge feature/add-navigation
```

## Project Structure

```
my-portfolio/
├── index.html          # Main HTML file
├── css/
│   └── style.css      # All styles
├── images/            # Student images
│   ├── profile.jpg
│   └── projects/
├── .gitignore
└── README.md
```

## Lesson Branches

Each lesson is a separate branch containing:
- `LESSON.md` - Instructions, theory, and practice tasks
- `starter/` - Starting code (previous lesson's solution)
- `solution/` - Reference implementation
- `assets/` - Images and resources needed

## Assessment

Each lesson includes:
- **Checkpoint**: Teacher reviews code
- **Peer Review**: Students review each other's work
- **Debugging Challenge**: Fix intentionally broken code
- **Final Milestone**: Class presentation of deployed portfolio

## Learning Outcomes

By the end of this course, students will:
- ✅ Build responsive websites from scratch
- ✅ Use HTML5 semantic elements properly
- ✅ Style with modern CSS (Flexbox & Grid)
- ✅ Use Git for version control
- ✅ Deploy websites to the internet
- ✅ Debug using browser DevTools
- ✅ Follow web accessibility basics
- ✅ Write clean, organized code

## Tech Stack

- **HTML5** - Semantic markup
- **CSS3** - Modern styling (Flexbox, Grid, Custom Properties)
- **Git** - Version control
- **GitHub Pages** - Free hosting
- **VS Code** - Recommended editor

## Support Resources

- [MDN Web Docs](https://developer.mozilla.org/) - Best reference
- [CSS Tricks](https://css-tricks.com/) - Great tutorials
- [Can I Use](https://caniuse.com/) - Browser compatibility
- [GitHub Pages Guide](https://pages.github.com/) - Deployment help

## Contributing

Found a typo or want to improve a lesson? Submit a pull request!

## License

MIT License - Free for educational use

---

**Built with ❤️ for 4F4 Students**

Let's build something amazing together!
