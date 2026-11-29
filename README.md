# C_Canon12 | Engineering Portfolio

> Electromechanical & Robotics R&D Engineer

Source for [c-canon12.github.io](https://c-canon12.github.io): remote-handling robotics, tactile sensing, IoT hardware, additive manufacturing and simulation-driven design.

## Structure
Built as a **vanilla Jekyll** site:
- **`_layouts/default.html`**: single HTML skeleton shared by every page
- **`assets/css/custom.css`**: responsive, full-viewport CSS grid layout with a dark "glow/glass" theme driven by CSS variables
- **`_data/`**: content kept in YAML (`projects.yml`, `publications.yml`) and rendered with Liquid

## Run locally
```bash
bundle install
bundle exec jekyll serve
```
Deployed to **GitHub Pages** from `main` via the workflow in `.github/workflows/jekyll.yml`.
