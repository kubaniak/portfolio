# Portfolio site

A static GitHub Pages site with no build step, served at https://kubaniak.github.io/portfolio/.

```
index.html                                        landing page
writing/agent-skills-for-engineering-teams.html   essay
assets/style.css                                  shared styles (light and dark mode)
.nojekyll                                         tells GitHub Pages to serve the files as they are
```

## Before publishing

1. Add the LinkedIn URL in the contact section of `index.html` (currently commented out).
2. Get written approval from Pilatus for the final text.
3. Optional: add impact numbers you can back up (hours saved, number of users) to the project cards.

## Deploy

In the repository, open Settings → Pages and set Source to "Deploy from a branch", `main`, `/ (root)`.
The site goes live at https://kubaniak.github.io/portfolio/ within a minute or two. All links are relative, so it works under the `/portfolio/` path.

To preview it locally, run `python -m http.server` in this folder and open http://localhost:8000.
