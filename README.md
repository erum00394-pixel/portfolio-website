# Neshat Saeed — Full-Stack & Systems Developer Portfolio

A modern, responsive, high-performance portfolio website built with clean architectural minimalism, showcasing production-grade distributed systems, frontend engineering craft, and technical leadership.

🔗 **Live Preview:** [GitHub Pages Live Demo](https://erum00394-pixel.github.io/portfolio-website/)  
💻 **Repository:** [https://github.com/erum00394-pixel/portfolio-website](https://github.com/erum00394-pixel/portfolio-website)

---

## 🎨 Design System & Aesthetic: Cobalt Precision

- **Design Philosophy:** Clean light-mode architectural minimalism (Linear/Vercel style) on `#FFFFFF` / `#FAFBFF` surfaces with `1px solid #E2E8F0` hairline borders, `1280px` max-width, and subtle rounded corners.
- **Color Palette:**
  - **Primary:** Deep Cobalt (`#004AC6` / `#2563EB`) for focused CTAs and highlights.
  - **Secondary:** Electric Indigo (`#4B41E1`) for hover gradients and secondary badges.
  - **Live Status:** Emerald Teal (`#006058` / `#007B71`) for real-time uptime and availability indicators.
- **Typography:**
  - Headings: `Plus Jakarta Sans` (bold, geometric, authoritative)
  - Body: `Inter` (neutral, readable, optimized for long technical descriptions)
  - Code & Metrics: `JetBrains Mono` (monospaced data chips, metrics, and architecture specs)

---

## 📁 Project Structure

```
portfolio-website/
├── index.html              # Home page: Hero, interactive systems showcase, core metrics
├── projects.html           # Production Architecture Index: filterable project showcase
├── tech-stack.html         # Core competencies, distributed primitives, infrastructure
├── about.html              # Engineering principles, latency targets, and experience
├── contact.html            # Contact gateway, 1-click email copy, PGP key, socials
├── serve.ps1               # Lightweight standalone PowerShell HTTP web server
├── README.md               # Project documentation & setup guide
└── stitch_neshat_saeed_developer_portfolio/
    ├── cobalt_precision/   # Design tokens & system rules
    └── */                  # High-resolution UI screenshots & design references
```

---

## 🚀 Key Features

1. **Standalone Architecture**: Zero required dependencies or node_modules to run. Can be served by any static file server or opened directly in a browser.
2. **Interactive Showcase**:
   - Hero system carousel with auto-play, pause, and manual navigation.
   - Filterable project catalog (All, Systems, Full-Stack, etc.).
   - 1-click clipboard copy for email, PGP keys, and code snippets with live feedback.
3. **Responsive & Accessible**: Optimized for all device viewports from mobile smartphones to ultra-wide desktop displays.

---

## 💻 Running Locally

### Option 1: Using PowerShell (Windows)
Run the included standalone server:
```powershell
.\serve.ps1 -Port 8080
```
Then visit `http://localhost:8080` in your browser.

### Option 2: Python
```bash
python -m http.server 8080
```

### Option 3: Direct Browser Launch
Open `index.html` directly in any web browser.

---

## 👤 Author

- **Neshat Saeed** — Software Developer (Full-Stack & Distributed Systems)
- **GitHub**: [@erum00394-pixel](https://github.com/erum00394-pixel)
