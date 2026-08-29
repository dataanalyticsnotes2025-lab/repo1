# Kestrel Ridge College — website

A simple static website (HTML + CSS, no build step, no dependencies) for a
fictional small college. Five pages — Home, About, Academics, Admissions,
Contact — sharing one stylesheet at `css/style.css`.

```
kestrel-ridge-college/
├── index.html
├── about.html
├── academics.html
├── admissions.html
├── contact.html
└── css/
    └── style.css
```

## Preview locally

Just open `index.html` in a browser — no server needed. (Or run
`python3 -m http.server` from this folder and visit `http://localhost:8000`.)

## Host it on GitHub Pages

1. **Create a repository.**
   Go to [github.com/new](https://github.com/new), give it a name (e.g.
   `kestrel-ridge-college`), and create it — public, no README/license needed
   since you already have files.

2. **Push these files to it.** From inside this folder:
   ```bash
   git init
   git add .
   git commit -m "Initial site"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO.git
   git push -u origin main
   ```
   Replace `YOUR-USERNAME/YOUR-REPO` with your actual GitHub username and
   repository name.

3. **Turn on Pages.**
   On GitHub, go to your repo → **Settings** → **Pages** (left sidebar).
   Under "Build and deployment", set **Source** to **Deploy from a branch**,
   choose branch **main** and folder **/ (root)**, then click **Save**.

4. **Visit your site.**
   After a minute or two, GitHub shows the live URL at the top of that same
   Pages settings screen — typically:
   ```
   https://YOUR-USERNAME.github.io/YOUR-REPO/
   ```

That's it — no build tools, no server to maintain. Any time you push a
change to `main`, GitHub Pages redeploys automatically within a minute or
two.

## Customizing

- Swap the college name, copy, and fictional stats throughout the `.html`
  files with real content.
- Colors, fonts, and spacing all live in `css/style.css` as CSS variables at
  the top of the file (`:root { ... }`) — change those to re-theme the whole
  site at once.
- Fonts (Fraunces, Inter, IBM Plex Mono) load from Google Fonts via the
  `<link>` tags in each page's `<head>`.
