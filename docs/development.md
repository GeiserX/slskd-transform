---
title: "Local dev setup, mocked pytest suite, releases, and docs"
description: "Set up a Python virtualenv, run the mocked pytest suite with coverage, tag GitHub releases, and build and verify the strict Zensical documentation."
---

# Development

## Set up

```bash
git clone https://github.com/GeiserX/slskd-transform.git
cd slskd-transform
python3 -m venv .venv && . .venv/bin/activate
pip install -e ".[dev]"
cp config.example.yml config.yml
# edit config.yml: host and api_key of your slskd
slskd-transform --help
```

`config.yml` is in `.gitignore`, so your key stays out of commits.

## Test

```bash
pytest tests/ --cov=src/slskd_transform --cov-report=term -v
```

The same command runs on every pull request and push to `main` as the `Tests` workflow, on Python 3.12, and uploads coverage to [Codecov](https://codecov.io/gh/GeiserX/slskd-transform). The tests mock slskd, so they need no running instance.

## Release

1. Bump the version in `pyproject.toml` and in `src/slskd_transform/__init__.py`.
2. Push to `main`, then push a new tag `vX.Y.Z`. Never move an existing tag.
3. Create the GitHub release from the tag, with the changes in its notes. Nothing is published to a registry: people install from the tag with `pip install git+https://github.com/GeiserX/slskd-transform.git@vX.Y.Z`.

## Docs

The site is built with [Zensical](https://zensical.org/) from `docs/` and `zensical.toml`:

```bash
pip install -r docs/requirements-docs.txt
python -m zensical build --clean --strict
python -I .github/scripts/site-check.py site
```

The `Docs` workflow runs the same two steps on every pull request, and a push to `main` that touches the docs deploys the site. The strict build fails on a broken link or anchor; `site-check.py` fails on what the build lets through: a page left out of the nav, a nav entry for a missing file, a missing image, a link rooted at `/`.
