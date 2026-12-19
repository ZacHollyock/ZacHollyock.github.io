# Zac Hollyock: portfolio site

Plain HTML and CSS, no build step. Open `index.html` in a browser to preview.

- `index.html`: home page (about, projects, experience, certificates, skills, contact)
- `projects/mine-operations.html`: Mine Operations Data Pipeline case study. Its layout (at a glance, dashboard, KPIs, how I built it) is the pattern for every project page
- `portfolio.css`: personal colours and the page sections; it loads `styles.css`, `tokens.css` and `base.css`

## Adding a certificate you've passed

In `index.html`, find the certificate under "Working towards", move its `<li>` into the "Earned" list, change `class="cert cert-slot"` to `class="cert"`, and swap the status line for the date and verify link. The steps are also in a comment above that list.

## Projects

The goal is three strong projects, not lots of small ones. Each gets one card on the home page and one case study page.

- To add a project, copy `projects/mine-operations.html`, keep the sections and swap the content. The card to copy is in the Projects section of `index.html`, with a comment showing how.
- The Mine Operations page has three more sections ready to switch on when you have the content: key DAX measures, what the report shows, and design choices and next steps. They're in a comment near the bottom of the page.
- To embed the live Power BI report, use Publish to web and paste the link into the commented iframe in the Dashboard section. Anyone can see a Publish to web report, so only use it with synthetic or public data.

## Going live

The repository is private, so GitHub Pages is off. When it's ready: make the repository public, then turn on Pages (Settings > Pages > Deploy from branch > `main` / root). It will be at https://zachollyock.github.io/.
