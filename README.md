<p align="center">
  <img src="public/favicon.svg" alt="" width="96" height="96">
</p>

<h1 align="center">RFC Reader</h1>

<p align="center">
  <strong>Search every IETF RFC and read it on a phone. The official pages are fixed-width plain text; this reflows them into a readable page with a table of contents.</strong>
</p>

<p align="center">
  <a href="https://github.com/meysam81/rfcreader/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/meysam81/rfcreader/ci.yml?branch=main&label=CI&logo=githubactions&logoColor=white&style=flat-square"></a>
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/github/license/meysam81/rfcreader?style=flat-square"></a>
  <a href="https://developer.mend.io/github/meysam81/rfcreader"><img alt="Renovate" src="https://img.shields.io/badge/renovate-enabled-1f8b4c?logo=renovatebot&logoColor=white&style=flat-square"></a>
  <br>
  <a href="https://meysam81.github.io/rfcreader/"><img alt="Live site" src="https://img.shields.io/website?url=https%3A%2F%2Fmeysam81.github.io%2Frfcreader%2F&label=live%20site&style=flat-square"></a>
</p>

An RFC is published as plain text hard-wrapped at 72 columns, which scrolls sideways on a phone.
RFC Reader keeps a searchable index of the whole catalogue in your browser and re-wraps the text of
any RFC to fit your screen. It is an independent project, not affiliated with the IETF or the RFC Editor.

![RFC 9110 open in the reader on a phone, with the text-size and save buttons, the front matter and the abstract](assets/screenshots/reader.png)

## Try it

Open [meysam81.github.io/rfcreader](https://meysam81.github.io/rfcreader/) and type a number, a
title word, a keyword or an author's name. It is a static site with no account and no sign-in.

## What you get

- Search over number, title, abstract, keywords and authors, with typo tolerance. Filter by status
  and stream, hide RFCs that a later one obsoleted, and sort by relevance, number or year.
- A reader that drops the page headers and footers, rejoins hard-wrapped paragraphs, keeps
  diagrams and tables in a scrollable block, links `RFC NNNN` references and builds a table of
  contents.
- Adjustable text size, and a light or dark theme.
- Bookmarks and a list of recently read RFCs, kept in your browser.
- Internet-Drafts: one draft is in the index, and you can search for any other by its full name
  (for example `draft-ietf-dkim-dkim2-spec`).
- An installable web app with a service worker: the app, the search index and the RFCs you have
  opened are cached for offline use.

## How RFC content is loaded

The site is static and has no backend of its own.

- **The index.** `bun run build` downloads the RFC Editor's `rfc-index.xml` and writes a compact
  `rfc-index.json` (about 7 MB, under 2 MB compressed) that ships with the site. The deployed site is
  rebuilt every Monday, so new RFCs appear within a week. If the download fails, the build falls
  back to a small seed list instead of failing.
- **The text.** When you open an RFC, your browser fetches the plain text from `rfc-editor.org`
  directly. If that fails or takes longer than 12 seconds it tries `ietf.org`, then three public
  CORS proxies in turn (allorigins.win, corsproxy.io, r.jina.ai), and if all fail it links you to
  the sources. The page says which source answered. At the time of writing `rfc-editor.org`
  answers directly, so the proxies are a fallback.
- **The cache.** A service worker keeps the index (refreshed in the background) and every RFC you
  have opened for up to 30 days.

What leaves your browser: the number of each RFC you open goes to `rfc-editor.org`, or to a proxy
if the fallback is used. Search runs locally on the downloaded index, and bookmarks and history
stay in `localStorage`. The app has no analytics.

## Limits

- It needs JavaScript. Without it the page shows nothing.
- RFC text comes from the RFC Editor as it is published, so the reflow is a best-effort guess:
  an unusual table or diagram can end up as a paragraph. Each RFC links to the original.

## Contributing

[CONTRIBUTING.md](CONTRIBUTING.md) covers the stack, how to run it and how the site is deployed.

## License

[Apache 2.0](LICENSE).

---

If RFC Reader saves you a sideways scroll, a [star](https://github.com/meysam81/rfcreader) helps
other people find it. If you want to back the work, you can
[sponsor it](https://github.com/sponsors/meysam81).
