# DigiMic platform website

<img src="assets/figures/identity/digimic-logo-light.svg" alt="DigiMic logo" width="56">

This repository is the DigiMic organisation website source and the platform
landing page for `digimic.org`. Package documentation remains owned and built
by each package repository, with DigiMicPy published at
[digimic.org/DigiMicPy/](https://digimic.org/DigiMicPy/).

This repository is the source of truth for platform-wide content: the project
vision, shared scientific workflows, implementation comparisons, roadmap,
training directory, funding, team, contribution routes, and general contact
information. Package repositories own installation, API, implementation,
examples, and package-development documentation. See the public
[documentation ownership policy](documentation.md).

## Local development

Ruby 3.3 is used in CI.

```bash
bundle install
bundle exec jekyll serve
```

Run the production-equivalent build before opening a pull request:

```bash
JEKYLL_ENV=production bundle exec jekyll build --trace
```

## Deployment

Pushes to `master` build and deploy through GitHub Actions. Pull requests run
the same Jekyll build without deploying.

Current public routing is:

- platform site: `https://digimic.org/`;
- DigiMicPy documentation: `https://digimic.org/DigiMicPy/`.

The `digimicpy_docs_url` setting in `_config.yml` is the canonical package-docs
base URL used by this site. The custom domain is assigned to this repository's
GitHub Pages deployment, while DigiMicPy is published beneath `/DigiMicPy/`.

After deployment, verify that `digimic.org` serves this gateway and that
`digimic.org/DigiMicPy/` serves the package documentation with working assets,
canonical links, and HTTPS.

GitHub ignores a source-tree `CNAME` when deployment uses a custom Actions
workflow, so the domain must be set in the repository's Pages settings.
