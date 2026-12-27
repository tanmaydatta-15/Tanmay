# Tanmay — Personal Portfolio

A warm, minimalist, zero-dependency developer portfolio built with plain HTML, CSS, and vanilla JavaScript for GitHub Pages.

**Live site:** https://tanmaydatta-15.github.io/Tanmay/

## Featured Projects

| Project | Description | Links |
| --- | --- | --- |
| **OneCraft** | Offline-first Android media player, PDF Studio & privacy browser (`Kotlin`, `Compose`, `Media3`, `Rust`, `GPL-3.0`) | [GitHub](https://github.com/tanmaydatta-15/OneCraft-) |
| **Zerovoice** | Open-source free voice typing alternative (`Kotlin`, `Android`, `Open Source`) | [GitHub](https://github.com/tanmaydatta-15/Zerovoice) |
| **Web Player** | Zero-dependency browser audio deck with offline Web Audio demos and local file playback | [./player/](./player/) |

## Folder Structure

```text
.
├── .github/workflows/deploy-pages.yml   # GitHub Pages deployment workflow
├── .nojekyll                            # Disable Jekyll processing on GitHub Pages
├── assets/
│   └── avatar.jpg                       # Existing profile image asset (drop WebP photos here)
├── player/
│   └── index.html                       # Standalone Web Player (Web Audio + local files)
├── index.html                           # Main portfolio page
├── package.json                         # Optional local dev server & lint scripts
├── README.md                            # Project overview and usage
└── site-config.json                     # Editable profile, F-Droid, email, and snapshots config
```

## Customization

Edit [`site-config.json`](./site-config.json) to update:

- `contactEmail` — single email address used by the **Copy Contact Email** button in the footer.
- `fdroidRepoUrl`, `fdroidReady`, and `fdroidStatusNote` — F-Droid URL and readiness message.
- `snapshots` — horizontal photo rail items. Add `.webp` images into `assets/` and point each item's `image` field to `./assets/<filename>.webp`.

The site supports both light mode (default warm stone) and dark mode (`html[data-mode="dark"]`), persisted in `localStorage` across both the main site and `./player/`.

## Local Preview

Since the site has zero build dependencies, any static HTTP server works:

```bash
# Using Python
python3 -m http.server 8000

# Or using npx serve
npx serve .
```

Then open `http://localhost:8000` (Python) in your browser.
