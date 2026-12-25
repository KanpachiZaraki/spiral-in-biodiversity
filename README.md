# 🌀 Spirals in Biodiversity

A multi-page educational website exploring how spiral patterns — from Fibonacci numbers in sunflowers and pinecones to DNA double helices and spiral galaxies — shape the living world.

![Spirals in Biodiversity home page](docs/screenshots/home.webp)

## ✨ What's inside

| Page | What it covers |
| --- | --- |
| **`index.html`** | Animated hero landing page, highlights (Fibonacci spirals, DNA structure, natural phenomena), virtual garden preview, and cards linking to every section |
| **`about.html`** | Nature's mathematical language, the golden ratio in life, examples in biodiversity, scientific significance, and interactive learning ideas |
| **`patterns.html`** | The Fibonacci sequence in nature (sunflowers, pinecones, nautilus shells), an **interactive canvas spiral generator** with sliders for spiral type, growth factor, turns and speed, plus golden ratio and logarithmic spiral explanations |
| **`research.html`** | Mathematical foundations, evolutionary advantages, field observations, mathematical modeling, microscopic analysis, and current studies |
| **`gallery.html`** | A 3D coverflow-style gallery of spiral photographs and illustrations, each with a category tag and scientific note |

### Screenshots

| Patterns & Interactive Spiral Generator | Research | About |
| --- | --- | --- |
| ![Patterns page](docs/screenshots/patterns.webp) | ![Research page](docs/screenshots/research.webp) | ![About page](docs/screenshots/about.webp) |

## 🛠️ Built with

- **HTML5** — semantic, multi-page structure
- **Tailwind CSS** (CDN) — utility-first styling and responsive layouts
- **Vanilla JavaScript + Canvas API** — interactive spiral generator and gallery behavior
- **[AOS](https://michalsnik.github.io/aos/) 2.3.4** — scroll animations
- **Google Fonts** — Inter

## 🚀 Run it locally

No build step required — it's plain HTML/CSS/JS.

```bash
# Option 1: just open the home page
xdg-open index.html

# Option 2: serve it locally (recommended)
python3 -m http.server 8000
# then visit http://localhost:8000
```

> Some features (Tailwind, AOS, fonts and images via CDN) load from the internet, so keep a connection open.

## 📁 Project structure

```
spiral-in-biodiversity/
├── index.html          # Landing page
├── about.html          # About spirals in biodiversity
├── patterns.html       # Patterns + interactive spiral generator
├── research.html       # Research & discoveries
├── gallery.html        # Spiral gallery
├── Bg-index.png        # Hero background
├── logo.png            # Site logo
└── *.png               # Gallery / section artwork
```

## 📝 Notes

- This started as a school project and grew into a full multi-page experience.
- An earlier prototype of this project lives in the [`Aryan`](https://github.com/KanpachiZaraki/Aryan) repository.

## 👤 Author

**Aryan** ([@KanpachiZaraki](https://github.com/KanpachiZaraki))
