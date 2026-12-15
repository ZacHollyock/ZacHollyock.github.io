# Zac Hollyock: portfolio site

Plain HTML and CSS, no build step. Open `index.html` in a browser to preview.

- `index.html`: home page (about, projects, experience, certificates, skills, contact)
- `projects/mine-operations.html`: Mine Operations Data Pipeline case study
- `portfolio.css`: personal colours and the page sections; it loads `styles.css`, `tokens.css` and `base.css`

## Adding a certificate you've passed

In `index.html`, find the certificate under "Working towards", move its `<li>` into the "Earned" list, change `class="cert cert-slot"` to `class="cert"`, and swap the status line for the date and verify link. The steps are also in a comment above that list.

## Going live

The repository is private, so GitHub Pages is off. When it's ready: make the repository public, then turn on Pages (Settings > Pages > Deploy from branch > `main` / root). It will be at https://zachollyock.github.io/.
