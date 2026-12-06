# Precious Okpunor — Portfolio

A static portfolio site with a built-in CMS. No build step, no framework.

| File | What it is |
|---|---|
| `index.html` | The website (Home, Work, About, Contact, case studies, 404) |
| `404.html` | Copy of index.html that Netlify serves for unknown paths |
| `content.js` | **All text, images, projects and social links** |
| `admin.html` | The CMS: edit `content.js` visually, with a live preview |
| `images/` | Your own images |
| `netlify.toml` | Netlify settings |

## Pages
`/#home` `/#work` `/#about` `/#contact` and one page per project, e.g. `/#montra`.

## Deploy (first time)
1. Create a GitHub repo (e.g. `portfolio`) and push this folder to it.
2. On Netlify: **Add new site → Import an existing project → GitHub →** pick the repo. Leave the build command empty, publish directory `.`
3. Done. Every push to `main` redeploys automatically.

## Editing with the CMS
Open `https://your-site.netlify.app/admin.html`.

- **Projects**: add, duplicate, reorder (↑ ↓) or delete. Each project has its own page address.
- **Images**: every image spot is a list. Paste a link, type a path like `images/me.jpg`, or **Upload**.
  Two or more images make that spot transition automatically (style and speed in *Site & socials*).
  An empty list shows a dashed placeholder on the site so you can see where images go.
- **Social links**: *Site & socials → Social media links*. Pick an icon (X, LinkedIn, Instagram, Dribbble,
  Behance, GitHub, TikTok, YouTube, email, website) and paste the URL. Icons without a link are hidden.
- Edits are kept as a draft in your browser until you publish.

### Publishing from the CMS (recommended)
Click **GitHub settings** once and enter your username, repo, branch and a fine-grained token
(GitHub → Settings → Developer settings → Fine-grained tokens → this repo only → Contents: Read and write).
Then **Publish** commits `content.js` and any uploaded images; Netlify redeploys in about a minute.
The token is stored only in that browser. Anyone can open admin.html, but nobody can publish without your token.

### Without GitHub
Click **Download content.js** (and any uploaded images), replace the files in your repo, and push.

## Notes
- The original images are still loaded from Framer's CDN (`framerusercontent.com`). If you close the Framer
  site, re-upload them through the CMS so they live in `images/`.
- Editing by hand: open `content.js` — it's plain, commented data.
