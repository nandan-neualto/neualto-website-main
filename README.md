# NeuAlto Technologies — website

Static marketing site for NeuAlto Technologies. **No build step, no framework, no
dependencies** — the files in this repository are exactly what gets served.

---

## Running it locally

Any static file server works. The repo ships a config for the one used during
development:

```bash
npx http-server -p 4173 -c-1 .
```

Then open <http://localhost:4173>.

> Prefer a server over opening `index.html` directly. Some behaviour (the blog's
> LinkedIn embeds, the D-U-N-S seal) depends on a real HTTP origin.

---

## Deploying

neualto.com is the Vercel project **neualto-website-main** (team
*neualtotechinject's projects*). It is **not connected to GitHub**, so pushing
to `main` does not deploy - every release is a manual production deploy from
a local copy of this repository:

```bash
git pull                 # be on the latest main
# ...make and commit your changes, then:
git push
npm run deploy
```

`npm run deploy` (`scripts/deploy.js`) refuses to deploy uncommitted changes
(so what is live is always a commit on GitHub), runs `npm test`, checks the
folder is linked to the right Vercel project, deploys, and then confirms
www.neualto.com is serving the new CSS/JS. It takes about a minute.

Note that the Vercel CLI uploads the whole folder, including files git ignores
or does not track - keep stray files out of the repo folder.

**First time on a machine**, sign in and link the folder (one-off):

```bash
npx vercel login
npx vercel link --project neualto-website-main --scope neualtotechinjects-projects
```

Why not automatic? The Vercel account's single GitHub login belongs to a
different GitHub user than the one that owns this repository, so Vercel cannot
see the repo. Linking it would mean changing that login connection, or adding
a GitHub Action that deploys with a Vercel token.

---

## Layout of the repository

| Path | Purpose |
| --- | --- |
| `index.html` | Home page — the only page with the full section set |
| `services.html` | All six service lines in detail |
| `products.html` | Product overview: DeltaMax™ and OptiMax |
| `solutions.html` | Custom application work: test administration, social media, taxi hailing |
| `deltamax.html` / `optimax.html` | Per-product deep dives |
| `blog.html` | LinkedIn post feed (see *Adding a blog post*) |
| `careers.html` | Open roles, with `JobPosting` structured data |
| `privacy.html` | Privacy policy |
| `404.html` | Not-found page |
| `assets/app.js` | All site behaviour (see *JavaScript*) |
| `assets/styles.css` | All styling (see *CSS*) |
| `pics/` | Images: logos, founders, client marks, product screenshots (WebP) |
| `pics/tour/` | Poster for the virtual office tour (see *Virtual office tour*) |
| `sitemap.xml`, `robots.txt` | Crawler directives — **update the sitemap when adding a page** |
| `llms.txt` | Plain-language facts for AI crawlers — update when contacts or products change |
| `_headers` | Netlify/Cloudflare caching + security headers |
| **Chatbot** | |
| `assets/assistant-widget.js` | The site assistant: search engine + Shadow-DOM UI. No dependencies, no network calls |
| `assets/kb-data.js` | **The chatbot's content.** The only file to edit when changing what it says |
| `docs/kb.json`, `docs/kb-review.md` | Generated from `assets/kb-data.js` by `scripts/build-kb-docs.js` — **do not hand-edit** |
| **Blog** | |
| `content/blog/`, `content/careers/` | **Blog posts and job openings.** The only content you edit (see *Editing content*) |
| `.pages.yml` | Pages CMS configuration — turns `content/` into edit forms |
| **Checks** (see *Checks*) | |
| `scripts/check-seo.js` | Structured data, meta, canonicals, links, image alts |
| `scripts/check-chrome.js` | Header/footer parity across all 9 pages |
| `scripts/check-posts.js` | Blog post entries |
| `scripts/assistant-widget.test.js` | Chatbot search accuracy + intent boundaries |
| `scripts/build-kb-docs.js` | Regenerates `docs/kb.json` and `docs/kb-review.md` |
| `scripts/build-content.js` | Regenerates the blog and careers pages from `content/` |
| `scripts/site-pages.js` | The page list the checkers validate (globbed, not hand-kept) |
| `scripts/content-lib.js` | Shared front-matter loading for the generator and the checker |
| `scripts/deploy.js` | `npm run deploy`: checked production deploy to Vercel (see *Deploying*) |
| `tools/png-to-webp.py` | One-time image migration (already run; kept for reference) |
| `docs/WEBSITE-IMPROVEMENTS.md` | Past improvement audit, kept for reference |

---

## JavaScript (`assets/app.js`)

One file, loaded by every page, structured as a **registry of independent
feature modules**. Each module declares the DOM it needs and exits quietly when
that DOM is absent — which is the normal case, since every page loads the same
script.

```js
var myFeature = {
  name: 'myFeature',            // used in error reporting
  init: function () {
    var el = document.getElementById('thing');
    if (!el) return;            // not on this page — do nothing
    // …
  }
};

var MODULES = [ /* …, */ myFeature ];
```

Modules are initialised inside a `try/catch` **individually**, so a failure in
one degrades to "that feature is missing" rather than taking down every feature
declared after it.

### Why one file rather than ES modules

The site is deployed as plain static files. A single classic script keeps that
true: one request, no bundler, and it still works from `file://` — which ES
modules cannot do, because of their CORS rules. The module *structure* provides
the separation of concerns; the single file is only a delivery choice.

### Canvas backgrounds

Decorative canvases share one engine (`mountCanvas`) that handles hi-DPI sizing,
pausing when scrolled out of view, and reduced-motion. A "scene" is a setup
function returning a per-frame draw function, so each scene allocates its
buffers once and keeps the hot loop allocation-free.

To add a background: add a `<canvas id="bgThing" class="bg-canvas">` to the page
and one entry to the `SCENES` map. Nothing else needs to change.

Canvases are skipped entirely on touch devices and viewports under 720px — they
are pointer-reactive, so there is nothing to gain there and battery to lose.

---

## CSS (`assets/styles.css`)

Ordered **broadest to narrowest**, so a rule's position tells you its scope:

```
FOUNDATION          design tokens, reset, base elements, dark theme
LAYOUT              wrappers, section rhythm, sub-page shells
CHROME              header, nav, footer, skip link, progress bar
COMPONENTS          hero, tabs, accordion, marquee, cards, canvases
HOME PAGE           blocks used only by index.html
SUB PAGES           blocks scoped to a single page
RESPONSIVE          cross-cutting breakpoint overrides
MOTION PREFERENCES  the single prefers-reduced-motion block
```

Conventions:

- **Use the tokens.** Colour, shadow and radius come from the custom properties
  in `FOUNDATION`. Add a token rather than hard-coding a hex value.
- **Dark theme is token-driven.** Only add a `[data-theme="dark"]` override when
  a component needs more than a different token value, and keep that override
  beside the component it belongs to.
- **Component media queries stay with their component.** Only cross-cutting
  breakpoint changes belong in `RESPONSIVE`.
- **Every animation needs a counterpart** in `MOTION PREFERENCES`.

---

## Editing content (blog + careers)

Blog posts and job openings are files in **`content/`**. Two ways to edit them:

**Pages CMS** — sign in at [app.pagescms.org](https://app.pagescms.org) with
GitHub and pick this repository. `.pages.yml` turns both collections into
forms. Saving commits the file; the *Regenerate site content* Action then runs
the generator and commits the HTML, so a published post is live in a minute or
two without anyone touching code.

**By hand** — edit the `.md` file, then:

```bash
npm run content
```

Both routes do exactly the same thing. The CMS is a convenience, not a
dependency: there is no database and no service to go down.

### How it works

`content/blog/*.md` and `content/careers/*.md` are the source. Everything else
is generated and committed:

| Generated | From |
| --- | --- |
| `blog.html` post cards + filter chips | `content/blog/` |
| `blog-<slug>.html` article pages | posts that have a body |
| `careers.html` job cards + `JobPosting` JSON-LD | `content/careers/` |
| `sitemap.xml`, `llms.txt` generated blocks | both |

CI regenerates and fails if the committed output differs, so the pages can
never drift from `content/`.

**Why static HTML and not client-side rendering.** The cards used to be built
in the browser, which meant a crawler that does not run JavaScript saw
*nothing* — no title, no summary. The generator writes them into `blog.html`
instead, and `app.js` only wires up the filter chips. Nothing on the blog is
rendered in the browser.

### A post

Front matter is JSON between `---` fences, then optional markdown:

```markdown
---
{
  "title": "Your headline",
  "date": "2026-07-23",
  "tags": ["DeltaMax", "Data Quality"],
  "summary": "Two or three sentences. Also used as the meta description.",
  "linkedin": "https://www.linkedin.com/posts/...-activity-7486023292294754304-uhN5",
  "linkedinOnly": false
}
---

## A heading

Your article.
```

The **filename is the URL** (`data-quality.md` → `blog-data-quality.html`) and
is permanent — renaming it breaks the live link.

The blog page is two bands: **articles** written here, then **From LinkedIn**
below them. Which band a post lands in is derived from whether it has a body —
write one for a LinkedIn post and it moves itself up into the articles grid,
gaining its own page, a sitemap entry and schema. Nothing to configure.

The newest four LinkedIn posts render with a real embed; older ones keep their
card but drop the iframe. Each embed is a 480px cross-origin frame, so the cap
stops the section growing into twenty of them — change `EMBED_LIMIT` in
`scripts/build-content.js` if you want more. They are lazy-loaded and sit below
the articles, so they cost nothing until someone scrolls that far.

Topic filter chips only appear once there are **two or more articles**: below
that there is nothing to filter.

Set `"linkedinOnly": true` for a card that just points at LinkedIn, with no
article page. That is what both current posts use, because the original
LinkedIn text was never written up as an article. Prefer a real body where you
can: embedded post text lives in an iframe on LinkedIn's domain and is **not
indexed as your content**.

Markdown supported: `##`/`###`, paragraphs, `-` and `1.` lists, `>` quotes,
fenced code, `---`, `**bold**`, `*italic*`, `` `code` ``, links, images, and
`{{linkedin}}` on its own line to embed the post. Not supported: `#` (the title
is the page's only H1 — using one is an error), nested lists, tables, raw HTML.

### A job posting

Same shape, under `content/careers/`. Fields map onto the card and the
`JobPosting` structured data Google Jobs reads.

`validThrough` is the one to watch: once that date passes **Google drops the
listing**, so a stale date silently removes the role from job search.

---

## Checks

Four dependency-free Node scripts. They run in CI on every push, and each exits
non-zero on failure so they can gate a deploy:

```bash
npm test
```

| Command | Checks |
| --- | --- |
| `node scripts/check-seo.js` | JSON-LD parses; FAQ schema matches visible text; titles/descriptions within display length; canonicals absolute and in the sitemap; in-page anchors resolve; robots.txt and sitemap.xml do not contradict each other; every `<img>` has alt and exists on disk; `assets/kb-data.js` links resolve |
| `node scripts/check-chrome.js` | The header and footer are identical across all 9 pages |
| `node scripts/check-posts.js` | Blog entries in `content/blog/` |
| `npm run content` | Regenerates blog + careers from `content/`; CI fails if the committed output differs |
| `node scripts/assistant-widget.test.js` | Chatbot answers the right entry, refuses off-topic questions, and small talk does not swallow real questions |

After editing `assets/kb-data.js`, run `node scripts/build-kb-docs.js` to
regenerate `docs/kb.json` and `docs/kb-review.md`. CI fails if you forget. `kb-review.md` is the client-facing
review document — send it to have answers signed off.

---

## The D-U-N-S Registered Seal

The footer of `index.html` carries D&B's official seal, installed per their DRS
instructions as a **plain synchronous script** in the body:

```html
<script src="https://dunsregistered.dnb.com"></script>
```

Things that will break it, all learned the hard way:

- **Do not add `defer` or `async`.** The seal is written out at the script's
  position; deferring detaches it from its container.
- **Do not set `width`/`height` on the injected iframe.** D&B ships it at
  114×97 with explicit attributes; forcing `width:100%` stretches it out of
  proportion.
- **It renders only on the registered production domain.** Everywhere else the
  container stays empty and the static `pics/Certificate.png` is shown instead;
  `assets/app.js` hides that fallback as soon as the real seal appears.
- The injected iframe uses `http://`, which is mixed content on an https site.
  The `upgrade-insecure-requests` meta tag in `index.html` fixes that — remove
  it and the seal disappears in production.

---

## Virtual office tour

The 360° office tour is a separate app: a WebGL panorama viewer hosted on
Render at <https://streetviewcontrol.onrender.com/>. This site links to it and
embeds it on demand; nothing of the tour lives in this repository except the
poster images in `pics/tour/`.

- **Every way in is an ordinary link** marked `data-tour-open`: the home page's
  *Virtual Office Tour* section (`#tour`) and its Bengaluru contact card, a card
  on `careers.html`, and **Office Tour** in every page's header nav. (The header
  link warms the Render host on hover/focus, not on page load.) Without JavaScript, or on a ctrl/middle-click, the
  link opens the tour in a new tab.
- **With JavaScript**, the `virtualTour` module in `assets/app.js` opens it in
  a full-window `<dialog>` instead, loading the viewer with `?embed=1` - its own
  embed mode, which hides the tour's "Login as admin" button. The iframe is
  created on click and removed on close (the first panorama alone is ~15 MB),
  and it is sandboxed so it cannot navigate this page.
- **A link's fragment picks the starting room**: `#/p23` is the rooftop pool.
  These are the tour's own panorama ids; an id the tour no longer has falls back
  to the entrance, so a re-shot room degrades gracefully.
- **Cold starts.** Render puts idle services to sleep. When a tour link scrolls
  near the viewport, the page sends one request to the tour's `/api/health` so
  it starts waking before anyone clicks, and the dialog explains a slow start
  instead of showing a blank frame.

To move the tour to another address (a `tour.neualto.com` subdomain, say),
replace `https://streetviewcontrol.onrender.com` in `index.html` and
`careers.html`: the script reads the address off the links.

The posters are flat perspective renders of the tour's *Office Floor* panorama
(1920, 1440 and 960 px wide). A screenshot from the tour works just as well if
they ever need replacing.

---

## Conventions worth keeping

- **Accessibility.** Every page has a skip link and a `<main id="main">`. The
  tabs implement the full ARIA pattern (roving tabindex, arrow keys); the FAQ
  keeps `aria-expanded` in sync. Colour choices target WCAG AA.
- **Theme flash.** Each page sets `data-theme` from an inline `<head>` script
  *before* first paint. Keep it inline — moving it to `assets/app.js` reintroduces a
  flash of the wrong theme.
- **Adding a page:** copy the header/footer from an existing page, then update
  the nav on the other pages, `sitemap.xml`, and the footer link lists.

### Known trade-off: duplicated header and footer

The header, nav and footer are copied into all nine pages. That is deliberate —
it keeps the site buildless and the nav server-rendered for crawlers — but it
means **a nav change is a nine-file change**. If that becomes painful, the fix
is a small build step assembling pages from partials, which would trade the
"no build" property for single-source navigation.
