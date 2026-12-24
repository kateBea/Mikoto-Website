# Mikoto Docs

Documentation website for the [Mikoto](https://github.com/kateBea/Mikoto) game engine, made with [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/). Read it at <https://katebea.github.io/Mikoto-Website/>.

## Run locally

Needs Python 3.

```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python -m mkdocs serve
```

Then open <http://127.0.0.1:8000/Mikoto-Website/>.

## Edit it

Pages are Markdown files in `docs`, and `mkdocs.yml` holds the menu and settings. Screenshots go in `docs/images/<page name>`, where a `README.md` lists the file names and what each picture should show.

Check for broken links before pushing:

```powershell
python -m mkdocs build --strict
```

## Publish it

Every push to `main` builds and deploys the site. The [API reference](https://katebea.github.io/Mikoto-Website/api/) is generated in the same run, from the headers on the engine's `develop` branch.
