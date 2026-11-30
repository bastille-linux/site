# Bastille OS website and documentation

This repository contains the public Bastille OS website and user documentation.
The static GitHub Pages site lives in `www/`; the Markdown guides in `docs/` are
maintained as editable source.

## Website

`www/index.html` is the site home. The navigation links to the documentation
index, release notes, features, and threat model. Pages are plain HTML and CSS;
no local build step is needed.

## User guides

- [`docs/first-boot.md`](docs/first-boot.md): prepare a live USB and install Bastille.
- [`docs/threat-model.md`](docs/threat-model.md): security controls, assumptions, and limits.
- [`www/updates.html`](www/updates.html): update a live USB or installed system.
- [`www/recovery.html`](www/recovery.html): encrypted home backups and local recovery points.
- [`www/whats-new.html`](www/whats-new.html): release notes and recent changes.

Keep the rendered pages in `www/` aligned with the Markdown guides when either
is updated. Update `www/whats-new.html` and its home page summary when preparing
a release; check version, date, and release links against the distro repository
and its GitHub Release.

## Publishing

`.github/workflows/deploy-pages.yml` deploys `www/` to GitHub Pages after changes
reach `main`, or when run manually. Set **Settings → Pages → Source** to
**GitHub Actions** once for this repository.
