# meander: the published site only

This repository holds only the built public site of The Meander, served by GitHub Pages from `main` (root):
`index.html`, its images, its tab icons, the share-card image `share.jpg` and `.nojekyll` (so the files are served as they are).

Do not edit these files here. Changes are made in the private source repository `PochaYu/the-meander`: follow its
CLAUDE.md and guide, run `python3 scripts/build.py` there, then copy everything in `dist/` except `meander.html` and `The-Meander.html` here,
commit and push. Publish only a version the owner has confirmed. Nothing else belongs in this repository: no notes,
drafts, guides, logs or working files.
