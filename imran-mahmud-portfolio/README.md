# Imran Mahmud — Personal Portfolio

A full-screen, slide-based portfolio website built with HTML, CSS, and vanilla JavaScript.

## Features

- No vertical page scrolling; each section is a full-screen slide.
- Animated slide transitions, progress indicator, and slide navigation dots.
- Navigate with the Previous/Next buttons, keyboard arrows, mouse wheel, or mobile swipe.
- Responsive layout for desktop, tablet, and mobile.
- Includes all sections and personal information from the supplied CV.
- Includes supplied campus photos, the CV portrait, and a downloadable copy of the CV.
- No build step or JavaScript framework required.

## Run locally

Open `index.html` in a modern browser.

## Publish with GitHub Pages

This folder contains a GitHub Actions workflow at `.github/workflows/pages.yml` that deploys the site whenever you push to the `main` branch.

1. Create a new **public** GitHub repository named `imran-mahmud-ceo.github.io` under the GitHub account `imran-mahmud-ceo`.
2. Upload the contents of this folder to the repository root (make sure `index.html`, `assets/`, and `.github/` are at the root, not nested inside another folder).
3. In the repository, open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**.
4. Open the **Actions** tab and check that “Deploy portfolio to GitHub Pages” completes successfully.
5. The expected site address is `https://imran-mahmud-ceo.github.io/`.

GitHub Pages sites are public. This portfolio intentionally reproduces the personal information, addresses, family details, and reference contact information in the supplied CV at the owner's request. Review this information before making the repository public.

## Files

- `index.html` — complete website
- `assets/` — portrait, campus images, and supplied CV PDF
- `.github/workflows/pages.yml` — automatic GitHub Pages deployment workflow
- `.nojekyll` — disables Jekyll processing for this static site
