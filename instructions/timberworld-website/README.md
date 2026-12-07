# Timber World Limited — Website

Static website (HTML · CSS · JavaScript). Runs on **GitHub Pages** with no build step and no server.

---

## 1. Folder map — what you can edit, and what you shouldn't

```
timberworld-website/
│
├── index.html            ✏️ Home page
├── about.html            ✏️ About / story / values
├── craft.html            ✏️ Process, timeline, quality, TWL OS
├── collections.html      ✏️ Catalogue page (cards come from collections.js)
├── projects.html         ✏️ Portfolio (cards come from projects.js)
├── contact.html          ✏️ Enquiry form + map
├── 404.html              ✏️ "Page not found"
│
├── assets/
│   ├── css/
│   │   ├── tokens.css    ✏️ SAFE   → brand colours, fonts, sizes, spacing
│   │   └── style.css     ⚙️ CORE   → layout & components (edit with care)
│   │
│   ├── js/
│   │   ├── config/
│   │   │   └── site-config.js   ✏️ SAFE → phone, email, WhatsApp, address, socials, menu, headline numbers
│   │   ├── data/
│   │   │   ├── services.js      ✏️ SAFE → "Eight ways we build"
│   │   │   ├── projects.js      ✏️ SAFE → project cards + galleries + filter sectors
│   │   │   ├── collections.js   ✏️ SAFE → doors, seating, tables, FSUs + door standard
│   │   │   └── portfolio.js     ✏️ SAFE → full 107-project list + "Trusted by" names
│   │   └── core/
│   │       └── main.js          ⚙️ CORE → renders everything; no edits needed
│   │
│   ├── images/           🖼️ ALL PICTURES (see section 3)
│   │   ├── brand/        logo-white.png, logo-dark.png, mark-*.png, favicon.png, og-image.jpg
│   │   ├── hero/         big banner photos
│   │   ├── about/
│   │   ├── services/     one photo per service (file name = service)
│   │   ├── process/      workshop / stage photos
│   │   ├── collections/  doors/ seating/ tables/ brand-assets/
│   │   ├── projects/     one folder per project
│   │   └── textures/     burgundy / cream / charcoal stripe backgrounds
│   │
│   └── docs/             📄 downloadable PDFs (catalogue, company profile)
│
├── .nojekyll             tells GitHub Pages to serve files as-is (keep it)
└── .vscode/              recommended VS Code extensions
```

**Rule of thumb:** ✏️ files are made for you to change. ⚙️ files only need touching if you are changing how the site *works*, not what it *says*.

---

## 2. Edit in VS Code

1. Open VS Code → **File → Open Folder…** → select `timberworld-website`.
2. Accept the prompt to install the recommended extension **Live Server**.
3. Right-click `index.html` → **Open with Live Server**. The site opens in your browser and refreshes every time you save.

> Don't double-click the HTML files to preview — use Live Server so everything loads correctly.

---

## 3. Common changes (no coding knowledge needed)

| I want to… | Open this file | Do this |
|---|---|---|
| Change phone / email / WhatsApp / hours | `assets/js/config/site-config.js` | Replace the values marked `// TODO` |
| Change brand colours or fonts | `assets/css/tokens.css` | Edit the hex codes / font names |
| Change the headline numbers (58, 36, 107, 3) | `site-config.js` → `stats` | Edit `value` / `label` |
| Replace a photo | `assets/images/...` | Save your new photo **with the same file name** over the old one |
| Add a project | `assets/js/data/projects.js` | Make a folder in `assets/images/projects/`, then copy-paste a project block |
| Show a project on the homepage | `projects.js` | Add `featured: true` |
| Add a door / chair / FSU | `assets/js/data/collections.js` | Copy-paste an item line, change code/name/image |
| Add a name to the 107-project list | `assets/js/data/portfolio.js` | Add it inside the right sector list |
| Add a catalogue PDF | `assets/docs/` | Name it `timber-world-catalogue.pdf` (or change the name in `site-config.js`) |
| Change a page's wording | the page's `.html` file | Edit the text between the tags; each section has a `<!-- ==== NAME ==== -->` label |
| Change the menu | `site-config.js` → `nav` | Add / remove / reorder lines |

**Photo guidelines (keeps the site crisp on Retina / 4K screens):**
- JPG, **2400 px on the long side** (2800 px for full-screen hero photos), quality ~85 %, aim for 300–700 KB.
- Always start from the camera original or the highest-resolution file you have — never a WhatsApp-forwarded or screenshot copy (those are heavily compressed and will look soft).
- Lower-case file names with hyphens, no spaces (`new-bar-front.jpg`).
- Free tools: <https://squoosh.app> (resize + compress in the browser). For older, low-resolution photos, an AI upscaler such as Upscayl (free desktop app) gives much sharper results than simple resizing.

**Italic gold words** in headings: wrap them in `<em>…</em>` — e.g. `Turning ideas into <em>crafted</em> realities.`

---

## 4. Premium features (and how to switch them off)

