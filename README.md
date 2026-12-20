# Nallabelli Akash – Portfolio

Personal portfolio website of **Nallabelli Akash**, an IT infrastructure, networking and cyber security professional based in Hyderabad, India.

It is a single-file website (`index.html`) with no build step, so it can be hosted for free on GitHub Pages, Netlify or any static host.

**LinkedIn:** [linkedin.com/in/nallabelli-akash](https://www.linkedin.com/in/nallabelli-akash/)

---

## What is on the site

| Section | Content |
|---|---|
| Hero | Animated name, typed job titles, skill chips, resume downloads and a 3D network sphere |
| Cyber security | Radar chart, skill bars, an illustrative daily-routine terminal and six security cards |
| Experience | Timeline: Pearl Distillery, Lactalis India, Foster Technologies, Edzu Edtech |
| Projects | CCTV-Monitor (PowerShell), 120+ camera installation, daily task automation (PowerShell and .NET), uninterrupted network, ESSL biometric rollout |
| Salesforce | Administrator training and developer basics |
| SAP | SAP PP support and ABAP training |
| Skills and roles | Skill cards and target roles |
| LinkedIn and contact | Profile link, email, phone |

## Features

- **Dark theme by default**, with a manual light/dark toggle (the "Theme" link).
- **Device-aware layout:** an app-style layout with a bottom tab bar on phones and tablets, and the full desktop layout on PCs.
- **3D and 2D animation:** a Three.js sphere, a drifting network background, a typed role line, counters, a radar chart, scroll reveals, 3D card tilt and a skills ticker.
- **Accessibility:** it respects the "reduce motion" setting, and the controls can be used with a keyboard.
- **Resume downloads:** 10 role-based resume PDFs are embedded in the page.

## Project structure

```
.
├── index.html   # the whole website (HTML, CSS, JS and embedded resume PDFs)
└── README.md
```

## Deploy on GitHub Pages

1. Create a new repository on GitHub, for example `akash-portfolio`.
2. Upload `index.html` and `README.md` to the repository root.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and the `/ (root)` folder, then click **Save**.
6. After a minute or two the site is live at:

   `https://<your-github-username>.github.io/akash-portfolio/`

> Tip: to get the shorter address `https://<your-github-username>.github.io`, name the repository exactly `<your-github-username>.github.io`.

### Other hosts

- **Netlify:** drag and drop `index.html` at [app.netlify.com/drop](https://app.netlify.com/drop).
- **Cloudflare Pages or Vercel:** import the repository. No build command is needed, and the output folder is the root.

### Custom domain (optional)

Buy a domain, then add it under **Settings → Pages → Custom domain** and add the DNS records GitHub shows you. HTTPS is turned on automatically.

## Run locally

Open `index.html` in any modern browser. For a local server:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Customize

Everything is in `index.html`.

- **Text and projects:** edit the HTML inside each `<section>`.
- **Security radar and bars:** change the `AX` list in the script (for example `["Identity and access",88]`). These percentages are self-assessed.
- **Skill chips:** change the `S` list in the script.
- **Colors:** change the CSS variables at the top (`--bg`, `--a`, `--b`, and so on).
- **Resumes:** each PDF is stored as base64 in the `window.RES` script at the bottom of the file. To update one, re-encode the new PDF (`base64 -w0 resume.pdf` on Linux) and replace its value.
- **Default theme:** the `<html>` tag has `data-theme="dark"`. Change it to `light` to default to the light theme.

## Notes

- The 3D sphere loads **Three.js r128 from cdnjs**, and the fonts load from Google Fonts. An internet connection is needed for those. The rest of the page works without it.
- The terminal and camera-status panels are **illustrations**, not live data.
- The page is public, so the email, phone number and resumes in it will be too. Remove anything you don't want shared before you publish.

## Tech stack

HTML5, CSS3 (custom properties, grid, flexbox), vanilla JavaScript, [Three.js](https://threejs.org/) r128, the Canvas 2D API and SVG.

## License

© 2026 Nallabelli Akash. All rights reserved. Please don't copy the content, resumes or personal details. If you want to reuse the layout, contact the author first.

## Contact

- Email: nallabelliakash@gmail.com
- Email (alternate): akashnallabelli2003@outlook.com
- LinkedIn: [nallabelli-akash](https://www.linkedin.com/in/nallabelli-akash/)
- Location: Hyderabad, Telangana, India
