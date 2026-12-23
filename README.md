# PROX NOTES

A static study-notes website for Nepali Grade 11 and Grade 12 (NEB) students, covering the Science and Management streams. It brings subject notes, a daily MCQ quiz, the exam routine, and notices together in one mobile-friendly page.

The site is plain HTML, CSS, and JavaScript — there is no build step, backend, or package manager.

## Features

- **Notes browser** — pick a stream (Science / Management), a class (11 / 12), and a subject (English, Physics, Chemistry, Maths, Nepali, Computer).
- **Question of the Day** — a random Mathematics multiple-choice question fetched from the Open Trivia Database, with instant answer feedback.
- **Exam routine** — NEB Grade 12 routine card with a download button.
- **Notice board** — form-submission deadline notices.
- **Rotating quotes** — a random English or Nepali saying in the scrolling banner.
- Responsive bottom navigation, built mobile-first.

## Project structure

```
PROX-NOTES/
├── index.html                  # Main landing page (home, notes, MCQs, routine, notice)
├── assets/
│   ├── css/styles.css          # Compiled stylesheet
│   ├── scss/                   # SCSS sources (base, components, config, layout, theme)
│   ├── js/main.js              # Active-link scrolling and header scroll behaviour
│   └── img/perfil.png          # Header avatar
├── units/
│   ├── index.html              # Alternate/legacy landing page
│   ├── Class12.html            # Class 12 routine page
│   ├── Maths.html              # Maths notes and unit downloads
│   ├── chemistry.html          # Chemistry notes
│   ├── physics.html            # Physics notes
│   ├── toolbar.html            # Shared Bootstrap navbar (embedded via <object>)
│   ├── toolbar.php             # PHP variant of the shared navbar
│   └── styles.css              # Styles used by the subject pages
└── images/                     # Subject thumbnails, logo, routine and notice images
```

## Running locally

Because a few pages reference assets from the site root (for example `/images/...`), serve the folder with a local web server rather than opening `index.html` directly via `file://`:

```bash
# from the repository root
python -m http.server 8000
```

Then open <http://localhost:8000/> in your browser.

Any static file server works (for example `npx serve`, Live Server in VS Code, or PHP's built-in server for `toolbar.php`).

## Deployment

This is a static site, so it can be hosted anywhere that serves files:

- **GitHub Pages** — in the repository settings, go to **Pages**, choose the `main` branch and `/` (root) folder, then save.
- **Netlify / Vercel / Cloudflare Pages** — connect the repository and set the publish directory to the repository root. No build command is needed.

The question quiz uses the public Open Trivia Database API (`https://opentdb.com/api.php`), so visitors need an internet connection for that feature. Bootstrap, Boxicons, and Animate.css are loaded from CDNs.

## Credits

- Layout and bottom-navigation styling adapted from the [Responsive Bottom Navigation](https://www.youtube.com/c/Bedimcode) template by [Bedimcode](https://www.youtube.com/c/Bedimcode).
- [Bootstrap](https://getbootstrap.com/), [Boxicons](https://boxicons.com/), and [Animate.css](https://animate.style/) for UI components and icons.
- Quiz questions provided by the [Open Trivia Database](https://opentdb.com/).
- Notes, subject images, and site content by Preshak Bhattarai.

## License

Unless otherwise noted, the code in this repository is released under the MIT License — see [LICENSE](LICENSE) for details.

Copyright (c) 2026 Preshak Bhattarai
