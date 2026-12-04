# Sagada Mountain Province — Tourism Guide

A responsive static website about Sagada (Ganduyan), Mountain Province, Philippines.
Built with semantic HTML5, CSS3, and vanilla JavaScript. No build tools required.

## Project structure
```
sagada-site/
├── index.html          <- main page (all 7 sections)
├── favicon.svg         <- site icon
├── assets/             <- 6 real Sagada photos from Wikimedia Commons
│   ├── hero-sagada.jpg
│   ├── hanging-coffins.jpg
│   ├── sumaguing-cave.jpg
│   ├── bomod-ok-falls.jpg
│   ├── rice-terraces.jpg
│   └── st-mary-church.jpg
└── .nojekyll           <- tells GitHub Pages not to ignore files
```

## Website contents (requirement checklist)
- **Home** — welcoming hero overview with background photo and 2 CTA buttons
- **About Us** — purpose and group/organization introduction
- **Main Content** — 6 destinations with real photographs
- **Gallery** — 6 real Sagada photos + embedded YouTube video (multimedia element)
- **Resources** — travel tips and 3 external hyperlinks
- **Contact Us** — email (mailto link), location, and a tourism-site button
- **References** — sources with hyperlinks and photo credits

## How to publish on GitHub Pages (no Git required)

1. Go to https://github.com and sign in.
2. Click the **+** icon (top right) → **New repository**.
3. Repository name: e.g. `sagada-tourism-guide` (this becomes your URL).
4. Set it to **Public**, leave other options as default, click **Create repository**.
5. On the new repository page click **uploading an existing file**.
6. Drag in **all files and the assets folder** from this `sagada-site` folder
   (index.html, README.md, .nojekyll, and the whole assets folder).
7. Click **Commit changes**.
8. Go to **Settings** → **Pages** (left sidebar).
9. Under **Build and deployment**:
   - Source: **Deploy from a branch**
   - Branch: **main** (or master) and folder: **/ (root)**
   - Click **Save**.
10. Wait 1–2 minutes, then refresh the Pages page. Your live URL appears at the top:
    `https://YOUR_USERNAME.github.io/sagada-tourism-guide/`

## Testing locally before pushing
Open PowerShell in this folder and run:
```
py -m http.server 8010
```
Then visit http://localhost:8010/index.html

## Making changes later
- Edit `index.html` (e.g. group name, email address, links).
- To update GitHub without Git: open the file in the repository on github.com,
  click the pencil icon, edit, then **Commit changes**.
- The live site updates within a minute or two.

## Credits
Photos from Wikimedia Commons (CC BY-SA). See the References section of the site
for each photographer and license. Video: "SAGADA MOUNTAIN PROVINCE" on YouTube.
