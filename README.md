# Jai Krishna Pathakamudi — Developer Portfolio

[![GitHub Pages](https://img.shields.io/badge/Live-GitHub%20Pages-c8ff00?style=flat-square&logo=github)](https://jaikrishna-pathakamudi.github.io/portfolio)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)](CONTRIBUTING.md)

> **A premium, futuristic developer portfolio** — Terminal × Luxury Editorial dark aesthetic with custom cursor, scroll animations, typing effects, skill marquee, and a fully illustrated SVG profile card.

---

## ✨ Live Preview

🔗 **[View Live Portfolio →](https://jaikrishna-pathakamudi.github.io/portfolio)**

---

## 📸 Sections

| Section | Description |
|---|---|
| **Hero** | Animated name, typing roles, stats counter, scroll indicator |
| **Marquee** | Smooth infinite tech-stack ticker |
| **About** | Illustrated SVG portrait card with skill bars + info table |
| **Skills** | 4-category grid with hover slide-right chip interactions |
| **Projects** | 6 horizontal project rows with left-border reveal animation |
| **Certifications** | 10 credential cards with top-border sweep on hover |
| **Resume** | Download section with giant typographic anchor |
| **Contact** | Full contact form + info panel with live validation |
| **Footer** | Clean footer with social links |

---

## 🚀 Features

- **Custom Cursor** — Acid-green lerp trailing ring cursor with `mix-blend-mode: difference`
- **Scroll Progress Bar** — Acid-green top progress indicator
- **Typing Animation** — Cycles through 5 developer roles
- **Scroll Reveal** — Left, right, and up reveal animations using IntersectionObserver
- **Counter Animation** — Stats count up on viewport entry
- **Active Nav Tracking** — Section-aware navigation highlighting
- **Animated Marquee** — Pauseable infinite ticker strip
- **SVG Profile Card** — Fully illustrated portrait with orbit rings, tech badges, skill bars, and code snippet
- **Contact Form** — Client-side validation with animated success/error states
- **Background Effects** — Noise overlay, scanlines, dot grid, parallax hero text
- **Zero Dependencies** — Pure HTML, CSS, JavaScript — no frameworks, no build step
- **SEO Optimized** — Meta tags, Open Graph, semantic HTML
- **Fully Responsive** — Mobile-first with hamburger drawer navigation
- **Accessible** — ARIA labels, `aria-live`, `prefers-reduced-motion` support
- **Resume Download** — Direct PDF download wired to `Jai_Krishna_Pathakamudi_Resume.pdf`

---

## 🎨 Design System

| Token | Value | Usage |
|---|---|---|
| `--acid` | `#c8ff00` | Primary accent — CTAs, borders, highlights |
| `--ice` | `#00f0ff` | Secondary — links, TensorFlow badge |
| `--plasma` | `#be5bff` | Tertiary — JS skill bar, badge |
| `--gold` | `#f5c842` | Quaternary — batch year, SQL bar |
| `--paper` | `#0d0d0f` | Base background |
| `--paper2` | `#111116` | Elevated surfaces |
| `--paper3` | `#16161d` | Card interiors |
| **Bebas Neue** | Display | Hero name, section titles, stats |
| **Instrument Serif** | Serif italic | Subheadings, decorative text |
| **Space Mono** | Monospace | Labels, nav, code elements |
| **DM Sans** | Body | Paragraphs, descriptions |

---

## 📁 Project Structure

```
portfolio/
├── index.html                        # Main portfolio file (single-page)
├── Jai_Krishna_Pathakamudi_Resume.pdf # Resume (must stay in same folder)
├── README.md                         # Project documentation
├── LICENSE                           # MIT License
├── .gitignore                        # Git ignore rules
├── CONTRIBUTING.md                   # Contribution guidelines
└── CHANGELOG.md                      # Version history
```

> ⚠️ **Important:** `index.html` and `Jai_Krishna_Pathakamudi_Resume.pdf` **must be in the same directory** for the resume download button to work.

---

## 🛠️ Local Setup

No build tools or installations required.

### Option 1 — Open directly
```bash
# Clone the repo
git clone https://github.com/jaikrishna-pathakamudi/portfolio.git

# Navigate into it
cd portfolio

# Open in browser
open index.html        # macOS
start index.html       # Windows
xdg-open index.html    # Linux
```

### Option 2 — Local server (recommended for best experience)
```bash
# Python 3
python -m http.server 3000

# Node.js (npx)
npx serve .

# VS Code
# Install "Live Server" extension → Right-click index.html → "Open with Live Server"
```
Then visit `http://localhost:3000`

---

## 🌐 Deploy to GitHub Pages

1. Push this repository to GitHub
2. Go to **Settings → Pages**
3. Under **Source**, select `main` branch and `/ (root)` folder
4. Click **Save**
5. Your site will be live at `https://<your-username>.github.io/<repo-name>`

> **Tip:** Name the repo `<your-username>.github.io` to get a root domain URL like `https://jaikrishna-pathakamudi.github.io`

---

## 🔧 Customisation Guide

### Update personal info
All content is in `index.html`. Search for these markers:

| What to change | Search for |
|---|---|
| Name | `JAI KRISHNA` |
| Email | `pathakamudijaikrishna@gmail.com` |
| Phone | `+91 93929 58289` |
| LinkedIn | `pathakamudi-jai-krishna-485430344` |
| GitHub | `jaikrishna-pathakamudi` |
| Projects | `proj-item` |
| Certifications | `cert-card` |

### Change accent color
Find `--acid: #c8ff00;` in the `:root` block and replace with your preferred color.

### Add/replace resume
Replace `Jai_Krishna_Pathakamudi_Resume.pdf` with your new PDF.  
Update the filename in the `href` and `download` attributes of the resume button:
```html
<a href="YOUR_RESUME.pdf" download="YOUR_RESUME.pdf" class="btn-acid">
```

---

## 📊 Performance

| Metric | Score |
|---|---|
| No external JS libraries | ✅ Zero dependencies |
| Fonts | Google Fonts (4 families) |
| Images | Inline SVG only — no external images |
| CSS | Single `<style>` block, ~750 lines |
| JS | Single `<script>` block, ~80 lines |
| Total file size | ~88 KB (HTML) + ~12 KB (PDF) |

---

## 🤝 Contributing

Contributions, issues and feature requests are welcome!  
See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

---

## 📄 License

This project is licensed under the **MIT License** — see [LICENSE](LICENSE) for details.

---

## 👤 Author

**Jai Krishna Pathakamudi**

- 🌐 Portfolio: [jaikrishna-pathakamudi.github.io/portfolio](https://jaikrishna-pathakamudi.github.io/portfolio)
- 💼 LinkedIn: [pathakamudi-jai-krishna-485430344](https://linkedin.com/in/pathakamudi-jai-krishna-485430344)
- 🐱 GitHub: [@jaikrishna-pathakamudi](https://github.com/jaikrishna-pathakamudi)
- 📧 Email: [pathakamudijaikrishna@gmail.com](mailto:pathakamudijaikrishna@gmail.com)

---

<p align="center">
  Made with ❤️ by <strong>Jai Krishna Pathakamudi</strong> · © 2025
</p>
