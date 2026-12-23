# Muniyandi K — Personal Portfolio

A responsive personal portfolio built with plain HTML, CSS and vanilla JavaScript.

## Project files

All files are kept in the project root; there are no asset or image subfolders.

- `index.html` — page structure and portfolio content
- `style.css` — responsive styling
- `main.js` — mobile navigation and footer year
- `profile-photo.webp` — supplied portrait photo
- `resume.pdf` — original supplied resume PDF

## Run locally

Open `index.html` in a modern browser, or run a local static server from this directory:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Resume

Both resume buttons link to `./resume.pdf` and use the browser download attribute. Keep `resume.pdf` beside `index.html` when hosting the site.

## Deployment

Deploy this directory as the site root on a static host such as Vercel. No build command or framework is required. The deployed file at `/resume.pdf` should be the same PDF included here.

## Content note

Portfolio details are based on the supplied resume. Academic marks shown as `XX` in the resume are presented as not provided rather than guessed. The LinkedIn URL is reproduced as supplied in the resume.
