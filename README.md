# Mukesh Kumar’s portfolio

[Visit the live portfolio](https://mukeshloney67.github.io/portfolio-site/)

An interactive portfolio covering my work in full-stack development, interface design, and computer vision. Featured projects include CurryAF, retinopathy detection, and FORM.

## Run locally

The deployed assets use the /portfolio-site/ URL prefix. Clone into a directory with that name, then serve its parent directory:

```sh
git clone https://github.com/mukeshloney67/portfolio-site.git
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [the local portfolio](http://127.0.0.1:8000/portfolio-site/).

## Publish updates

This repository contains the static deployment files. GitHub Pages publishes from the root of the main branch. Push updated files to main and check the Pages deployment in the Actions tab. Keep the .nojekyll file so GitHub serves the _nuxt directory.
