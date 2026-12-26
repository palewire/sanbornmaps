A bot that posts random images from the Library of Congress collection of Sanborn Fire Insurance Company maps

Follow it on Mastodon at [@sanbornmaps](https://mastodon.palewi.re/@sanbornmaps)


## Development

This project uses [uv](https://docs.astral.sh/uv/).

```bash
make install                  # install dependencies and pre-commit hooks
uv sync --group analysis      # extra packages for the exploratory notebooks
make check                    # lint, format check and type check
make format                   # format the notebooks
```

Do not execute `tweet.ipynb` locally. It posts to the real Mastodon account.
