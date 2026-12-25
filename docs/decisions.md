# Decisions

An append-only log of the constraints this project chose and why. The "why" is the part that rots
first, so it goes here rather than in someone's memory. New decisions get a new number; superseded
ones are marked, never deleted.

---

## D-01 — Zero infrastructure cost

**Decision.** The product is a single static HTML file. No server, no database, no build service,
no CDN bill. Domain registration (~USD 11.17/yr on Cloudflare Registrar) is the entire committed
cost.

**Why.** The maintainer's ability to fund a subscription is not the binding constraint — his
time is, and his legal position makes any recurring Thai-side payment a visible commitment. A cost
of zero means the project can be dormant for a year without dying, which is the realistic shape of
a side project on a visa.

**Consequences accepted.** No accounts, no server-side entitlement checks, no personalisation, no
analytics beyond a cookieless counter, and a 400 KB size ceiling enforced by a test. The
constraint is honest but not free: it is paid for in retention.

**Superseded by nothing.** Revisit only if real revenue exists.

---

## D-02 — Provenance is the product, not a feature

**Decision.** Every published claim must be traceable to an opened document, and the build fails
when it is not.

**Why.** In a niche where the free competition is a blog post that states repealed rules with
total confidence, accuracy is the only defensible differentiator. A claim we cannot check is worth
nothing to us, however useful it looks.

**Consequences accepted.** Slow growth; a `negative` status that reads as hedging to some users;
and 18 published rules currently capped out on verbatim debt.

---

## D-03 — Ratchet caps, not aspirations

**Decision.** Technical debt is expressed as numeric caps that may only shrink:
`ROOT_CAP = 0`, `VERBATIM_CAP = 18`, byte-keeping coverage ≥ 29.

**Why.** "Clean it up later" never happens in a one-person project. A number that fails the build
when it grows is a mechanism; a TODO is a wish.

---

## D-04 — Statuses are words, not percentages

**Decision.** Ship `published` / `discretionary` / `unverified` / `negative` in the UI, not a
confidence score.

**Why.** An answer engine and a tired user at 11pm both need the *kind* of certainty, and a number
invites false precision. `negative` in particular — a documented absence — is the most valuable
category and cannot be expressed as a score.

---

## D-05 — No referral or brokerage income

**Decision.** The project takes no affiliate or commission revenue.

**Why.** Advising a foreigner on immigration while earning a commission from the services
recommended is the exact conflict that discredits the existing players in this niche. It also moves
the activity closer to brokerage, an occupation restricted to Thais.

---

## D-06 — Merchant of record: Polar.sh, deferred

**Superseded by D-17 (2026-11-30).** There is no merchant of record to choose; the project is not
intended to earn. The payout-mechanics finding below stays useful — it describes a real constraint
on anyone in this position, and it is cited by the corpus.

**Decision.** If monetisation ever happens, Polar is the intended merchant of record — but **no
payout account will be created until the legal question in D-12 is settled.**

**Why.** A merchant of record solves sales tax, not status. Creating a Stripe Connect payout
account forces a country-of-residence declaration, which is a legal act, not a setup step.

**Known constraint.** Polar pays out through Stripe Connect Express, which requires the bank
account to be in the same country as the declared residence, in local currency, and multi-currency
accounts generally fail verification. So "earn offshore, never remit" is not available as a
configuration choice; the destination country follows the residence declaration.

---

## D-07 — Monetisation-ready, unplugged

**Superseded by D-17 (2026-11-30).** "Build the sellable machinery and leave it switched off"
assumed the checkout was on the roadmap. It is not: the constraint was never technical, and the
work it justified was engineering done against a legal question engineering cannot answer. Only the
**free** export is kept.

**Decision.** Build the sellable machinery (exports, attestations, licence text, snapshot pinning)
and keep it switched off: no published prices, no checkout, no payout account.

**Why.** These are one URL and one form, so nothing needs rebuilding later. Meanwhile the site can
be public and honest without a commercial act. Readiness is defined by a checklist, not a feeling.

---

## D-08 — The Inversion Rule

**Decision.** For every feature, ask what it would look like if the project were already failing.

**Applied.** "Nobody can see the quality of this corpus" is the failure this rule surfaced: the
main value — *this did not lie to you* — is only legible to someone already burned by bad Thai
visa information. Recorded because it should shape what gets built next, not what gets polished.

