# Muthuvel Mukesh K — Portfolio

Static personal portfolio website for **Muthuvel Mukesh K**, a developer and B.Tech IT student (Class of 2028) at M. Kumarasamy College of Engineering in Karur, Tamil Nadu.

## Overview

Built with semantic HTML, custom CSS, and vanilla JavaScript in a single zero-dependency bundle ready for static hosting (including GitHub Pages).

- **Hero & Toolkit**: Introduction, status indicator, social links, custom SVG portrait framing, and core toolkit (`Python`, `JavaScript`, `Java`, `Flask`, `SQLite`, `Git`).
- **Selected Projects**: Custom inline SVG artwork cards linking to featured repositories.
- **About & Photo Carousel**: Interactive 4-slide campus and lifestyle gallery with button, keyboard (`ArrowLeft`/`ArrowRight`), and touch-swipe navigation.
- **Highlights**: Timeline of internships, certifications, and achievements.
- **Accessible & Responsive**: Keyboard focus outlines, ARIA attributes, `prefers-reduced-motion` support, and mobile navigation drawer.

## Selected Projects

| Project | Description | Stack | Repository |
| --- | --- | --- | --- |
| **SUBSEA** | A monitoring dashboard that combines vessel tracks and vibration readings to flag possible threats to underwater cables. | `Python` · `IoT` · `Simulation` | [MuthuvelMukesh/SUBSEA](https://github.com/MuthuvelMukesh/SUBSEA) |
| **CATRS** | A traffic routing system that forecasts congestion and spreads vehicles across alternative routes. | `FastAPI` · `PyTorch` · `JavaScript` | [MuthuvelMukesh/catrs](https://github.com/MuthuvelMukesh/catrs) |
| **Crypto Intelligence Platform** | A trading research app for replaying historical prices and testing strategies with simulated orders. | `Python` · `Next.js` · `Backtesting` | [MuthuvelMukesh/CRYPTO-](https://github.com/MuthuvelMukesh/CRYPTO-) |
| **Echo AI** | A writing tool that turns one set of notes into social posts, summaries, and video scripts. Built with Team Technovia. | `Flask` · `JavaScript` · `Gemini API` | [MuthuvelMukesh/ECHO_AI](https://github.com/MuthuvelMukesh/ECHO_AI) |

## Project Structure

```text
.
├── index.html             # Complete single-page portfolio (HTML, CSS, SVG art, JS)
├── .nojekyll              # Disables Jekyll processing for GitHub Pages
├── README.md
└── assets/
    ├── portrait.jpg       # Hero portrait
    ├── building.jpg       # Gallery slide 1
    ├── markets.jpg        # Gallery slide 2
    ├── speaking.jpg       # Gallery slide 3
    ├── shore.jpg          # Gallery slide 4
    ├── dm.woff2           # DM Sans webfont
    ├── dm-license.txt     # DM Sans SIL OFL 1.1 license
    ├── hand.woff2         # Caveat webfont
    └── hand-license.txt   # Caveat SIL OFL 1.1 license
```

## Local Preview & Deployment

No build step is required. Open `index.html` directly in a browser or serve the directory locally:

```bash
python -m http.server 8000
```

Because `.nojekyll` is included at the root, the repository can be deployed directly with **GitHub Pages** from the `main` branch.

## Licenses

- Self-hosted fonts **DM Sans** (`assets/dm.woff2`) and **Caveat** (`assets/hand.woff2`) are licensed under the SIL Open Font License, Version 1.1 (see `assets/dm-license.txt` and `assets/hand-license.txt`).

## Contact

- **GitHub**: [github.com/MuthuvelMukesh](https://github.com/MuthuvelMukesh)
- **LinkedIn**: [linkedin.com/in/muthuvel-mukesh-k-02733732b](https://www.linkedin.com/in/muthuvel-mukesh-k-02733732b)
- **Email**: [muthuvelmukesh0609@gmail.com](mailto:muthuvelmukesh0609@gmail.com)
