# imertekin.github.io

Personal site served at https://imertekin.com via GitHub Pages.

## Site structure

- Static HTML only — no build step, no framework.
- The site is English-only (`lang="en"`); there is no language toggle and no Turkish UI.
- Articles live under `writing/`.
- `yazilar/*/index.html` are redirect stubs (meta refresh + JS) that send the old Turkish article URLs to their English versions. Keep them; the Turkish texts are in git history.
- `feed.xml` (Atom) and `og-image.png` (1200×630 link preview) are maintained by hand.

## Adding a new article

1. Article page: `writing/<slug>/index.html`, copied from an existing article. Update `<title>`, `description`, `canonical`, `og:title`, `og:description` (= the subtitle/dek line), `og:url`; keep `og:type` article, `og:image`, `twitter:card` and the feed `<link rel="alternate">`.
2. Home page list: add the entry at the top of the Writing list in `index.html` (and a project card link if relevant).
3. Sitemap: add the URL to `sitemap.xml`.
4. Feed: add an `<entry>` at the top of `feed.xml` (title, link, id, published month as `YYYY-MM-01T00:00:00Z`, the dek as summary) and set the feed's `<updated>`. Use real characters, not HTML entities like `&rsquo;`. Check it is well-formed.
5. Last updated: set the footer date to the publish day on every page you touched.

## Commit rules

- Message in English, imperative mood, summary line ≤72 characters (e.g. "Add …", "Fix …", "Publish …").
- If the reason is not obvious, add a blank line and then a short "why" paragraph.
- One commit = one meaningful change. Do not mix unrelated edits.
- No meaningless messages: "update", "Add files via upload", "wip", "fix stuff", etc.
- Commits are authored by İlkay Murat Ertekin <40001929+imertekin@users.noreply.github.com> only. No `Co-Authored-By`, `Claude-Session` or "Generated with" trailers.
- Before pushing, check the message with `git log -1`.
- Never force-push to `main`.
