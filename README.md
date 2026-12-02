# savannah.dev

My personal site — blog, about, talks. Built with FastAPI, deployed on FastAPI Cloud.

## Local development

```
uv run fastapi dev main.py
```

Or via Docker (hot-reload):

```
docker compose -f docker-compose.dev.yml up --build
```

## Deploy

Push to `main` — GitHub Actions runs `fastapi deploy` against FastAPI Cloud. See `.github/workflows/fastapicloud-deploy.yml`.

The workflow builds the playground from `savannahostrowski/pyrepl-web` on `main`
and serves it at `/pyrepl-playground/`. After merging a change to `pyrepl-web`,
run this workflow again to publish it. Each push to this site's `main` also
picks up the latest playground.

```sh
gh workflow run fastapicloud-deploy.yml --repo savannahostrowski/savannah.dev --ref main
```

To preview the mount locally, build `pyrepl-web` with `bun run site:build`,
copy its `out/site/` directory to `pyrepl-playground/` at the root of this
checkout, and start the app. The blog can run without the playground build.
For a manual CLI deploy, prepare the same static assets locally before running
`uv run fastapi deploy`.

## Adding content

- **Posts**: drop a directory under `content/posts/<slug>/` with an `index.md` (frontmatter: `title`, `date`, `summary`, `tags`). Images go in `images/` next to it.
- **Talks**: add entries to `content/talks.yml` in the order they should appear. Each has a `title`, `event`, `year`, and YouTube `youtube_id` (the value after `v=` in the video URL). `kind`, `summary`, and `slides_url` are optional.
- **About**: edit `content/about.md`.

## Lint & typecheck

```
uv run ruff check .
uv run ruff format .
uv run ty check
```
