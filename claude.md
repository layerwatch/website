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
  revisions, paths, line numbers and values everywhere it appears). Label each example claim correctly (e.g. a cause that isn't proven is
  not "observed").
- Each section makes one distinct point. The example recurs, but each section
  shows a different view of it (answer, scattered clues, layers, path, record);
  don't repeat the same explanation.

## Site
- Stack: Astro 6 (static) + Tailwind CSS v4 (`@theme` tokens in
  `src/styles/global.css`) + GSAP/ScrollTrigger for scroll motion. Fonts
  self-hosted via @fontsource.
- Hosting: Cloudflare (wrangler assets, `not_found_handling: 404-page`),
  auto-deploys on push to `main` of github.com/layerwatch/website.
  **Pushing to main deploys to production: confirm before pushing.**
- Live: https://layerwatch.dev. Early-access forms post to Formspree (`mrevognv`).
- Commands: `npm run dev` (localhost:4321), `npm run build`.

### Structure
- `src/pages/index.astro`: landing page; data arrays in frontmatter.
  Section order: hero (HeroAnswer + early-access form) → sources strip →
  problem (`#problem`) → layers (`#layers`) → workflow map (`#map`) →
  evidence (`#evidence`) → limits (`#limits`) → FAQ (`#faq`) → early access
  (`#early-access`). Nav and Footer anchors must point at these ids.
- `src/components/`: Nav (desktop links + mobile menu), Footer, HeroAnswer,
  LayerScroll, WorkflowMap, WaitlistForm (email-only early-access form;
  Formspree, inline errors).
- `src/layouts/Layout.astro` (head, canonical, social tags, fonts,
  scroll/hash handling), `LegalLayout.astro` (privacy, terms),
  `src/pages/404.astro`.
- `public/`: logo.svg (primary logo), favicons, og-image.png, robots.txt,
  sitemap.xml, .well-known/security.txt.

### Design conventions
- The visual baseline is the original dark design (website commit 3cdc87b):
  dark navy base (`#0a1122`) with a page-wide hairline grid, per-section
  accent via `data-tone`, the isometric layer stack, the clickable workflow
  map and the floating hero answer card. Changes to it are copy edits
  unless the owner asks otherwise.
- Light "paper" panels (`.panel.paper`) are used for product surfaces:
  problem cards, workflow map, the answer record, early-access form card.
  Avoid full-width white sections.
- Evidence-label colours are fixed tokens (declared/configured/observed/
  inferred/unresolved); inside `.paper` they switch to darker AA-contrast
  shades. Status colour always sits next to a status word.
- Keep copy short: one short paragraph per section, no explanation repeated
  across sections.
- Text must meet WCAG AA (4.5:1); no horizontal overflow at 390px; tap
  targets of at least 44px on mobile.

### Hard-won behaviour (don't regress)
- **The example** is synthetic and the same everywhere (hero card, problem
  fragments, layer labels, workflow map, answer record): change `a1f3c9e` in
  `invoice-api`, deploy repo `invoice-deploy` at `7c2e0b4`, setting
  `BATCH_EXPORT`, values files per environment. Each evidence panel is
  labelled "Illustrative example · synthetic code and configuration · not
  output from a real system" (the problem cards carry a short form of it).
  eu-prod "is configured to use the changed
  path" (inferred), never "is affected"; us-prod "revision not established",
  no rollout record links it to `a1f3c9e` (unresolved).
- **Layer by layer** (`LayerScroll.astro`) is a CSS-sticky scrollytelling
  section: the page scrolls natively and each text block activates its layer
  as it crosses the reading line. Do NOT intercept wheel/touch or hijack scroll
  (every attempt at "one layer per scroll" broke on real trackpads). Desktop:
  heading pinned left, diagram pinned right. Phone/tablet: only "Layer by layer"
  and progress bars pinned; headline scrolls. Runtime and data layers stay in
  the stack but are drawn dashed and captioned "not in the private preview";
  don't present them as read.
- **Workflow map** (`WorkflowMap.astro`): each step is a button
  (`aria-pressed`, `aria-controls="wf-drawer"`) that opens its evidence
  drawer. The last step (rollout record) is outside the private preview and
  stays unresolved.
- Under prefers-reduced-motion nothing animates and every layer renders
  statically.
- Signup is interest only: email, nothing else. Don't add fields asking for
  repository/production access or incident details.
- Refresh always starts at the top: in-page links don't write `#hash`, and
  scroll restoration is off (browser and ScrollTrigger).

## Accounts (reference, not secrets)
- Domain layerwatch.dev on Cloudflare; hi@ and security@ forward to personal Gmail.
- GitHub org github.com/layerwatch; X @layerwatch (both confirmed owned).
- Confirm before destructive git operations or DNS/Cloudflare/GitHub org changes.
