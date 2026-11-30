## Build and contribute


Build Bastille images from source and make changes reviewable.



### Repositories


The website and this documentation live in [bastille-linux/site](https://github.com/bastille-linux/site). The Linux distribution, build configuration, and system tools live in [bastille-linux/bastille](https://github.com/bastille-linux/bastille). Application catalog data is maintained separately in [bastille-linux/apps](https://github.com/bastille-linux/apps).



### Build requirements


Local image builds use Debian Live Build inside Docker and require privileged container support. Building images can consume substantial disk space and time. Use a disposable or dedicated build environment and do not run untrusted build scripts with access to sensitive host data.



### Build commands


From the distro repository root, use the architecture-specific scripts:


```
# amd64
bash build-amd64-local.sh

# arm64 (Apple Silicon or ARM host)
bash build-arm64-local.sh
```


The scripts place generated images under `build/` and checksums under `output/`, subject to the current repository configuration. Read the scripts before changing build options.



### Change workflow


- Open an issue or describe the problem the change addresses.
- Keep unrelated changes separate.
- Update user documentation when behavior changes.
- For security-sensitive changes, explain assumptions and failure modes.
- Include reproducible steps and relevant test output in the pull request.



### Website contributions


Pages are plain static HTML and CSS in `www/`; Markdown source guides are in `docs/`. Keep both aligned when editing. GitHub Actions publishes the `www/` directory to GitHub Pages after changes reach the configured branch.



### Security reports


Do not publish exploitable details in a public issue. Use the [private security advisory form](https://github.com/bastille-linux/bastille/security/advisories/new) in the distro repository.
