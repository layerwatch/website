# Layerwatch website: project context

## What Layerwatch is (as of Dec 2026)
Layerwatch traces a change across code repositories and deployment
configuration and answers questions like "which environments could this change
affect?" with evidence. The private preview reads exactly two inputs: Git
source at a pinned commit, and Helm charts with their values files rendered
offline from that commit (values files in order, later file wins; no network,
no cluster). Rendered configuration is "configured", never what is running.
Do not name other collected sources (Kustomize, Kubernetes API, registries,
Redis) until the product collects them. The public story is deliberately
narrow and matches what the product supports today:

- **Pinned sources**: each answer names the repositories and revisions it read.
- **Reopenable citations**: each step cites the file and line behind it.
- **Explicit unknowns**: a missing link is shown as unresolved, never guessed,
  next to the specific question that lacks evidence. There is no separate
  "collection stage" for unknowns.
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
- Example data uses owned synthetic inputs with fictional names (never
  private notes, customer data, internal repo links or evaluator material).
  Each example is visibly labelled (illustrative, or from owned practice
  material), says which parts are hand-authored, and is consistent within
  itself (same repos, revisions, paths, line numbers and values). Label each
  example claim correctly (e.g. a cause that isn't proven is not "observed";
  a conclusion reasoned by hand is "inferred", never Layerwatch output).
- Each section has its own job and its own example, with a sentence of
  context so it stands alone. Don't repeat one example's findings in other
  sections (see "Examples" below).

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
  LayerScroll, WorkflowMap, EvidenceReopen, WaitlistForm (email-only
  early-access form; Formspree, inline errors).
- `src/layouts/Layout.astro` (head, canonical, social tags, fonts,
  scroll/hash handling), `LegalLayout.astro` (privacy, terms),
  `src/pages/404.astro`.
- `public/`: logo.svg (primary logo), favicons, og-image.png, robots.txt,
  sitemap.xml, .well-known/security.txt.

### Design conventions
- The visual baseline is the original dark design (website commit 3cdc87b):
  dark navy base (`#0a1122`) with a page-wide hairline grid, per-section
  accent via `data-tone`, the two-plane isometric layer stack, the profile-switch workflow
  map and the floating hero answer card. Changes to it are copy edits
  unless the owner asks otherwise.
- Light "paper" panels (`.panel.paper`) are used for product surfaces:
  problem cards, workflow map, the citation reopen, early-access form card.
  Avoid full-width white sections.
- Evidence-label colours are fixed tokens (declared/configured/observed/
  inferred/unresolved); inside `.paper` they switch to darker AA-contrast
  shades. Status colour always sits next to a status word.
- Keep copy short: one short paragraph per section, no explanation repeated
  across sections.
- Text must meet WCAG AA (4.5:1); no horizontal overflow at 390px; tap
  targets of at least 44px on mobile.

### Examples: what each section shows, and where it came from
Every example is labelled on the page. Record of what is hand-authored and
what was checked with Layerwatch (offline, no model call):

- **Hero** (HeroAnswer): change-impact example, invoice-api @ `a1f3c9e`,
  invoice-deploy @ `7c2e0b4`, setting `BATCH_EXPORT`. The eu-prod "is
  configured to use the changed path" (inferred) and us-prod "revision not
  established" (unresolved) findings appear only here; never "is affected".
  Hand-authored: the displayed revisions (not real commits) and both outcomes.
  Checked: the same structure was rebuilt as owned synthetic repositories (at
  different, real revisions) and read and rendered by Layerwatch; the shown
  line text matches.
- **Workflow map** (WorkflowMap): a customer-specific override. One synthetic
  repository (fictional statement-service, fictional customer Alder) pinned
  at `ce85f01`; two small profiles, standard and customer-alder. Shown lines:
  `app/export.py` 10-13 (line 12 is the changed branch), `values.yaml:6`
  `format: csv`, `values-customer-alder.yaml:3` `format: parquet`, rendered
  `EXPORT_FORMAT` (lines 20-21) per profile, and the template line 20.
  Checked by Layerwatch: the code and values lines at `ce85f01`, and the
  rendered value for each profile with the values layers recorded in order.
  Plain git, not Layerwatch: the template line (Layerwatch withholds raw Helm
  templates and cites rendered lines instead) and that line 12 changed in
  `ce85f01`. Hand-authored: the repository, which exporter each value selects,
  the "inferred" profile statements, and the unresolved image-tag question.
  No fleet counts.
- **Evidence** (EvidenceReopen): from owned practice material, not invented
  for the page. Question: "Which configuration value selects the zq service's
  mode, and where is it set?" Stored citation `internal/zqmode/mode.go` lines
  5-6, reopened in the drawer; withdrawn access shows a refusal. Product
  behaviour (checked by an integration test): the stored citation, the reopen
  with identical bytes, and the refusal. Not product output: the question (a
  fixture), the answer text (scripted test provider, so not shown), the
  revision (a fixture placeholder, labelled as such) and the captions. The
  `zqmodeword...` suffix is a per-run random token and is labelled so.
- **Problem cards** are generic (where clues usually sit), not an example.

### Hard-won behaviour (don't regress)
- **Layer by layer** (`LayerScroll.astro`): exactly two planes, Code (pinned
  Git source) and Deploy (Helm rendered offline), plus the threads that join
  them. No runtime or data plane, no "not read" nodes. CSS-sticky
  scrollytelling with three short steps: the page scrolls natively and each
  text block activates as it crosses the reading line. Do NOT intercept
  wheel/touch or hijack scroll. Desktop: heading pinned left, diagram pinned
  right. Phone/tablet: only "Layer by layer" and progress bars pinned.
- **Workflow map** (`WorkflowMap.astro`): a Standard / Customer override
  switch (`role="radiogroup"`, roving tabindex, arrow keys). Code and nodes
  stay in place; on a pointer switch the old path undraws, the value is
  emphasised, and the new path draws once to the selected branch and stops
  (no pulsing, no implied traffic). Keyboard and reduced-motion switches jump
  straight to the end state. Every card is a button (`aria-pressed`,
  `aria-controls="wf-drawer"`) that opens its lines in the evidence drawer.
  On phones the switch and the selected branch fit in one view. No rollout
  stage.
- **Evidence** (`EvidenceReopen.astro`): the same drawer pattern; buttons
  reopen the cited lines or show the refusal after access is withdrawn.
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
