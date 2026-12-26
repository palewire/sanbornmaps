# Agent Guide

This repository is a Mastodon bot. Every eight hours a GitHub workflow runs a
notebook that posts a random Library of Congress Sanborn fire insurance map to
@sanbornmaps.

## Repository Structure

- `tweet.ipynb`: The production bot. The Toot workflow executes it.
- `crawl.ipynb`, `download.ipynb`, `brighten.ipynb`, `swatches.ipynb`:
  Exploratory notebooks used to build the collection. They are not run by CI.
- `data/`: The stored catalog of maps. Do not edit or regenerate it.
- `img/`: Downloaded images. Do not edit or regenerate them. The folders are
  huge, so never run tools across them.
- `datestamp.txt`: Updated by the Toot workflow after each post.
- `.github/workflows/toot.yml`: The scheduled posting workflow.
- `.github/workflows/test.yaml`: Lint and format checks.
- `Makefile`: Setup and check commands.

## Setup

- Use `uv` for everything. Run `make install` to set up the project. The
  exploratory notebooks need extra packages: `uv sync --group analysis`.
- Run `make check` before you commit. It lints and format-checks the
  notebooks with `ruff` and type-checks `tweet.ipynb` with `ty`. There are no
  tests.
- The pre-commit hooks also run on commit. When you run them by hand, name the
  changed files instead of using `--all-files`, because of the image folders.

## Rules

- Never execute `tweet.ipynb` past the Mastodon setup cell, and never trigger
  the Toot workflow unless Ben asks. It posts to the real account.
- Change `tweet.ipynb` with lint, format and type hint fixes only. Do not
  change what it downloads, picks or posts.
- Never read, print or commit `.env` files or the Mastodon credentials.
- Write Google-style docstrings for functions in `tweet.ipynb`, with Args,
  Returns and Examples. The exploratory notebooks are exempt from the
  docstring, annotation and pathlib rules.
- Use type hints in the short form (`list`, `X | None`).
- Prefer a per-line `# noqa: RULE  # reason` over a risky rewrite.
