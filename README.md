# TaskFlow Docs

A demo documentation site for a fictional project, "TaskFlow". Built with
[MkDocs](https://www.mkdocs.org/) and the
[Material](https://squidfunk.github.io/mkdocs-material/) theme, ready to publish
to GitHub Pages.

## Local preview

```bash
pip install -r requirements.txt
mkdocs serve
```

Then open <http://127.0.0.1:8000>.

## Publishing

Push this folder to a public GitHub repository, then in the repo go to
**Settings → Pages** and set the source to **GitHub Actions**. The included
workflow (`.github/workflows/deploy.yml`) builds and publishes the site.
