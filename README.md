# Portfolio

Static site: everything lives in `public/`. No build step.

## Preview locally

    python3 -m http.server 8000 -d public

## Deploy on Render

1. Push this folder to a GitHub/GitLab repo.
2. In Render: **New → Blueprint**, pick the repo. `render.yaml` sets it up as a free static site.
   (Or **New → Static Site**: build command empty, publish directory `public`.)
