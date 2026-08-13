# Dr. Umm-e-Laila — Portfolio (white + purple)

Modern single-page portfolio: hero + CV download, about + stats, experience (with full professorial duties), education, research focus, a searchable/categorised publications index (62 entries), and a contact section with real links + a message form. Static — no build step.

```
portfolio/
├── index.html          ← the whole site
├── CV_UmmeLaila.pdf     ← linked by the "Download CV" button (latest CV)
├── assets/profile.jpg   ← portrait
└── README.md
```

## Publications
- Grouped into **International Journal Papers, National Journal Papers, Conference Papers, and Books & Chapters** (shown as sections when the "All" filter is active; filter buttons narrow to one category).
- **44 of 62** entries link directly to their DOI / source (title → opens the paper). The rest have no public link in the CV.
- Every entry has a **"Cited by · Scholar ↗"** link that opens a Google Scholar title search showing the live citation count. Scholar blocks automated reading and per-paper counts change constantly, so these are live links rather than hard-coded numbers.
- The header shows **"Cited 780+ times"** linking to the verified profile: https://scholar.google.com/citations?user=wib1gQkAAAAJ (total was ~789 at time of build — Scholar updates it automatically).

## Contact links (all live)
- Email: Umme.laila@iobm.edu.pk · WhatsApp: +92 331 5129228
- Google Scholar (verified profile) · ResearchGate: Umme-Laila-2 · ORCID: 0000-0001-9975-4483
- LinkedIn currently points to a name search — paste your exact profile URL in the matching `<a class="cd">` card if you have it.

## Make the message form deliver to ulaila2002@gmail.com (1 minute)
The contact form is wired to **Web3Forms** (free, no server needed). To turn it on:
1. Go to https://web3forms.com and enter **ulaila2002@gmail.com**.
2. They email you an **Access Key** — copy it.
3. In `index.html`, find `const WEB3FORMS_KEY = "YOUR_ACCESS_KEY_HERE";` and paste your key between the quotes.
4. Redeploy. Submissions now arrive in the Gmail inbox; the sender's address is set as reply-to so you can reply directly.

Until a key is added, the form safely falls back to opening the visitor's email app addressed to ulaila2002@gmail.com. A spam honeypot and inline success/error messages are already built in.

## Deploy to Vercel
- **Drag & drop:** https://vercel.com/new → drop this folder → Deploy.
- **GitHub:** push to a repo → Vercel → Add New → Project → Import → preset "Other" → Deploy.
- **CLI:** `npm i -g vercel && vercel && vercel --prod`

## Editing
- **Add a publication / real citation counts:** edit the `PUBS` array in the `<script>`. To pin a static number instead of the live Scholar link, this is where you'd add it. `type` is one of `journal-intl`, `journal-local`, `conference`, `book`.
- **Colors/fonts:** design tokens in the `:root` block at the top of `<style>`.
