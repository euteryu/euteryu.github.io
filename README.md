# Minseok Ryu — portfolio

A static neuroscience and robotics portfolio designed for GitHub Pages and `minseokryu.com`.

## Preview locally

Run this command from the project directory:

```powershell
python -m http.server 8000
```

Then open <http://localhost:8000>.

## Where to edit site content

This is a static site, so ordinary text can be edited directly in the HTML files without a build step:

- `index.html` — landing-page title, portrait text/tickers and the four featured project links.
- `projects.html` — project archive cards, categories, summaries and filter labels.
- `projects/unibots/index.html` — full Unibots case study.
- `projects/spiderman-wearable/index.html` — full Spider-Man Augmentation case study.
- `projects/ccta-segmentation/index.html` — full CCTA case study.
- `projects/ppi-dissertation/index.html` — full protein-interactions case study.
- `about.html` — biography, interests and profile details.
- `cv.html` — education, research and experience entries.
- `contact.html` — contact wording and profile links.
- `assets/` — portraits, project images and illustrations. Replacing an image while keeping its existing filename is the simplest option.

Change the wording between HTML tags, but keep the surrounding tags and class names intact. `assets/styles-v2.css` controls the visual layout and `assets/site.js` controls the menu, filters and reveal effects; neither normally needs editing for content updates.

## Content still needed

- Portrait and any alternative lab/action photograph
- Academic biography, current degree and intended MRes direction
- Preferred email and profile links
- CV PDF and education/experience details
- For each project: dates, role, collaborators, methods, results and reflection
- Project photographs, diagrams, plots and YouTube URLs

The abstract SVG project covers in `assets/` are intentional placeholders and can remain as social/share artwork after real media is added.

## Publishing

The site has no build step. Publish the repository's `main` branch from `/ (root)` in GitHub Pages settings. The root `CNAME` file sets the canonical domain to `minseokryu.com`.
