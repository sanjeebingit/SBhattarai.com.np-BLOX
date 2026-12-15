# Silvics of syllabus species (SFB 111, Units 4–5)

A static website for GitHub Pages, built as ONE scrolling page (`index.html`): dashboard,
classification, taxonomy, silvics, memorize, 42 species sections and references, joined by
anchor links (`#classification`, `#sp-sal`, ...) with smooth scrolling. One comment section sits
at the end of the page.

Old addresses (`classification.html`, `species/sal.html`, ...) are tiny redirect pages that jump
to the matching section, so links already shared with students keep working.

For students with poor internet, `assets/silvics-offline.zip` (about 40 KB) holds a fully
self-contained copy: unzip it and open `index.html` in any browser. A button at the top of the
site downloads it. (GitHub's green **Code → Download ZIP** gives the whole site, PDFs included,
which also opens offline from `index.html`.)

## 1. Publish on GitHub Pages

1. Create a new public repository on GitHub, e.g. `silvics`.
2. Upload everything in this folder (keep the `assets/` and `species/` folders and the
   `.nojekyll` file) to the repository root.
3. In the repository: **Settings → Pages → Build and deployment → Source: Deploy from a branch**,
   branch `main`, folder `/ (root)`. Save.
4. After a minute the site is live at `https://<your-username>.github.io/silvics/`.
5. Open `assets/config.js` and set `siteUrl` to that address (no trailing slash).

## 2. Switch on comments (choose one)

### Option A — Disqus (Google, Facebook, X/Twitter or Disqus sign-in; guests optional)

1. Sign up at https://disqus.com and choose **"I want to install Disqus on my site"**.
2. Give the site a name; Disqus suggests a **shortname** (e.g. `iof-silvics`). Pick the free Basic plan.
3. Choose **Universal Code** as the platform (no further code needed; this site already contains it).
4. In `assets/config.js` set `provider: "disqus"` and `disqusShortname: "iof-silvics"`.
5. In the Disqus admin (**Settings → Community**) set moderation as you prefer, e.g. require
   approval of first comments, and decide whether guests may comment without signing in.
6. In **Settings → Advanced → Trusted Domains** add `<your-username>.github.io`.

Note: the free Disqus plan shows advertisements in the comment area; a paid plan removes them.

### Option B — giscus (GitHub sign-in only; no ads)

1. In the repository: **Settings → General → Features → Discussions** (tick it).
2. Install the giscus app on that repository: https://github.com/apps/giscus
3. Open https://giscus.app, enter `<your-username>/silvics`, pick a Discussion category
   (e.g. "Announcements" or a new "Comments" category) and copy the values shown for
   `data-repo`, `data-repo-id`, `data-category`, `data-category-id`.
4. In `assets/config.js` set `provider: "giscus"` and fill the `giscus` block.

The single page uses the comment thread id `home` (the old dashboard thread), so comments
already posted on the dashboard stay visible. Comments posted on the old separate pages remain
in your Disqus/giscus admin but are no longer shown on the site.

## 3. Editing content

The pages are generated from `src/data.py` with `src/build.py` (Python 3, no extra packages):

```
cd src
python3 build.py      # rewrites index.html, the redirect pages and assets/silvics-offline.zip
```

- `src/data.py` holds the species data; `src/pages.py` writes each section; `src/build.py`
  joins them into the single page and makes the offline zip.
- To correct a species, edit its row in `src/data.py`, rebuild and upload the changed files
  (`index.html` and `assets/silvics-offline.zip`).
- `assets/config.js` (your comment settings) is never overwritten by the build.
