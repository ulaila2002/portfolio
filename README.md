# Dr. Umm-e-Laila — Portfolio

A single-page academic portfolio: hero, career timeline, a filterable/searchable publications index (56 papers + 6 books/chapters), editorial service, awards, credentials, and references.

Static site — no build step, no dependencies. Just HTML/CSS/JS.

```
portfolio/
├── index.html        ← the whole site
├── assets/
│   └── profile.jpg   ← portrait
└── README.md
```

## Deploy to Vercel

**Option A — drag & drop (fastest)**
1. Go to https://vercel.com/new
2. Drag the `portfolio` folder onto the page (or zip it and upload).
3. Vercel auto-detects it as a static site. Click **Deploy**. Done.

**Option B — GitHub + Vercel (recommended for a real domain)**
1. Create a new GitHub repo and push these files:
   ```bash
   cd portfolio
   git init && git add . && git commit -m "portfolio"
   git branch -M main
   git remote add origin https://github.com/<you>/<repo>.git
   git push -u origin main
   ```
2. On Vercel: **Add New → Project → Import** your repo.
3. Framework Preset: **Other**. Leave build & output settings empty. Click **Deploy**.

**Option C — Vercel CLI**
```bash
npm i -g vercel
cd portfolio
vercel        # follow prompts; accept defaults
vercel --prod # promote to production
```

## Editing

- **Contact / socials:** edit the reference cards near the bottom of `index.html` (search for `id="contact"`). Add your email, LinkedIn, or Google Scholar link.
- **Add a publication:** find the `PUBS` array in the `<script>` at the bottom and add an object. Filter counts, search, and totals update automatically:
  ```js
  {t:"Title", v:"Venue name", y:2026, type:"journal-intl",
   tags:[{k:"hec",v:"HEC W"},{k:"if",v:"IF 2.0"}]}
  ```
  `type` is one of: `journal-intl`, `journal-local`, `conference`, `book`.
- **Colors / fonts:** all design tokens live in the `:root` block at the top of the `<style>`.
- **Replace the photo:** drop a new square image at `assets/profile.jpg`.
