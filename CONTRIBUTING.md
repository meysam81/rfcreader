# Contributing

Bug reports and pull requests are welcome. Open an issue first for anything larger than a fix.
Security problems go through [SECURITY.md](SECURITY.md), never a public issue.

## Run it

You need [bun](https://bun.sh); `.bun-version` pins the version CI uses.

```sh
bun install
bun run dev      # builds the icons and the search index, then starts the dev server
bun run build    # builds them, type-checks, and writes the site to dist/
bun run preview  # serves the production build
bun run lint     # prettier and oxlint, both with --write/--fix
```

The dev server answers at `http://localhost:4321/rfcreader/` (the site lives under a `/rfcreader`
base path). `bun run start` starts only the dev server, so run `bun run dev` or
`bun run prepare:assets` once first: `prepare:assets` creates the PWA icons and
`public/rfc-index.json`, and search shows an error without that file. Without network access
it uses `scripts/seed-rfc-index.json`, a seed of 30 RFCs, instead of the live RFC Editor index.

## Stack

[Astro](https://astro.build) pages with [Vue 3](https://vuejs.org) islands,
[Tailwind CSS 4](https://tailwindcss.com), [MiniSearch](https://github.com/lucaong/minisearch) for
search and [vite-plugin-pwa](https://vite-pwa-org.netlify.app) for the service worker.

## Layout

- `src/components/Search.vue` and `Reader.vue`: the search page and the reading page.
- `src/lib/rfc-sources.ts`: where RFC text is fetched from, in order.
- `src/lib/rfc-text.ts`: turns the plain text into HTML and a table of contents.
- `src/lib/store.ts`: bookmarks and history in `localStorage`.
- `scripts/build-rfc-index.mjs`: builds `public/rfc-index.json`. `CURATED_DRAFTS` lists the
  Internet-Drafts baked into the index.

## Deployment

A push to `main` runs `.github/workflows/ci.yml`, which builds the site and deploys it to GitHub
Pages. The same workflow runs every Monday so the catalogue stays current. It does not run on pull
requests. Pages needs **Settings, Pages, Source: GitHub Actions**.

## Pull requests

Run `bun run lint` and `bun run build` before you push, and keep a pull request to one change.

## License

By contributing you agree that your contribution is licensed under the [Apache 2.0 license](LICENSE),
the license of this project.
