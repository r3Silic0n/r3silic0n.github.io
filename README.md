# r3Silic0n website

Static site for GitHub Pages: no build step.

- `index.html`: main page, leads to `vice/` as long as that is the only project
- `vice/`: VICE for macOS

Every project gets a folder of its own.

The download button reads the latest release of the repository named in `REPO` at the end of `vice/index.html`.
Until that repository is public and has a release with a `.zip`, the page says that the download is coming soon.

Fonts: Jersey 15, VT323 and IBM Plex Sans, SIL Open Font License (see `vice/fonts/`).
