---
name: company-profile
description: Build a print-quality, non-generic company profile (A4 PDF) for any company from its website URL, using real stock photos from Unsplash/Pexels.
---

# Company Profile Builder

Makes a company profile that looks like a design studio made it, not an AI. Works for any company: give it a website URL. Output: `profile.html` (print CSS) → `out/<company>-profile.pdf` plus a PNG of every page.

Use npm only. Never yarn or pnpm.

All copy in the profile follows the `copywriting` skill.

## 0. Inputs

Ask only what you can't find:
- Company website URL (required)
- Audience (prospects, tender/procurement, investors, partners)
- Format: A4 portrait (default) or A4 landscape

## 1. Gather facts

1. Fetch the website: home, about, services, work/portfolio, process, pricing, contact. Follow internal links until you've covered the main pages.
2. Pull the real logo (SVG if possible) and brand colours from the site's CSS / logo file. Save to `assets/brand/`.
3. Write `content.md` with only verified facts from the site or the user: name, tagline, positioning, services, process, real figures, testimonials, tech stack, contact details, socials.
4. Never invent stats, clients, team members, awards, years or mission statements. If a section has no real content, cut it.
5. Flag anything doubtful (inflated numbers, inconsistent voice like mixed "we"/"I") in an "Open questions" list at the top of `content.md` and tell the user.

## 2. Design direction (before any code)

Study references, then write a 10-line `direction.md`: concept in one sentence, type pairing, palette (hex), grid, photo mood, 3 references and what you took from each.

Where to study (look at layout, type, rhythm; don't copy):
- Annual reports and editorial print: Pentagram, Stripe Press, Readymag, Fonts In Use (filter: print/annual report), Typewolf
- Behance "Best of Behance" editorial/print
- Skip generic "Company Profile Template" shots on Dribbble/Behance. Those swooshes and diagonal colour blocks are exactly what we're avoiding.

If the Impeccable skill (impeccable.style) or Anthropic's frontend-design skill is installed, apply it too.

Each company gets its own direction derived from its brand and audience. Don't reuse the previous company's look.

### Rules

**Type**
- One display face with character + one workhorse sans. Max 2 families. Load via npm `@fontsource/*` packages so the PDF renders offline.
- Good free picks: Fraunces, Instrument Serif, Newsreader, Bricolage Grotesque, Familjen Grotesk, IBM Plex Sans, Geist.
- Banned as defaults: Inter, Roboto, Poppins, Montserrat, Open Sans.
- Real hierarchy: huge display sizes (60–120pt on openers), body 10–11pt, 1.4–1.5 line height, 55–75 characters per line.

**Layout**
- 12-column grid, 15–20mm outer margins, baseline rhythm. Asymmetry is fine; randomness isn't.
- Alternate dense and quiet pages. At least one full-bleed photo spread and one mostly-white typographic page.
- Folios (page numbers) and a running section label on every inner page.
- Big numerals for real figures only.

**Colour**
- Brand colour as one accent used sparingly. Neutral base (warm off-white or near-black ink, not pure #000 on #fff).
- No gradients, no purple-blue "tech" glow, no glassmorphism, no drop shadows on cards.

**Banned AI-slop patterns**
- 3-up icon-in-a-circle feature grids, emoji icons, rounded cards everywhere
- Diagonal swooshes, hexagons, blob shapes, circuit-board or binary-code backgrounds
- Everything centred
- Stock clichés: handshakes, hooded hacker, glowing brain, padlock on keyboard, people high-fiving at a whiteboard, people pointing at a blank screen
- Copy words: empower, innovative, cutting-edge, seamless, leverage, synergy, world-class, solutions-driven, "in today's digital landscape". No em-dash spam.

**Copy**
- Short, plain, confident sentences. Match the company's site voice. Concrete over grand: "Most projects go live in 1–4 weeks" beats "We deliver at speed."

## 3. Page plan

Write `pages.md` first, one line per page. Default (8–10 pages), drop any page without real content:
1. Cover: name, one-line positioning, one strong photo or pure type
2. At a glance: who we are, where, who for, 3–4 real facts
3. What we do: services, each with a 1–2 line outcome
4. How we work: the real process steps
5. What we build: types of work/products with short descriptions and stack (no client names)
6. Tech & security: stack grouped by layer
7. Why us: real differentiators (pricing model, timelines, support, location)
8. Contact: big, simple, QR code to the site
9. Photo credits (small, last page)

**No clients list.** No client logo wall, no "trusted by" strip, no client names on any page unless the user explicitly asks for them.

If the company has sub-brands or products, offer an optional page for them.

## 4. Photos (Unsplash + Pexels, no API keys)

Unsplash is the default source: free, no account, no API key. Use Pexels only when Unsplash has nothing good for a shot. Both licenses allow free commercial use without attribution. Skip Unsplash+ (premium, `plus.unsplash.com`) and anything marked paid.

1. Write a shot list in `shots.md`: one line per slot with id, orientation and mood. Make queries specific, local and unglamorous for the company's market (e.g. "Nairobi office team laptop", "African woman developer desk", "shop owner phone payment", "server room cables"). Prefer natural light, real workplaces, people and places from the company's region.
2. Find candidates with WebSearch, e.g. `site:unsplash.com/photos Nairobi office` (fallback: `site:pexels.com/photo African developer`). Collect 3–4 photo page URLs per shot.
3. Download them with `scripts/fetch-images.mjs` (below). It pulls full-size files straight from the photo URLs.
4. Open each candidate with the Read tool and actually look at it. Pick one per shot. Reject anything clichéd, off-brand, low-res for its slot, or with visible third-party logos/text. Search again with different words if none are good.
5. Delete unused candidates. Keep `assets/img/sources.json` for the credits page.
6. Treat photos consistently: same crop logic, optional single colour grade (subtle duotone or warm tone via CSS filter) so they feel like one shoot.
7. Optional, but nice: a small credits line on the last page ("Photo by {name} on Unsplash/Pexels").

If downloads get blocked (403), ask the user to download the picks manually into `assets/img/` and carry on.

`urls.txt`, one per line: `<shot-id> <photo page URL>`

```
cover https://unsplash.com/photos/nairobi-skyline-AbC123xyz
team-1 https://www.pexels.com/photo/people-working-in-office-3184465/
```

`scripts/fetch-images.mjs` (Node 18+, no deps):

```js
import fs from 'node:fs/promises';
const lines = (await fs.readFile(process.argv[2] || 'urls.txt', 'utf8')).split('\n').map(l => l.trim()).filter(Boolean);
await fs.mkdir('assets/img', { recursive: true });
const out = [], count = {};
const UA = { 'User-Agent': 'Mozilla/5.0 (company-profile builder)' };

function direct(url) {
  const u = new URL(url);
  if (u.hostname.endsWith('unsplash.com')) {
    const id = u.pathname.split('/').filter(Boolean).pop().slice(-11); // Unsplash IDs are 11 chars and can contain '-'
    return { src: `https://unsplash.com/photos/${id}/download?force=true`, site: 'Unsplash', id };
  }
  if (u.hostname.endsWith('pexels.com')) {
    const id = u.pathname.split('/').filter(Boolean).pop().split('-').pop();
    return { src: `https://images.pexels.com/photos/${id}/pexels-photo-${id}.jpeg?auto=compress&cs=tinysrgb&w=2400`, site: 'Pexels', id };
  }
  throw new Error('Unsupported host: ' + url);
}

