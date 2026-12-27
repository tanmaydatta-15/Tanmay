# Why This Portfolio Ships Zero Build Dependencies

Most personal sites do not need a bundler, a Node runtime, or a hundred megabytes of `node_modules`. This site runs as plain **HTML, CSS, and vanilla JavaScript** deployed straight to GitHub Pages.

## Editable content via JSON

Instead of scattering profile links, snapshots, and posts across markup, everything lives inside `site-config.json`. Updating an Instagram link, contact email, or new blog post is a single commit right on GitHub.

```json
{
  "title": "Why This Portfolio Ships Zero Build Dependencies",
  "date": "Dec 2026",
  "readTime": "3 min read",
  "file": "./posts/zero-build-github-pages.md"
}
```

## Safe Markdown rendering in vanilla JS

When rendering Markdown directly in the browser, never pipe fetched text into `innerHTML`. Build nodes explicitly using `document.createElement` and `textContent` so headings, code blocks, lists, and links stay fast and XSS-safe.

## Benefits over time

- **Instant loads** — no framework hydration or runtime overhead.
- **Zero dependency drift** — nothing breaks when packages deprecate a year later.
- **Simple hosting** — push to `main` and GitHub Pages serves the exact files.

> Simplicity compounds. Every line you skip is one you never have to debug.
