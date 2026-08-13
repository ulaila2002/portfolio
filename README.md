# Dr. Umm-e-Laila — Portfolio (white + purple)

Modern single-page portfolio: hero with CV download, about + stats, experience (with full professorial duties), education, research focus, a searchable publications index (56 papers + books), and a contact section with real links + a message form. Static — no build step.

```
portfolio/
├── index.html          ← the whole site
├── CV_UmmeLaila.pdf     ← linked by the "Download CV" button (your latest CV)
├── assets/profile.jpg   ← portrait
└── README.md
```

## Contact links already wired in
- Email: Umme.laila@iobm.edu.pk (nav icon, contact card, and the message form)
- WhatsApp: +92 331 5129228 → wa.me/923315129228
- ORCID: 0000-0001-9975-4483 → direct link
- ResearchGate: Umme-Laila-2 → direct profile link
- Google Scholar & LinkedIn currently point to a **name search** (I don't have the exact profile URLs). To make them exact, open your profile, copy the URL, and replace the `href` in the two matching `<a class="cd" ...>` cards (and the nav `.nav-social` Scholar link).

## Deploy to Vercel
- **Drag & drop:** go to https://vercel.com/new and drop this folder → Deploy.
- **GitHub:** push the folder to a repo, then Vercel → Add New → Project → Import. Framework preset: Other → Deploy.
- **CLI:** `npm i -g vercel && vercel && vercel --prod`

## Editing
- **Add a publication:** append to the `PUBS` array in the `<script>`. `type` is one of `journal-intl`, `journal-local`, `conference`, `book`. Counts/search update automatically.
- **Colors:** all purple/neutral tokens live in the `:root` block at the top of `<style>`.
- **Replace the photo:** drop a new square image at `assets/profile.jpg`.
