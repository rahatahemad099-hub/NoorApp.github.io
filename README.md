# Noor — Dua for Study (GitHub Pages build)

## Upload these files to the ROOT of your GitHub repository

- `index.html`
- `bismillah-art.png`
- `icon.svg`
- `manifest.webmanifest`
- `sw.js`

**Important:** Keep `index.html` and `bismillah-art.png` in the same folder.
The page loads the artwork with the relative path `./bismillah-art.png`.
Do not use a Windows temporary path such as `file:///C:/Users/...`.

## Publish with GitHub Pages

1. Extract this ZIP.
2. Open your GitHub repository.
3. Upload all five files from inside the extracted folder directly to the repository root (not a nested folder).
4. Commit the changes.
5. In repository Settings → Pages, select the branch and `/ (root)` as the publishing source.
6. Open the published HTTPS GitHub Pages URL.

After the first successful load, the service worker can cache the app and artwork for offline use.

## Troubleshooting a missing Bismillah image

- Check that the exact filename is `bismillah-art.png` (lowercase).
- Check that it is next to `index.html`.
- Check that the repository contains the image at `https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/bismillah-art.png`.
- After updating, hard-refresh the site. If an old cached version remains, close the site and reopen it after the new deployment finishes.

This project uses relative paths so it works when hosted at a GitHub Pages project URL.
