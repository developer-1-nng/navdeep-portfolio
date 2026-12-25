# Navdeep Portfolio

Static portfolio website (HTML, CSS and vanilla JavaScript) — no build step, no dependencies. Deployed to GitHub Pages.

## Deployment

The workflow in `.github/workflows/static.yml` deploys the repository root to GitHub Pages on every push to `main`.

1. Push the repository to GitHub
2. Go to **Settings → Pages**
3. Under **Build and deployment**, set **Source** to **GitHub Actions**

## Structure

```
index.html                         page markup
assets/
  css/style.css                    all styles (theme colours are CSS variables at the top)
  js/script.js                     portfolio data + rendering + interactions
  images/profile.jpg               profile photo shown in the About section
  resume/                          PDF(s) offered by the "Download Resume" button
.github/workflows/static.yml       GitHub Pages deployment
```

## Editing content

Almost everything is data in `assets/js/script.js` → `PORTFOLIO_DATA`:

- `typingPhrases` — rotating titles in the hero
- `counters` — hero stats (years, microfrontends, awards)
- `profilePhoto` — path to the About photo (falls back to initials if missing)
- `skills`, `experience`, `projects`, `certifications` — rendered into their sections

Project cards support optional fields:

- `status: 'In Progress'` — amber status badge
- `roadmap: [...]` — "Planned next" list
- `github: ''` — shows a disabled "Repo coming soon" button
- `demo: ''` — hides the Live Demo button
- `npm: '<url>'` — npm package card

Headline text, section copy and contact details live in `index.html`.

## Resume

Replace the PDF in `assets/resume/` and update the `href` of the **Download Resume** button in `index.html`.

## Contact form

The form posts to Formspree. The endpoint is `FORMSPREE_URL` in `assets/js/script.js`, and the field names (`firstName`, `lastName`, `email`, `subject`, `message`) must stay in sync with the inputs in `index.html`.

## Run locally

Open `index.html` in a browser, or serve the folder with any static server, for example:

```
python3 -m http.server 8000
```


## Profile photo

`assets/images/profile.jpg` is a small (480×640) web copy with a discreet corner mark. Keep the full-resolution original out of the repo. The photo is drawn as a CSS background with right-click/drag disabled; this only deters casual saving, since anything a browser displays can still be fetched.
