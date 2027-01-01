# wafaalhayek.com

Personal site: digital collage and drawing, writing, data analysis. One page,
no build step, no framework. Deployed as static files to Cloudflare Pages.
Content is edited through Pages CMS (pagescms.org), which commits JSON to this
repo.

---

## Files

```
index.html               the whole site: markup, CSS, rendering JS (no deps)
content/*.json           all content (works, writing, projects, decorations, site)
.pages.yml               Pages CMS schema for those JSON files
img/uploads/             masters uploaded through the CMS
img/works/               generated: <ref>-1600.webp and <ref>-640.webp
img/deco/                decoration cut-outs (transparent WebP)
scripts/process_images.py  masters -> img/works + width/height into works.json
.github/workflows/images.yml  runs process_images.py on every CMS save
scripts/make_scraps.py   generated the starter torn-paper scraps
dither.py                original duotone pipeline (not used by the site now)
```

## Run it

The page fetches `content/*.json`, so it needs a local server:

```
python3 -m http.server   # then open http://localhost:8000
```

No build step and no dependencies. Keep it that way unless there's a strong
reason not to.

---

## Design system

Editorial, one column of numbered sections, approved 2027-01-01 (built first
as the Framer Home page, then rebuilt here; the site stays on Cloudflare).

| token      | value     | role                                    |
|------------|-----------|-----------------------------------------|
| `--ground` | `#121014` | page background, near-black             |
| `--paper`  | `#EDEAE2` | text, and the About panel               |
| `--accent` | `#D6177A` | the only chromatic colour; overridable from site settings |

Type: **Archivo** (light 300 display, 400 body) with **Bodoni Moda italic**
for accent words. In any CMS headline, `*stars*` mark the italic words.
**No monospace font anywhere** (Wafa asked for the "terminal" font to go).

Order: hero, table of contents, [01–03] data/tools/research projects,
[04] drawings, [05] collage ("just for fun", last on purpose), [06] about and
contact. Professional work comes first; collage is the fun addition.

Works: `content/works.json`, `set` is `drawing` or `collage`. With no
drawings yet, the Drawing section shows placeholders. Both open in a viewer.

Motion (Wafa likes smooth motion): hero words rise in one by one, sections
and cards reveal on scroll, collage drifts at different parallax speeds, the
top bar hides while scrolling down. All off under `prefers-reduced-motion`.

---

## Decisions already made — don't undo without asking

**The works are untitled, permanently.** They're addressed by the capture
number iOS assigned (`IMG_1055`) and ordered by it. This is a stated position,
not an oversight. Precedents: Gonzalez-Torres, On Kawara. The About section
says so explicitly.

**Collage shows in full colour.** The earlier two-colour plates and the game
were dropped with the 2027 redesign.

**Hosted here on Cloudflare, not Framer.** The design was made in Framer
(project ytDErHFp7RxcO6eEWMeQ) but Wafa chose to keep Cloudflare + Pages CMS.

**Source material is public domain.** Mostly the British Library's Flickr
Commons release (the Mechanical Curator collection, 1M+ images from digitised
17th–19th century books). No attribution required; the About section offers it
anyway. Earlier work used Pinterest saves — those are not on the site.

---

## Outstanding

- [ ] **British Library cut-outs.** Botanical engravings with background
      removed, for the decoration library. Blocked: this environment's network
      denies flickr.com / wikimedia. Engravings on plain paper can be cut out
      locally by mapping luminance to alpha; no API needed.
- [ ] **Remaining works.** 9 of 46 are online. Add the rest through the CMS.
- [ ] IMG_1230 and IMG_1237 were not in the original 46-work list (which has
      IMG_1239). Confirm with Wafa.
- [ ] **Alt text per work.** Description, not title. IMG_1070, IMG_1157 and
      IMG_1175 have it.
- [ ] **Real content.** Writing and Data entries are marked as samples.
- [ ] Contact email and social links (site settings in the CMS).
- [ ] Exhibition "learn more" link to the Pulp Stiction page on
      lovelybutdead.com once it is live.
- [ ] Social preview image is IMG_1175; replace with a purpose-made one.

---

## Deploy — Cloudflare Workers (static assets)

The site is served by the `wafaalhayek-com` Worker, connected to this repo
under Settings → Builds (branch `main`, no build command, deploy command
`npx wrangler deploy`). Every push to `main` deploys. Builds only start on a
push made after the repo is connected.

- `wrangler.jsonc` serves the repo root as static assets; its `name` must
  match the Worker or the build fails.
- `.assetsignore` keeps repo internals and `img/uploads` (masters, can exceed
  the 25 MiB per-file limit) off the site.
- The domain should be attached as a Custom Domain (Settings → Domains &
  Routes), for both `wafaalhayek.com` and `www.wafaalhayek.com`.

---

## Notes

- `image-rendering: pixelated` must stay off. The smoothing is the effect.
- `prefers-reduced-motion` disables the card flip and page animations.
