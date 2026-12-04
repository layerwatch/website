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
- `src/components/`: Nav (plain masthead: logo, text links, one action;
  links collapse to the footer on phones), Footer, ChangeExample (the
  illustrative change report), WaitlistForm (email-only early-access form;
  Formspree).
- `src/layouts/Layout.astro` (head, canonical, social tags, fonts, scroll/hash
  handling), `LegalLayout.astro` (privacy, terms), `src/pages/404.astro`.
- `public/`: logo.svg (primary logo, white wordmark for dark backgrounds),
  logo-ink.svg (same artwork with a near-black wordmark, used on the paper
  site), favicons, og-image.png, robots.txt, sitemap.xml,
  .well-known/security.txt.

### Design conventions
- Warm paper background (`#f5f1e8`), near-black ink (`#16161a`), and one
  cobalt interaction accent from the logo (`#266af3`) for buttons, selected
  rows, highlighted lines and focus rings. Text in the accent colour uses the
  deeper `primary-ink` shade (`#1f5ad6`) because the logo cobalt is only
  4.2:1 on paper. No page-wide grid, glows, gradient text or floating nav.
- The first screen is built around one question ("Where does this change
  reach?"), one sentence, and the change report; heading and report share the
  same left edge. Sections below use a 5/6 column split with a rule on top.
- Status colour only appears next to a status word: `inferred` is an ink
  chip, `unresolved` a dashed dark-amber chip. Never colour alone.
- Body text 16px or larger; labels and captions no smaller than 13-14px.
  Text must meet WCAG AA (4.5:1); no horizontal overflow at 390px; tap
  targets at least 44px.

### Hard-won behaviour (don't regress)
- **The change report** (`ChangeExample.astro`) is synthetic: change `a1f3c9e`
  in `invoice-api`, deploy repo `invoice-deploy` pinned at `7c2e0b4`, with
  the "Illustrative example" label always visible. Two environment rows:
  eu-prod "is configured to use the changed path" (inferred), never "is
  affected"; us-prod "revision not established", no rollout record links it
  to this revision (unresolved). The default view shows both rows plus the
  changed line in `app/export.py`. Each row is a toggle button
  (`aria-pressed`, `aria-controls="report-detail"`) that swaps the evidence
  panel to that environment's exact files, revisions and lines, or to the
  missing-evidence explanation; a visible polite status line says what is
  shown. The detailed reasoning lives only there; don't repeat the answer
  elsewhere on the page. Both rows must be fully visible on first paint at
  1440x900 and 390x844.
- The small stacked-layers glyph in each row is an original motif echoing
  the logo (code, configuration, rollout record); it is decorative.
- Nothing animates in. Opening a row only scrolls when the panel is off-screen,
  and instantly under prefers-reduced-motion.
- Signup is interest only: email, nothing else. Don't add fields asking for
  repository/production access or incident details.
- Refresh always starts at the top: in-page links don't write `#hash`, and
  scroll restoration is off.

## Accounts (reference, not secrets)
- Domain layerwatch.dev on Cloudflare; hi@ and security@ forward to personal Gmail.
- GitHub org github.com/layerwatch; X @layerwatch (both confirmed owned).
- Confirm before destructive git operations or DNS/Cloudflare/GitHub org changes.
