# polhem-dev.github.io

The page at the root of the organization's GitHub Pages address, which lists the documentation websites. The page is
[`site/index.html`](site/index.html), and `.github/workflows/pages.yml` publishes it when `main` changes.

Each documentation website is built and published by its own repository, and GitHub serves it under this address with the
repository name as the first part of the path: `/polhem/`, `/polhem-oauth2/`. The links here have no host, so they work
wherever the address moves.

A custom domain belongs in the settings of this repository only. A repository that sets a domain of its own leaves the
shared address.

To list another documentation website, add a card to `site/index.html`.
