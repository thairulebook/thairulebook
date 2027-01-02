# Source evidence

The authoritative machine-readable list is **`app/sources/MANIFEST.json`**, written by
`node app/build.js` from `app/data/rules.json` and re-hashed at build time. It is
committed; the evidence bytes themselves are not (see `docs/decisions.md`, D-10).

```
node app/build.js            # regenerates MANIFEST.json
node -e "console.table(require('./app/sources/MANIFEST.json').entries.map(e=>({id:e.id,file:e.file,kb:Math.round(e.bytes/1024),gazette:!!e.gazette,drifted:e.drifted})))"
```

As of corpus 0.19.0: **44 sources, 43 with retained bytes, all 43 re-hashed against the
digest the site displays, 41.8 MB total, 17 carrying Royal Gazette coordinates.**

The archive holds 46 files while the manifest lists 43 retained sources, because four MOI
notifications were gazetted in one issue and `s_moi_exempt26` cites one of them. The other
three are kept as `also_retained` entries — declared, sized and digested like everything
else, and re-hashed by the build. Bytes that sit in a directory undeclared are the dangerous
kind: they look like evidence, nothing checks them, and they rot.

Separate from `entries`, the manifest carries an `assets` array: the shipped font files and
their license (`app/fonts/…`). Those bytes are committed in git, are not corpus evidence, and
are deliberately excluded from the release archive and from the CI re-hash job — the array
exists so their digests are still declared and checked, not so they can be mistaken for
retained sources.

```bash
ls app/sources/s_* | wc -l
node -e "const m=require('./app/sources/MANIFEST.json');console.log(m.entries.length,'declared',m.evidence)"
```

## What a source record asserts

| field | meaning | enforced by |
| --- | --- | --- |
| `url` | where it was read | build requires absolute http(s) |
| `url_state` | `live`, `redirected`, `dead`, `soft404`, `captcha`, `unreachable` | — |
| `url_was` | the URL before it moved, when known | — |
| `status` | `live`, `repealed`, `superseded`, `unknown` for the *instrument* | build blocks `published` on repealed/superseded |
| `sha256` | digest of bytes **we hold** | build fails if `sha256` and no `local_copy` |
| `local_copy` | path under `app/` of the retained bytes | build stats the file and re-hashes it |
| `sha256_of` | what the digest covers when not the whole artifact | — |
| `sha256_text` | normalised-content fingerprint for HTML pages | build requires it on every HTML digest |
| `sha256_unstable` / `sha256_drifted` / `sha256_prior` | the page changed between fetches | build requires a `CORRECTED` note when drifted |
| `sha256_claimed` | a digest reported by a pass we could not reproduce | build fails if both it and `sha256` are set |
| `gazette` / `gazette_verified` | เล่ม/ตอน/หน้า and whether the gazette copy was actually read | — |
| `verified_by` | who read it, where, and what was read | — |
| `integrity_note` | the specific trap or caveat attached to that file | — |

## The three things that repeatedly went wrong, and what stopped them

**1. A digest without bytes.** Nine sources had a `sha256` copied from a research pass
whose working files no longer existed. A digest nobody can re-read is decoration, so the
build now refuses it and `scripts/restore-sources.sh` re-fetches the bytes and runs the
suite to confirm they match.

**2. HTML digests do not reproduce.** The same URL returned 97,132 B and then 97,272 B;
a news article went 146,358 → 146,303 → 146,161 B across three fetches, because these
pages embed session tokens. Every HTML record now carries `sha256_text` (digest of
extracted visible text) next to `sha256`, and the site says *"page drifts, digest covers
our copy"* rather than implying the live page still matches.

**3. The wrong-document trap.** `ratchakitcha.soc.go.th/documents/37563.pdf` is *not* the
DTV notification; it is the 93-country 60-day exemption, whose หน้า ๒ looks like a visa
list if you skim. The DTV is **37565.pdf** (เล่ม ๑๔๑ ตอนพิเศษ ๑๙๒ ง, ๑๕ กรกฎาคม ๒๕๖๗,
หน้า ๙, 64,505 B, `51c3b1ce…`). The correction and the trap are both written into
`integrity_note` on the record, and a test asserts the trap is documented.

