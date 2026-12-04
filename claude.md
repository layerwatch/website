# Layerwatch website: project context

## What Layerwatch is (as of Dec 2026)
Layerwatch traces a change across code repositories and deployment
configuration (Helm/Kustomize values per environment) and answers questions
like "which environments could this change affect?" with evidence. The public
story is deliberately narrow and matches what the product supports today:

- **Pinned sources**: each answer names the repositories and revisions it read.
- **Reopenable citations**: each step cites the file and line behind it.
- **Explicit unknowns**: a missing link (e.g. no rollout record tying an
  environment to a revision) is shown as unresolved, never guessed.
- Every claim carries one of five labels: **declared, configured, observed,
  inferred, unresolved**. Configuration is not proof of what runs; a conclusion
  reasoned from config + code is inferred, not observed.
- Independent evaluation is pending: no accuracy figures, no customer claims.
- Do not make current-tense claims about an MCP server, live/runtime inspection
  (Celery/Redis/Postgres), automatic refresh, universal deletion or redaction.
  Reintroduce any of these only when the product ships them and the owner agrees.
- Target: backend teams whose services are configured per environment.
- Status: **private preview / early access**. One name for signups: "early access"
  (not waitlist, not design partner).
- "System Context" was the working name in the planning docs; the brand is Layerwatch.

The earlier direction (MCP security proxy, browser extension, CISO buyer) was
dropped. Don't reintroduce it.

Product spec (source of truth for messaging and claims): the product
specification maintained in the private planning repository (not in this repo).

## Copy rules
- No fabricated customers, metrics, testimonials or logos.
- No competitor-bashing; don't claim others "can't" do something.
- No internal roadmap, milestones, customer-profile guesses or dates on the public site.
- Example data is synthetic and newly authored for the site (never private notes,
  evaluation fixtures, internal repo links or raw product output), visibly
  labelled as illustrative, and internally consistent (same service, repos,
  revisions, paths, line numbers and values in the findings and the snippet
  view). Label each example claim correctly (e.g. a cause that isn't proven is
  not "observed").
- Each section makes one distinct point; avoid repeating the hero's example.

## Site
- Stack: Astro 6 (static) + Tailwind CSS v4 (`@theme` tokens in
  `src/styles/global.css`). No animation library. Fonts self-hosted via @fontsource.
- Hosting: Cloudflare (wrangler assets, `not_found_handling: 404-page`),
  auto-deploys on push to `main` of github.com/layerwatch/website.
  **Pushing to main deploys to production: confirm before pushing.**
- Live: https://layerwatch.dev. Early-access forms post to Formspree (`mrevognv`).
- Commands: `npm run dev` (localhost:4321), `npm run build`.

### Structure
- `src/pages/index.astro`: landing page; data arrays in frontmatter.
  Section order: hero + example (`#example`) → evidence and limits
  (`#evidence`) → early access (`#early-access`, the only signup form) → FAQ
  (`#faq`). Nav and Footer anchors must point at these ids.
- `src/components/`: Nav (desktop links + mobile menu), Footer, ChangeExample
  (the illustrative change example: answer card plus snippet view, placed by
  the hero grid), WaitlistForm
  (email-only early-access form; Formspree).
- `src/layouts/Layout.astro` (head, canonical, social tags, fonts, scroll/hash
  handling), `LegalLayout.astro` (privacy, terms), `src/pages/404.astro`.
- `public/`: logo.svg (primary logo), favicons, og-image.png, robots.txt,
  sitemap.xml, .well-known/security.txt.

### Design conventions
- Dark navy base (`#0a1122`) with a page-wide hairline grid; per-section accent
  via `data-tone`. Light "paper" panels (`.paper`) are used for product
  surfaces: the example's snippet view and the early-access form card.
  Avoid full-width white sections. Keep the page calm: one answer card,
  typographic lists with hairline rules instead of walls of small cards, no
  card nested in a card, body text at 16px or larger.
- Evidence-label colours are fixed tokens (declared/configured/observed/
  inferred/unresolved); inside `.paper` they switch to darker AA-contrast shades.
- Text must meet WCAG AA (4.5:1); no horizontal overflow at 390px; tap
  targets ≥44px on mobile.

### Hard-won behaviour (don't regress)
- **The hero example** (`ChangeExample.astro`) is synthetic: change `a1f3c9e`
  in `invoice-api`, deploy repo `invoice-deploy` at `7c2e0b4`. Its supported
  finding is worded "eu-prod is configured to use the changed path" (label:
  inferred), never "eu-prod is affected", which would imply the change reached
  production. The gap: no rollout record links us-prod to `a1f3c9e`
  (unresolved). The answer is shown once, in a single answer card beside the
  hero intro (below it on phones), with one paper snippet view under both.
  The card stays compact (fits a 1440x900 first view): answer box, three
  "how we know" rows, the us-prod gap; the longer explanations sit at the
  top of the snippet view.
  At 390x844 the eu-prod finding, its environment and revision must be
  visible on first paint; keep them there.
- **The example answers without animation.** The findings are server-rendered
  and visible on first paint; nothing fades in. The "open lines" buttons
  highlight cited lines (with label text on each line, not colour alone), set
  `aria-pressed`, update a polite live region, and only scroll when the first
  cited line is off-screen (instant under prefers-reduced-motion).
- Signup is interest only: email, nothing else. Don't add fields asking for
  repository/production access or incident details.
- Refresh always starts at the top: in-page links don't write `#hash`, and
  scroll restoration is off.

## Accounts (reference, not secrets)
- Domain layerwatch.dev on Cloudflare; hi@ and security@ forward to personal Gmail.
- GitHub org github.com/layerwatch; X @layerwatch (both confirmed owned).
- Confirm before destructive git operations or DNS/Cloudflare/GitHub org changes.
