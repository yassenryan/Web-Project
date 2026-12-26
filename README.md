# Mealify

A responsive restaurant landing page built with plain HTML, CSS and JavaScript — no frameworks.

## Features

- Sticky navbar with anchor links and an active-link indicator
- Responsive mobile menu: hamburger opens a slide-in panel, closes on the X or on any link
- Light / dark theme toggle, driven entirely by CSS custom properties
- Hero section with call-to-action buttons
- Chefs section with hover-reveal social icons
- Gallery laid out with CSS Grid `grid-template-areas` and hover captions
- Contact section with a Google Maps embed and a message form
- Footer with newsletter, quick links and contact details

## Tech Stack

- HTML5 (semantic sections: nav, main, section, footer)
- CSS3: custom properties, Flexbox, CSS Grid, media queries, transitions and keyframes
- Vanilla JavaScript (no libraries)
- Font Awesome icons and Google Fonts

## Structure
```
Mealify/
├── index.html
├── style.css
├── script.js
└── images/
```

## How to Run

Open `index.html` in a browser, or right-click it in VS Code and choose **Open with Live Server**.

## Implementation Notes

- **BEM naming** (`block__element--modifier`) keeps selectors readable and avoids collisions.
- **Theme switching**: every colour lives in a `:root` variable; adding `dark-mode` to `<body>` overrides those variables, so the whole site changes from one class.
- **Layout**: Flexbox for the navbar, hero and cards; CSS Grid for the gallery and the contact info blocks.
- **Breakpoints**: `992px` turns the menu into a slide-in panel and stacks the hero; `768px` narrows the container and stacks the buttons.
- **Gallery**: `grid-template-areas` defines the collage; the seven photos span cells by repeating their area name, and `.` marks empty cells.

## Possible Improvements

- Add client-side form validation and a real backend endpoint
- Persist the chosen theme in `localStorage`
- Add ARIA labels for the icon-only buttons
- Serve the icon font locally instead of from a CDN
