# Matchett Data Solutions

Live site: [https://matchettdata.com](https://matchettdata.com)

![Matchett Data Solutions: data cleanup, automation, and lead lists](og-image.png)

This is the business website for Matchett Data Solutions, a remote data cleanup and automation service for small businesses in Richmond, Texas. It is a single page covering services, how a project works, example projects, packages, a short about section, and a contact form.

## Tech

- Plain HTML, CSS, and vanilla JavaScript, with no framework and no build step.
- The contact form is sent with [Formspree](https://formspree.io/).
- GitHub Pages serves the site from the `main` branch at the repository root. The `CNAME` file sets the custom domain `matchettdata.com`, and Pages serves it over HTTPS.
- Text uses [Sora](https://fonts.google.com/specimen/Sora) and small labels use [IBM Plex Mono](https://fonts.google.com/specimen/IBM+Plex+Mono), both loaded from Google Fonts.

## Features

**Responsive layout.** Content sits in a centered column, and heading sizes scale with the viewport. Card grids are one column on small screens, two columns from 640px, and three columns from 900px.

**Mobile menu.** Below 1120px, the navigation sits in a panel opened by a button. `aria-expanded` reflects whether the panel is open. Choosing a link, clicking outside the header, or pressing Escape closes it. Escape also returns focus to the button. At desktop width the panel resets to closed and the links stay visible in the header.

**Accessibility.** A skip link jumps to the main content. Keyboard focus uses a visible outline. Form fields have labels, sections are named for assistive technology, and links that open in a new tab include extra text for screen readers. Scroll effects are limited to the `.js` class, so the page stays readable without JavaScript. If the visitor prefers reduced motion, or if `IntersectionObserver` is unavailable, content is shown immediately instead of fading in.

**SEO and link previews.** The page sets a title, description, canonical URL, and theme color. Open Graph and Twitter Card tags point at `og-image.png` (1200 by 630) so shares show a preview. A JSON-LD `ProfessionalService` block describes the business name, site URL, email, and Richmond, Texas location for search engines.

**Contact form.** The form posts to Formspree with `fetch`, so the page does not reload. The submit button stays disabled while the request is in flight, and a live status message reports success or failure. A hidden honeypot field is included for basic spam filtering.

## File structure

- `CNAME`: custom domain for GitHub Pages (`matchettdata.com`)
- `index.html`: the page
- `styles.css`: layout, theme, and responsive rules
- `script.js`: mobile menu, scroll animations, and the contact form
- `og-image.png`: social preview image, 1200 by 630
- `tools/make_og_image.py`: local script that regenerates `og-image.png` (requires Pillow). The live site does not run it.

GitHub Pages uses `index.html` as the homepage. This file is repository documentation.

## Preview locally

From the repository root:

```bash
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000).

Submitting the contact form from a local preview sends a real message through Formspree.

## Contact

c.match832@matchettdata.com
