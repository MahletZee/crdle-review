# CRDLE review site (Render)

Files: index.html (the whole site), render.yaml (Render settings and redirects).

1. Upload index.html and render.yaml to a GitHub repo (top level, not in a folder).
2. On Render: New + > Blueprint, pick the repo, click Apply. Render reads render.yaml and creates the static site, the noindex header and the redirects.
3. To update later, upload a new index.html to the repo. Render redeploys on its own.

Before going live for real: delete the robots noindex line in index.html and the headers block in render.yaml.
