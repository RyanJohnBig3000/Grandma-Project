# Easy Phone

A large-text, high-contrast phone interface for older users: calls, messages, photos and a calendar. One file (`index.html`), no build step.

## Publish on GitHub Pages
1. Create a new repository on GitHub (for example `easy-phone`).
2. Upload `index.html`, `.nojekyll` and `README.md` to the repository's root (Add file > Upload files).
3. Go to Settings > Pages. Under "Build and deployment", set Source to "Deploy from a branch", Branch to `main` and folder to `/ (root)`, then Save.
4. After a minute or two the site is live at `https://YOUR-USERNAME.github.io/easy-phone/`.

## Notes
- Contacts, photo groups, photos and appointments are kept in memory only and reset when the page is reloaded.
- The font loads from Google Fonts; if it is blocked, the page falls back to Verdana.
