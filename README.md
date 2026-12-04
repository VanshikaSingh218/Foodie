# Foodie

A food delivery landing page with a night-market look: thick borders, a turmeric and chilli palette, and a menu board with cuisine filters. It's a single HTML file with the CSS inside. There's no JavaScript, no build step and no dependencies.

## Features

- Hero section with an order ticket
- Menu board with filters for All, Street food, Home style, Pizza and Dessert
- "How it works" section with three steps
- Light and dark mode, following the system setting
- Responsive layout for phones, tablets and desktops
- Keyboard focus styles and reduced-motion support
- Filters work with CSS only, using radio buttons and the `:has()` selector

## Project structure

```
foodie/
├── index.html
└── README.md
```

## Getting started

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/foodie.git
   cd foodie
   ```
2. Open `index.html` in your browser.

No installation is needed.

## Customization

All styles are in the `<style>` block at the top of `index.html`.

| What to change | Where |
| --- | --- |
| Colors | CSS variables in `:root` (`--turmeric`, `--chilli`, `--ink`, `--bg`) |
| Fonts | The Google Fonts `<link>` and the `--display` and `--body` variables |
| Dishes and prices | The `.dish` blocks inside `#dishes` |
| Menu categories | The radio inputs in `.filters`, plus a matching `#menu:has(#f-name:checked)` rule for each new category |
| Sample order | The `<ul class="lines">` list inside the ticket |

To add a dish, copy an existing `.dish` block and set `data-c` to one of the filter names (`street`, `home`, `pizza` or `dessert`).

## Limitations

This version is static. The order ticket shows a fixed sample order, and the "Add" and "Place order" buttons don't change it. To get a working cart, add JavaScript or connect the page to a backend.

## Browser support

Works in current versions of Chrome, Edge, Safari and Firefox. The category filters need `:has()` support, which is available in Chrome and Edge 105+, Safari 15.4+ and Firefox 121+. In older browsers, all dishes stay visible.

## Deploy with GitHub Pages

1. Push the repository to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the `main` branch and the `/ (root)`
