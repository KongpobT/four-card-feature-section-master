# Frontend Mentor - Four card feature section solution

This is a solution to the [Four card feature section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the site depending on their device's screen size

### Screenshot

![Solution screenshot](./screenshot.jpg)

### Links

- Solution URL: [GitHub Repository](https://github.com/KongpobT/four-card-feature-section-master)
- Live Site URL: [GitHub Pages](https://kongpobt.github.io/four-card-feature-section-master/)

## My process

### Built with

- Semantic HTML5 markup (`<main>`, `<header>`, `<article>`)
- CSS custom properties
- Responsive layout with fluid sizing and media queries
- Google Fonts ([Poppins](https://fonts.google.com/specimen/Poppins))

### What I learned

In this project, I focused on writing clean semantic markup for a multi-card layout and thinking more intentionally about responsive sizing across screen widths. Key takeaways included:

- Grouping standalone feature cards as `<article>` elements inside a shared `.cards` container so layout changes stay decoupled from the HTML structure.
- Keeping a two-tone heading inside one semantic `<h1>` by wrapping the emphasized line in `<span class="highlight">`.
- Marking decorative SVG icons with `alt=""` and explicit `width`/`height` attributes so screen readers skip redundant graphics and layout stays stable while loading.
- Treating containers as fluid rather than targeting fixed screen dimensions—using outer padding to keep content off viewport edges and placing breakpoints only where the layout needs to reflow.

```html
<header class="intro">
  <h1>
    Reliable, efficient delivery
    <span class="highlight">Powered by Technology</span>
  </h1>
  <p>
    Our Artificial Intelligence powered tools use millions of project data points
    to ensure that your project is successful
  </p>
</header>

<article class="card card-supervisor">
  <h2>Supervisor</h2>
  <p>Monitors activity to identify project roadblocks</p>
  <img src="./images/icon-supervisor.svg" alt="" width="64" height="64">
</article>
```

### Continued development

In future projects, I want to continue practicing:
- Choosing between CSS Grid and Flexbox for staggered multi-column layouts.
- Deciding when mobile-first vs. intrinsic wrapping and targeted media queries keeps CSS simplest.
- Standardizing a starter CSS reset and semantic naming for color and spacing custom properties.

### Useful resources

- [Google Fonts - Poppins](https://fonts.google.com/specimen/Poppins) - Primary sans-serif typeface used for headings and body text (`200`, `400`, `600`).
- [MDN Web Docs](https://developer.mozilla.org/) - Reference for semantic HTML, responsive layout, and CSS custom properties.

### AI Collaboration

- **Tools used:** Gemini
- **How it helped:** Used to scaffold the semantic HTML markup, discuss responsive layout habits and media query strategy, and structure this `README.md`.

## Author

- GitHub - [@KongpobT](https://github.com/KongpobT)
- Frontend Mentor - [@KongpobT](https://www.frontendmentor.io/profile/KongpobT)