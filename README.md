# Tiago-Rocha.github.io

Tiago Rocha's GitHub Pages site, published at https://tiago-rocha.github.io/.

## Context

Created in September 2015 as a personal portfolio, a continuous work in progress with projects and events. The main skeleton came from the [developer profile template by Moghya](https://medium.com/howcatcancode/developer-profile-template-2017-219f43147efe).

Since September 2025 the main page (`index.html`) is a page titled "Francisca e Tiago" that only shows a seating plan PDF (`assets/seating_plan.pdf`). The old portfolio files (`css/`, `js/`, `fonts/`, `img/`, `design.txt`) are still in the repo. `test-pdf.html` and `temp.html` were tests for the PDF embedding.

The course site at https://tiago-rocha.github.io/pdm-aulas/ lives under the same domain, but it is published from its own repo, `pdm-aulas`.

## How to run

Static HTML, no build:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Publishing

Every push to `master` publishes the site through GitHub Pages.

## Status

Not clear whether the seating plan page is still needed or whether the portfolio should come back.