**Amended 2026-12-18 (bounded revival).** The rule's money edge is restored with a ceiling: the
project may cover **its own costs — about $15/yr (the domain) — and no more**. Self-funding is the
principle; a livelihood is not the goal. This is what D-21's disabled support surface and the
editorial policy's funding posture implement.

**Amended 2026-12-21 (figure retired, principle unchanged).** The dollar figure is no longer
published. The page that printed it retired its cost story and became `/independence.html`: a
number a reader cannot verify is assertion rather than evidence, and "covered personally by the
maintainer" leans on the personal framing D-16 closed. What stands, unchanged, is the ceiling
itself — self-funding, not a livelihood — now enforced structurally: no support surface, no
affiliate income, and the pledges that remain on-site are the checkable ones (no ads, no
fingerprinting, no cookies; and no request to another origin unless the visitor explicitly accepts
the cookieless analytics — see the v0.12.6 consent-first amendment).

---

## D-09 — Chinese-language content: refused

**Decision.** No Chinese layer. `inLanguage` and `availableLanguage` metadata only, so a Chinese-
speaking partner could build the layer without us paying for it.

**Why.** Negative expected value in year one; WeChat and Xiaohongshu disallow Googlebot, so the
distribution that would justify the cost is not available; there is no Thai-side Chinese machine
translation support we would trust; and `build.js` rejects Han and Kana in shipped output.

---

## D-10 — Evidence bytes live outside git

**Decision.** 28 MB of archived documents are not committed. `app/sources/MANIFEST.json` is, and
the archive attaches to a release.

**Why.** Bytes committed to a tree are carried by every clone forever, including every ephemeral
cloud session, which makes the next working session slow. The manifest keeps the claim reviewable,
and `node app/test.js` re-hashes every file after restore — so the archive is verified rather than
trusted.

---

## D-11 — `notes/` is separate from `docs/` by audience

**Decision.** Working research about a specific person's circumstances is not publishable and never
enters the public tree. `build.js` fails if a private pattern appears in `docs/`, `app/` or
`template.html`.

**Why.** The knowledge base is meant to be public and cited; research notes about an individual's
immigration file, income and family are not. Splitting them by *audience* rather than by topic is
the only arrangement that survives someone making the repo public in a hurry.

**Amended by D-16 and D-18 (2026-11-30).** The *audience* split stands; the mechanism changed.
`notes/` is now committed to this repository, which is private and stays private, so the reasoning
behind decisions survives a lost laptop. The public artifact is built into a **new, product-only
repository** — never by flipping this repo's visibility, which would publish every note along with
the maintainer's immigration circumstances. Enforcement therefore moved from git to the payload:
`scripts/deploy-site.sh` refuses anything but the four product files, and the D-18 publish checklist
must reject `notes/` and `app/sources/`. The PII guard keeps its original job for the files that
ship, and the rule "never paste personal detail from a note into `docs/`" holds — a generated public
tree gets no script protection against a sentence that was written in a note and carried over by hand.

**Amended again (2026-11-30, after a pre-push security review).** Committing `notes/` had put
identity-bearing case detail — nationality, profession, family, an income figure — into version
history, and the pattern list could not see it: that combination identifies one person with no name
attached. The material now lives in the gitignored private-notes directory, and the guard's identifier
patterns also scan every other `notes/**.md`. The wall is positional rather than an allowlist, so a
new tracked note is covered the moment it is written, and opting out means *moving a file*, which shows
up in `git status` instead of in a forgotten exception. The consequence is stated rather than glossed:
that directory has **no backup**, the same exposure that lost two session transcripts and motivated
tracking notes in the first place. It is accepted for the one class of material where committing it is
the worse failure.

---

## D-12 — Open legal question, blocking only P6

**Decision.** Whether maintaining and monetising this site constitutes "work" requiring a permit,
or is instead the passive management of an asset, is **unresolved** and being taken to a Thai
lawyer separately. Nothing in P0–P5 depends on the answer, because none of it involves money.

**Why.** The activity-based definition in Section 5 of the Emergency Decree does not care who pays
or where the server is, so this is genuinely a legal question and not an engineering one. Estimating
it ourselves would be exactly the kind of confident, unverified claim the rest of the project
exists to avoid.

---

## D-13 — Single source of truth for facts

