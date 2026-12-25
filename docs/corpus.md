# The corpus method

This file explains what the fields mean. It is the shortest description of why this dataset
exists: a legal reference is only useful if you can tell, from the artefact itself, how much to
trust a given line.

## Rules

Each rule has a statement, a status, a confidence, a route it belongs to, the date its source was
retrieved, and optionally the verbatim source text and a source id.

### Status

| status | meaning | how to read it |
|---|---|---|
| `published` | the instrument or page was **opened**, and the claim is traceable to it | usable, subject to the retrieved date |
| `discretionary` | official guidance or settled practice; no binding text located | depends on the officer; plan a margin |
| `unverified` | believed, but the supporting bytes were never opened | do not rely on it; treat as a question to ask |
| `negative` | **documented absence** — no published instrument imposes this | the absence is the finding; it is not a licence |

`negative` deserves the extra warning. "Nothing published forbids X" is not the same as "X is
allowed", and it is the category most likely to be over-read. It exists in this corpus because
silence about what a rule does *not* require is the most common way immigration information goes
wrong — the classic instance being the claim that some nationalities cannot get a Thai visa in
certain ways, when the published list that says so governs **applications lodged abroad at
specific consulates**, not extensions inside Thailand.

### Confidence

`low` / `medium` / `high` describe how directly the statement follows from what was read, not how
much we like the answer. A `high` confidence `negative` rule ("no published instrument exists") is
an assertion about the state of the record, and it can be falsified by a document nobody found.

## Sources

A source is one document. The fields that matter:

- `tier` — `primary` (the instrument: Royal Gazette, ministry order, act) or `secondary`
  (news, consultancy, embassy summary of a primary we could not reach)
- `url` — a **deep link a reader can open**. `ROOT_CAP = 0`: no source may be pinned to a bare
  site root, because "see the Ministry of Interior website" is not a citation
- `url_was` — the superseded address, kept so the citation history is auditable
- `gazette` — volume, part, date and page in Royal Gazette coordinates. This is the
  host-independent identifier; the URL may die, the coordinate does not
- `gazette_verified` — whether the coordinate was read from the document's own text layer rather
  than transcribed from someone else's page
- `status` — `live` / `repealed` / `superseded` / `unknown`
- `issued`, `effective`, `repealed_on`, `repealed_by` — ISO dates. **The gazette date and the
  operative date are different facts** and the dataset is not allowed to blur them: the 2568 TDAC
  announcement was published 30 April and took effect 1 May; the 2569 exemption notifications were
  published 31 August and take effect 15 September 2026
- `sha256`, `sha256_of`, `sha256_media`, `bytes`, `local_copy` — the integrity claim, what it
  covers, and where the bytes are
- `sha256_claimed` — a digest somebody else reported that we **could not reproduce**. Reserved for
  cases like `s_imm_fees`, whose host resolved for one research pass and not for another
- `sha256_unstable`, `sha256_text`, `sha256_drifted` — for HTML pages. A raw-byte digest of a live
  page is a weak claim, because these pages embed session state
- `verified_by` — for sources with no bytes: who read what, where, when, and what was found
- `mirror` — when the copy is not on the issuing government's own host
- `integrity_note` — what blocked us, what drifted, and what a reader must know

## The invariant

The build enforces one sentence:

> A `published` assertion may not rest on bytes nobody opened, nor on an instrument that has been
> repealed or superseded.

Every defect found during hardening was a violation of that sentence, including one rule shipped
as `published`/`high` whose only source returns a Cloudflare challenge on every path, and one
cited under a "Royal Decree No. 480" title whose URL was actually a Revenue Department
clarification signed in 2009.

## What we deliberately do not claim

- **We do not claim completeness.** 68 rules is a well-mapped corner of Thai immigration, work and
  tax law, not the field.
- **We do not claim the record is closed.** One retired citation cannot be opened by any machine here (it has no remaining rules), and
  12 published rules still lack retained verbatim text. Both counts are printed by the build.
- **We do not claim to be current past the retrieved date.** Facts about Thai visa rules have an
  estimated half-life around two years; the 93-country 60-day entry exemption is a live example of
  a widely-repeated rule with a fixed death date of 15 September 2026.
- **We do not automate Thai legal extraction.** One automated pass produced four gazette PDFs with
  real reproducible hashes, three of which were unrelated laws. The digests were fine; the *meaning*
  was wrong. Verbatim text is filled in by hand.
