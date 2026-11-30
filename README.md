# Bastille Linux website and documentation

This repository publishes the Bastille Linux website and user documentation to GitHub Pages.

## Website structure

- `www/index.html` is the home page.
- `www/whats-new.html` contains release notes.
- `www/docs/` contains the published documentation pages.
- `www/site.css` provides the shared layout and styling.
- `docs/` contains editable Markdown copies of the published guides.

The site uses static HTML and CSS, so no local package installation or JavaScript build is required. Keep each Markdown guide aligned with its HTML page when making a change. Relative links between the pages should be checked before publishing.

## Documentation

The documentation covers download verification and installation, desktop use, network and DNS behavior, applications, updates, backups and recovery, security controls, duress actions, hardware expectations, the threat model, builds, and FAQs. Start at [`www/docs/index.html`](www/docs/index.html).

The distro source and build configuration are maintained separately in [`bastille-linux/bastille`](https://github.com/bastille-linux/bastille). The application catalog is in [`bastille-linux/apps`](https://github.com/bastille-linux/apps).

## Release notes

When preparing a release, update `www/whats-new.html` and the corresponding Markdown copy at `docs/whats-new.md`. Check the version, codename, date, features, and release link against the distro repository and its GitHub Release. Update the home page summary in `www/index.html` at the same time.

## Publishing

`.github/workflows/deploy-pages.yml` publishes the contents of `www/` to GitHub Pages after a change reaches `main`, or when manually dispatched. The repository's Pages source must be configured to **GitHub Actions**.

The deployed site is [bastille-linux.github.io/site](https://bastille-linux.github.io/site/).

## Contributing

Open a pull request for website or documentation changes. Report distro bugs in the [distro issue tracker](https://github.com/bastille-linux/bastille/issues), website issues in this repository, and sensitive security issues through a [private security advisory](https://github.com/bastille-linux/bastille/security/advisories/new).
