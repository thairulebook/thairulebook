# Changelog

Rules data lives in `app/data/rules.json`; `meta.changelog` there is the machine-readable
counterpart of this file. Versions before 0.10 were internal research passes and their
working notes were not kept in a form worth publishing — what is below starts where the
record does.

## v0.19.0 — Arrive splits into one guide per visa type (2026-12-26)

- Four sources join and the corpus grows 77 → 92: the e-Visa portal's category, purpose
  and combined document-list API payloads (`s_evisa_types`, `s_evisa_purpose`,
  `s_evisa_docs`) and the Thailand Privilege operator homepage (`s_tp_home`, flagged
  `sha256_unstable` with a normalised-text anchor like every HTML source before it). From
  them: the portal's ten-category map (`v_categories`), the three-nationality visa-on-arrival
  list (`v_voa`), the statutory fee table (`v_fees`), the five privilege tiers with the
  golden-visa street-name caveat (`v_privilege`), seven per-type document lists
  (`v_docs_tourist` … `v_docs_privilege`) and the LTR lane roster (`v_ltr_lanes`).
- Three stay-duty rules read from the Immigration Act mirror the corpus already retained
  (`s_imm_act2522`, unchanged bytes, newly read — no new fetch): the host-side 24-hour
  address report of section 38 (`v_tm30`, which names the hotel manager, so a hotel filing
  for a guest is statute, not courtesy), the traveller's 90-day report of section 37(5) with
  its section 76 fine (`v_90report`), and the section 39 re-entry mechanism (`v_reentry`).
- Nine new guides, EN and TH, all in Arrive, which flips from rules-state to guides-state:
  the tourist visa, the exemption and what replaced it, retirement (O-A/O-X plus the LTR
  pensioner lane), education, marriage, business (meetings versus a job under one code),
  the DTV with both conversion traps, the Privilege card, and a four-clocks page (TDAC,
  TM.30, the 90-day report, re-entry before you leave). The Arrive area page carries the
  combined query; each guide's short-list links its siblings.
- The landing "Browse by area" strip needed no edit: it derives state from the area data,
  and Arrive's badge moved to *Guides* on its own.
- The partial-view banner is retired from the area pages (owner call 2026-12-26): it was
  written on 2026-12-18 for rules-state pages, and a guides surface that answers its
  question should not lead by sending the reader elsewhere. The sentence stays on the
  rule pages, sources and glossary, where a single fragment genuinely is a partial view.
- Test suite: the area-state gate probe retargets from arrive to business; the phone-size
  cap moves 400,000 → 450,000 bytes with a dated comment (the growth is retained verbatim,
  the product, not chrome); digest pins re-ritualized. The CI evidence guard moves to
  `sources-v0.19.0.tar.gz` — release `v0.19.0` carries the 46 archived files (42 through the
  v0.15.0–v0.18.2 span, whose evidence bytes never changed, plus this release's four new
  sources), 30.3 MB, every manifest digest re-hashed at pack time. Verification: build clean, suite
  333/0, double-build byte-identical.

## v0.18.2 — the working guide opens with a self-check (2026-12-25)

- The working-in-thailand guide takes the device kit with no new rules: every fact it
  prints already had a corpus owner. It opens with a "Are you allowed to work?" five-door
  checklist — does the activity count as work (`w_def`, `w_self`), does the stay carry a
  work right (`w_marriage_no_right`), can you apply (`w_eligibility`), is the occupation
  open (`w_prohibited`), is there an employer to file (`w_form`) — in the order the form
  reads them, admission class first.
- The before-you-file checklist now ends on three moves for the week: read the admission
  class off the passport stamp, test the job title against the published list, settle the
  employer side before anything is filed.
- No where-to-go section: no rule owns a work-permit filing venue, and the guide does not
  print an address it cannot cite. The Thai twin mirrors the eight sections id for id.
- Verification: build clean at the 12-warning baseline, suite 333/0, double-build
  byte-identical, digest pins re-ritualized with the dated comment.

## v0.18.1 — the citizenship guide takes the same path; the PR window says how it opens (2026-12-25)

- Three rules join from the retained Nationality Act mirror (`s_nat_act`), the corpus to 77:
  `n_income_general` (the general occupation tier: THB 80,000/month, or PIT from 100,000
  baht in each of three years, for applicants without Thai ties), `n_475` (the section 9
  spouse-route flowchart's published 475-day total) and `nat_filing_place` (naturalisation
  files go to the police: Special Branch for a Bangkok domicile, the provincial police
  commander upcountry, and a diplomatic or consular officer for section 9 applicants
  domiciled abroad). All were read visually from 300 dpi renders of pages 5, 12 and 14;
  the retained text layer mangles the Thai vowels, so the page images are the authority,
  same method as v0.18.0. `n_income`'s note now defers its general-tier aside to its owner.
- The citizenship guide restructures to the pilot design: it opens with a "Can you file?"
  requirement checklist and a "Where and when to file" section, states plainly that
  naturalisation carries no annual window (the published charts show standing intake, not
  a spring announcement), adds the 80,000/40,000 tie distinction to the income section and
  the 475-versus-730 comparison to the wait, and closes with three moves to make before
  the file opens. The "three-year PR gate" phrase is corrected to the three-year extension
  gate, in both languages. The Thai twin mirrors the nine sections id for id.
- The permanent-residence guide answers two owner reads of the shipped pilot: it now says
  how the window opens — with each spring's announcement, which sets its own dates, no
  fixed calendar day — in the checklist, the where-and-when section and the closing moves;
  and the closing block grows to four moves, the last one recommending a pre-window visit
  to the desk to have the assembled document set checked, anchored on the list's own
  catch-all item ("any other documents the officer deems appropriate", `pr_docs_work`).
- Verification: build clean at the 12-warning baseline, claim-local token/date pairing
  holds, suite 333/0, double-build byte-identical, digest pins re-ritualized with the
  dated comment.

## v0.18.0 — the PR guide turns into a task path, fed by four extracted rules (2026-12-25)

- The permanent-residence guide was restructured along the pilot design in
  `notes/design/2026-12-25-guides-adversarial.md`: it now opens with a "Can you file this
  year?" requirement checklist and a "Where and when to file" section, keeps the explanation
  and timing sections after them, leads the documents checklist with the employment-category
  list ahead of the spouse-category one, and closes the last section with three next moves.
  Section ids are stable; seven old ids survive and two are added, and the Thai twin mirrors
  the nine sections id for id, same order.
- Six new rules feed the new sections, all extracted from sources the corpus already
  retained, so no new fetch was needed: `pr_visa_class` and `pr_income_exec` from the
  B.E. 2546 criteria clauses 1.1 and 3.2.1, `pr_income_work` and `pr_income_family` from
  the same criteria's category tests, `pr_docs_work` from the B.E. 2567 per-category
  document lists, and `pr_filing_place` from the current opening announcement (quota year
  B.E. 2568). The two PDFs carry
  no usable text layer (subset Thai fonts), so the clauses were transcribed visually from
  300 dpi page renders with tesseract `tha` as a transcription aid, the recorded method of
  the earlier Order 777/2551 salary-band corrections.
- A fresh-eyes critique pass over the restructured guide was checked against the retained
  bytes before anything merged: its non-immigrant-visa and executive-route gaps were real
  and became the two extra rules; its "five-year gate" and "3.1.1 DNA" citations did not
  survive page reads of the same PDF. The DNA checklist line now scopes the "no minimum
  marriage duration" statement to the document rule and points at the eligibility criteria.
- The filing-place rule is the corpus's first volatile-venue fact under a stated refresh
  regime: re-checked against each year's announcement on a six-month horizon, with the
  check date printed in the guide sentence itself.
