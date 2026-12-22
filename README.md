# Yalla Mangia

A mobile-friendly restaurant menu presented as a tactile, three-panel cardboard menu. It uses plain HTML, CSS, and JavaScript so it can be served directly by GitHub Pages.

## Menu content

Edit `menu.json` to change starters, sandwiches, and desserts or drinks. Each item has a `name`, `description`, and `price`. The page loads this file at runtime and displays a short fallback message if it cannot be loaded.

## Interaction

- The cover opens in two sequential folds.
- Swipe left or right to focus each panel. Use the arrow buttons or keyboard arrow keys as alternatives.
- The layout respects reduced-motion preferences.

## Local preview

Serve this folder over HTTP so the browser can load `menu.json`:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Hosting

The site is static and can be deployed with GitHub Pages.
