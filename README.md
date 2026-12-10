# 🍹 JuiceVerse — Fresh Fruits. Fresh Juice. Fresh You.

<p align="center">
  <a href="https://1st-web-eta.vercel.app/">
    <img src="assets/hero-juice-3d.svg" alt="Fresh Juice Shop 3D Banner" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://1st-web-eta.vercel.app/"><img src="https://img.shields.io/badge/LIVE%20DEMO-Vercel-ff6b00?style=for-the-badge&amp;logo=vercel" alt="Live Demo" /></a>
  <a href="https://1st-web-eta.vercel.app/"><img src="https://img.shields.io/badge/HTML5-%2305110c?style=for-the-badge&amp;logo=html5&amp;logoColor=fff" alt="HTML5" /></a>
  <a href="https://1st-web-eta.vercel.app/"><img src="https://img.shields.io/badge/CSS3-%2305110c?style=for-the-badge&amp;logo=css3&amp;logoColor=fff" alt="CSS3" /></a>
  <a href="https://1st-web-eta.vercel.app/"><img src="https://img.shields.io/badge/JavaScript-%23ff6b00?style=for-the-badge&amp;logo=javascript&amp;logoColor=fff" alt="JavaScript" /></a>
  <a href="https://1st-web-eta.vercel.app/"><img src="https://img.shields.io/badge/Responsive%20UI-%2305110c?style=for-the-badge" alt="Responsive UI" /></a>
  <a href="https://1st-web-eta.vercel.app/"><img src="https://img.shields.io/badge/MIT%20License-%23ff2a5f?style=for-the-badge" alt="MIT License" /></a>
</p>

<p align="center">🍹 <strong>Live Demo:</strong> <a href="https://1st-web-eta.vercel.app/">https://1st-web-eta.vercel.app/</a></p>

---

## 📱 Visual Showcase

JuiceVerse is a zero-dependency, single-file responsive juice bar built entirely in `index.html`. It runs five views through a hash-based router on one persistent background layer: a **Home Video Hero**, an **Interactive Juice Menu**, a **Live Order Configurator**, **Contact & Location**, and an **Animated Thank-You Flow**.

| Page / Module | File | Route | Description |
|---|---|---|---|
| Home Video Hero | `index.html` | `#/home` | Full-bleed hero with parallax glass panel, floating fruit, splash rings, and feature stats. |
| Interactive Juice Menu | `index.html` | `#/menu` | Filterable juice catalogue (10 blends) with add-to-order and category chips. |
| Live Order Configurator | `index.html` | `#/order` | Delivery form with live validation, cart sync, order summary, and simulated submit flow. |
| Contact & Location | `index.html` | `#/contact` | Shop details, opening hours, delivery info, map embed, and social/WhatsApp links. |
| Animated Thank-You Flow | `index.html` | `#/thanks` | Animated juice character with wobbling liquid, rising bubbles, and waving hand. |

All views share one `index.html` file — no build step, no framework, no external dependencies beyond Google Fonts.

<p align="center">
  <img src="assets/divider-citrus.svg" alt="Citrus telemetry divider" width="100%" />
</p>

## 🏗️ System Architecture

<p align="center">
  <img src="assets/architecture-juice-3d.svg" alt="JuiceVerse 3D system architecture" width="100%" />
</p>

Five feature modules connect into the **Zero-Dependency Responsive Web Core**, with glowing orange/green data packets flowing along the isometric paths.

---

<details>
<summary>📂 Project Folder Tree</summary>

```
1st-web/
├── index.html
├── assets/
│   ├── divider-citrus.svg
│   ├── hero-juice-3d.svg
│   └── architecture-juice-3d.svg
└── README.md
```

All website code lives in `index.html` (HTML + embedded CSS + embedded JS). The `assets/` folder holds the three animated SVG showcase graphics used by this README.
</details>

<details>
<summary>🚀 Local Quick Start</summary>

Clone the repository and open `index.html` directly in your browser — no install, no build step, no server required.

```bash
git clone https://github.com/Cleopatra-Jaza/1st-web.git
cd 1st-web
# open index.html in your browser, or serve it locally
```

If you prefer a local server:

```bash
# Python 3
python -m http.server 8000

# Node (npx)
npx serve .
```

Then visit `http://localhost:8000`.
</details>

---

## 📦 Tech Stack

- **HTML5** — semantic, single-page structure with 5 router views
- **CSS3** — glassmorphism, backdrop-filter, scroll-reveal, 3D card tilt, reduced-motion support
- **JavaScript (Vanilla)** — hash router, menu rendering, cart state, form validation, toast system, boot loader
- **Responsive UI** — mobile drawer navigation, fluid typography, breakpoints at 1100 / 900 / 560 px
- **Zero dependencies** — no frameworks, bundlers, or build tools

## 📄 License

MIT License — see the LICENSE file for details.

<p align="center">
  <img src="assets/divider-citrus.svg" alt="Citrus telemetry divider" width="100%" />
</p>
<p align="center"><sub>JuiceVerse — fresh fruit juices pressed to order, every single day. 🍊</sub></p>
