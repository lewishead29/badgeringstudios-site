# badgeringstudios.com

Static company website for Badgering Studios Ltd, served by GitHub Pages
at https://badgeringstudios.com (custom domain set in `CNAME`).

No build step, no dependencies. Edit the HTML/CSS and push to `main`.

Legal details must match Companies House (company 17594504) exactly.

## Pages

- `/` (`index.html`, `styles.css`): the company home page, with a Games section and an Apps section.
- `/privacy.html`: privacy notice for the website itself.
- `/akimbo/`: the Akimbo page. It is also Akimbo's App Store support page, so keep the Help section and support@badgeringstudios.com on it.
- `/akimbo/terms/` and `/akimbo/privacy/`: Akimbo's terms of use and privacy policy. The app links to these addresses, so do not move them.

Akimbo's pages share `akimbo/akimbo.css`, the fonts in `akimbo/fonts/` (subsets of Bricolage Grotesque and DM Sans, both SIL Open Font License, licences alongside) and the pictures in `akimbo/img/`.

Akimbo is on the App Store (id 6847879387). The badge on its page, `akimbo/img/app-store-badge.svg`, is Apple's own artwork: do not recolour or redraw it.

- `/mega-jump-racing/`: the Roblox game's page. When the game is public, swap "Coming to Roblox" here and on the home page for the Play on Roblox link (the line is ready in a comment).

## Adding a game or an app

1. In `index.html`, copy the `<li class="app">` block inside `<ul class="app-list">` and put the new one where it should appear in the list.
2. Set `--app-colour` (the cover colour) and `--app-ink` (the colour of the icon drawn on it) in its `style` attribute.
3. Swap the icon `<svg>`, the cover picture (`app-art`, a cut-out about 300 px wide, with `alt=""` because it is decoration), the name, the one-line description, the status line and the link.
4. Give the app its own folder, like `akimbo/`, for its page, terms and privacy policy.

Each app is one row: cover on the left, words on the right, stacked on phones. More apps simply add more rows.
