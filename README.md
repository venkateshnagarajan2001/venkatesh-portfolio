# Venkatesh Nagarajan — Engineering Portfolio

Bilingual (EN/DE) single-page portfolio. React + Vite, dark technical-drawing theme, fully static — free to host on GitHub Pages.

---

## How to edit content (no coding needed)

**Everything you would ever want to change lives in `src/content.js`.**

- Contact details, links, CV file paths → the `site` object at the top
- All text (both languages) → `content.en` and `content.de`
- Add/remove a project → add/remove an entry in `projects.items` (do it in **both** `en` and `de`)
- Swap an image → drop the new file into `public/assets/` and update the `src` path in `content.js`
- Update your CV → replace `public/assets/Venkatesh_Nagarajan_CV_EN.pdf` / `..._DE.pdf` (keep the same filenames and nothing else needs to change)

You never need to touch anything in `src/components/`.

## Run locally

```bash
npm install     # first time only (requires Node.js 18+)
npm run dev     # opens http://localhost:5173
npm run build   # production build → dist/
```

## Deploy to GitHub Pages (free)

1. Create a new GitHub repository (e.g. `portfolio`), push this folder to it:
   ```bash
   git init
   git add .
   git commit -m "Initial portfolio"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/portfolio.git
   git push -u origin main
   ```
2. In the repo: **Settings → Pages → Source: "GitHub Actions"**
3. Done. The included workflow (`.github/workflows/deploy.yml`) builds and publishes
   automatically on every push. Your site appears at
   `https://YOUR_USERNAME.github.io/portfolio/`

Alternative: [Vercel](https://vercel.com) or [Netlify](https://netlify.com) — import the repo, framework preset "Vite", done.

## Structure

```
public/assets/       images + downloadable CVs
src/content.js       ← ALL text and data (EN + DE) — edit here
src/styles.css       design tokens & styling
src/components/      section components (Nav, Hero, Projects, ...)
```

## Design notes

The visual language borrows from the DIN technical drawing sheet: page frame with
grid references, dimension-line section headers, figure captions, and a title-block
footer. Accent color `#45c4b0` echoes the Abaqus viewport. Fonts: IBM Plex Sans + Mono.
