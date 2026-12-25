# Corrections

A corpus that cites law is only worth as much as its willingness to publish its own
mistakes. This file is the record. Four of these entries are marked inside
`app/data/rules.json` on the affected rule, so a reader sees the correction where the claim
was made and not only in a file nobody opens.

## Substantive corrections to legal claims

| date | what was wrong | what is true | how it was caught |
| --- | --- | --- | --- |
| 2026-11-28 | The definition of "work" was cited to **s.4** of the Emergency Decree. | s.4 is the list of *excluded* activities; the definitions are in **s.5**, and the operative wording is the (No. 2) B.E. 2561 amendment. Activity-based — who pays and where the money lands does not enter the definition. | Direct read of the retained Decree PDF while checking whether a citation supported the claim being made. |
| 2026-11-28 | The 4:1 Thai-to-foreigner workforce ratio was flagged *unverified* because the only text located was the LTR exemption from it. | The ratio is published in the Ministerial Regulation on foreign workforce management; an exemption from a rule is evidence the rule exists. Moved to **published**. | Re-reading the same material for the citation rather than for the conclusion. |
| 2026-11-29 | Permanent residence filings were said to close **on the last business day of the year**, with the per-nationality number "not retrieved". | The window is announced annually and sits in the **spring**: B.E. 2568 ran 5 Mar – 15 May 2025, B.E. 2569 ran 9 Mar – 3 Apr 2026, with **≤100 places per nationality and ≤50 stateless** — uniform, so no nationality is singled out by the quota itself. The engine's deadline logic changed; 9 March is now an expectation, not a deadline. | OCR of the gazetted B.E. 2569 announcement (1700362.pdf, เล่ม ๑๔๓ ตอนที่ ๑๐๙ ก, ๒๘ เมษายน ๒๕๖๙, หน้า ๑๒๙). The 100/50 figures are spelled in Thai words, so they are not exposed to numeral misreading; the window dates are numeral OCR and carry less weight. |
| 2026-11-29 | The dataset asserted there is **no in-country conversion path**. | **Withdrawn.** Order 14/2568 (23 Jan 2025, replacing Order 41/2559) is a change-of-type table and it simply has no DTV row we could read — which is a procedural observation, not a published prohibition on any nationality. The DTV verdict is now reached on that basis plus the e-Visa channel being closed to applications made from inside Thailand. | Reading Order 14/2568 itself instead of relying on the summary sentence that had been trusted. |
| 2026-11-29 | `pr_still_permit` (permanent residence does not remove the work-permit requirement) was carried as *published*. | Demoted to **unverified / low**. The proposition is near-certain but the retained document does not state it in terms we can quote. | Provenance gate: a `published` assertion may not rest on bytes that do not say it. |
| 2026-12-23 | The s_pr_quota2569 entry above (2026-11-29) reported its gazette citation — เล่ม ๑๔๓ ตอนที่ ๑๐๙ ก, ๒๘ เมษายน ๒๕๖๙, หน้า ๑๒๙ — as read off the retained PDF image, and the 100/50 figures as re-verified by independent OCR of that page. | **Withdrawn.** The retained PDF is not the quota announcement: full PyMuPDF text-layer extraction shows an unrelated bankruptcy order (คำบังคับ คดี ล. ๒๓/๒๕๕๑, เล่ม ๑๑๕ ตอนที่ ๓๖ ง, ๕ พฤษภาคม ๒๕๕๑). pdftotext had returned 2 bytes of junk, which is why nobody could see the misfiling. The quota facts stand but rest on new bytes: the official Immigration Division Chiang Rai restatement page, re-pinned 2026-12-23 with `sha256_text` anchor; `gazette_verified` → false until a real gazette copy is retrievable. Title year also resolved: **ประจำปี พ.ศ. ๒๕๖๘**, issued ๒๖ กุมภาพันธ์ ๒๕๖๙. | Attaching the verbatim quote required actually extracting the retained file's text — the pin said the bytes were verified, extraction said they were the wrong document. |

## Process corrections — these are the more interesting ones

