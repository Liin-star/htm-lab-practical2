# 👕 Clothing Materials Guide  

A **multi-page HTML5 website** exploring the history, properties, and sustainability of clothing fabrics. The site demonstrates **semantic structure**, **multimedia integration**, and **accessibility best practices**, making it both informative and technically robust.  

This project was developed as part of a **Web Development practical assignment (2025)** and serves as a showcase of modern HTML5 capabilities.  

---

## 📂 Project Structure  

clothing-materials-guide/
│
├── index.html # Home page — overview of fabrics
├── about.html # About Fabrics — history, types, and categories
├── media.html # Fabrics Guide — responsive images, video, audio, captions
├── extras.html # Material Data — tables, metrics, and interactive content
│
└── assets/
├── images/ # Fabric photos, responsive hero images
├── video/ # Fabric showcase video (MP4, optional WebM fallback)
├── audio/ # Fabric properties narration (MP3 + OGG)
└── captions/ # Video captions file (WebVTT format)

---

## ✨ Key Features  

### 🖥 Semantic HTML5  
- Proper use of `<header>`, `<main>`, `<article>`, `<section>`, `<aside>`, `<footer>`.  
- Navigation menus with `aria-label` for screen readers.  
- Skip-to-content links for keyboard accessibility.  

### 🎨 Multimedia  
- **Responsive images** with `<picture>` for optimized display across devices.  
- **Video player** supporting multiple formats with captions (`.vtt`) for accessibility.  
- **Audio guide** with multiple formats (`.mp3`, `.ogg`) for compatibility.  

### ♿ Accessibility  
- Descriptive `alt` text for all images.  
- Captions for video content.  
- ARIA roles and labels for improved screen reader support.  
- Inclusive use of `<abbr>`, `<time>`, `<blockquote>`, `<kbd>`, `<samp>`, and `<mark>`.  

### 📊 Data & Interactivity  
- **Tables** with `<thead>`, `<tbody>`, `<tfoot>` for structured textile data.  
- **Progress** and **meter** elements for sustainability metrics.  
- **Details/summary** for collapsible FAQs.  
- **Dialog** for important notices and care instructions.  

---

## 🚀 Getting Started  

### Prerequisites  
- Any modern web browser (Chrome, Firefox, Safari, Edge).  
- No server setup required — purely static HTML.  

### Run Locally  
1. Clone the repository or download the ZIP.  
2. Open `index.html` in your browser.  
3. Navigate via the top menu (Home, About Fabrics, Fabrics Guide, Material Data).  

---

## 📖 Page Overview  

- **Home (`index.html`)**  
  Introduces the project, importance of fabric properties, and navigation hints.  

- **About Fabrics (`about.html`)**  
  Covers textile history, natural vs. synthetic fibers, and construction methods.  

- **Fabrics Guide (`media.html`)**  
  Features responsive images, a video with captions, and an audio narration.  

- **Material Data (`extras.html`)**  
  Provides comparative fabric tables, sustainability metrics, and interactive Q&A.  

---

## 🧵 Technical Highlights  

- Demonstrates **cross-browser media fallback** with MP4/WebM (video) and MP3/OGG (audio).  
- Uses **WebVTT captions** for video accessibility.  
- Ensures **responsive images** via `<picture>` and `srcset`.  
- Employs **HTML5-only solutions** — no external CSS/JS frameworks.  

---
## 🎨 CSS3 Styling (Lab 2)

This project adds a modern CSS3 layer to the HTML5 practical:

- `assets/css/styles.css` contains:
  - Design tokens (CSS custom properties), dark mode, reduced motion handling
  - Base reset, vertical rhythm, container sizing
  - Header/nav (flex), main grid (responsive content + sidebar)
  - Components: `.card`, responsive tables, media styling for `<picture>`, `<video>`, `<figcaption>`
  - Utilities: `.mt-2`, `.mb-3`, `.text-center`, `.visually-hidden`
  - Accessible focus & hover states and a subtle card hover animation

Design decisions:
- **Palette**: teal brand (`--brand: #0f766e`) with high-contrast foreground
- **Typography**: system UI stack for reliability and performance (no external fonts to reduce FOIT)
- **Spacing**: 5-step spacing scale (`--space-1`…`--space-5`)
- **Accessibility**: skip link visible on focus, strong focus outlines, captions, descriptive alt text, and `prefers-reduced-motion` handling

---

## 🐳 Docker: Build, Run & Publish

### Build (local)
From the repository root (where `Dockerfile` lives), run:
```bash



👩‍💻 Author

Developed by **Istar Abdille**

📧 Contact: istarabdille2050@gmail.com
