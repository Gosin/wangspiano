# Wang's Piano — Agent Guide

Marketing site for Wang's Piano (王的琴), a home piano studio in Champaign,
Illinois. The site's one job is to get prospective students (or their parents)
to email the teacher. It is a single bilingual landing page.

## Facts (source of truth for copy)

Do not invent facts beyond these. No fabricated testimonials, rates, student
counts, or credentials. If new copy needs a fact that isn't listed here, ask
the owner and add it to this list.

- Studio: **Wang's Piano** / Chinese name **王的琴** (the brand is bilingual)
- Teacher: **Xuejiao Wang (王雪姣)** — "Mrs. Wang" in English copy, 王老师 in Chinese
- Playing piano since age 4; has performed in China and abroad
- Bachelor's degree: National Academy of Chinese Theatre Arts (中国戏曲学院), Beijing
- Master's degree: New York University (纽约大学)
- Specialty: young beginners; adult students welcome
- Lessons are one-on-one at her home studio in Champaign, IL
- Contact: **wang.pianoland@gmail.com** (email is the only contact channel)

## Stack & commands

- Nuxt 3 + Vue 3, no other runtime dependencies.
- The whole landing page (copy, head/SEO tags, styles, piano synth) lives in
  `components/LandingPage.vue`, which takes a `locale` prop. `pages/index.vue`
  renders it as English, `pages/zh/index.vue` as Chinese.
- `npm run dev` — dev server at http://localhost:3000
- `npm run dev -- --host 0.0.0.0` — expose the dev server to other devices on
  the same LAN; use the Network URL printed by Nuxt
- `npm run build` / `npm run generate` / `npm run preview`

## Deployment

- Hosted on Cloudflare (repo: github.com/Gosin/wangspiano), using Cloudflare's
  **v3 build system**. Build command is `npm run build`; Nuxt/Nitro detects
  Cloudflare and picks the right preset automatically.
- Node is pinned via `.node-version` (and `engines` in `package.json`)
  because current Nuxt 3.x requires Node `^20.19.0 || >=22.12.0`. Cloudflare's
  v2 build system defaulted to Node 18 and failed the build; keep the pin so
  builds don't depend on Cloudflare's default.

## Internationalization

The site is bilingual (English / Simplified Chinese) via a plain `copy`
dictionary in `LandingPage.vue` — deliberately no i18n module.

- English lives at `/`, Chinese at `/zh` — separate URLs so both languages
  are indexable. The header language switch is a plain `NuxtLink` between
  them; do not add client-side locale auto-redirects (they hurt SEO).
- **Every copy change must update both `copy.en` and `copy.zh`.** Keep the two
  structures identical (same keys, same array shapes).
- `useHead`/`useSeoMeta` derive `<html lang>`, title, description,
  canonical, hreflang alternates, and Open Graph tags from the `locale` prop.

## SEO

Live at **https://wangspiano.com**. In place: canonical + hreflang links,
Open Graph/Twitter meta, JSON-LD (`LocalBusiness` + `EducationalOrganization`
with the teacher as founder) in `LandingPage.vue`, and `public/robots.txt`,
`public/sitemap.xml`, `public/llms.txt`, `public/og-image.png`.

- If a page URL is added or removed, update `sitemap.xml` (and its hreflang
  alternates) and `llms.txt`.
- Keep JSON-LD facts in sync with the Facts section above — same
  no-fabrication rule.

## Design system (don't drift from it casually)

Palette and type come from the piano's own materials:

- Ivory `#fbf7ee` background, key-white `#fffdf6`, ebony ink `#23212b`,
  **felt red** `#a93429` accent (the red felt strip under real piano keys),
  brass `#b3925a` reserved for the dark "fallboard" footer lettering.
- Type: Young Serif (display), Karla (body), Noto Serif SC for CJK serif.
  Note: the Noto Serif SC Google Fonts request is **subset to the three
  glyphs 王的琴** to keep it light — other Chinese text intentionally falls
  back to system fonts (Songti SC / PingFang SC).
- Signature element: the playable octave in the hero (Web Audio API synth in
  `playNote`). Keys are real `<button>`s — keep them keyboard-accessible.
- The page opens on open keys and closes on a dark fallboard footer with
  brass lettering; preserve that bookend.

Quality floor: responsive to mobile, visible `:focus-visible` outlines, and
`prefers-reduced-motion` disables all animation. Keep those intact.

## Conventions

- Tone: warm, plain, personal — copy speaks to parents and adult learners,
  never marketing-speak.
- Small, well-scoped changes; match existing style.
- Commit messages: one summary line, blank line, body explaining what and why,
  ending with the coding agent's `Co-authored-by:` trailer.
