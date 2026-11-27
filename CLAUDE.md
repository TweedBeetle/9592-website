# 9592 Solutions Website

Personal/business website for Christo Wilken / 9592 Solutions.

## About

**Business**: 9592 Solutions UG (German limited liability)
**Location**: Berlin (as of Nov 2025)
**Email**: christo@9592.tech
**Domain**: 9592.tech

**What I do**: AI systems and software development. Conversational agents, retrieval pipelines, LLM integrations, data extraction. Clients include content creators and small businesses needing AI-powered tools.

**Background**: CS from TU Munich. Self-employed, working with clients worldwide.

## Stack

- **Framework**: Astro 5 (static site generator)
- **Styling**: Tailwind CSS v4
- **TypeScript**: Strict mode
- **Hosting**: Vercel
- **Fonts**: Inter (body), JetBrains Mono (code), self-hosted via `@fontsource/*` (no Google Fonts CDN)
- **i18n**: Astro built-in routing, bilingual DE/EN (`prefixDefaultLocale: true`); see Gotchas

## Design Philosophy

**Minimalist, not minimal**: Clean and uncluttered, but with enough personality to be memorable. Typography and spacing do the heavy lifting.

**Dark theme primary**: #0a0a0a background, off-white text. Easier on eyes, fits the technical aesthetic.

**No gratuitous animations**: Subtle hover states and transitions only. Motion should feel purposeful.

**Professional but not corporate**: This is a personal brand. Technical sophistication over marketing polish.

## Design System

### Colors

| Token | Value | Usage |
|-------|-------|-------|
| `bg-primary` | `#0a0a0a` | Page background |
| `bg-secondary` | `#141414` | Card/section backgrounds |
| `text-primary` | `#fafafa` | Headings, important text |
| `text-secondary` | `#a1a1a1` | Body text, descriptions |
| `accent` | `#3b82f6` | Links, highlights |
| `accent-hover` | `#60a5fa` | Hover states |