for (const line of lines) {
  const [shot, page] = line.split(/\s+/);
  const d = direct(page);
  const n = (count[shot] = (count[shot] ?? -1) + 1);
  const file = `assets/img/${shot}-${n}.jpg`;
  const res = await fetch(d.src, { headers: UA, redirect: 'follow' });
  if (!res.ok) { console.error(`FAILED ${res.status} ${page}`); continue; }
  await fs.writeFile(file, Buffer.from(await res.arrayBuffer()));
  out.push({ shot, file, page, site: d.site, id: d.id });
  console.log('saved', file);
}
await fs.writeFile('assets/img/sources.json', JSON.stringify(out, null, 2));
```

Run: `node scripts/fetch-images.mjs urls.txt`

## 5. Build

```bash
npm init -y
npm i -D playwright qrcode @fontsource/<display> @fontsource/<sans>
npx playwright install chromium
```

- Single `profile.html`, each page a `<section class="page">` with fixed size.
- `@page { size: A4; margin: 0 }` (or `A4 landscape`), `.page { width: 210mm; height: 297mm; overflow: hidden; break-after: page; position: relative }`, `* { print-color-adjust: exact; -webkit-print-color-adjust: exact }`.
- CSS custom properties for colours, type scale and grid. No Tailwind CDN, no remote assets: everything local.
- Logos as SVG. Generate the contact QR with the `qrcode` package.

`scripts/render.mjs`:

```js
import { chromium } from 'playwright';
import path from 'node:path';
import fs from 'node:fs/promises';
const name = process.argv[2] || 'company';
await fs.mkdir('out/pages', { recursive: true });
const b = await chromium.launch();
const p = await b.newPage({ deviceScaleFactor: 2 });
await p.goto('file://' + path.resolve('profile.html'), { waitUntil: 'networkidle' });
await p.evaluate(() => document.fonts.ready);
await p.pdf({ path: `out/${name}-profile.pdf`, preferCSSPageSize: true, printBackground: true });
const pages = p.locator('.page');
for (let i = 0; i < await pages.count(); i++)
  await pages.nth(i).screenshot({ path: `out/pages/${String(i + 1).padStart(2, '0')}.png` });
await b.close();
```

Run: `node scripts/render.mjs <company-slug>`

## 6. Review loop (mandatory)

Open every PNG in `out/pages/` with the Read tool. For each page check:
- Would this pass as studio work? Does anything match the banned list?
- Any client names or logos slipped in? Remove them.
- Overflow, clipped text, widows/orphans, awkward rag, images stretched or pixelated
- Consistent margins, grid alignment, folios, type sizes
- Every fact traceable to `content.md`; no invented numbers
- Contrast readable when printed

Fix and re-render. Do at least 2 passes. Then give the user the PDF path, the open questions from `content.md`, and one line on the design direction.

## Folder layout

```
company-profiles/<company-slug>/
  content.md  direction.md  pages.md  shots.md  urls.txt
  profile.html
  assets/brand/  assets/img/
  scripts/fetch-images.mjs  scripts/render.mjs
  out/<company-slug>-profile.pdf  out/pages/*.png
```
