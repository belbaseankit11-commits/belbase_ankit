# Ankit Belbase: academic website

A static, single-page academic portfolio (HTML, CSS and a little JavaScript). No build step and no third-party dependencies, so it works as-is on GitHub Pages.

## Structure

```
index.html            Page content
favicon.svg           Favicon
css/style.css         All styling
js/main.js            Mobile menu and active-section highlighting
assets/
  Ankit_Belbase_CV.pdf   Downloadable CV
  img/                   Portrait (two sizes) and apple-touch icon
  img/papers/            Graphical abstracts (thumbnail and full size) for each paper
.nojekyll             Tells GitHub Pages to serve files as they are
```

All paths are relative, so the site works under a project URL such as `https://USERNAME.github.io/REPOSITORY/`.

## Deploy on GitHub Pages

1. Create a new repository on GitHub (for a root address use `USERNAME.github.io`, otherwise any name).
2. Upload the contents of this folder to the repository root, or push them:
   ```
   git init
   git add .
   git commit -m "Add academic website"
   git branch -M main
   git remote add origin https://github.com/USERNAME/REPOSITORY.git
   git push -u origin main
   ```
3. In the repository, open **Settings > Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select branch `main` and folder `/ (root)`, then **Save**.
4. After a minute or two the site is live at `https://USERNAME.github.io/REPOSITORY/`.
5. Replace `https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/` in the `<link rel="canonical">` tag of `index.html` with your real URL.

## Before publishing: things to check

- **LinkedIn and GitHub:** no URLs were supplied, so they are left out. In `index.html`, uncomment the marked lines (in the home links and in the Contact section) and add your URLs.
- **Co-authored papers:** seven papers show shortened author lists ("et al.") taken from your publications list. Replace them with the full author lists from the publisher pages, and add volume and article numbers where available.
- **First-author paper:** the author list on the site has 12 names (from a collaborator's site that cites the published paper), while your Word list shows 5. Check the publisher page and edit if needed.
- **Paper status:** all five journal papers are marked "Published" because the CV gives final DOIs. Change the label if any of them is not yet in print.
- **Privacy:** the References section and the CV PDF show your referees' emails and phone numbers publicly. Remove the `references` section in `index.html` (and its menu link) if you would rather share them on request.
- **Dates:** the MS and consultant positions are shown with end dates from the CV. Update them if your situation changes.

## Updating content

Everything lives in `index.html`. To add a publication, copy an existing `<li class="media-item">` inside the `pub-list`, edit the title, authors, venue and DOI, and put a graphical abstract in `assets/img/papers/` (a ~560 px thumbnail and a larger version). Put the newest year first.