| Feature | What it does | Switch |
|---|---|---|
| Preloader | Logo intro on the first page of a visit | `effects.preloader` in `site-config.js` |
| Page transitions | Burgundy wipe between pages | `effects.pageTransitions` |
| Custom cursor + magnetic buttons | Gold ring that grows to "View" over projects (mouse/trackpad only) | `effects.customCursor` |
| Film grain | Very subtle photographic texture | `effects.filmGrain` |
| Parallax | Hero photos drift slower than the page | `effects.parallax` |
| Word-by-word heading reveal, image curtain reveals | Automatic on all headings / photos | — |
| Before/after slider | Drag to compare (Projects → Chui Bar) | copy the `<div class="ba">` block to reuse |
| Swipe rails | Service & collection cards become swipeable carousels on phones | add/remove `data-rail` on a grid |
| Gallery lightbox | Thumbnails, keyboard arrows, swipe on touch | automatic |

All motion is disabled automatically for visitors who have "Reduce motion" turned on in their phone/computer settings.

**Tested sizes:** small phones (360 px) → phones (390–430 px) → tablets portrait/landscape (768–1024 px) → laptops (1280–1440 px) → large monitors (1920 px) → 4K/ultra-wide (2560 px+). Also handles iPhone notches/home bar and landscape phones.

## 5. Contact form

By default the form opens **WhatsApp** with the enquiry pre-filled (works on GitHub Pages with no setup).
To receive enquiries by **email** instead:

1. Create a free form at <https://formspree.io> and copy its endpoint (looks like `https://formspree.io/f/abcdwxyz`).
2. Paste it into `formEndpoint` in `site-config.js`.

---

## 6. Put the site online (timberworld.co.ke)

📄 **Full illustrated walkthrough:** `DEPLOYMENT-GUIDE.pdf` in this folder (printable, with a go-live checklist).

### Which hosting? (domain stays at HostAfrica in every option)

| | A. GitHub Pages | B. Cloudflare Pages ⭐ upgrade | C. HostAfrica cPanel |
|---|---|---|---|
| Cost | Free | Free | Paid hosting plan |
| Bandwidth | 100 GB/month soft limit | Unlimited | Plan-dependent |
| Commercial use | OK for a company profile site (GitHub says Pages isn't meant to host an online business/shop) | Fully allowed | Fully allowed |
| Updates | Push from GitHub Desktop → live in ~1 min | Same | Manual upload |
| DNS work | Add 5 records at HostAfrica | Move nameservers to Cloudflare | None |
| Risk to @timberworld.co.ke email | Very low | Medium if email records aren't copied | None |

**Recommendation:** go live on **A (GitHub Pages)** now. Move to **B (Cloudflare Pages)** later for unlimited bandwidth and the strongest commercial footing. It uses the same GitHub repository, so nothing gets rebuilt.

### Option A: GitHub Pages + HostAfrica DNS (quick version)

1. **Before anything else, screenshot all existing DNS records** for timberworld.co.ke (MX/TXT = company email).
2. Create a GitHub account with a **company email**, turn on 2-factor.
3. GitHub Desktop → *File → Add local repository* → this folder → *create a repository* → **Publish** (untick "private"; free Pages needs a public repo).
4. github.com → repo **Settings → Pages** → *Deploy from a branch* → `main` / `(root)` → Save. Test at `https://USERNAME.github.io/timberworld-website/`.
5. Account **Settings → Pages → Add a domain** → `timberworld.co.ke` → add the TXT record it shows → Verify.
6. HostAfrica Client Area → **Domains → Manage DNS** (or cPanel → Zone Editor) and add:

| Type | Name | Value |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | USERNAME.github.io |

   Delete old website A/www records. **Do not touch MX, SPF, DKIM, mail or autodiscover records.** Never add a wildcard `*` record.
7. Repo **Settings → Pages → Custom domain** → `www.timberworld.co.ke` → Save → tick **Enforce HTTPS** when available (up to 24 h).
8. In GitHub Desktop: **Fetch → Pull** (GitHub added a `CNAME` file). Send a test email to confirm email still works.

### Option B: Cloudflare Pages (upgrade path)

1. dash.cloudflare.com → **Add a site** → timberworld.co.ke (Free). **Check every MX/TXT email record was imported** against your screenshot.
2. HostAfrica → Domains → timberworld.co.ke → **Nameservers** → enter the two Cloudflare nameservers.
3. Cloudflare → **Workers & Pages → Create → Pages → Connect to Git** → this repo. Build command: *(empty)*. Output directory: `/`.
4. Project → **Custom domains** → add `timberworld.co.ke` and `www.timberworld.co.ke` (add here *first*; adding DNS by hand first causes a 522 error).
5. Turn off GitHub Pages in the repo so only one copy is live.

### Option C: HostAfrica hosting (fallback)
cPanel/DirectAdmin → File Manager → `public_html` → upload this folder as a ZIP → Extract. Updates are manual; no version history.

### After go-live
Google Search Console (submit the site) · Google Business Profile (add the link) · email signatures, quotations and LinkedIn.

## 7. Before going live — checklist

- [ ] Real phone, WhatsApp, email and hours in `site-config.js` (all `// TODO` lines)
- [ ] Social media links in `site-config.js`
- [ ] Catalogue and company-profile PDFs in `assets/docs/`
- [ ] Optional: Formspree endpoint for email enquiries
- [ ] Check client brand names/logos shown in project photos are cleared for public use
- [ ] Test on a phone
