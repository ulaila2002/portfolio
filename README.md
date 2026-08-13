# Dr. Umm-e-Laila — Portfolio (white + purple)

A modern single-page portfolio: hero with CV download, about + stats, experience, education, research focus areas, a searchable publications index (56 papers + books), and a contact form. Static — no build step.

```
portfolio/
├── index.html          ← the whole site
├── CV_UmmeLaila.pdf     ← linked by the "Download CV" button
├── assets/profile.jpg   ← portrait
└── README.md
```

## Deploy to Vercel
- **Drag & drop:** go to https://vercel.com/new and drop this folder. Click Deploy.
- **GitHub:** push the folder to a repo, then Vercel → Add New → Project → Import. Framework preset: Other. Deploy.
- **CLI:** `npm i -g vercel && vercel && vercel --prod`

## Before you publish — edit these placeholders in index.html
1. **Email:** replace every `youremail@example.com` (nav icon, contact card, and the contact form's `mailto:` at the bottom of the script).
2. **Google Scholar / LinkedIn:** set the real URLs in the nav `.nav-social` links and in the two `.cd` contact cards (currently `href="#"`).
3. **Add a publication:** append to the `PUBS` array in the `<script>`. `type` is one of `journal-intl`, `journal-local`, `conference`, `book`. Counts/search update automatically.
4. **Colors:** all purple/neutral tokens live in the `:root` block at the top of `<style>`.
