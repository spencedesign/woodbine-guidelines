# Woodbine Lands — Visual Identity Guidelines

Static GitHub Pages site. No build step required.

## Publish

1. Create a **public** GitHub repository named `woodbine-guidelines` at https://github.com/new (do not add an initial README, Gitignore or license).
2. Open the repository and click **uploading an existing file** (or **Add file → Upload files**).
3. Unzip the provided archive, then drag the **contents** of this directory into the upload area: `index.html`, `assets/`, `README.md` and `.nojekyll` (the hidden file is optional). Commit to `main`.
4. Open **Settings → Pages**. Set **Build and deployment → Source: Deploy from a branch**, **Branch: main**, **Folder: /(root)**, then click **Save**.
5. Your published URL will be: https://cemspen.github.io/woodbine-guidelines/ (assuming you use the GitHub account currently connected to ChatGPT and the repository name shown above).

Future updates: replace `index.html` in the same repository, commit, and refresh the published site once deployed. Keep `assets/` for PDF downloads.

## Privacy

A public GitHub repository and its Pages website are publicly accessible. All artwork, PDF pages, copy and SVGs should be approved for public hosting before upload. GitHub Pages does **not** provide link-only protection.

## Assets

- `index.html` — website (inline CSS, JavaScript and image previews).
- `assets/woodbine-lookbook.pdf` — web-optimized 16-page lookbook PDF, preserving vector content and selectable text where supported; images recompressed to fit GitHub's browser upload limits.
- `assets/woodbine-logo.svg` and `assets/racetrack-motif.svg` — original SVG assets.

Adobe Fonts is loaded from the supplied Adobe-hosted project `https://use.typekit.net/rrk4zqw.css` and Lexend Deca from Google Fonts. No proprietary font files are included.
