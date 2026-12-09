# OCT Scan – company website

Static website for **OCT Scan**, a New Zealand structural scanning, intrusive investigation and materials testing company.

## Pages

| File | Content |
|---|---|
| `index.html` | Home: positioning, services overview, process, client types |
| `capabilities.html` | Scanning & NDT, intrusive investigation, materials testing, reporting, quality & safety |
| `projects.html` | Project experience (template cards – replace with real projects) |
| `team.html` | Staff profiles (placeholders – replace with real people) and memberships |
| `contact.html` | Quote request form and contact details |
| `assets/style.css` | Shared styles (graphite / grey palette, orange highlights) |
| `assets/logo-mark.svg` | Logo mark (Grid concept) |

No build step is needed to host it. It's plain HTML and CSS.

## Before going live

- [ ] Replace every `[placeholder]` (names, phone, address, NZBN, GST, project clients).
- [ ] Add real staff photos and project photos (with client permission).
- [ ] Create a Formspree (or similar) form and replace `YOUR_FORM_ID` in `contact.html`.
- [ ] Register the domain (e.g. `octscan.co.nz`) and set up `hello@` email.
- [ ] Only claim accreditations and memberships you actually hold.

## Hosting options

- **GitHub Pages:** Settings → Pages → deploy from the `main` branch, root folder.
- **Netlify / Cloudflare Pages:** connect the repo; there's no build command, and the publish directory is the repo root.
