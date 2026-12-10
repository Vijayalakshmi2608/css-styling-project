# Modern Student Dashboard — CSS Styling Project

A lightweight, responsive student dashboard built with semantic HTML5 and CSS3 for the Week 2 CSS Styling practical. It uses no framework, JavaScript, database, or paid API.

## Project structure

```text
css-styling-project/
├── index.html       # Semantic page content + internal and inline CSS examples
├── style.css        # Main visual styling, layout, and responsive breakpoints
├── README.md        # Setup, explanations, practical checklist, and demo notes
└── screenshot.png   # Desktop preview of the completed dashboard
```

## Run the project

1. Download or clone the project folder.
2. Open `index.html` in Google Chrome. No build step or server is required.
3. Resize the browser to test desktop, tablet, and mobile layouts. The Google Fonts import needs an internet connection; system sans-serif fallbacks keep the page usable offline.

## CSS implementation: three types

- **External CSS:** `index.html` loads `style.css` with `<link rel="stylesheet" href="style.css">`. The external file contains the main colors, typography, box model, navigation, cards, Flexbox, Grid, transitions, and media queries.
- **Internal CSS:** the `<style>` block in the document head defines `.assignment-note`, a small page-specific footer note. This demonstrates page-level rules without moving them into the shared stylesheet.
- **Inline CSS:** the seven small `style="height:..."` values on the activity chart bars in the Learning Snapshot set individual bar heights. Shared color, spacing, and visual rules remain in the external stylesheet.

## Important CSS properties demonstrated

- `background` / `color`: layered page, card, banner, and text colors establish visual hierarchy.
- `font-family`, `font-size`, `font-weight`, `line-height`, `letter-spacing`: create readable typography and distinct headings. DM Sans and Manrope are loaded from Google Fonts with sans-serif fallbacks.
- `margin`, `padding`, `width`, `min-height`, `border`, `border-radius`: show the CSS box model on the sidebar, cards, buttons, and banner. `box-sizing: border-box` makes declared dimensions include padding and borders.
- Element, class, ID, pseudo-class, and pseudo-element selectors are used throughout. Examples include `body`, `.stat-card`, `#dashboard`, `a:hover`, and `.progress-ring:before`.
- `display: flex`, `justify-content`, `align-items`, `flex-direction`, `gap`, and `flex-wrap` (via wrapping focus content) align the navigation, focus rows, and three wellbeing cards. The wellbeing cards are centered in a Flexbox row and stack vertically on mobile.
- `display: grid`, `grid-template-columns: repeat(3, minmax(0, 1fr))`, and `gap` make the six-card dashboard. Breakpoints change it to two columns on tablet and one on narrow mobile.
- `:hover`, `transition`, `transform`, and `box-shadow` give buttons, links, navigation, and cards interactive feedback. `:focus` keeps the skip link accessible; reduced-motion preferences disable transitions.
- `@media` queries at 1100px, 800px, and 560px adapt spacing, navigation, dashboard columns, and card stacking to screen size.

## Practical checklist

| Practical question / topic | Where to find it |
|---|---|
| 1. Colors, fonts, selectors, and CSS box model | `:root`, global selectors, `.stat-card`, `.feature-banner`, navigation and text rules in `style.css` |
| 2. Flexbox centering | “Your focus for today” rows and “A little space to recharge” section; `.wellbeing-row` uses `display:flex`, `justify-content:center`, `align-items:center`, `flex-direction`, and `gap` |
| 3. Responsive three-column CSS Grid | “Learning snapshot” contains six cards in `.stats-grid`; desktop 3 columns, tablet 2, mobile 1 via media queries |
| 4. Hover effects on buttons, links, and cards | `.primary-button:hover`, `a:hover`, `.stat-card:hover`, `.focus-card:hover`, `.wellbeing-card:hover`; navigation is interactive too |
| Three CSS types | External `style.css`, internal `.assignment-note` style block, and inline chart-bar heights in `index.html` |

## Short faculty demonstration

“This dashboard demonstrates the three ways to add CSS: the external stylesheet handles the reusable site design, an internal rule styles a page-specific footer note, and inline styles give the activity bars their individual heights. The Learning Snapshot is a six-card CSS Grid: it changes from three columns on desktop to two on tablet and one on mobile. The focus area and recharge cards demonstrate Flexbox alignment, while the navigation, buttons, and cards use hover transitions and subtle transforms. I also used the CSS box model, semantic HTML, selector types, and media queries to keep the page organized and responsive.”

## Preview and testing

Open `screenshot.png` for the desktop visual preview. The stylesheet includes explicit tablet and mobile breakpoints, hover/focus states, and a reduced-motion preference. Test by opening `index.html` in Chrome and resizing the viewport; hover the navigation links, action button, and cards to see transitions.