**Contrast: avoid `/NN` opacity modifiers on `text-secondary` for small text** <!-- added: 2026-05-23 -->: `text-text-secondary/70` composites to ~4.3:1 on `#0a0a0a` (below WCAG2AA's 4.5:1 small-text threshold) and Pa11y/axe flags it. Use full `text-text-secondary` (~7.7:1) for muted small labels (mono uppercase eyebrow labels, captions). The `/arbeiten` ↔ `/en/work` index demonstrator-label eyebrow was reconciled to full `text-text-secondary` in G2 (no `/70` eyebrows remain). For muted text that must stay dimmer than `text-secondary`, use the `text-text-muted` token (`#888`, 5.58:1 on `#0a0a0a`) added in G2; never a darker grey at small sizes. Button fills with white text use `--color-accent-strong` (`#2563eb`, white = 5.17:1), NOT `--color-accent` (`#3b82f6`, white = only 3.68:1).

### Typography

- **Headings**: Inter, semibold/bold
- **Body**: Inter, regular
- **Code/monospace**: JetBrains Mono

### Spacing

Generous whitespace. Use Tailwind's scale:
- Section padding: `py-24` or `py-32`
- Content max-width: `max-w-3xl` for text, `max-w-5xl` for wider layouts

## Content & Voice

**Be direct**: Say what you mean. No filler, no hedging.

**No superlatives**: Avoid "amazing", "incredible", "cutting-edge". Let the work speak.

**Technically accurate**: Prefer precise descriptions over marketing speak.

**Honest about scope**: Don't overclaim. If it's a small project, say so.

### Writing Style

- Active voice
- Short sentences and paragraphs
- No em dashes (use colons or break into sentences)
- No emoji unless explicitly requested

## Code Standards

**No over-engineering**: Only add what's needed. Three similar lines > premature abstraction.

**No dead code**: Delete unused code completely. No commented-out blocks.

**TypeScript strict**: Avoid `any`. Use proper types.

**Edit over create**: Prefer modifying existing files over adding new ones.

## Project Structure

```
src/
  layouts/
    Layout.astro      # Base layout: html lang, hreflang, og:locale, JSON-LD, Header/Footer
  pages/
    index.astro       # On-demand Accept-Language redirector (/ -> /de/ or /en/)
    de/index.astro    # German homepage
    en/index.astro    # English homepage
    [lang]/blog/      # Locale-aware blog: index + [...slug] (/de/blog, /en/blog)
    de/arbeiten.astro + de/arbeiten/*  # Work index + case studies (DE)
    en/work.astro + en/work/*          # Work index + case studies (EN)
  content/
    config.ts         # Content Layer glob loader + Zod schema (mandatory cta)
    blog/{de,en}/     # MDX posts; locale = first path segment of the entry id
  data/
    work/             # Per-case-study win-flip data objects (anonymized flag, localized slugs, screenshots)
  components/         # Header, Footer, LanguageSwitcher, BlogCTA, ContactCTA, CaseStudy
  i18n/               # routes.ts (route-map), utils.ts, ui.ts (chrome dict), legal.ts
  styles/
    global.css        # Tailwind imports + theme tokens
public/
  favicon.svg         # the 9592 mark, white on #0a0a0a; source and all brand files: ~/projects/9592-logo (final/, built by tools/export.py)
```

## Content

### Current Pages

- `/` - On-demand redirect by browser language to `/de/` or `/en/`
- `/de/`, `/en/` - Bilingual homepage (hero, services, selected work)
- `/leistungen` ↔ `/en/services` - Capabilities page (procurement-facing) + homepage teaser
- `/de/blog` ↔ `/en/blog` - Blog index + posts (MDX). EN lists all posts; DE lists translated posts plus an "only in English" affordance for unpaired ones
- `/impressum`, `/datenschutz` (both locales) - Legal pages (§5 DDG Impressum, minimised Datenschutz)
- `/kontakt` ↔ `/en/contact` - Contact page (Web3Forms; email + form is the Impressum's second contact)
- `/arbeiten` ↔ `/en/work` - Work index + two anonymized demonstrator case studies (offer-map, editorial-workflow). Data-driven win-flip (see Gotchas)

### Status

The site is live at 9592.tech and has been since the 2026-05 launch sequence; Vercel deploys
`main` on push. The D1-D4 / E1 / F1 / G1-G3 launch gates are discharged: the pre-deploy review's
blockers were fixed in `0033995`, and B1/M1 (buyer term and domain legible in demo screenshots)
in `09304a1`, which re-skinned the editorial screenshots off the buyer domain. Gate-by-gate
history is in `PLAN.md` + the `BUILD-NOTES-*.md` files; ongoing project state lives in
`~/memex/Executive/state/queues/9592-website.md`, not here. <!-- rewritten: 2026-09-12; the
previous block still read "NOT yet deployed" and listed B1/M1/G1/G3 as gating, all of which had
been discharged months earlier -->

## Blog Infrastructure

- **Content**: MDX files in `src/content/blog/{de,en}/` (locale = first path segment of the entry id)
- **Schema**: Defined in `src/content/config.ts` (Content Layer glob loader) with Zod validation; `translationKey` is optional and pairs locale siblings
- **CTA required**: Every blog post must have a `cta` frontmatter block (headline, description, buttonText). Build fails without it.

### Blog Post Frontmatter

```yaml
---
title: "Post Title"
description: "Meta description"
publishedAt: 2026-01-28
author: "Christo Wilken"
tags: ["tag1", "tag2"]
cta:
  headline: "CTA headline"
  description: "CTA description"
  buttonText: "Button text"
---
```

## Forms

**Web3Forms** for serverless form handling (free tier: 250/mo). Deploy target is Vercel (Cloudflare is only a CDN/proxy in front), so there is no Pages-Function/KV/D1 path; all form capture goes through Web3Forms.

- **Dashboard**: https://app.web3forms.com
- **Access key**: In `src/components/BlogCTA.astro` (shared by all three form components)
- **Submissions**: Stored 30 days on free plan; the notification email to christo@9592.tech is the durable record
- **Three form components**: `ContactCTA.astro` (contact page inquiry), `BlogCTA.astro` (per-post inquiry, email + website), and `SubscribeCTA.astro` (newsletter email capture, EN/DE, on blog post pages + blog index)
- **Newsletter seed capture** <!-- added: 2026-07-16 -->: `SubscribeCTA` collects subscriber emails before a real newsletter platform exists. Signups carry stable `subject="Newsletter signup, 9592.tech"` + `from_name="9592.tech Newsletter"` + hidden `list=newsletter` and `locale` fields, so they filter cleanly in Gmail and the whole list is trivially exportable when it migrates to a real newsletter tool. Consent is Art. 6(1)(a) DSGVO (see Datenschutz §7 in both locales). No double opt-in yet (nothing is sent at the seed stage); the eventual newsletter tool handles opt-in on first send.

**⚠️ Gmail spam issue**: First Web3Forms notification may land in spam. Mark as "not spam" or create filter for `from:notify@web3forms.com`. <!-- added: 2026-02-01 -->

## Development

```bash
npm run dev      # Start dev server (localhost:4321)
npm run build    # Build for production
npm run preview  # DOES NOT WORK: the Vercel adapter has no preview command. Use `npm run dev`.
```

## Infrastructure

**Hosting**: Vercel (auto-deploys from `main`)
**CDN/Proxy**: Cloudflare (nameservers: anahi/rodrigo.ns.cloudflare.com) <!-- added: 2026-02-02 -->
**Domain**: 9592.tech (managed in Cloudflare)

Traffic flow: User → Cloudflare → Vercel

**Cloudflare features available:**
- Bot protection (Security → Bots)
- Rate limiting (Security → WAF → Rate limiting rules)
- Turnstile (CAPTCHA for specific actions - doesn't require domain move, can be added standalone)

**Verify Cloudflare is proxying:** Check for `cf-ray` and `server: cloudflare` headers.

## Deployment

Vercel auto-deploys from `main` branch.

```bash
npx vercel        # Deploy preview
npx vercel --prod # Deploy production
```

### Workflow

**Always preview locally before deploying to production.** Use `npm run dev` and Playwright to verify changes visually before running `vercel --prod`.

For pixel-perfect adjustments, use Playwright's `browser_evaluate()` to tweak styles in real-time before committing to code.

## Rulings

Christo's rulings on what the site says are in `RULINGS.md` (verbatim, append-only). Read it before changing copy.

## Reference Material

For profile content and project details: `~/memex/2_Areas/Self/Profile/`

## Gotchas

**Locale pages are hand-authored twins, not translations** <!-- added: 2026-09-12 -->: `/de/*` and `/en/*` are separate page files whose body copy is written independently (only `src/i18n/` chrome is genuinely shared), so a copy or voice fix in one locale does not reach its sibling and nothing in the build or the a11y gate catches the drift. **Every copy change names both files.** Receipt: the fixpass unified `/de/leistungen` to "Ich" (m3) and left `/en/services` mixing "I deliver" with "We build" and "What we do not do" for months, through a full pre-deploy review, until 2026-09-12. DE copy additionally wants a false-friend read against the DE strings already live elsewhere on the site, which is how the homepage ended up heading its writing section "Schreiben" (the act of writing) and calling production systems "die Produktion" (manufacturing) while the blog index had "im echten Betrieb" right all along.


**Astro i18n routing (`prefixDefaultLocale: true`)** <!-- added: 2026-05-23 -->: Both locales are explicitly prefixed (`/de/...`, `/en/...`); all content pages live under `src/pages/<locale>/`. There is no content page at the bare root: `src/pages/index.astro` is an on-demand (`export const prerender = false`) redirector that reads `Accept-Language` and 302s to `/de/` or `/en/` (real per-request decision, so `redirectToDefaultLocale: false` in `astro.config.mjs`). **Gotcha:** a physical unprefixed route (a file directly under `src/pages/` rather than under a locale folder) still PRERENDERS to a static file in `npm run build` even though `astro dev` returns 404 for it at the locale-prefix check. So such routes work in production (Vercel serves the static file) but appear broken in dev. Don't "fix" a dev-only 404 on an unprefixed legacy route by panicking; check the build output. i18n single-source-of-truth lives in `src/i18n/`: `routes.ts` (page-key -> per-locale slug map; localized slugs leistungen/services, arbeiten/work), `utils.ts` (`getLangFromUrl`, `localizedPath`, `pickLocaleFromAcceptLanguage`, `useTranslations`), `ui.ts` (chrome-string dictionary), `legal.ts` (the ONE legal-entity constant consumed by Impressum, footer, and JSON-LD; register fact = Amtsgericht München, no public phone). `<html lang>`, hreflang (x-default -> /en), and og:locale are set in `Layout.astro` from the active locale + an optional `pageKey` prop.

**Accessibility / Pa11y gate (WCAG 2.1 AA)** <!-- added: 2026-05-23 -->: Verified with Pa11y-CI (axe + htmlcs, WCAG2AA) + Lighthouse mobile, modelled on the demos' config. Gate met: 24/24 pages 0 errors, Lighthouse a11y=100, mobile perf >=90 on key pages (full results + measured contrast ratios in `BUILD-NOTES-integration-a11y.md`). Gotchas for re-running: (1) **pa11y types axe `incomplete`/needs-review (`needsFurtherReview:true`) as `error`.** Use `levelCapWhenNeedsReview: "warning"` in the pa11y config so "0 errors" means 0 real *violations*. The legitimate needs-review here is **Mermaid SVG text** (axe cannot measure SVG contrast; the labels render `#fafafa` on dark = 17:1, i.e. actually passing) on the one diagram post. (2) **axe color-contrast checks VISIBLE text even when `aria-hidden`** (low contrast still harms sighted low-vision users), so aria-hidden does NOT exempt text from contrast, and bare decorative glyph nodes (literal `&rarr;`/`&larr;`) trip a "non-text characters" needs-review — render arrows as CSS generated content on an empty aria-hidden span (`.deco-arrow-l`/`.deco-arrow-r` in `global.css`), never as literal entity text. (3) **pa11y-ci buffers per-URL output to the end** (looks hung but isn't) and can exhaust resources at high concurrency — run with `concurrency:1` and let it finish, or drive `pa11y` per-URL with `timeout`. (4) pa11y's JSON reporter strips axe's computed fg/bg/ratio — to see real numbers, run axe-core directly via puppeteer. (5) Touch-target sizing only matters on touch: verify with an emulated touch device (`pointer: coarse`), where the switcher links and submit buttons expand to 44x44; small mouse targets on desktop are fine. Tokens: dim text = `text-text-muted` (#888, 5.58:1); white-text button fills = `--color-accent-strong` (#2563eb), never `--color-accent` (3.68:1 with white).

**Legacy redirects on the Vercel adapter** <!-- added: 2026-05-23, corrected: 2026-05-23 -->: `redirects` in `astro.config.mjs` become **exact-anchored** regex routes in `.vercel/output/config.json` (`^/path$`), with NO automatic trailing-slash normalization. ⚠️ **Listing both the `/foo` and `/foo/` keys does NOT work** (this was the prior belief and it was wrong — caught by the pre-deploy review): `@astrojs/vercel` builds each redirect's `src` from the path *segments* (`getRedirects` → `getMatchPattern`), which drop the trailing slash, so both keys collapse to the identical `^/foo$` and are emitted twice as exact duplicates. With Astro's default `trailingSlash: 'ignore'`, `getTransformedRoutes` gets `trailingSlash: undefined` so no normalization route is emitted and the regex has no optional slash — the canonical trailing-slash form `/foo/` (the directory-format canonical search engines index) matches no route and 404s on the real Vercel edge. `astro dev` matches both forms, masking it. The emitted regex can't be shaped through the `redirects` config, so the three legacy `/blog/<slug>` 301s are made slash-tolerant by the **`patchLegacyBlogRedirects` Astro integration** (inline in `astro.config.mjs`): it runs in `astro:build:done` *after* the adapter writes config.json (verified by build-log ordering), rewrites the trailing `$` → `/?$` on the legacy blog 301s, dedupes, and throws (no silent no-op) if it finds nothing to patch. Running inside `astro build` means it applies whether Vercel runs `astro build` or `npm run build`. Verify against the built `.vercel/output/config.json` + the Vercel routing model, never `astro dev`.

**ContactCTA locale defaults** <!-- added: 2026-05-23 -->: `ContactCTA.astro` defaults **all** form-chrome strings to English (`emailLabel`, `messageLabel`, `placeholder`, `fallbackBefore`, `successMessage`, `sendingText`, `errorText`, and the Web3Forms `subject`). German pages MUST pass the German overrides or the form renders half-English (`Email`, `What are you working on?`, `Or email me directly at`) amid German copy — easy to miss because the form looks fine in isolation. Copy the full prop set from `/de/kontakt` or `/de/arbeiten` when adding a contact form to any new DE page. (This is the same trap as `BlogCTA.astro`'s `lang` prop, but ContactCTA has no single `lang` switch — each string is its own prop.) A half-English form on `/de/` + `/de/leistungen` shipped past the first build and was caught only by the pre-deploy review (M2).

**Mermaid diagrams in blog posts** <!-- added: 2026-05-21 -->: Client-side Mermaid is wired in `src/pages/[lang]/blog/[...slug].astro` and triggers on any fenced `mermaid` block in MDX. **Selector caveat**: Astro's default Shiki syntax-highlighter rewrites fenced blocks and strips the `language-mermaid` class from the `<code>` element. The standard `pre > code.language-mermaid` selector returns 0 nodes. Use `pre[data-language="mermaid"]` instead and read `textContent` from the `<pre>` itself (Shiki splits source across many spans; `textContent` reassembles cleanly). Theme variables in the `mermaid.initialize` config match the site's dark palette; if you re-theme the site, update those too. Quote node labels containing `=`, `:`, or `@` (Mermaid 11+ parser sees them as link-IDs otherwise). **Perf (G2):** Mermaid is ~0.5MB; it is `await import()`ed (dynamic) only when the page actually contains a `pre[data-language="mermaid"]` block. Do NOT convert this back to a top-level `import mermaid` — that ships the bundle on every blog post (eager import measured LCP 5.3s / Lighthouse perf 67 on text-only posts; dynamic import → perf 97+). Only the one post that uses diagrams pays the cost. **A11y (G2):** each rendered diagram gets `role="img"` + an `aria-label` taken from the introducing sentence (faithful text equivalent, since SVG diagrams are not reliably read), and the inner `<svg>` is `aria-hidden`. axe still cannot compute SVG text contrast, so the diagrams produce axe needs-review (see the Pa11y gotcha) — that is expected, not a failure.

**Bare `{...}` in MDX prose parses as a JSX expression** <!-- added: 2026-07-08 -->: MDX evaluates `{...}` in body text as JavaScript, so a placeholder like `{task}` in prose fails `astro build` with `ReferenceError: task is not defined` — a render-time error, so it slips past a quick source eyeball; always run `npm run build`. Wrap placeholders in an inline code span (`` `{task}` ``) or escape the brace (`\{`). Fenced code blocks and `mermaid` blocks are exempt (braces there are literal), which is why the diagram/code-heavy posts never hit it.

**Blog i18n / content collection (E1)** <!-- added: 2026-05-23 -->: The blog collection uses the **Astro 5 Content Layer glob loader** (`src/content/config.ts`), NOT legacy `type: 'content'`. This matters: under the glob loader the entry `id` is **extensionless** with the locale as its first path segment (`en/<slug>`, `de/<slug>`), so `const [lang, ...slug] = post.id.split('/')` and `render(post)` (top-level import from `astro:content`, not `post.render()`) work per the official Astro i18n recipe. Legacy `type: 'content'` keeps the `.mdx` extension in `post.id`, which would break that split. Posts live under `src/content/blog/{de,en}/`; routes are the dynamic `src/pages/[lang]/blog/{index,[...slug]}.astro` rendering `/de/blog/<slug>` + `/en/blog/<slug>` (both prefixed; directory build → trailing-slash canonical, so links/redirects use the trailing slash). `translationKey` (optional) pairs siblings: the `LanguageSwitcher` detects a blog-post path itself, queries the collection, and jumps to the sibling or degrades to the localized blog index (never a 404) without any change to the global Header/Footer/Layout chrome. The DE index surfaces English-only posts with the `blog.onlyEnglish` ui key (there is no `blog.onlyGerman`; add one only if a DE-only post is ever introduced). `BlogCTA.astro` takes an optional `lang` prop for German form chrome (defaults to `'en'`, so EN posts are unchanged). The remark footnotes heading ("Footnotes") is localized to "Quellen" on DE pages via the footnote script in `[...slug].astro` (the global markdown `footnoteLabel` can't vary per locale). Legacy `/blog/<slug>` URLs 301 to `/en/blog/<slug>/` via `redirects` in `astro.config.mjs` (the Vercel adapter emits real 301s; the sitemap excludes the redirect stubs). hreflang is NOT emitted on blog *posts* (Layout builds hreflang from `pageKey`, and posts have none); the blog *index* pages do emit it.

**Work section / case-study win-flip (D2)** <!-- added: 2026-05-23 -->: `/arbeiten` ↔ `/en/work` (index) plus two case studies are STATIC de/en pages (`src/pages/de/arbeiten{,/*}.astro`, `src/pages/en/work{,/*}.astro`), NOT a `[lang]` route. Each case study is driven by a data object in `src/data/work/<key>.ts` rendered through the shared `src/components/CaseStudy.astro` (prose via named slots `problem`/`approach`/`demonstrates`; the section labels live in a local per-locale dict inside that component, NOT `ui.ts`). **WIN-FLIP**: the boolean `anonymized` is the single award-day switch. `true` = generic title (authored in the page) + `Demonstrator/Arbeitsprobe` label + screenshots + a `Live-Demo auf Anfrage` callout that links to the contact page (no buyer URL). To go named + live on award, edit ONLY the data file: set `anonymized:false` and fill `liveUrl`/`buyerName`/`namedTitle`; the page then renders the named title + a live-link button (render branch is `study.anonymized` in `CaseStudy.astro`). ⚠️ That holds only for a named page that keeps the demonstrator framing <!-- added: 2026-10-26 -->: the work index heading/intro/meta and every card carry the label "Demonstrator / work sample" and say the samples are "not customer projects", and the flipped branch still prints that label, a "Client:" line and "What the demonstrator shows", and drops the request-access box. Naming a CLIENT (a customer project, not a demo on award) makes all of those strings false, so the reviewed draft must include their replacements before the flip, and the page needs its own sections rather than the flipped component. A named client project renders through `src/components/ClientCaseStudy.astro` (course-sync is the first, 2026-10-26: no gallery, quoted review, a box offering a SEPARATE demonstrator) and sets `eyebrow` in its data file; the work-index and homepage cards print `study.eyebrow` with the demonstrator label as the fallback, and the work index heading/intro/meta are hand-written per locale, so adding a client project means re-reading them. Case-study sub-route slugs (`angebotskarte`/`offer-map`, `redaktions-workflow`/`editorial-workflow`) are hardcoded in the data `slug:{de,en}` map, NOT in `routes.ts`; the URL is built by `caseStudyPath()` in `src/data/work/index.ts`. Consequence: case-study pages pass `pageKey="arbeiten"`, so the global `LanguageSwitcher` degrades DE↔EN to the work *index* (never a 404), not the sibling case study, and hreflang points at the index pair (same tradeoff the blog solved with a switcher special-case; mirror that in the switcher if sibling-accurate work switching is ever wanted). The homepage demonstrator links (D4) should import `caseStudyPath` from `src/data/work`. Strip-list discipline carried into this section: the offer-map slug/title use the neutral `Angebotskarte` (never the buyer's `Angebotslandkarte`), the entry count is generalised ("weit über tausend" / "well over a thousand", since `1.600` is a strip token), and the nationwide-offers surface is omitted (absent in the prototype, no screenshot). Screenshot alt text is the single source in the data files (verified clean against `public/work/INVENTORY.md`).