| date | what happened |
| --- | --- |
| 2026-11-29 | **A research pass reported gazette digests that could not be reproduced.** Three citations were confidently formatted and wrong. The pass also mis-paired document ids with notification titles. An adversarial review of that pass then *confabulated*: it told the researcher its own ids (128702–128705, 37565, 68852) were mis-paired and should be corrected. Re-hashing every file in-sandbox showed the researcher was right and **two of the reviewer's three corrections were false**. Nothing was changed on the reviewer's authority. Any digest that could not be re-read was demoted to `sha256_claimed` and labelled a report rather than integrity. |
| 2026-11-29 | **A citation to the wrong document.** `37563.pdf` was linked as the DTV notification. It is the 93-country 60-day visa exemption, whose หน้า ๒ is a country list that reads like a visa schedule if you skim it. The DTV is `37565.pdf`. Both the correction and the trap are now written into the record, and a test asserts the trap is documented so nobody re-introduces it. |
| 2026-11-29 | **A dead host was being cited as live.** `ratchaburi.immigration.go.th` now returns 403. The dependent `pr_*` cluster is flagged for individual re-sourcing instead of a bulk URL swap. |
| 2026-11-29 | **A live URL was called a soft 404 by this project.** The DTV Ankara page was reported dead; it works, and the query string (`?page=…&menu=…`) is required. The diagnosis was wrong and the correction stands in the data. |
| 2026-11-29 | **A Russian word shipped in the Thai interface.** The label for "Blocked" was `ติด блок`. No gate noticed, because the script check that exists covers Han/Kana characters only. It now covers Cyrillic, Greek, Arabic, Hebrew, Devanagari, Hangul and CJK in any shipped file, which is a direct consequence of this miss rather than a generic improvement. |
| 2026-11-29 | **HTML digests are not reproducible.** The same URL returned 97,132 B and then 97,272 B; a news article measured 146,358 → 146,303 → 146,161 B across three fetches. Any integrity claim over raw HTML was therefore partly theatre. Records were corrected to state what the digest actually covers, with `sha256_text` (normalised visible text) alongside, and the UI wording changed from implying the live page still matches to *"page drifts, digest covers our copy"*. |
| 2026-11-29 | **A typo in a Thai date was shipped in four places.** `วันที` instead of `วันที่`. A test now asserts the correct form is universal, which is a strange test to write until you have shipped the typo. |
| 2026-12-23 | **A correctly-reproduced digest can still be the wrong document.** `1700362.pdf` hashed exactly as pinned and passed every byte check for a month — because a hash proves you kept *a* file, not that the file *is* the citation. The misfiling only surfaced when the verbatim program forced a full text extraction of every retained source. Consequence: attaching the twelve quotes was also a corpus-wide re-read, and it is now the standing order for any quote work — extract before you trust a pin. |

## Still open, published rather than hidden

- Whether **food preparation** appears on the prohibited-occupations list for foreigners.
  The retained PDF has no usable text layer and there is no Thai OCR model available here.
- **Immigration Bureau Orders 145/2569 and 214/2569.** Reported amendments whose only
  supporting pages found are 120,498-byte identical JavaScript shells containing zero
  occurrences of "2569". Recorded as unverified, and the corpus does not rely on them.
- The **22 vs 26 August 2569** date conflict on the visa-exemption notifications. The conflict is
  retained in the notes instead of being resolved by picking the tidier value. (The third item this
  bullet used to carry — the **dual printing** of เล่ม ๑๔๓ ตอนที่ ๑๐๙ ก — was not a printing
  conflict after all: the "second reading" described bytes that turned out to be a mis-archived
  unrelated PDF, withdrawn 2026-12-23; see the corrections table.)
- The **ratchakitcha.soc.go.th copy of the B.E. 2568 quota announcement** — the official gazette
  typesetting is not byte-retained (the immigration.go.th upload links are dead, Wayback was
  offline); the record rests on the provincial restatement until a retrievable gazette copy lands.
- Fee figures for extensions of stay: `s_imm_fees` is read but not reconfirmed, so the
  numbers stay out of the corpus.
- `s_tceb` — nothing now depends on it; it needs retiring or re-citing.

## How to add to this file

While the working tree is private (D-18), send the correction to the address on the site. Once the
dataset is published, open an issue with the template `Correction`, or a pull request that changes
the rule. Either way a correction adds a dated entry here **and** marks the correction on the rule's
`note` — the pattern used by `w_def`, `c_ratio`, `pr_quota` and `dtv_convert`. A correction that only
lives in an inbox or an issue tracker is a correction nobody reads at the point of use.