**Decision.** `app/data/rules.json` owns every factual claim. Prose in `docs/` that restates corpus
facts is generated by the build (`docs/rules.md`).

**Why.** A hand-copied second source of truth is the disease this corpus treats.

---

## D-14 — Cloud/local parity is a hard requirement

**Decision.** No runtime dependencies, no lockfile, paths derived from `__dirname`, Node 18+, and
everything runnable as `node app/build.js && node app/test.js` from the repository root.

**Why.** Work alternates between a cloud sandbox and a local checkout. The first `require()` of a
third-party package is the day those two stop producing the same bytes.

---

## D-15 — The deploy payload is four files, not `app/`

**Decision.** Publishing means staging `index.html`, `_headers`, `_redirects` and `robots.txt` into
`deliver/` and uploading that directory. `app/` is never pointed at Pages, and
`scripts/deploy-site.sh` is the supported path — it fails if anything else lands in the stage
directory.

**Why.** Cloudflare Pages uploads every file in the directory it is given and honours neither
`.gitignore` nor `.assetsignore`; the request to change that (cloudflare/workers-sdk#14500) was
closed NOT_PLANNED with "This is the documented behaviour of Pages and there is no plan to change
it." `app/` also holds `sources/` — 27 MB of archived evidence that D-10 keeps out of git precisely
so it is not replicated everywhere — plus `build.js` and `test.js`. Pointing Pages at `app/` would
have turned the private release asset into public downloads.

**Consequences accepted.** One extra directory, a script standing between the tree and the host,
and no dashboard deploy by pointing at a folder. The guard checks the exclusion instead of trusting
someone to remember it.

**Amended 2026-12-19.** The upload target became a Cloudflare Worker with static assets (D-23).
The staging wall this decision describes is unchanged — only the name of the thing on the far side.

---

## D-16 — The dataset describes no individual

**Decision.** Nothing in the public surface refers to any real person's immigration file. That
includes the maintainer. The case field is gone, the interface preset uses invented figures, and
worked examples are labelled as illustrations. The site speaks as **Thai Rulebook**, a reference
project, not as a person describing their own visa.

**Why.** Two reasons, one honest and one strategic. Honest: an information site whose authority is
"we read the instrument" does not need a biography attached, and a reader who shares the profile
should not have to read someone else's circumstances to find their answer. Strategic: the moment a
reference work is visibly one person's case, every correction becomes a dispute about that person
rather than about the cited text, and the project cannot outgrow its founder.

**Consequences accepted.** The site loses the strongest empathy signal it had — "the author is in
this situation" is precisely the credibility that a burned reader responds to (D-08). Replacing it
takes the things that are true without a biography: dated citations, a stated review cadence, a
public corrections record, and an identifiable maintainer in an editorial-policy page. Where earlier
decisions reason from the maintainer's own circumstances (D-01, D-06, D-07, D-12), those reasons are
**historical**: the constraints they produced stand, the personal framing does not.

**Amended 2026-12-18.** The money half of this ruling is restated: the project is **self-funding,
not a livelihood** — it may earn enough to pay for its own existence (see D-08 amendment, D-21),
which replaces the earlier flat "not a revenue vehicle" wording without reopening the identity
question this entry closes.

---

## D-17 — Breadth is gated per vertical, and the checkout is closed

**Decision.** The site covers everything a foreign resident actually has to do in Thailand —
status, work, tax, permanent residence, naturalisation, banking, remittance and payment apps,
condominium purchase, vehicle registration. It is built **one vertical at a time**, and a vertical
publishes only when it clears the gates that already exist. Monetisation is dropped as an objective:
no prices, no checkout, no payout account, no merchant of record. The free export stays free.

**Supersedes** the monetisation half of **D-07** and therefore **D-06**; `docs/papers/` is parked as
a secondary objective rather than a schedule. D-12 remains a real legal question, but it is no
longer a gate on anything, because nothing here is intended to earn.

**Why the per-vertical gate.** Breadth tempts a project like this into exactly the failure it
exists to oppose: filling a table with confident, unsourced lines because the table looks empty.
The corpus today is 68 rules on status, work and tax; banking, property and vehicles are at zero,
and the English-language material there is *worse* than the visa material, not better. Publishing
all of it at once would mean publishing `unverified` at scale. So a vertical ships when its claims
carry a source with retained bytes and a retrieved date, or it stays out of the public index.

**Why the discipline does not bend.** `ROOT_CAP = 0`, `VERBATIM_CAP = 18` and byte-keeping ≥ 29 are
built for statutory texts with stable URLs. The new material is harder: provider terms (a payment
app, a bank's product page) are neither primary nor secondary sources of law — they are a private
company's policy, revised without notice, usually cited at a bare site root that the gates already
refuse. Rather than loosen the caps, the schema grows to describe what these sources are:

| addition | what it holds |
| --- | --- |
| a **journey** axis beside `routes` | "open an account", "buy a condo" — a life task, not an immigration status |
| a `provider_policy` source tier | a company's terms, with the retrieval date doing the work the gazette date does elsewhere |
| `discretion_at` | which office, branch or registry decides — the answer that `discretionary` currently asserts without naming |
| a numbers discipline | fees, spreads and thresholds may only ship with a source, a date, and a review cadence |

**Consequences accepted.** The public index shows what is *not yet* covered, and says so. The
project's value becomes provable coverage rather than claimed completeness, and the roadmap is the
coverage table. At this breadth one maintainer is a contradiction within a few years — but the answer
to that is contributors to a public *dataset*, not a public working repository; see D-18, which settles
when this tree is published and how.

---

## D-18 — The working repository stays private; publication means a new repository

**Decision.** This repository is the private working tree and stays that way. Nothing here is
scheduled to become public. The site is published by deploying four files (D-15); if a public
repository ever happens, it is **built fresh** — a new repo containing only the product surface
(`app/` minus `app/sources/`, `docs/` minus anything personal, `LICENSE.md`, `README.md`, the workflow
and scripts), with its own initial commit. **Never by flipping this repository's visibility.**

**Why.** Three reasons, in order of weight.

1. **A visibility flip publishes history, and history is not deletable.** `notes/` now holds the
   maintainer's immigration circumstances and the reasoning behind decisions (D-11 as amended),
   committed deliberately so a lost machine does not mean a lost record. Once that is in git history,
   every later public moment carries it: `git rm` removes a tip, not an object. Building a fresh tree
   makes the leak a *construction* step someone must get wrong, instead of a checkbox that is right
   until the day it isn't.
2. **The deployed page does not need the repository.** The shipped `index.html` carries no link to
   GitHub, no repository name, no contact address, and no maintainer identity — verified. Everything a
   reader can check is already inside the file: citations to the instrument, retrieval dates, status
   badges, and the per-rule `CORRECTED` notes. The privacy promise and the provenance promise are both
   discharged by one static file.
3. **D-16 removed the reason to publish it.** Under an institutional voice the repository earns no
   reputational credit for anyone. What publication used to buy — attribution of quality to its
   author — is exactly what D-16 gave up.

**What is lost, honestly.** Two things. A stranger cannot re-run the gates against the bytes, so
"verify us" applies to the citations, not to the machinery; and there is no issue tracker, so
corrections arrive by e-mail and are recorded by the maintainer rather than argued in public. Both are
acceptable while the project is one person, and the first is fixable at any time by depositing the
dataset (with the manifest) somewhere public without publishing the working tree.

**Triggers that reopen this decision.** Any one of these makes a public repository worth building:
outside contributors become necessary because breadth outruns one maintainer; a paper or dataset
deposit requires a citable public tag; or a reader, journalist or institution asks to inspect the
process and that request is worth answering structurally. When one fires, execute the checklist:
build the product-only tree, confirm `notes/` and `app/sources/` are absent from it, run
`node app/build.js` and read the PII guard, decide what happens to the release asset (its retained
secondary-source pages are other publishers' HTML — `LICENSE.md` says so), and check the git author
addresses in the new tree before the first push.

**Amended the same day.** Reason 1 was written while `notes/` still carried the case in full. A
pre-push review of that commit found the identity-bearing paragraph — nationality, profession, family
and an income figure, which single out one person with no name attached — sitting in tracked history,
so it moved to the gitignored private-notes directory and the guard's identifier patterns were extended to every
other tracked note. A visibility flip would therefore publish the reasoning but not that combination,
which makes the flip *less* harmful and still not acceptable: tracked notes carry dates, references and
the shape of one person's file, and that directory holds precisely the material that must never leave
this machine. So the checklist gains one item — verify that no private-notes path appears anywhere
in the new tree's history, not merely that the directory is missing from its tip.

---

## D-19 — The repository history was rewritten to remove the case description

**Decision (2026-11-30).** The private repository's published history was rewritten so that no commit
contains the identity-bearing case description: the nationality × profession × family × income
combination that sat in `app/data/rules.json` (the modelled-case preset), in the DOM text generated from
it, and in one changelog sentence. Every commit from the root forward was rebuilt from the corpus at
that commit rather than text-scissored, so the rewritten commits still pass their own build and test
run. The root commit was retagged in place (`v0.11.1` moved, never deleted) because the evidence
release asset hangs off that tag name.

**Why.** D-11 as amended says tracked material must not identify a person; D-18's checklist assumes a
public tree is built fresh. Both are weaker than they look while the *private* history still carries
the description, because the next convenience — flipping visibility, adding a collaborator,
sharing a clone, pasting a permalink to a blob — surfaces it without anyone deciding to publish. A
claim that needs everyone to keep making the same careful choice is not a control.

**What this costs, stated.** Three things.
1. **The old SHAs are gone.** Anything citing `6e14669` or `305b52b` — the paper drafts' citable-tag
   plan, a bookmark, Actions run 46406593612's checkout — now points at an unreachable commit.
   `docs/papers/` treats this as an open item, not a regression.
2. **Rewriting is not the same as erasing.** On a hosting provider, detached commits generally remain
   fetchable **by their exact SHA** for some time and may be recoverable from caches; the honest
   boundary is that they are no longer on any branch, tag, or reachable object, which removes them from
   every normal path a reader, a collaborator or a crawler would take. If the requirement ever becomes
   "provably gone", the move is a new repository with a fresh initial commit, not a further rewrite.
3. **History is now less honest than it was.** The rewritten root reads as though the corpus never
   carried a personal case description, which understates what actually happened: it did, and this
   ADR is where that is admitted rather than hidden. A redaction that is not recorded is the failure
   mode `docs/corrections.md` exists to prevent, so D-11, D-18 and this entry are the record.

**Rules that follow.** The modelled-case preset and its DOM text must not return to any commit, tracked or
not; the private-notes directory stays untracked for the same reason; and a history rewrite of a remote is done
only on instruction, with the tip tree verified identical to the pre-rewrite tip before anything is
pushed.


---

## D-20 — The machine-readable layer ships with v0.12

**Decision.** Every public fact stays single-sourced in `app/data/rules.json`; v0.12 adds a
generated output layer derived from it after the existing gates pass: route pages, per-rule HTML
and Markdown, `llms.txt`, a dataset export, a sitemap, and structured markup. Markup uses
`Dataset`/`WebPage` types — **not** `FAQPage`, because schema markup for content no human sees on
the page is rich-result abuse, and this project would rather have no rich results than a penalty
for gaming them.

**Why.** The audience for a cited reference is machines and mediators as much as readers: answer
engines, crawlers, and a human with JavaScript disabled all need to read the corpus without
executing the app. A raw-HTML fetch of any rule URL must contain the rule text and its dated
citations — that is the testable form of "verifiable without trust."

**Consequences accepted.** The build grows generators and a public manifest; determinism (byte-
identical rebuilds) now covers every new surface; the deploy payload is manifest-staged, never a
directory dump. URLs key off rule/route ids, not the product name, so a rename cannot rot existing
citations.

---

## D-21 — The support surface exists, is config-gated, and ships disabled

**Decision.** A support page generator is written in v0.12 and ships dark:
`meta.support = {enabled: false, rail: null, url: null}`, schema-enforced (enabled requires an
https rail and url; disabled requires both null). While disabled, **zero money surface** appears in
any built or staged file — enforced by test, not by memory.

**Why.** Building the surface now costs one module and makes the later change trivial and auditable;
shipping it enabled would violate the standing constraint that no income path runs until the owner's
external clearances complete. The distinction between *built* and *plugged in* is the whole design.

**Consequences accepted.** Plugging in later is, in order: external review complete → a rail chosen
and verified by real account → flip one meta field → rebuild → deploy. Anything that adds a payment
step, checkout, or affiliate link to the shipped tree while `enabled` is false fails the build.

---

## D-22 — Review cadence: quarterly rules, monthly dates

**Decision.** The corpus is re-checked on a published cadence: nationality-conditioned lists and
exemption tables **quarterly**; gazette publication dates versus operative dates **monthly**. Each
check is logged in `docs/changelog.md` with date and scope, including checks that found nothing.
The same quarterly rhythm applies to the project's own money-rail findings ledger.

**Why.** A dated citation is only an authority while the date means something. The cadence is the
part of "trust, but verify" that the project owes rather than the reader gets to demand — and a
review that leaves no trace did not happen.

**Consequences accepted.** A recurring maintenance obligation of roughly an hour per month; overdue
checks become visible on the pages themselves (staleness banners), so a missed cadence degrades
honestly instead of silently.

---

## D-23 — Hosting is Workers static assets, deployed from CI

**Decision.** The site publishes as an assets-only Cloudflare Worker — static files, no Worker
script — uploaded by `scripts/deploy-site.sh` from GitHub Actions. It is not a Pages project, and
no Cloudflare service is connected to the public GitHub repository as a deploy source.

**Why.** Platform research on 2026-12-19: Cloudflare Pages carries no deprecation and no sunset —
it is documented on all plans, with Direct Upload and Git integration intact — but its own docs
now open with "For new static sites and full-stack applications, start with Cloudflare Workers,"
and the dashboard labels Pages the legacy workflow. New feature investment lands on Workers.
Choosing Workers at first deploy avoids a later migration for a site that needs exactly what
static assets provide: `_headers` (the CSP that makes the privacy promise structural) and
`_redirects` are honoured natively; a request served without a Worker script is not an invocable
unit, so the free plan is not metered by traffic. Keeping the deploy artifact-based rather than
repository-connected preserves the whole wall this project runs on: the build gates, the test
suite and the manifest staging check (D-15) run before anything uploads, and a public-repo push
cannot make a deployment happen on its own.

**Consequences accepted.** A generated wrangler config that lives outside the stage directory (so
it never ships as a served file), an API token scoped to Workers scripts, and domain attachment
through the Worker's settings rather than Pages'. If the platform shifts again, the payload is
the same directory of static files — moving it is a script change, not a corpus change.

---

## D-24 — reserved, never used

The id was skipped in the numbering after D-23 and no ruling ever attached to it. The gap is a
recorded reservation, not a lost entry; nothing will be filed under D-24 retroactively.

---

## D-25 — content stays files; no database in the corpus path (2026-12-21)

Guides, not growth, motivated the question. A mutable store would dissolve the property the
product is made of — every public file is a deterministic build output of `rules.json` (+
`guides.json`), gates run at build, live equals committed. Cloudflare D1 was rejected as the
most provider-pinned choice available; the per-page output model scales without it. A runtime
database remains permitted only for user-owned mutable data, on a separate dynamic subdomain,
chosen at time of need. Local-first is also the PDPA posture.

---

## D-26 — guides: a corpus-grounded narrative layer, our own menu (2026-12-21)

Topic guides ship as a second corpus file (`guides.json`) gated like the first: citations are
mandatory tokens that must resolve to rules, sections without authority fail the build, an area
labelled `guides` must cite two thirds of its rules, and a cited rule verified after the guide
raises a named warning. The menu is derived from the corpus and the D-17 roadmap, not from
competitor sitemaps; uncovered areas are labelled “Not covered yet” with no link. Alpine-CSP is
vendored and digest-pinned, inlined on guide pages only, spike-verified under the shipped CSP.

---

## D-27 — language: the toggle is the interface, URLs are the commitment (2026-12-21)

No geolocation auto-switch: browsing from Thailand describes where a reader is, not what they
read — the audience is foreigners living in Thailand, where those sets barely overlap. No flags:
they encode countries, not languages (Bangla: Bangladesh or India?), on a site whose asset is
source neutrality. No `navigator.language` default while the corpus renders English-only: a
half-translated site is the worst first impression for the least English-proficient reader.
English stays default; the toggle persists its choice like the theme, labels in native script,
and a third language turns it into a short list. “Multilingual as a major focus” is proven by a
`/th/` URL tree with `hreflang` alternates when Thai content is deep — visible to search
engines, not just to eyes — which is the deferred `/th/` pass, not a switcher redesign.

---

## D-28 — every nav item has an address (2026-12-21)

**Context.** Sources pointed at `/#sources`, a JS-rendered home tab; Routes at
`/rules/#by-route`, a fragment of another page. In a citation-first site, a nav item that
lands on generated-by-nothing content is a defect, not a shortcut.

**Decision.** Three generated pages (`/sources/`, `/glossary/`, `/r/`) from the single-source
DB; the nav targets the pages; the home tabs shrink to pointers. `/#case` stays — the checker
is the home's function. The register ships at `register/index.html` served via explicit-200 at
`/sources/` (R1) because `app/sources/` is the unshipped evidence archive and the deploy wall
(`scripts/deploy-site.sh`) must never weaken.

**Consequences.** Five new manifest files, eight redirect lines, three sitemap entries; the
bytedrawer golden now pins "no byte-file hrefs" rather than "no sources/ hrefs";
`/rules/#by-route` stays (generated from the same DB, cannot drift); D-23's exact-path rule
gains one known file/URL divergence, recorded here. The `/register` + `/register/`
explicit-200 lines make `/register` a live second address for the register page — an accepted
Task-1 deviation, forced by the both-slash-forms test convention.

---

## D-29 — the disclaimer lives in a divided footer band (2026-12-21)

**Context.** The full multi-sentence disclaimer paragraph shipped verbatim at the foot of
every page, and the coverage declaration was restated inside page bodies — legal boilerplate
dominating the fold-to-foot transition, duplicated statements drifting toward inconsistent
wording (owner UX review, 2026-12-21).

**Decision.** A site-level band at the foot of every surface: a visible divider, then the
distilled lead line, then the coverage declaration, then the full paragraph behind a native
`<details>`. The lead is not rewritten copy — it is sliced verbatim out of the canonical
`DISC`/`DISC_TH` constants, one source of wording so short and long can never drift. The band
renders from one `discBand()` helper in both shared footers and both home static blocks;
body-level coverage calls were removed (exactly one per page, golden-enforced). The text
layer is unchanged: `.md` twins keep the full block inline, `llms.txt` keeps its pointer line,
no band markup in either.

**Consequences.** The existing footer goldens (independence link on every page, one-constant
disclosure, coverage declaration on route pages and the corpus index) still pass; four new
goldens pin the band. Eleven body-level coverage call sites collapsed into the band. Closed
`<details>` content does not
print — a printed page shows lead and coverage only, an accepted trade-off. Native
`<details>` needs no script, so the CSP and the no-runtime-fetch rule are untouched.

---

## D-30 — the shell is one shared chrome layer (2026-12-21)

**Context.** The home and the generated pages had drifted into separate copies of
the same shell: two container widths (760px page, 820px wrap) beside a wider
display shell, two top bars (home template markup vs the shared renderer), three
footer wordings (the `pageShell` inline variant, the shared `footerHtml`, and home
blocks assembling their own tail) — every shell change had to be written in three
places, and each copy was free to drift (owner UX review, 2026-12-21).

**Decision.** One layer, rendered everywhere. `CHROME_CSS` is the single
containers/top-bar/band/measure block, carried into `PAGE_CSS` and the home's
inline style; `topbarHtml()` renders the top bar for every generated page and for
the home, byte-identical at default opts; `footerHtml()` renders one footer on
every page — the third wording variant is deleted from `pageShell`, the home
renders through the same function via a template placeholder, and the home's
tool-scoped bar is renamed `.toolbar`. Containers widen to the 1120px shell,
running text caps at 74ch, the engine band's column caps at 920px, and every
footer carries the corpus-version line. Two owner rulings folded in post-plan: the
home's duplicate tail stats box is removed so a single hero ledger stands, and the
About section's route enumeration becomes one coverage pointer line to `/rules/`
and `/r/` in both languages — with the intro copy that announced the deleted list
amended and golden-pinned.

**Consequences.** Goldens now pin the sameness itself: the shared function's
output appears verbatim in the home top bar, one license sentence closes every
page, chrome rules occur exactly once per page, and the 1120/74ch pair ships on
every surface. v0.13.2's band totals hold (home keeps exactly 2 `dlead` — EN
footer plus the Thai tail band). Intended visual deltas ride along: line-height
1.55→1.6, unified top-bar padding and gap. The queued tool-friendliness release
renumbers to v0.13.4, which picks up the parked minors: per-page theme reset in
the shared footer (owner-requested), the home footer's missing top margin, TH
pre-link micro-spacing, and test.js's EOF newline. No legal finding changed.
