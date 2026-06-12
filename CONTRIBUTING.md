# Contributing to Jai Krishna's Portfolio

First off, thank you for considering contributing! 🎉

This is a personal portfolio project, but suggestions, bug reports, and improvements are welcome.

---

## 📋 Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How Can I Contribute?](#how-can-i-contribute)
- [Development Setup](#development-setup)
- [Pull Request Process](#pull-request-process)
- [Style Guidelines](#style-guidelines)

---

## Code of Conduct

This project follows a simple rule: **be respectful and constructive**.  
Any abusive, harassing, or harmful behaviour will not be tolerated.

---

## How Can I Contribute?

### 🐛 Reporting Bugs

If you find a visual glitch, broken link, or JavaScript error:

1. Check [existing issues](https://github.com/jaikrishna-pathakamudi/portfolio/issues) first
2. Open a new issue with:
   - **Title:** Clear, one-line description
   - **Browser & OS:** e.g. Chrome 124 on Windows 11
   - **Steps to reproduce**
   - **Expected vs actual behaviour**
   - **Screenshot** (if applicable)

### 💡 Suggesting Enhancements

Have an idea for a better animation, new section, or UX improvement?

1. Open an issue with the label `enhancement`
2. Describe the improvement and why it adds value
3. Include mockups or references if possible

### 🔧 Submitting Code Changes

Suitable contributions include:
- Bug fixes (broken links, JS errors, layout issues)
- Accessibility improvements (ARIA, keyboard nav, contrast)
- Performance improvements
- Mobile responsiveness fixes
- Typo corrections in content

Please do **not** submit PRs that:
- Change personal information (name, email, projects, certifications)
- Replace the design aesthetic significantly
- Add external dependencies without discussion

---

## Development Setup

No build tools required — it's a plain static site.

```bash
# 1. Fork the repository on GitHub

# 2. Clone your fork
git clone https://github.com/YOUR-USERNAME/portfolio.git
cd portfolio

# 3. Open in browser or use a local server
npx serve .
# or
python -m http.server 3000

# 4. Create a feature branch
git checkout -b fix/your-fix-name
```

---

## Pull Request Process

1. **Branch naming:** use `fix/`, `feat/`, or `chore/` prefixes  
   e.g. `fix/mobile-nav-overflow`, `feat/dark-mode-toggle`

2. **Commit messages:** use clear, present-tense messages  
   e.g. `Fix hamburger menu z-index on iOS Safari`

3. **Test across browsers:** Chrome, Firefox, Safari (at minimum)

4. **Test responsiveness:** desktop (1280px+), tablet (768px), mobile (375px)

5. **Open the PR** against the `main` branch with:
   - What was changed and why
   - Screenshots of before/after (for visual changes)

6. PRs will be reviewed within a few days.

---

## Style Guidelines

### HTML
- Use semantic elements (`<section>`, `<article>`, `<nav>`, `<footer>`)
- Add `aria-label` to interactive elements without visible text
- Keep indentation at 2 spaces

### CSS
- Use CSS custom properties (`var(--acid)`, etc.) — never hardcode colours
- Mobile styles inside `@media(max-width:...)` blocks at the bottom
- Class names: `kebab-case`

### JavaScript
- Vanilla JS only — no libraries
- Use `const`/`let`, never `var`
- Comment non-obvious logic

---

## Questions?

Open an issue or reach out at [pathakamudijaikrishna@gmail.com](mailto:pathakamudijaikrishna@gmail.com)

---

*Thank you for helping make this portfolio better!* 🚀
