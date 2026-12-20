# Zac Hollyock: portfolio site

Plain HTML and CSS, no build step. Open `index.html` in a browser to preview.

- `index.html`: home page (about, projects, experience, certificates, skills, contact)
- `projects/mine-operations.html`: Iron Wattle Mining Report case study (live Power BI embed). Its layout (at a glance, live report, pages, KPIs, how I built it) is the pattern for every project page
- `portfolio.css`: personal colours and the page sections; it loads `styles.css`, `tokens.css` and `base.css`

## Adding a certificate you've passed

In `index.html`, find the certificate under "Working towards", move its `<li>` into the "Earned" list, change `class="cert cert-slot"` to `class="cert"`, and swap the status line for the date and verify link. The steps are also in a comment above that list.

## Projects

The goal is three strong projects, not lots of small ones. Each gets one card on the home page and one case study page.

- To add a project, copy `projects/mine-operations.html`, keep the sections and swap the content. The card to copy is in the Projects section of `index.html`, with a comment showing how.
- The live report is a Power BI Publish to web embed in the "live report" section. Republishing from Power BI Desktop updates it without changing the link. Anyone can see a Publish to web report, so only use it with synthetic or public data.
- The raw and cleaned sample tables on that page are real rows from the drill log (`04_Drill_Production_2025.csv`).

## Live site

The repository is public and GitHub Pages deploys `main` (root) to https://zachollyock.github.io/.