- Directive voice was limited to published rules; every sentence citing a discretionary,
  unverified or negative rule keeps its hedge verbatim ("no pass mark and no scoring method
  are", the unhedged-permit caution on `pr_still_permit`). Verified dates stay sentence-local.
- Unlike the v0.17 line, this release does change findings: six clauses of Thai permanent-
  residence law and procedure enter the corpus for the first time. No existing rule's text
  was altered.
- Verification: build clean at the 12-warning baseline, claim-local token/date pairing holds
  in both languages, suite 333/0 with the three digest pins retargeted, double-build
  byte-identical.
- Version ritual: 0.18.0 in package.json and package-lock, `meta.version` and the machine
  changelog segment in the rules data.

## v0.17.1 — the guide bodies get the readability trim (2026-12-25)

- The owner's read of v0.17.0 — "too much to read… people do not read that" — answered with a
  surgical trim pass over all three guides in both languages, scoped by an adversarial review of
  itself: no restyle release, no question-heading rewrite, no competitor page-shape mimicry.
  What changed: every paragraph opens with its decision, bolded; prose that enumerated became
  lists; meta-narration ("start with the numbers", "two things to stress") was cut; sentences
  shortened where they were only circling. Average prose paragraph went from ~62 words to
  ~50; the longest wall (115 words) went to 77; body length dropped 8–14% with no fact lost.
- What held, pinned by a pre/post guard script over frozen originals: per-section citation-token
  multisets (duplicates included), verified-date strings with their qualifier words, every
  number and currency figure, headings and frontmatter. One accepted normalization: the PR
  guide's quota figures now print as 100/50 numerals, matching the rest of that guide.
- The pass was written against a new durable style note, `notes/design/guide-content-style.md`,
  which also records the standing rule that when a law or rule changes, every guide citing the
  affected token is updated in the same release in both languages, dates re-verified.
- A dark-theme legibility fix rode the same release (owner: "in the dark theme bold text and
  regular text do not seem so different"): light-on-dark halation smears a weight-only
  emphasis, so guide sections now carry a two-tier ink in dark mode — body `#d5d2ca`, bold
  leads and section headings `#f5f2ec` — while the light theme keeps its single ink untouched.
- Version ritual: 0.17.1 in package.json and package-lock, `meta.version` and the machine
  changelog segment in the rules data; suite 333/0 with the three digest pins retargeted.
  No legal finding changed.

## v0.17.0 — the guide bodies get their author rewrite (2026-12-25)

- D-49 revision 2's structural bar executed: all three guides — permanent residence, PR to
  citizenship, working in Thailand — are fully rewritten in both languages. What was rewritten
  is the writing: sentence rhythm, epigram density, connectives, paragraph grouping, and the
  Thai section headings, authored natively rather than mirroring English phrasing. What was
  frozen: the section skeletons and their ids and order, every citation token and its verified
  date, the checklist shapes, the claim set, titles and summaries pinned by the suite.
- No machine output landed in this release. The v0.16.3 sentence-level model pass was stopped
  unapplied by the owner's ruling; the rewrite is the session editor working as voice author,
  with the gate contract (token subsets, coverage floor, overlay pairing) checked by the build.
- Verification: build clean, warning baseline unchanged at 12 (the two guide-body Latin residues
  are the same OCI/Non-Immigrant references as before), suite at 333/0 with the three digest
  pins retargeted, double-build byte-identical, EN and Thai headless walks over the landing,
  guides index, all three guide pages and a rule page — zero page errors, the language toggle
  correct; the English still visible on Thai guide pages is the pre-existing design (the
  per-section notes box carries the English rule text).
- Version ritual: 0.17.0 in package.json and package-lock, `meta.version` and the machine
  changelog segment in the rules data. No legal finding changed.

## v0.16.3 — the human surfaces get the D-49 naturalness pass (2026-12-25)

- D-49's gate, as revised the same day, says human-facing text must read native in every
  language and the check is a machine pass at generation time, with corrections from readers
  applied manually through the report-a-correction channel. This release runs that gate
  retroactively over everything already shipped outside the rule corpus: a two-model
  critique pipeline (editor draft → Kimi first pass → Gemini final adjudication, free-tier
  endpoints optional and every gap tracked) reviewed 96 chrome strings and the static-page,
  index and guide-index prose; 60 vetted rewrites landed — spacing, English punctuation
  rhythm, calques, leftover function words.
- `meta.translation_policy` in the rules data now states the gate honestly (machine-assisted
  first passes, generation-time machine check, manual reader corrections) instead of the old
  ongoing-human-review claim, closing the review's Important 2; the dangling "coverage map"
  phrasing in the no-rule message — Important 1 — is gone with the map's retirement, and the
  guides lede no longer promises "gaps included" (Minor 3).
- A typo sweep ran across the Thai data and guide text (วันที่่, พำเนา, หัก เงินได้สุทธิ,
  the 180-day renewal phrase, สถานะ/สถานที่), and topic blurbs, guide titles and summaries
  were reworked where they read translated.
- The MT_NOTE banner stays verbatim: "not yet checked by an expert by parts" remains true
  under machine gating, and a reword would re-pin every static digest for no reader gain.
  Guide bodies ride the next release: the owner ruled a full author rewrite of both English
  and Thai (D-49 revision 2), so the sentence-level body pass was stopped unapplied.
- The three page digest pins retarget (chrome dictionary, shared footer strings and the
  0.16.3 stamp); suite at 333/0, warning baseline unchanged, double-build byte check holds,
  EN and Thai walks clean on landing, guides index, topic page, guide page, rules index.

## v0.16.2 — the guides index slims to its corpus list (2026-12-25)

- Owner ruling after the slim-vs-leave review (D-48): `/guides/` carried two organizations of
  the same items — the guide cards and a Topic map restating, in prose, what every
  `/topics/<id>/` page owns. The map section retires; the page keeps its URL, honesty lede,
  machine-translation note and the guide cards, and its lede now points at the topic pages
  for coverage instead of restating it.
- The map's list CSS (`.gareas`, `.gstate`) had no other consumer and left with it.
- Goldens retargeted to the new shape: the not-covered count now pins against the areas data
  itself rather than the map's copy, and asserts the slimmed page carries the phrase in
  neither language; the topic-destination golden checks each topic page's own bar where it
  used to check the map's link rows.
- The three page digest pins retarget (shared CSS change plus the 0.16.2 stamp); build stays
  at the warning baseline and the double-build byte check holds.

## v0.16.1 — the footer switches language everywhere (2026-12-24)

- Owner report 2026-12-24: in the Thai view the shared footer stayed English on every
  page, the landing printed the raw key names `footerSources · footerIndependence` in the
  actions row, and the rules index opened and closed with untranslated English.
- The footer band is bilingual now: the disclaimer lead, the full disclaimer behind the
  details, the coverage line and the firewall sentence ride the `data-l` twin mechanism
  as content does, built from the Thai halves that used to ship only in the landing's
  `#static-home-th` tail — which retires, because the footer carries them everywhere and
  the tail would only duplicate them.
- The colophon composes its fragments per language from the locale table, so a language
  that ships later joins the pair with its L10N group alone; the analytics link, the
  quiet privacy note and the system-theme button swap through the chrome dictionary, and
  the landing's dictionary mirror regains the footer keys D-46 had added only to the
  locale table.
- The rules index ships Thai twins for its intro paragraph, the topic-group hint and the
  whole-site text-index outro — machine-assisted first passes under the page's standing
  honesty line, English authoritative as everywhere.
- A drift-guard golden now pins the contract that broke: every `data-i18n` key emitted in
  shipped markup must exist in the swap dictionary of the surface that carries it —
  app.js's mirror on the landing, `TH_CHROME` on the statics. Dead pre-D-46 nav labels
  leave the mirror with it.
- The three page digest pins retarget; build stays at the warning baseline.
- Post-review addendum the same day: the owner re-endorsed KISS as the standing tie-breaker
  (D-47), written into the locked design's hard constraints and the architecture's hard
  rules, and the locale table's dead nav rows left with the ruling — the digest pins held,
  proving those rows never reached a shipped page.

## v0.16.0 — the menu is goal-first (2026-12-24)

- Owner ruling 2026-12-24: the guide areas become top-level menu items and Guides leaves the
  bar — people arrive with a goal ("work permit", "visa exemption", searches the site's
  Google Search Console top queries mirror), not looking for a container. One click from the
  bar to a section beats a hover menu for a short-attention first visit.
- The bar now carries the utilities first (brand · Rule corpus · My case, owner's ordering
  opinion), then every content-bearing area of `content/guides/areas.yaml` as its own item.
  Areas not yet covered stay off the bar until they have rules; the item list stays
  data-owned — a new area with rules joins the menu without touching code.
- Each area gets a real destination: `/topics/<id>/` pages, server-rendered from the corpus —
  the area's published rules with their bilingual statements and status, its guides with
  verified dates, and an honest one-line coverage blurb. The `/guides/` map keeps its URL and
  now points at the topics pages.
- Trust pages move to the shared footer: Sources and Independence are credibility, not
  navigation goals; they join Correct there, out of the bar.
- Honest naming from the corpus audit: the enforcement item ships as **Penalties**, not
  "Overstay" — the corpus holds no overstay rules; each blurb names only rules that exist;
  and the SMART visa threshold rule moves from the visa topic to work, where it belongs.
- Language mechanics carry over unchanged: area labels render through the existing
  `data-l` twin pair from `nav`/`nav_th` in the data (no chrome-dictionary copies), topic
  page titles ride the v0.15.3 `data-t-*` pattern with the area's Thai title. At narrow
  widths the bar collapses to one scrollable row as before.
- Everything on a topic page switches language (owner fix-up 2026-12-24: "this text does
  not change when language is changed"): the partial-view sentence and the section
  headings now swap through the locale table (a new `page` group), blurbs ship a
  `blurb_th` twin in the data, and guide titles/summaries on the page pair like the map
  does. The pairs are built by a `twins(record, field)` helper that reads `ALT_LOCALES`
  by field name — a future language following the add-a-language recipe appears on the
  topic pages with zero call-site edits; the Thai title separator reads the table
  generically too, retiring the third bridge before it ever shipped.
- Sitemap, llms.txt and the build's prune list carry the new pages; `_redirects` pins both
  slash forms. No legal finding changed.

## v0.15.3 — titles speak every language the page does (2026-12-24)

- Owner ruling 2026-12-24 ("support these 2 and all future language seo aeo friendly"):
  page titles join the dynamic-language mechanism. Every `<title>` now carries one
  `data-t-<lang>` full title per available language and renders, server-side, the English
  title concatenated with each alternate's brand-free part — so a raw-HTML crawler gets
  title-level relevance in every script while the visible default render stays
  English-first. The shared language control selects `data-t-<lang>` into
  `document.title` on both the landing and the statics; a fresh visit to a page remembers
  nothing beyond the existing `trb-lang` key.
- Language-generic by construction, like the content pairs: a future language adds one
  `ALT_LOCALES` entry, its `L10N.<lang>.title` strings (or a `title_<lang>` data field
  for guides) — no renderer or script change. Rule pages keep their English statement
  titles by editorial choice: a truncated statement doubled with its Thai mirror reads as
  SERP clutter; the Thai text is indexed from the body pairs.
- Machine surface unchanged where it matters: canonicals, JSON-LD, sitemap, markdown
  twins and llms.txt bytes are untouched; the three page digest pins retarget.

## v0.15.2 — one look and feel, everywhere (2026-12-24)

- Owner consistency ruling 2026-12-24: the static pages, the landing and the Thai surfaces must
  read as one design. Containers stop hardcoding pixel shells: `.shell`/`.page`/`.wrap` become
  fluid (padding-driven, `--shell-max` 1600px engages only on ultrawide monitors), prose rides
  `--measure` at 94% of its column with no pixel cap — body text on `/independence`,
  `/sources/`, `/guides/` and the rule pages now takes its page.
- One type scale: ~40 scattered font-size literals fold into named `--fs-*`/`--lh-*` tokens in
  the TOKENS block; the landing grows to the statics' 16.5px/1.7 (lede, topic areas, TH tail),
  near-duplicate steps (12.5/13/13.5, 14/14.5, 15/15.5) collapse onto the scale.
- The landing ledger column tightens 420px → 360px (owner: the box was wider than its content).
- The verified-date stamp on rule pages drops its default-black numerals for `currentColor`: in
  dark theme the Thai numerals were invisible; the stamp now reads in both themes. Its pixel size
  moves from the SVG attributes into CSS (`--stamp`).
- Least-code pass (owner rulings 2026-12-24): one inline `style=` leaves app.js, the redundant
  mobile padding override goes, and no speculative utility mirror was kept.
- The language control ships on every surface: one shared ไทย/English button in the top bar
  (it was landing-only), chrome labels swap through the single L10N table, the choice persists
  in `trb-lang` across pages, and no language tree ships — one URL, one page tree, English first.
- Page content switches language too (owner: "make language change dynamic too… support future
  languages too"): every field that carries a Thai twin renders as a `lang`-tagged `data-l`
  pair driven by `<html lang>` — guide titles, headings, bodies, contents lists and the status
  vocabulary, rule statements on the rule pages and the corpus index, route and topic names,
  and the landing's rule drawer. Two lines of CSS and zero new JS; untranslated stretches stay
  English, and the Thai view carries a machine-translation honesty line. The mechanism is
  language-generic: a future language is one data field per record, one CSS selector pair and
  one L10N entry — no renderer change (planned for Bangla). For crawlers and answer engines the
  shipped page is unchanged where it counts: English is the visible default render, JSON-LD,
  canonical URLs, the sitemap, the markdown twins and llms.txt carry the same authoritative
  bytes, and the Thai alternates are `lang`-declared beside their English.
- D-41 amended (same batch): the guide Thai overlay was an always-visible mirror under the
  English; it is now an exclusive toggle view — one language on screen at a time.
- D-40 version ritual: `meta.version`, `package.json` and the lockfile move together; the three
  page digest pins retarget. No legal finding changed.
- D-45 (single source of truth, owner ruling 2026-12-24): current-state docs stop restating
  volatile facts. `docs/ARCHITECTURE.md` gains an artifact ledger (every shipped file mapped to
  its generator and source of record); README's facts table references the ledger, dataset and
  suite instead of copying counts, sizes and cap values; the locked design spec points at `NAV`
  and §2's language mechanism instead of re-enumerating them. Two new suite goldens enforce it:
  a restated nav list or a stale byte size, test count, cap value or retired surface in README
  or ARCHITECTURE now fails the build. No shipped page changed.

## v0.15.1 — the round stamp catches up (2026-12-24)

- `meta.research_date` refreshes 2026-11-28 → 2026-12-23: the PR batch was re-read 2026-12-19 and
  the quota sources 2026-12-23, so the footer round stamp no longer understates the research
  (next-release queue item ②, owner ruling 2026-12-24). Data-only change; no rule text, no legal
  finding moved.
- The footer colophon rewords "researched <date>" → "research round <date>" (TH วิจัยเมื่อ →
  รอบวิจัย), so the hand-set round stamp and the build-derived "Last verified" date on the landing
  ledger read as two different kinds of claim, not a contradiction (queue item ③).
- D-40 version ritual: `meta.version`, `package.json` and the lockfile move together; the three
  page digest pins retarget (index, r/r_dtv stub, PR guide).
- Design-review batch (owner pick 2026-12-24, folded into this unreleased version): a skip link
  fronts the shared top bar on every page so a keyboard reaches the content in one tab (EN
  "Skip to content", TH "ข้ามไปที่เนื้อหา", `#main` targets on home and page shell); the mobile
  top bar collapses into one horizontally scrollable nav row at ≤640px; the cookie notice compacts
  into a low band at ≤560px instead of stacking over the first screen; the stepper buttons drop
  their ←/→ arrows (EN Back / Next, TH ย้อนกลับ / ขั้นถัดไป). All three pins retarget again.

## v0.15.0 — the site rides a standard CSS engine (2026-12-24)

- D-44 lands: every generated style block — static pages and the home/engine shell alike — is now
  compiled through Tailwind v4's layer pipeline (`tailwindcss` + `@tailwindcss/cli` 4.3.5).
  Preflight stays off, so the shipped look is unchanged: before/after captures of the home page are
  pixel-identical at 1440 light, 1440 dark and 390 mobile.
- The authored constants in `publish.js` (and the template's style block) remain the source of
  truth; the build compiles them and inlines the minified result. If the compile step ever fails,
  pages fall back to the raw assembly — no page can ship without its CSS, and the build depends on
  neither the network nor a healthy native binary.
- Home/engine joined the pipeline in phase 1b (`publish.homeCss` + `app/tw/home-input.css`, a
  lockstep mirror of `input.css`); goldens that byte-pinned home now pin rule identity instead
  (same selector, same declaration set), and all digest pins retarget.
- Design tooling moved to `playwright-core` driving the installed Edge: a shared `pw.mjs` rig backs
  shoot, audit, focus-smoke, audit-network and the preview bakes. The two generic brand bakes keep
  hand-rolled CDP as a deliberate byte contract — Playwright's launch defaults re-encode shipped
  rasters, and those files exist to reproduce committed bytes exactly.
- `robots.txt` now also welcomes Yandex/YandexBot. `sharp` and `opentype.js` leave devDependencies
  until a brand/glyph task needs them. `notes/design` lost superseded drafts and stale benchmark
  churn.
- The CI evidence guard moves to `sources-v0.15.0.tar.gz` — the same 42 archived files,
  sha `eda6e4fb…` unchanged. No legal finding changed. 331 tests, 0 failures; double build
  byte-stable.

## v0.14.10 — one mark everywhere (2026-12-23)

- The top-bar seal becomes the disc: indigo field, white knockout double rings, the outlined ท —
  the same mark the favicon carries since v0.14.9. Owner ruling from a rendered chrome preview
  (real tokens, 26px and 2x, light and dark): the disc reads stronger beside the wordmark than
  the outline seal, and one mark now lives in the tab, the bar, the footer and `brand/`.
- The glyph is vector paths, so the mark no longer drifts across operating systems' Thai fonts
  (the old inline seal rendered a different ท on Windows, macOS and Android).
- `brand/` recreated around the disc: `logo.svg`, `logo.png` (512, transparent), `logo.jpg`
  (512, white ground) and `logo.gif` (512) re-rasterized.
- Build hygiene: Pagefind is spawned via `cmd.exe` instead of `shell: true` — the Node DEP0190
  deprecation warnings leave CI logs; output bytes are unchanged (verified by double build).
- No legal finding changed.

## v0.14.9 — the favicon becomes the seal (2026-12-23)

- The site's tab icon moves from the pre-seal square ท tile to the seal itself: an indigo disc
  with white knockout double rings and the outlined Thai letter that opens the rulebook's name
  (candidate B, picked from rendered 16/32/64px previews on light and dark tabs — tech-debt
  item 1, closed).
- The glyph is baked to vector paths (Leelawadee UI Bold, outlined with opentype.js) into a
  64px PNG shipped as a data URI beside a real `/favicon.ico`, because Chromium's favicon
  pipeline rasterizes neither `<text>` nor `@font-face` inside SVG-as-image. Zero extra
  requests; re-bake only via `notes/design/bake-favicon.mjs`.
- No legal finding changed.

## v0.14.8 — two names, one search box, a wider page (2026-12-23)

- **D-43 naming lands**: two registers, as ruled. The site refers to itself as **the rulebook**
  (hero about copy, landing band); the collection is the **rule corpus** everywhere it is named
  publicly — the nav label (`Rule corpus` / `คลังข้อมูลกฎ`), the footer stamp
  (`Rule corpus 0.14.8`), attribution, JSON-LD, the markdown twins and llms.txt. Bare "corpus"
  stays maintainer voice in notes and comments.
- **/search/ retires into /rules/** (debt 2g): one box does both jobs. Typing filters the rule
  rows instantly; a query that matches no row boots the inlined Pagefind core and searches the
  whole site (guides, routes, register, glossary, rule bodies) — lazily, so the page costs zero
  extra requests until it is actually needed. `/search/` 301s to `/rules/`; the nav drops to
  six items (both locales), the sitemap drops the entry, `app/search/` is deleted.
- **The page reads wider** (debt 2b/2e): body type 15 → 16px, the prose measure 560px → 68ch,
  h1 24 → 28px, and register-style lists (rules index, sources, glossary, topic map) get a
  920px cap. `/sources/` entries coalesce their 4–6 stacked meta paragraphs into one inline run.
- **Landing reorders** (debt 2f): hero → *About the rulebook* trust band → four answers → the
  tool → browse-by-area tail. The coverage counts (routes, questions) moved into the hero
  ledger; the area strip links guides where they exist, the rule corpus where they don't, and
  names the planned-but-uncovered verticals plainly. One name for the entry point: **My case**
  (nav, hero lede, tab — both locales).
- **Claims split as ruled** (item 4): the independence page keeps the privacy pledge
  (no third-party requests unless analytics is accepted) and attaches non-commercial only to
  corrections intake ("Submitting a correction is free and non-commercial"); the blanket
  no-ads/no-sponsored and no-affiliate-income pledges leave the page, its markdown twin, and
  "non-commercial" drops from both-language disclaimers. The editorial-firewall paragraphs —
  no funder or subject has review rights, no commercial relationship changes an entry — stay.
- The CI evidence guard moves to `sources-v0.14.8.tar.gz` — the same 42 archived files,
  sha `eda6e4fb…` (re-tagged, not re-made).
- No legal finding, number or citation changed.

## v0.14.7 — the /q/ question pages retire (2026-12-23)

- **Owner ruling 2026-12-23**: the static question pages are dropped — guides suffice, and the
  question content will be regenerated/reorganized in the later guides restructure. Absorption
  was checked first: three questions (`pr-year-end-myth`, `work-permit-scope`, `pr-work-permit`)
  were already fully covered by guide citations; the two partials would have needed new prose,
  which is exactly what the restructure will do. Nothing is lost — the data stays in the corpus
  (`db.queries`), and every answer is re-derivable from its cited rules.
- **The whole surface goes**: 12 pages + the index + their markdown twins stop shipping; the
  sitemap, llms.txt, public manifest and the top bar's Questions item are gone (nav 8 → 7:
  Rules · Your case · Routes · Guides · Search · Sources · Independence, both locales).
- **Every old URL keeps answering**: `_redirects` 301s absorbed questions to their guide,
  route-shaped ones to the route page, the rest to the primary cited rule page, and `/q/`
  itself to the rules index.
- **Tests retargeted accordingly**: seven page-reading question goldens out, one
  "the /q/ surface is fully retired" gate in (no files, no sitemap entries, 301 map verified),
  nav goldens pinned to the seven-item bar, digest pins turned over.
- The CI evidence guard moves to `sources-v0.14.7.tar.gz` — the same 42 archived files,
  sha `eda6e4fb…` (no evidence bytes changed; the archive is re-tagged, not re-made).
- No legal finding, number or citation changed. Suite 330/0.

## v0.14.6 — the work guide gains its Thai overlay (2026-12-23)

- **`content/guides/th/working-in-thailand.md` ships** — the D-41 merged overlay for the work
  guide: all seven sections mirrored under the English they translate, same section ids and
  order, per-section citations kept a subset of the English, and Thai headings rendered as
  `gsub` blocks with the mirror body in `gthai`. The guide page is now bilingual like the two
  settle-area guides; no new URL exists — the overlay adds fields, not a page tree.
- **Terminology follows the corpus's own Thai**: ใบอนุญาตทำงาน, นายทะเบียน, บต.25, and the
  visa-class term Non-Immigrant are kept in the form `w_form.statement_th` already uses. The
  build's Latin-word warning queue moves 11 → 12 for exactly that term — the same intentional
  source-form carry-over previously recorded for OCI and Nominee, and stays the visible marker
  for the scheduled Thai review pass.
- **First-pass provenance, said plainly**: like the v0.14.1 rule Thai, this overlay is
  model-authored pending human review (D-38 doctrine: the English statement remains
  authoritative everywhere). The scheduled 2026-12-25 review reads it section-by-section
  against the ten w_* rules.
- **Pins retargeted** (index, r_dtv, PR guide — the footer version moves every page), the CI
  evidence guard moves to `sources-v0.14.6.tar.gz` — the same 42 archived files, sha `eda6e4fb…`
  (no evidence bytes changed; the archive is re-tagged, not re-made).
- No legal finding, number or citation changed. Suite 336/0; tree digest `38b059af…`.

## v0.14.5 — the work area gets its guide (2026-12-23)

- **`/guides/working-in-thailand/` ships** — the work-area guide, citing **all ten published
  work rules** (the coverage floor for a 10-rule area is seven): the s.5 activity definition
  and its unpaid/foreign-paid width, the marriage-extension boundary, who may apply and who
  may not, the ED s.59 / บต.25 employer-filed route, the 39-item prohibited list (programming
  is not on it), permit scope, and both penalty columns plus the independent false-paper
  offence. Seven sections, one of them a pre-filing checklist; every substantive sentence
  carries its `[[rule]]` token and the rule's own verified date.
- **`areas.yaml`**: work flips `state: "rules"` → `state: "guides"` and the guide joins `order:`.
  The guide ships English-only; the Thai overlay (D-41 merged fields) is queued as a follow-up,
  and the bilingual golden now binds to guides that declare an overlay, with the citation-anchor
  uniqueness checks kept universal.
- **Pins retargeted** (index, r_dtv, PR guide), `_redirects` carries the new page's two slash
  forms, and the CI evidence guard moves to `sources-v0.14.5.tar.gz` — the same 42 archived
  files as v0.14.4 (no evidence bytes changed this release; the archive was re-tagged, not
  re-made, sha `eda6e4fb…`).
- No legal finding changed: every claim in the guide is a restatement of an already-published
  rule. Suite 336/0; tree digest `cbd9b8b1…`.

## v0.14.4 — the verbatim batch, and the pr_quota evidence correction (2026-12-23)

The verbatim ratchet reaches zero, and getting there caught a real integrity failure:

- **Twelve verbatim quotes attached** — the last published assertions without retained text
  (9 rules + 3 nationality extras). Eleven come from machine-extracted layers of files already
  in the evidence set (PyMuPDF text layers, or tesseract OCR where the bytes are scans); each
  rule's note records which method, which page, and every normalisation applied. Where the
  source document's own typography is odd — the Nationality Act guide layer spells ผู้/ให้/ถ้า as
  ผู่/ให่/ถ่า, the Emergency Decree layer fuses a footnote marker into its section numeral — the
  quote reproduces the stored form and the note says so; two OCR-restored quotes (the treaty's
  Art. 15(1), the prohibited-work decree s.4) are explicitly labelled not-byte-identical.
  `VERBATIM_CAP` 12 → 0.
- **s_pr_quota2569 evidence corrected** — full text-layer extraction of the retained gazette PDF
  showed it is an unrelated bankruptcy order (คำบังคับ คดี ล. ๒๓/๒๕๕๑, ๒๕๕๑, not ๒๕๖๙). The
  2026-11-28 pass had digested and pinned the wrong document, and the "masthead read off the
  rendered scan" integrity story described bytes that were never in the evidence set. Those
  claims are withdrawn in the record and in `docs/corrections.md`. The official gazette PDF
  copies on immigration.go.th are dead (uploads no longer served) and Wayback was offline at
  check time, so the retained bytes are now the **Immigration Division Chiang Rai official
  announcement page**, which restates the quota announcement in full; `sha256_text` anchors the
  visible text per house rule. `gazette_verified` → false; the ratchakitcha copy is the upgrade
  target.
- **Title year resolved** — the announcement is ประจำปี พ.ศ. ๒๕๖๘, issued ๒๖ กุมภาพันธ์ ๒๕๖๙; the
  "year genuinely unresolved" stance is retired. The pr_quota rule, both PR guides (EN and TH)
  and the route statement were corrected from "B.E. 2569 announcement" accordingly; the
  false "re-verified by independent OCR of the gazette page image" claim was removed from the
  rule note.
- **Evidence archive** — `sources-v0.14.4.tar.gz` published as a release asset and CI's byte
  guard retargeted to it (the guard had been pinned to v0.11.2 and was skipping byte checks).
  The first CI run of that guard immediately earned its keep: it caught that the manifest —
  and therefore the archive — covered only `local_copy` files, so the three `also_retained`
  gazette siblings of `s_moi_exempt26` were declared in the corpus but missing from the restore
  path. The manifest generator now emits sibling entries (39 → 42 archived files) and the
  archive was re-published; the fix is a toolchain correction inside v0.14.4, no shipped
  page content changed (all three digest pins still hold).

## v0.14.3 — guides speak Thai (2026-12-22)

The parked Guides-Thai decision (D-41, owner-approved Option A) and the silent
`sources.title_th` debt, shipped together:

- **Thai overlays for both settle-permanently guides** — `content/guides/th/` carries
  per-guide files whose strings merge onto the English host guide at load:
  `title_th`/`summary_th` plus per-section `heading_th`/`body_th`, matched by section id
  and order. No `/th/` URL tree ships; the Thai renders bilingually inside the same page,
  the shape `statement_th` took for rules in v0.14.1. Overlay citation tokens are gated to
  a subset of the English section's tokens, so the Thai mirrors the English references and
  never introduces an uncited claim. Checklist bodies render Thai prose while the
  interactive English checklist stays single-instance.
- **scriptScan token strip** — the Latin-word check now removes `[[rule_id]]` tokens before
  scanning `*_th` values, so overlay bodies report their real Latin strays, not their own
  citations.
- **18 missing `sources.title_th` filled** — data-only; the register renders them where a
  Thai locale asks.
- **Review queue** — one expected new warning: `OCI` in the naturalisation guide's
  renouncing section (same precedent as `n_bd_loss.statement_th`); pre-existing warnings
  unchanged. Both overlay files are a session-model first pass under the D-38 amendment;
  the scheduled review cron now covers them alongside the 33 rule statements.

Suite 336/0 (the data-gated guide-Thai page golden activates); the three release-byte pins
retargeted. No legal finding changed.

## v0.14.2 — hygiene: the parked list closes (2026-12-22)

Four items parked at the v0.14.0 final review, shipped as one low-risk cleanup:

- **package.json version ritual restored** — 0.11.1 → 0.14.2, lockfile synced in the same
  commit. From here the root version moves with every `meta.version` bump (recorded in
  `notes/decisions.md`).
- **`wasm.unknown.pagefind` dropped** — pagefind ships it next to `wasm.en.pagefind`, but
  `pagefind-entry.json` advertises only `en` (wasm: "en"), no unknown-language index or
  fragment exists, and the `_pagefind` tree carries zero references to the blob. The build
  now deletes it alongside the UI bundles, so the manifest names only loadable bytes. The
  search page's inline-core PIN did not move; the tree digest moved with the version bump
  alone (`ca30aded…` → `029695e7…`).
- **dataset-MANIFEST one-build lag fixed** — `publish.generate` copied `dataset/MANIFEST.json`
  from disk before the build wrote the fresh evidence manifest, so the shipped dataset always
  claimed the previous build's file. The build now writes the same in-memory bytes to both
  `sources/MANIFEST.json` and `dataset/MANIFEST.json`; the no-archive guard (never replace a
  verified manifest with nulls) is unchanged.
- **`/search/` sitemap lastmod reviewed and kept** — dropping the entry would fail the
  "sitemap covers every staged html page" golden, and the page is deliberately indexable;
  lastmod = corpus research date is the documented convention, never the build clock.

Suite 334/0; the three release-byte pins retargeted to the 0.14.2 footers.

## v0.14.1 — Thai rule statements ship (machine-assisted, under human review) (2026-12-22)

Every rule in the corpus now carries a Thai statement. The 33 added `statement_th`
fields complete the 68-rule set; the existing 35 (from earlier verified passes) are
untouched. The owner ruled ship-first with ongoing human review (D-38, amended
2026-12-22): this release's first-pass Thai was authored by the session model because
the two configured providers are quota- and availability-bound (Gemini free tier
measured at 20 requests/day; the NVIDIA endpoint degraded this week), and a scheduled
review pass upgrades the copy through the NVIDIA-draft → Gemini-humanize chain and
corrects anything review flags. The build gate's "Thai text still holds Latin words"
warnings are deliberately kept as the named review queue — the budget moves 15 → 18
(`n_bd_loss`: OCI; `ltr_criteria`: the LTR track name; `smart_thresholds`: NIA/Smart
tiers — each an intentional legal term kept in its source form). The English statement
remains the authoritative text everywhere; `meta.translation_policy` records the
policy as amended. No legal finding, number or citation changed. Suite: 334 goldens,
0 failed.

## v0.14.0 — the content-era groundwork: search, pipeline, locale-ready chrome (2026-12-22)

The site learns to search. **`/search/`** is a new page: Pagefind 1.6.0 — a
lockfile-pinned **dev-dependency** that runs at build time, never in the visitor's
runtime deps — indexes the generated HTML and its platform-independent core JS/CSS is
inlined into the page, digest-pinned, so the page still loads only our own files. The
CSP gained exactly three grants (`worker-src 'self'`, `connect-src 'self'`, and
`'wasm-unsafe-eval'`); `default-src 'none'` stands and third-party requests stay at
zero. The index ships English-only by ruling — Thai search arrives with Thai content,
not before — and the search page itself is not indexed. The guides moved onto the
**content pipeline**: markdown sources under `content/`, validated through the same
provenance gates as everything else (an unknown source id fails the build; `draft:` and
machine-translation-marked copy refuses to ship); the pilot migration renders
byte-compatible. The chrome — top bar, nav, footer, titles — now renders through one
**L10N locale table**, so a future language tree speaks through existing plumbing; this
release ships **no** new language trees: the Thai and Bangla statements stay out until
they pass the MT-draft-plus-human-review gate (D-38), so no legal copy is
machine-translated and shipped. `pagefind`, `markdown-it` and `js-yaml` entered as
dev-deps only; nothing new reaches the browser except the inlined Pagefind core on
`/search/`. Suite: 334 goldens, 0 failed (332 passed + 2 skipped without the evidence
archive). No legal finding changed.

## v0.13.5 — the debt release (2026-12-22)

Small and deliberate: the Next/Back stepper buttons no longer drop keyboard focus
when they switch stages; both drawer close buttons announce themselves in the
reader's own language; printing a checklist leaves no print-mode residue if a
browser skips its afterprint event; every body-text column on every page now
shares one measure token (`--measure`, 560px) instead of per-font `74ch`
estimates, so prose width finally matches across the site (hero ledes keep
their intentional display measures); and the build now deletes orphaned
generated pages instead of letting stale ones linger forever. Three parked
minors landed with them: the narrow-screen stage header wraps, and the
conditional-question helper got its boundary-fixture goldens. No corpus claim
changed; engine.js untouched.

## v0.13.4 — the checker got a guide rail (2026-12-22)

The home form now walks. Every question declares a `section` in the dataset and the
four declared stages (`core` · `work` · `money` · `dates`) open **one at a time** —
a stepper, not a wizard: verdicts stay live, there is no submit step, and the active
stage is remembered for the session (`trb-stage`). Eight questions declare a small
`when` condition and stay hidden until their anchor answer exists — **hiding is
presentation, not erasure**: answers persist and the engine never learns about it.
Every verdict card now opens with a plain **lead** composed from that route's own
gate labels, EN and TH — no per-combination authored prose, so no new corpus claim.
Each route gained a **printable gate checklist**: `Checklist` opens a drawer with one
row per gate — Done / Not yet / Needs attention, derived from the live verdict and
**stored nowhere** — and printing shows only that sheet (`body[data-print]`, new in
this release; the guides still use plain `@media print`). The language toggle is
labeled in native script (`ไทย`/`English`) and persists (`trb-lang`), and every
page's footer can return the site to the system appearance (`Use system theme`,
clearing `trb-theme`) (D-31). The parked-minors sweep from v0.13.1–v0.13.3 landed:
the register's double separators and the raw-JSON `s_imm_pr` integrity note are
prose now, the routes hub agrees its plurals and lists every guide that covers a
route, Thai preposition links carry their space, the dead `.src` styles are gone,
print chrome hides the theme reset and the consent notice, and the confirmed I18N
duplicate-key bug — `copyCite`/`copied` defined twice inside the EN block, so the
citation-copy button labels rendered in Thai even in the English view — is fixed by
moving the values into `th`.
Five defective goldens were **retargeted** to assert what they always claimed to,
and eight new goldens (seven sweep checks plus one from the footer-golden split)
pin the release. Suite: 313 goldens, 0 failed (311 passed + 2 skipped without the
evidence archive). `engine.js` unchanged; the `when` helper lives in `app.js` behind
a golden pinning it as a declared subset of the engine kinds. No legal finding
changed.

## v0.13.3 — the shell was made uniform (2026-12-21)

Home and the generated pages no longer each carried their own copy of the chrome.
One **`CHROME_CSS`** constant defines containers, the top bar and the band; one
**`topbarHtml()`** renderer emits the nav; one **`footerHtml()`** closes every page —
byte-identical default output, so the home and every rule, route, guide and Thai
surface wear the same shell (D-30). The third footer wording variant was deleted
from `pageShell`; the home renders its footer through the same function via a
template placeholder, and the home's tool bar was renamed `.toolbar` to match what
it is. Containers widened to the **1120px** shell (from 760/820px) with running
text capped at **74ch**; the engine band's column is capped at **920px** so the
form stays usable without stretching. The corpus-version line (`Corpus x.y.z ·
researched …`) now sits in every footer. Two owner rulings folded in after the
plan: the home's tail stats box was removed — **one hero ledger stands** instead
of two bands disagreeing on the same counts — and the About section's eight-route
list became a **single coverage pointer line** to `/rules/` and `/r/` in both
languages, with the intro sentence that announced the deleted list amended to match
("Each route in the corpus…", Thai twin likewise) and pinned by a golden. The
structural surfaces — register rows, glossary grid, hub cards — finally fill the
shell they were given; intended visual deltas moved with the release: line-height
1.55→1.6 and unified top-bar padding. Suite: 286 goldens, 0 failed (284 passed +
2 skipped without the evidence archive). No legal finding changed.

## v0.13.2 — the disclaimer gets a footer band (2026-12-21)

The full-block disclaimer no longer sits as a raw paragraph at the foot of every
page. Each page now ends in a **divided band**: a border-top separates it from the
page content; the always-visible line is a distilled lead — sliced verbatim out of
the canonical block, so the short copy can never drift from the long one (D-29);
the coverage declaration (`Coverage: … This corpus is bounded — not evaluated: …`)
moved into the same band, one per page instead of duplicated in bodies; and the
full paragraph hides behind a native `<details>` ("Full disclaimer"), which needs
no script and works under the unchanged CSP. The home's EN and TH static blocks
carry the band too; the Thai lead is likewise a verbatim slice of the Thai block.
The text layer keeps its own forms — the `.md` twins carry the full block inline,
`llms.txt` keeps its pointer line — with no band markup anywhere in them.
Known trade-off: closed `<details>` content does not print; a printed page shows
the lead and coverage lines. Suite: 277 goldens, 0 failed (275 passed + 2 skipped
without the evidence archive). No legal finding changed.

## v0.13.1 — nav addresses (2026-12-21)

Every nav item got its own address. `/sources/` is the provenance register,
server-rendered (the home tab's 40-entry JS list left a crawler with an empty div
for the site's core trust artifact), with a `/sources.md` twin carrying full
digests; `/glossary/` renders the terms **with their Thai forms** — the home tab
dropped `term_th`, a defect this release fixes; `/r/` is the routes hub the Routes
item always implied. The register ships at `register/index.html` behind a `/sources/`
rewrite because the deploy wall refuses `sources/` paths in the staged tree (D-28).
Home tabs shrank to pointers. Suite: 273 goldens, 0 failed; the bytedrawer golden
retargeted to its real invariant (no byte-file hrefs).

## v0.13.0 — the corpus grows a narrative layer: /guides/ (2026-12-21)

A second corpus file, gated like the first. `app/data/guides.json` carries ten menu areas in three
honest states (guides / rules / not covered yet — the menu derives from the corpus and the D-17 roadmap,
not from competitor sitemaps; uncovered areas are labelled **Not covered yet** and link nowhere), and every
guide sentence answers to a `[[rule]]` token. The build refuses to ship an unresolved token, a section
without a citation, a malformed residual bracket, a raw external URL (authority flows only through rule
citations), or a guide filed under an area not labelled `guides`; an area labelled `guides` must cite at
least two thirds of its rules — the floor computes from the data — and a rule verified after the guide that
cites it raises a named warning. **Settle permanently** ships first: the flagship pair — Thai permanent
residence, then naturalisation — citing 24 rules between them. Rule and route pages learn a “Cited in”
line from a build-time reverse index, so guide ↔ corpus cross-references cannot drift.

Interactivity was spiked before it shipped (spec §5): **`@alpinejs/csp` 3.17.6 is vendored at
`app/vendor/alpine-csp.js` — 72,652 bytes, SHA-256-pinned in the suite — served under the real shipped
CSP headers and running with zero `securitypolicyviolation` events, no `unsafe-eval`.** The spike also
corrected its own premise: the /csp build ships a real expression parser, so ordinary string expressions
in `x-data` work without eval; what it prohibits (throwing, never silently breaking) is `x-html`, property
assignment onto DOM objects, and expression-side access to `document`/`window`. And because the cdn build
self-starts, `Alpine.data` registrations go in an `alpine:init` listener placed before the inlined vendor
script. Three islands ship on it: a sticky scroll-spy TOC; per-section checklist persistence
(`localStorage` key `trb-<guide>-<section>`, the same namespacing as `trb-theme`); collapsible
section-end citation notes below 900px. All of them degrade to server-rendered-complete — with JS off the
TOC is a static list, checklists are readable lists and notes stand expanded; every guide is fully usable
and print-clean. Alpine is inlined into `/guides/` pages only; home, rule and route pages change only by
the Guides nav item (the nav is seven items now) and the cited-in line. The CSP is unchanged. No legal
finding changed; suite at 262 goldens, warning baseline unchanged (15).

## v0.12.7 — the example profile leads with Switzerland (2026-12-21)

Owner request: the interactive tool's illustrative default case showed a Bangladeshi national;
it should show a European or politically neutral country instead. A **Switzerland** nationality
group joins band 1 of the salary-floor table (Europe excl. Russia per the retained band list;
not consular-listed, no reported in-country extra), the UI preset now loads it, and the company
route's salary-gate wording was generalised to the band range rather than naming one nationality.
Every Bangladesh rule, source, question and document in the corpus stands untouched — the
Sep-2026 exemption cut, the consular document list, the renunciation paperwork are findings the
corpus keeps; only the demo default moved. No legal finding changed; suite at 236 goldens,
warning baseline unchanged.

## v0.12.6 — consent-gated analytics: the zero-request promise becomes prior opt-in (2026-12-21)

Owner ruling: the absolutist "no third-party requests on shipped pages" stance was too far — a
modern site can measure traffic and stay honest. It is replaced by **GDPR-style prior opt-in, at
the strictest reading, with the Thai PDPA (B.E. 2562 §19) as the named local equivalent.** Nothing
loads from another origin until a visitor clicks **Accept**; **Keep it local** — or never deciding —
leaves every page byte-for-byte as it was before analytics existed, so the checkable property
survives: open devtools, reject, and the network tab stays empty of `cloudflareinsights.com`. The
Cloudflare Web Analytics beacon is cookieless and trims the IP; no ad network, no cross-site
identifier, no fingerprinting. The CSP in `_headers` is narrowed *on purpose, in the open* — exactly
as its own comment said a future feature would be — to permit the one beacon origin, used only by
the consent gate; `connect-src` is scoped to that single origin so form answers still cannot be
exfiltrated anywhere. A bilingual notice sits at the foot of every surface, the choice lives only in
`localStorage`, and a footer **Analytics** control (and an `#analytics` section on the independence
page) makes withdrawal as easy as granting. The token is wired from `app/analytics.json`; with the
file absent the whole block is omitted, so the site ships with zero requests and CI stays green.
Four goldens now pin it: the consent-first wording, the absence of any off-origin `<script src>` in
shipped markup, the CSP scope, and the token plumbing (236 total).

## v0.12.5 — the funding page becomes /independence.html (2026-12-21)

Owner ruling with an adversarial-review amendment. The funding page retired its cost story: the
$15/yr figure and "covered personally by the maintainer" are unverifiable prose now (the deploy
moved to Workers) and a soft anonymity leak, and they left the corpus config with them. What the
page actually protects is independence, so it is now `/independence.html` — the full editorial
firewall, the corrections-intake sentence, and (over the owner's blunt cut, on the record) the
two pledges that survive scrutiny because they are checkable rather than monetary: no ads, no
tracking, no third-party requests on shipped pages, and no affiliate income ever without
same-day disclosure here. The firewall also gained a distilled one-line form in **every page's
footer**, beside the existing disclaimer — a site-wide claim, not a page buried one; the full
text stays on the linked page so no footer doubles in length. `funding.html` and `funding.md`
answer 301. The nav's sixth item reads **Independence**, the llms.txt section follows, and three
goldens now pin it: the page's contents and the absence of the cost story, the redirect's
existence, and `/independence.html` appearing in every manifest html (233 total).

## v0.12.4 — the brand is thairulebook (2026-12-21)

Owner correction: the locked v5 template puts the lowercase wordmark **thairulebook** in the top
bar, but the surfaces rendered "Thailand status, work and tax" there. The drift dates to the
identity-config move — when name and base became `meta` fields, the descriptive phrase was put
into `site_name`, and the design record repeated it. Since every surface reads identity from that
one field, the fix is one value: `meta.site_name` is now `thairulebook`, which flows to the top
bar on all pages, `<title>` brand slots, footer and disclaimer prose, the Dataset `name` and
typed `creator`, the CC-BY attribution string, and the public tree's author name. The descriptive
phrase stays where it belongs — hero copy, meta descriptions, the "what is this" sentences. Two
guards against a repeat: the design doc's identity section now states the ruling with its date,
and a new golden pins `site_name === 'thairulebook'` plus the literal `<span class="mark">
thairulebook</span>` in the shipped home page (232 total).

## v0.12.3 — typed creator on the Dataset node (2026-12-21)

Google Search Console validated the v0.12.2 work — it now detects the Dataset on the home page
and every route page — and reported one non-critical defect on it: `Invalid object type for
field "creator"`. Schema.org wants `Dataset.creator` to be an `Organization` or `Person`, and the
node carried a bare string, the site name. The original design refused an Organization node
because a non-registered entity with credential fields would be a fabrication; that refusal
overreached. The node now carries a minimal Organization — `name` (the site name the footer
already prints) and `url` (the canonical base) — and nothing else: no address, no registration,
no profiles. The home golden pins all three properties of the typed node.

## v0.12.2 — self-contained JSON-LD surfaces (2026-12-20)

Found during the AEO spot-check after the v0.12.1 deploy: the home page shipped no structured
data at all, and the question pages pointed their `about` reference at a `#dataset` node that
only existed on the route pages — an engine reading `/` or a `/q/` page alone had to chase a
second document to learn what the data described. The `Dataset` node was extracted from the
route-page generator into `publish.datasetNode()` and is now embedded where it is referenced:
the home page's `<head>` carries it, and every `/q/` graph leads with it, so each surface names
the corpus it speaks for in place. Two goldens added (231 total). No corpus rule, legal finding,
or re-verification baseline changed — `meta.generated` stays at 2026-12-19 on purpose.

## v0.12.1 — question-shaped pages (2026-12-20)

The v0.12.1 run, executed item-by-item from
`notes/plans/2026-12-19-v0.12.1-question-pages.md` against the owner-approved spec of
2026-12-19: a `/q/` surface for the questions people actually search. Twelve static pages, each
answering one searched question with an answer composed solely from the cited corpus rules —
zero new claims, the earliest cited verification date on the page. Every page has a markdown
twin (`/q/<id>.md`), and a `/q/` index lists the full set grouped by route. A `Question` /
`acceptedAnswer` JSON-LD graph ships for answer engines; there is no FAQ rich-result expectation
— Google restricts that rendering to government and health sites.

- The framing line — the one editorial sentence per page — is gated at build: a framing containing
  digits, currency, month names, or verdict words fails `node app/build.js`. Numbers belong to
  rules, not to navigation voice.
- Discovery wiring inherits: the sitemap carries every `/q/` entry with its verified date,
  robots.txt's allow-all covers them, llms.txt lists the questions, and the existing IndexNow ping
  covers the new URLs.
- The top bar gained a sixth item, **Questions** (Rules · Your case · Routes · Questions ·
  Sources · Funding) — an amendment to the locked design, recorded in the shipping commit, applied
  to both the static renderer's nav and the home page template with its i18n halves.
- The spec's "overstay consequences" candidate was **dropped**: the corpus holds no overstay rule,
  and a question that cannot be answered from cited rules does not ship approximated. The twelfth
  slot went to the permanent-residence / work-permit interaction instead.
- Test suite 218 → 229 goldens (+11), full gate pass green, triple build byte-identical.

## 0.12.0 — 2026-12-19 (the machine-readable public layer)

The v0.12 run, executed item-by-item from
`notes/plans/2026-12-01-v0.12-machine-readable.md`: the machine-readable public layer, identity
and support config, corpus debts paid at the byte level, and the E1–E4 design passes. Beyond the
retired exemption notification-date claim, no legal finding changed.

- Corpus conflicts pass (plan item 21), 2026-12-19:
  - The 22-vs-26 Aug 2569 exemption-notification conflict (`s_moi_exempt26`, `v_exemption_30`)
    is resolved **per document** from the retained gazette bytes. The TCPDF prints carry a font
    digit cipher anchored by known plaintext inside the same extraction ("Powered by TCPDF
    (www.tcpdf.org)" extracts corrupted); decoded, three of the four notifications read signed
    26 Aug 2569 — the advisory's date — and the dataset's blanket 22 Aug claim is retired. The
    fourth notification's digits collapse under its own font subset and are recorded as
    unreliable rather than tidied.
  - The dual printing of the annual PR-quota announcement (`s_pr_quota2569`) stays recorded, not
    resolved; its `integrity_note` no longer overstates retention — the second printing's bytes
    were digest-verified in the 2026-11-28 session but never entered the evidence archive.
- E1 + F1, the design layer's first cut (plan item 22), 2026-12-19:
  - Every shipped page now runs on one custom-property token table with light and dark values;
    system preference applies with no JavaScript, a stored override is restored before first
    paint, and the header eclipse button toggles light/dark with a "return to system appearance"
    control in the footer. The preference lives under the site-namespaced key `trb-theme`.
  - Newsreader (OFL) is self-hosted as a variable serif in its latin and latin-ext woff2 subsets
    (132,000 + 86,608 B + the 4,394 B license, in `app/fonts/`); Source Serif 4 stays a
    font-stack fallback, not a shipped file. Thai remains the system stack until `/th/`. The
    engine page preloads the roman face; static pages do not.
  - The favicon is an inline data-URI SVG of the ท mark drawn as stroked paths — zero files,
    zero requests, no `<text>`.
  - Doctrine amendment, one commit: shipped pages still make no requests of their own, but the
    promise is now stated as **no third-party requests, fonts included** — the honest form of a
    page that loads self-hosted fonts. CSP gains exactly one directive, `font-src 'self'`.
    `formHint`, the funding page, the footer and the home block were reworded together, EN and TH.
  - The font files join `public-manifest.txt` (so the deploy stages them) and carry digests in a
    new `assets` array of `app/sources/MANIFEST.json`. They are deliberately **not** in
    `entries`: committed in git, not corpus evidence, so the 0.11.2 archive and the CI re-hash
    job are untouched. 183 tests green (+13), double build byte-identical.
- E2, the two signature components (plan item 23), 2026-12-19:
  - One shared citation renderer (`app/engine.js`) now serves the static rule and route pages
    and the engine drawer: rule text → hairline → a plain verified sentence ("Verified
    <date> against <publisher>, Royal Gazette …") with the date set in tabular monospace and no
    dot-joined meta strings anywhere in the block.
  - Each block ends with the wordless two-ring date device: an inline SVG carrying only Thai
    numerals (B.E. conversion, day/month and year rings), `aria-hidden`, never rendered without
    its date and never on `unverified` content.
  - The byte-viewer drawer **ships dark behind `meta.bytedrawer={enabled:false}`** (R3 gate,
    validated at build like `meta.support`): until the rights consult clears gazette-byte
    republication, the drawer's cite toggle opens citation metadata only — title, publisher,
    link state, retrieval date, gazette string, integrity note — with no digest, byte count or
    local byte path rendered or linked.
  - Verdicts are now typographic states — yes / no / discretionary by weight, placement and one
    accent each — replacing the four-color chip system; the rule drawer's status reads as a
    typographic line. The "nothing filled in" screen is a designed scope statement ("Not covered
    yet" + what the reviewed corpus covers) instead of a blank card; its EN and TH strings are
    assembled only from spans already shipped.
  - 195 tests green (+12: renderer determinism, device wordlessness and absence on unchecked
    content, byte drawer dark, not-covered uniqueness), triple build byte-identical.
- E3, the answer surfaces, 390px-first (plan item 24), 2026-12-19:
  - Controls read as paper now, not as a dashboard: the radius token drops to 5px, tabs lose
    their pill and become underline-on-transparent, route tags become underlined monospace, and
    every interactive target is thumb-sized (≥44px hit boxes, the eclipse toggle a 44×44 square,
    the switch a pseudo-element hit area). Inputs sit at 16px so iOS refuses to zoom. Below
    430px labels stack above full-width fields; below 360px the verdict card's state word wraps
    onto its own line. Desktop is the expansion.
  - The rule index is rebuilt as citations: one row per rule — code in monospace, statement in
    serif, status at the margin, the verified sentence, and the markdown link — grouped by route
    (each heading links to its route page) and by topic, then the coverage table. The old
    dot-joined row is gone; repeated anchors deduplicate.
  - The not-covered screen is a scope statement with a way forward: what the reviewed corpus
    covers, a per-route ledger (EN + TH names, rule counts), and a report-a-gap line carrying a
    direct mail route to corrections@thairulebook.com. Its TH string is assembled only from
    pool-attested spans, per the Thai method.
  - Deferred with reasons: the copy-citation button ships in E4 (it needs the `clipboard-write`
    header), a fee roll-up waits on structured fee data, and the filter box, print CSS and the
    landing restyle are item 25.
  - Audit pass at 1440/768/390/320 in both themes: no horizontal overflow, contrast clean (the
    light "ok" green darkened to `#137341` to clear 4.5:1 in badges); captures in
    `notes/design/benchmarks/layout-e3/`. 204 tests green (+9), triple build byte-identical.
- E4, print, filter, copy (plan item 25), 2026-12-19:
  - The rules index gains a client-side filter box: type-to-filter over id, topic and statement
    with lowercase + strip-dots/spaces normalization, so "TM30" finds "TM.30". No dependencies,
    no requests, no storage; the row count updates live and empty group headings hide themselves.
    Source lists on route and rule pages render as hairline citation blocks (`.rulelist`), not
    bullets.
  - `@media print` on every surface: ink-only tokens, chrome (nav, tabs, chips, switches,
    buttons, drawer) hidden, every pane expanded, the verified sentence survives, and external
    links print their URL as a footnote in monospace. Captured under print emulation at a
    794×1123 page.
  - A copy-citation button sits in the engine drawer's citation footer (EN "Copy citation", TH
    assembled from pool-attested spans, "ทำสำเนาที่อ้างอิง"): it writes the statement, rule id,
    verified sentence and canonical URL to the clipboard and confirms in place for 1.5s. It is
    engine-only — static pages carry no interaction script for it — and `_headers` opens
    `clipboard-write=(self)` while `clipboard-read` stays denied.
  - The landing block is styled last at the remaining budget: Newsreader heading stack, a 65ch
    measure, section spacing, and the home list as hairline rows instead of bullets.
  - Audit pass at 1440/768/390/320 in both themes on both surfaces: no overflow, contrast clean,
    no sub-44px targets except the documented switch pseudo-element; captures in
    `notes/design/benchmarks/layout-e4/`. 212 tests green (+8), triple build byte-identical.
- The locked v5 template ported into the product (plan item 29), 2026-12-19:
  - After go-live the owner ruled the shipped look was not the design locked in the preview
    rounds. The ruling was correct: items 22–25 ported the design *system* — tokens, theme
    engine, fonts, citation components — and left the landing "styled last at the remaining
    budget", so the approved v5 layout (top bar, serif hero, ledger box, four-answers band)
    never reached a shipped file. This item ports it; no corpus data, dataset or machine-readable
    output changed, so the corpus version stays 0.12.0.
  - `app/template.html` now carries the v5 chrome: a 58px top bar (seal + lowercase wordmark,
    Rules / Your case / Routes / Sources / Funding, eclipse toggle, TH button), a serif hero on
    an 1120px shell with a lede capped at 44ch, the four-answers band ("Four answers, each
    honestly named", 2×2 grid, each verdict word in its own token colour), a banded engine section
    below, and a hairline-topped tail for the static home block. The hero copy and the four
    answers are i18n keys in both dictionaries.
  - The ledger box is corpus-fed, not prose: rules published, sources with retained bytes, the
    newest verification date across the corpus (fresh-accented), and "public, dated log" for
    corrections — computed by `ledgerHtml` in `app/publish.js` at build time, so it is identical
    in every deterministic rebuild.
  - The same top bar ships on every generated static surface (`/rules/`, every `/r/<id>/`,
    `/funding.html`) via `topbarHtml`, with the active section marked `aria-current`; the
    landing's "Your case" and "Sources" links activate engine tabs through a hash listener
    (`#case`, `#sources`). The old tab-bar rule was scoped to `.wrap nav` so it stops bleeding
    an underline into the top bar.
  - Verification: 214 tests green (+2 goldens pinning the chrome on the landing and the top bar
    on every manifest surface; one not-covered golden re-pinned for the new band), triple build
    byte-identical, captures at 1440 and 390 in light and dark on the landing plus light on the
    rules index and funding page.
- v5 port, owner review pass (plan item 29 follow-up), 2026-12-19:
  - The owner caught three misses against the locked preview. The top-bar seal and the favicon
    shipped as an interim hand-drawn mark instead of the preview's ท: both are now the preview
    art verbatim — the seal is the double-ring ท in accent ink (theme-tracking), the favicon the
    ท glyph on the ink-indigo field. The earlier "paths only, never `<text>`" icon rule is
    reversed: the preview is the spec, and every current OS ships a Thai-capable system font.
  - The About-this-corpus tail shipped as one narrow left strip — the under-designed-column
    shape the preview-round feedback ruled out. It is now the v5 two-column tail: intro prose
    beside a stats box (rules, sources, corpus version, researched date), route rows full-width
    below.
  - The tail and the hero ledger now follow the EN/TH toggle: a second build-time Thai half
    swaps in via `body.th` (chrome translated; corpus summaries stay English by the locked
    "UI translated, rules not" policy), and the ledger labels carry i18n keys.
  - The full finalized design system — layout, chrome, tokens, type, theme engine, citation
    components, language scope, print, hard constraints, verification protocol and this
    reversal — is now documented in `notes/design/locked-design.md` as the standing spec.
    216 tests green (+2 chrome goldens re-pinned, +2 new), triple build byte-identical.
  - Owner follow-up the same evening: the SVG `<text>` favicon rendered blank in Chromium
    tabs — that pipeline does not rasterize text inside SVG icons. The locked mark now ships
    baked as a 64px transparent PNG data URI (same ท on the same indigo field), re-bakeable
    only through `notes/design/bake-favicon.mjs`; the in-page seal keeps its SVG form, which
    renders normally there. A golden decodes the shipped base64 and checks the PNG signature.
  - Second favicon follow-up the same evening ("still not loading."): tab-icon caches do not
    reliably re-read a data URI that arrives after a cached blank, so the mark now ships twice —
    the baked-PNG data URI **and** a real `/favicon.ico` (the same PNG in an ICONDIR container,
    staged through `public-manifest.txt`). `_headers` was corrected from the malformed
    `img-src 'data:'` to `img-src 'self' data:`. Goldens assert both link tags, the ICO
    container type and the manifest entry; 216 tests stay green, triple build byte-identical.
- Item 28, `docs/ARCHITECTURE.md` (plan final item), 2026-12-19:
  - The gate-checked onboarding file: product promise, the top-level and `app/` file maps, the
    data flow from `rules.json` through gates to the deploy staging and the public-tree wall,
    the three maintenance commands with a worked edit-one-rule walkthrough, a table of what each
    gate catches and what to do when it fires, and the hard rules (no hand-editing generated
    files, caps and CSP never widened to pass a build, the private/ignore walls, publication via
    the product-only tree, locked-design-as-spec, determinism). The *why* is linked to
    `docs/decisions.md`, never duplicated here.
  - Enforcement: a test asserts every top-level file and directory appears in the file map, so
    new structure without documentation fails the suite. 217 tests green (+1), triple build
    byte-identical.
- Earlier item-21 passes, 2026-12-19 (commit 79a306e): Orders 145/2569 and 214/2569 are now
  byte-backed (`s_ord145_2569`, `s_ord214_2569`), the failed-read record on `s_ord14_2568` is
  closed, and the stale `s_imm_fees` / `s_tceb` gap rows in `docs/sources.md` were corrected
  alongside. No legal finding changed; evidence bytes and rule outcomes are as before.

## 0.11.2 — 2026-11-30 (the dataset describes no individual)

**No legal finding changed.** The rules, sources, routes and statuses are those of 0.11.1.

- The modelled-case preset is removed from the dataset, and four rule notes that referred to a
  specific person's file are rewritten as statements about what the rules themselves say
  (`x_fin_marriage`, `smart_thresholds`, `nat_ext_practice`, `v_tdac`).
- The interface preset is now an illustrative profile with invented figures and a neutral
  label; the empty-state text that described a person is gone.
- The PII guard's rationale (`app/build.js`, D-11) is restated: nothing in the public surface
  describes a real individual — neither the maintainer nor a reader who writes in. The guard's
  **scope** also widened: its identifier patterns now run over every tracked `notes/**.md` outside
  the gitignored private-notes directory, so private material has a place to live that is outside
  version history rather than inside it (D-11 and D-18 as amended, 2026-11-30). Four tests cover it.
- A test asserts the dataset carries no case field under either name.
- **The evidence restore command in the README did not work and now does.**
  `scripts/restore-sources.sh` had never completed a run: its repository root resolved to two
  paths glued together, its manifest read used a path form Node cannot see on Windows, and the
  archive name it derived from `meta.version` pointed at a release that had never been cut. Fixed,
  plus two behaviour changes: presence is now checked **file by file** rather than by comparing
  counts (one missing manifest file plus one untracked file balances a count and looks fine), and
  when the current version has no release the script falls back to the newest archive whose bytes
  are identical and says which it used. The 0.11.1 bullet below originally claimed this script
  "verifies the archive"; that was true of the suite, not of the script.
- **One claim in this file was wrong and is corrected here:** 0.11.1 said the corpus was
  "published as an open dataset". It was never published — the repository is private, and D-18
  makes it private by default. An assertion of an event that had not happened is the exact defect
  class this dataset exists to catch, so the wording is fixed rather than deleted.

## 0.11.1 — 2026-11-30 (repository release)

- Prepared for open publication — CC BY 4.0 data, MIT code, the evidence manifest and the
  112-test suite. **Not published**: the repository was, and remains, private (D-18). The claim
  this bullet originally made ("published as an open dataset") was written before any public tree
  existed, and 0.11.2 corrected it.
- **No legal finding changed.** The corpus content is the same as 0.11.0 apart from wording.
- A case field that had been described in the first person was renamed and rewritten in the
  third; 0.11.2 removed it entirely.
- Build now generates `docs/rules.md` and `app/sources/MANIFEST.json` from the data, and
  fails when private patterns (ID formats, phone numbers, personal e-mail, first-person case
  detail, address fragments) appear anywhere in the public surface.
- CI runs build + tests on every push.
- `scripts/restore-sources.sh` + a GitHub Release asset: the archive is verified by the test
  suite rather than assumed.

## 0.11.0 — 2026-11-29 (currency audit and Rung 0 hardening)

Two of this project's own published assertions were reversed by reading primary sources:

- **The permanent-residence filing window is not a year-end deadline.** It is an annually
  announced spring window with a per-nationality quota — B.E. 2568 ran 5 Mar – 15 May 2025,
  B.E. 2569 ran 9 Mar – 3 Apr 2026, ≤100 places per nationality and ≤50 stateless. The
  engine's deadline logic changed accordingly; 9 March is now shown as an expectation
  (`hard: false`), not a deadline.
- **"There is no in-country conversion path" was withdrawn** in favour of what the
  instruments actually say. The DTV verdict is now reached on a procedural basis (the
  change-of-type table has no readable DTV row and the e-Visa channel is closed to
  in-country applications), not on a blanket claim.

Added in the same pass: the 15 September 2026 visa-exemption cut with Bangladesh absent, the
TDAC as an arrival-only duty, the e-Visa's exclusion of in-country applications, the
THB 10,000 DTV fee confirmed in the gazetted notification, and a flagged-but-unverified note
on the reported closure of SMART T/I/E.

Provenance work, which produced more corrections than the legal research did — see
`docs/corrections.md`:

- 32 sources, 29 with retained bytes re-hashed in-build, 15 Royal Gazette coordinates,
  5 drift records, 1 explicitly-labelled unreproduced digest.
- `pr_still_permit` demoted out of `published`.
- Invariants made structural: `ROOT_CAP = 0` (no rule may rest on a root-pinned citation)
  and `VERBATIM_CAP = 18` (verbatim debt), both allowed to shrink and not to grow.

## 0.10.0 — 2026-11-28 (primary-source pass on Immigration Bureau Order 12/2568)

- The 4:1 Thai-to-foreigner workforce ratio moved from *unverified* to *published* on the
  strength of a direct read.
- The marriage-extension money test modelled for the first time: Order 12/2568 clause 2.1
  case (6) — THB 400,000 held two months, or THB 40,000/month, or the two combined, on forms
  คร.2/คร.22, for ≤1 year per grant.
- The published-in-Thailand nationality mechanism added as an *eligibility* entry rather than
  a document entry: the class list is set by an internal committee and has not been published.
- The definition of work moved from s.4 to s.5 of the Emergency Decree and updated to the
  (No. 2) B.E. 2561 wording — activity-based, independent of who pays.
- Incumbent audit recorded: Thai Visa Centre and thebaht.com both cite and date primary
  sources. The claim of this project is therefore not "we cite sources", it is the
  nationality × stage × route read that nobody publishes together.
- Dataset consumability fix (item 27 live-verification), 2026-12-19:
  - The live browser audit (`notes/design/audit-network.mjs`, kept as a standing tool) found
    Cloudflare **Web Analytics beacon injection** on every HTML response for browser-like
    requests — a `static.cloudflareinsights.com` script the product itself never references.
    It breaks the shipped privacy promise structurally; the owner is disabling automatic setup on
    the zone (pending — the audit must re-run clean before item 27 closes). The audit tool is
    kept and must re-run on every future deploy verification.
  - The route-page `Dataset` JSON-LD carried no `distribution`, so Google Dataset Search had
    no download URL to find. Every route page now emits a `DataDownload` node for
    `/dataset/rules.json`; a golden pins it on all eight pages. 218 tests green (+1),
    triple build byte-identical.