**4. A source that joins the corpus but not the watch.** The C2 liveness watch
(`scripts/watch-sources.js`, monthly in CI) fetches every URL in the sources array, but it
only reports a meaningful *drift* against the committed baseline `scripts/source-hashes.json`
— an unregistered URL surfaces once as "new" and then silently, because that first alarm
never re-raises. v0.19.0 caught this: three portal sources were registered and hashed into
the corpus, and the baseline still dated 2026-12-19. The rule from that release onward: any
version that adds a source also regenerates the baseline in the same commit
(`node scripts/watch-sources.js --update`, which double-fetches to mark live churn), so
every registered URL has a comparison point the very next month.

## Gazette access, as observed

- Bare host `ratchakitcha.soc.go.th/documents/<id>.pdf` → 200. With `www.` → 403. The
  path is the same document.
- The gazette's own HTML search is Cloudflare-gated, so citation discovery goes through
  publisher PDFs, and page coordinates are read from the PDF itself.
- Several gazette PDFs are **image-only** (no text layer, zero embedded fonts). Text was
  recovered by OCR; `verified_by`/`integrity_note` say so. Where a figure is spelled in
  Thai words (๑๐๐, ๕๐) it is not exposed to numeral misreading; where it is a numeral from
  OCR, the note says it carries less weight.
- `pdftotext` on the prohibited-occupations list returns garbage and this environment has
  no Thai OCR model (`tesseract --list-langs` → chi_sim, eng, osd). Whether *food
  preparation* sits on that list is therefore **open**, and `docs/papers/` does not claim
  it is closed.
- Wayback is not a durability plan here: the availability API returned 429 and the SPN
  endpoint timed out during the hardening pass. Durability is the 33.1 MB in the release.

## Known gaps worth closing before the next citation is trusted

| source | gap |
| --- | --- |
| `s_imm_pr` | `status: unknown`, host returns 403; superseded by `s_ord12` for anything the 7 dependent rules claim. Re-source each rule individually. |
| `s_imm_fees` | closed 2026-12-19: re-fetched (three byte-identical loads), fee table read from the retained copy, `pr_fees` quoted verbatim from it; the 2026-11-29 transcription errors are corrected in the record. Gazette coordinates are still not asserted — the page prints the regulation's coordinates, not the gazette itself. |
| `s_ord12` | closed at the existence level 2026-12-19: the official guideline attachment `s_ord145_2569` prints Orders 145/2569 and 146/2569 (both dated 24 Jun 2569) in clean text, and `s_ord214_2569` is the Royal Gazette page for Order 214/2569 — masthead legible, signature block prints "214/2569" and "25 ⟨month⟩ 2569". The gazette page's Thai body is font-garbled, so no amendment wording is quoted; which clause 214/2569 replaces (reported: a clause 11 on family criteria) stays a secondary claim. |
| `s_moi_exempt26` | all four gazette PDFs retained (local_copy + three siblings). Closed per document 2026-12-19: the TCPDF prints hide a provable font digit cipher (known-plaintext-anchored in the same extraction), and decoded signature lines read three notifications signed 26 Aug 2569 — the advisory's date, retiring the dataset's blanket 22 Aug. The fourth (128702) collapses its own digits and is recorded as unreliable, not tidied. |
| `s_pr_quota2569` | dual printing of เล่ม ๑๔๓ ตอนที่ ๑๐๙ ก (๒๘ เมษายน vs ๒๖ กุมภาพันธ์) recorded, not resolved. Corrected 2026-12-19: the second printing's bytes were digest-verified in the 2026-11-28 session but never entered the evidence archive; the integrity_note no longer claims they are retained. |
| `s_tceb` | closed 2026-12-19: the Cloudflare wall no longer fires; two fetches proved byte drift, so the raw hash is flagged unstable and the content anchor is the text fingerprint. `pr_still_permit` is restored to published on the retained ตท.1 sentence, conf medium (official agency, not the work-permit regulator). |
