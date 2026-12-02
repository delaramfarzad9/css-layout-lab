
# Layout Lab — The Art of Layouts

Five experiments in modern CSS architecture.

Layout Lab is a collection of five responsive web layouts exploring the capabilities of CSS Grid, Flexbox and CSS positioning. Each layout demonstrates a different real-world design pattern using semantic HTML and vanilla CSS, without relying on CSS frameworks.

![Layout Lab Homepage](./screenshots/homepage-desktop.png)

## Live Demo

[Explore Layout Lab](https://css-layout-lab-nine.vercel.app)

## Layout Challenges

| Layout | Description | Key CSS Techniques |
|---|---|---|
| 01 — Editorial | A modern developer journal with staggered article cards | Named grid areas, responsive columns, nested Flexbox |
| 02 — Masonry | A Pinterest-inspired developer moodboard | Implicit grid tracks, dense auto-placement, row and column spanning |
| 03 — Holy Grail | A portfolio case study showcasing the SetCoffee e-commerce project | Named grid areas, flexible columns, responsive page architecture |
| 04 — Equal-height Cards | A collection of front-end development tools | Flexbox wrapping, stretching, flexible sizing and aligned actions |
| 05 — Dashboard | A construction workforce management dashboard concept | Fixed sidebar, sticky header, independent scrolling, Grid and Flexbox |

## Features

- Five distinct, responsive layout patterns
- Mobile-first responsive design
- Shared CSS design tokens
- Modular and maintainable stylesheets
- Consistent dark visual identity
- Shared navigation and breadcrumbs
- CSS-only charts and progress indicators
- Semantic HTML and accessibility considerations
- Reduced-motion support for animated interactions

## Layout Previews

### 01 — Editorial

![Editorial Layout](./screenshots/editorial-desktop.png)

An editorial-style developer journal using named grid template areas, staggered cards and a featured article.

### 02 — Masonry

![Masonry Layout](./screenshots/masonry-desktop.png)

A developer inspiration board using implicit grid rows, different item spans and dense auto-placement to create a masonry-inspired layout.

### 03 — Holy Grail

![Holy Grail Layout](./screenshots/holy-grail-desktop.png)

A responsive SetCoffee case study featuring a header, navigation sidebar, main content, complementary sidebar and footer.

### 04 — Equal-height Cards

![Equal-height Cards](./screenshots/equal-height-desktop.png)

A developer toolkit demonstrating equal-height cards within each Flexbox row, flexible card widths and consistently aligned bottom actions.

### 05 — Dashboard

![Dashboard Layout](./screenshots/dashboard-desktop.png)

A workforce management dashboard concept featuring a fixed sidebar, sticky header, scrollable workspace, responsive statistics, CSS charts and workforce activity tables.

The dashboard uses fictional data for demonstration purposes.

## Technologies

- HTML5
- CSS3
- CSS Grid
- CSS Flexbox
- CSS Custom Properties
- Media Queries
- Bootstrap Icons
- Devicon
- Google Fonts

## Responsive Design

Each layout adapts to different viewport sizes through flexible sizing, responsive grid structures and mobile-first media queries.

The layouts were captured at the following viewport dimensions:

| Device | Viewport |
|---|---|
| Desktop | 1440 × 900 |
| Tablet | 768 × 1024 |
| Mobile | 390 × 844 |

## CSS Architecture

The project uses a modular stylesheet structure to separate shared design decisions from layout-specific styling.

- `tokens.css` — colours, typography, spacing and reusable design tokens
- `global.css` — shared base styles and resets
- `navigation.css` — consistent navigation across layout pages
- `home.css` — homepage and project gallery
- Individual layout stylesheets — independent layout implementations

## Project Structure

```text
css-layout-lab/
├── index.html
├── css/
│   ├── tokens.css
│   ├── global.css
│   ├── navigation.css
│   ├── home.css
│   ├── editorial.css
│   ├── masonry.css
│   ├── holy-grail.css
│   ├── equal-height.css
│   └── dashboard.css
├── layouts/
│   ├── editorial.html
│   ├── masonry.html
│   ├── holy-grail.html
│   ├── equal-height.html
│   └── dashboard.html
├── assets/
│   └── images/
│       ├── previews/
│       ├── masonry/
│       └── case-study/
├── screenshots/
└── README.md
```

## Getting Started

Clone the repository:

```bash
git clone https://github.com/delaramfarzad9/css-layout-lab.git
```

Open the project folder in Visual Studio Code and launch `index.html` using Live Server.

No package installation or build process is required.

An internet connection is required to load externally hosted fonts and icon libraries.

## Key Learning Outcomes

- Designing complex layouts with CSS Grid and Flexbox
- Understanding explicit and implicit grid tracks
- Implementing named grid template areas
- Using dense grid auto-placement
- Creating flexible, equal-height card arrangements
- Combining fixed and sticky positioning
- Building independently scrollable content areas
- Developing reusable CSS architecture
- Creating responsive interfaces without CSS frameworks

## Author

**Delaram Farzad — Front-End Developer**

- [Portfolio](https://dela-codes.vercel.app/)
- [GitHub](https://github.com/delaramfarzad9)

---

Designed and developed as an exploration of modern CSS layout techniques.
