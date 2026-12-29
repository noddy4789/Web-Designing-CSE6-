# Web-Designing-CSE6-

A clean, modular, responsive **HTML5 & CSS3** showcase website and pure-CSS component library created for Web Designing CSE6 coursework — with **zero JavaScript dependencies**.

## Features

- **16 Modular Stylesheets** organized under `css/` (tokens, reset, layout, navigation, buttons, components, forms, tables, pricing, gallery, animations, dark mode, responsive breakpoints, and print rules)
- **8 Semantic HTML5 Pages** with consistent navigation, breadcrumbs, and accessible skip links
- **Pure-CSS Interactive Patterns**: mobile menu toggle, radio-input tabs, `<details>` accordions, `:target` modal & lightbox, hover/focus tooltips, and toggle switches
- **Automatic Dark Mode** via `prefers-color-scheme: dark`
- **Reduced Motion & Print Support** via `prefers-reduced-motion: reduce` and `@media print`

## Project Structure

```text
Web-Designing-CSE6-/
├── index.html               # Home & module overview
├── pages/
│   ├── components.html      # Buttons, badges, alerts, tabs, accordion, modal, pagination
│   ├── layouts.html         # Flexbox, Grid, sidebar, holy-grail & bento layouts
│   ├── forms.html           # Accessible HTML5 forms, validation, toggles & radio cards
│   ├── tables.html          # Weekly schedule, assignment tracker & pricing plans
│   ├── gallery.html         # Responsive color/pattern gallery with CSS lightbox
│   ├── typography.html      # Type scale, editorial prose, blockquotes & code snippets
│   └── animations.html      # Keyframes, hover transitions, spinners & skeleton loaders
├── css/
│   ├── main.css             # Entry point importing all modules
│   ├── reset.css            # Modern CSS reset
│   ├── variables.css        # Design tokens & custom properties
│   ├── base.css             # Base typography, elements & accessibility helpers
│   ├── layout.css           # Containers, Grid & Flexbox utilities
│   ├── utilities.css        # Spacing, surface, text & screen-reader helpers
│   ├── navigation.css       # Header, pure-CSS mobile nav, hero & footer
│   ├── buttons.css          # Button variants, sizes & states
│   ├── components.css       # Cards, badges, alerts, tabs, accordion, modal & tooltip
│   ├── forms.css            # Inputs, validation states, switches & radio cards
│   ├── tables.css           # Responsive table & schedule styles
│   ├── pricing.css          # Pricing comparison cards
│   ├── gallery.css          # Gallery grid & :target lightbox
│   ├── animations.css       # Keyframes, loaders & reduced-motion safeguards
│   ├── themes.css           # Automatic dark mode overrides
│   ├── responsive.css       # Tablet & mobile breakpoints
│   └── print.css            # Print-friendly layout rules
└── README.md
```

## Viewing Locally

Open `index.html` directly in any modern web browser — no build step or server required.
