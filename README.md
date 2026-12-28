# r3Silic0n website

Static site for GitHub Pages: no build step.

- `index.html`: main page, one card for each project
- `minestorm/`: Mine Storm for the Plus/4. The download is `minestorm/MineStorm.zip`; its version and size are written in `minestorm/index.html`
- `vice/`: VICE for macOS

Every project gets a folder of its own.

The VICE download button reads the latest release of the repository named in `REPO` at the end of `vice/index.html`.
Until that repository is public and has a release with a `.zip`, the page says that the download is coming soon.

Fonts: Jersey 15, VT323 and IBM Plex Sans, SIL Open Font License (see `vice/fonts/`).
