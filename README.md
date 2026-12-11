# baselinematch.com

The public website for **Baseline Metrics**: a home page, a support page and the privacy policy.
It's plain HTML and CSS with no build step: edit a file, push to `main`, and it's live.

```
public/                  ← everything in here is the website
  index.html             home page
  support/index.html     support + FAQ           → baselinematch.com/support/
  privacy/index.html     privacy policy          → baselinematch.com/privacy/
  404.html               "page not found"
  hero/index.html        animated dark hero, preview only (not linked, noindex) → baselinematch.com/hero/
  hero2/index.html       slower v2: full game, head-to-head, one trend at a time (preview, noindex) → /hero2/
  hero3/index.html       v3: winner-name pop, opponent error breakdown, simpler trend cards (preview, noindex) → /hero3/
  hero4/index.html       v4: trends stack back-to-front, boxless stat list and error breakdown (preview, noindex) → /hero4/
  assets/site.css        all styling (colors/fonts at the top)
  assets/img/            app screenshots + icon
  privacy-policy/, privacy.html, help/, contact/, play/
                         short links that redirect (see "Redirects" below)
  robots.txt, sitemap.xml
.github/workflows/pages.yml   publishes public/ to GitHub Pages on every push to main
```

The privacy policy here is the **source of truth** for the app's privacy policy URL.

---

## Hosting

| What | Where |
|---|---|
| Domain and DNS | Squarespace Domains (registrar and DNS host) |
| Email `ace@baselinematch.com` | Google Workspace |
| Website | GitHub Pages, deployed from this repo by GitHub Actions |

DNS stays at Squarespace. GitHub Pages serves both `baselinematch.com` and `www.baselinematch.com` with a free HTTPS certificate.

---

## Day to day

**Preview locally:**
```bash
cd ~/Development/baselinematch-site
python3 -m http.server 4321 --directory public
```
Then open http://localhost:4321.

**Publish a change:**
```bash
git add -A && git commit -m "Update FAQ" && git push
```
The **Deploy site** workflow runs on every push to `main`; the change is live in about a minute. Watch it under the repo's **Actions** tab.

**Common edits**
- Update the FAQ or support email: `public/support/index.html`
- Change the privacy policy: `public/privacy/index.html`. Update "Last updated" too, and keep it in step with what the app actually does.
- Swap screenshots: replace the files in `public/assets/img/`. Keep them about 675×1200 JPG, made with `sips -s format jpeg -Z 1200 in.png --out out.jpg`.
- Add a page: copy `support/index.html` into a new folder such as `public/coaches/index.html`, edit it, and add it to `sitemap.xml`.

**Redirects.** GitHub Pages has no server-side redirect file, so each short link is a tiny HTML page that forwards the browser (and tells search engines the real address):

| Short link | Goes to |
|---|---|
| `/privacy-policy/`, `/privacy.html` | `/privacy/` |
| `/help/`, `/contact/` | `/support/` |
| `/play/` | the Google Play listing |

To add one, copy `public/help/index.html` into a new folder and change the two URLs in it.

---

## One-time setup

### 1. GitHub Pages
1. The repo is public (free GitHub Pages needs a public repo).
2. **Settings → Pages → Build and deployment → Source: GitHub Actions.**
3. Verify the domain so no one else can claim it: **your GitHub profile → Settings → Pages → Add a domain → `baselinematch.com`**. GitHub shows a TXT record; add it in Squarespace (step 2), then click **Verify**.

### 2. DNS in Squarespace Domains
Squarespace → Domains → baselinematch.com → **DNS settings**. Take a screenshot of every record first.

| Action | Type | Host | Value |
|---|---|---|---|
| Delete | the **Squarespace Defaults** group (A records `198.185.159.144`, `198.185.159.145`, `198.49.23.144`, `198.49.23.145`; CNAME `www` → `ext-sq.squarespace.com`) | | |
| Add | A | `@` | `185.199.108.153` |
| Add | A | `@` | `185.199.109.153` |
| Add | A | `@` | `185.199.110.153` |
| Add | A | `@` | `185.199.111.153` |
| Add | CNAME | `www` | `tnriley.github.io` |
| Add | TXT | `_github-pages-challenge-tnriley` | the value GitHub gives you in step 1.3 |
| Add | TXT | `_dmarc` | `v=DMARC1; p=none; rua=mailto:ace@baselinematch.com` |
| **Keep** | MX `smtp.google.com`, TXT `v=spf1 include:_spf.google.com ~all`, TXT `google._domainkey` (DKIM), TXT `google-site-verification=…` | | |

Delete only the Squarespace Defaults group. Never touch anything Google. The `_dmarc` record only asks mail servers for reports; it doesn't change delivery.

### 3. Attach the domain
1. Once the A records are in, go to the repo's **Settings → Pages → Custom domain**, enter `baselinematch.com`, and save. GitHub also serves `www` and redirects it to the bare domain.
2. When the DNS check turns green (minutes to an hour), tick **Enforce HTTPS**. The certificate can take up to an hour more.
3. Send an email to and from `ace@baselinematch.com` to confirm mail still works.

### 4. Point the app's listings at the site
- Play Console → **Policy → App content → Privacy policy**: `https://baselinematch.com/privacy/`
- Play Console → **Store presence → Store settings → Contact details**: website `https://baselinematch.com`, email `ace@baselinematch.com`
- App Store Connect, later: privacy policy URL `/privacy/`, support URL `/support/`.
