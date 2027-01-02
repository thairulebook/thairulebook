# Editorial policy

This page states how the corpus is made, checked and corrected. It exists so a reader — human or
machine — can judge the material without taking our word for it.

## What this project is

Thai Rulebook is a **rule-level, source-dated reference**: for each question it records what the
published instrument says, which source was opened, and on what date. It is **not legal advice**
and does not decide anyone's case. An officer's discretion, unpublished internal practice and
individual circumstances sit outside any reference work; where the corpus cannot tell binding text
from settled practice, it says so in the status field.

## Status vocabulary

Every rule carries a status (`published`, `discretionary`, `unverified`, `negative`) and a
confidence. The definitions — including why *documented absence* is its own category — are in
[the corpus method](corpus.md). Results are worded as **research results for a profile, as of a
date**, never as verdicts.

## Review cadence

- Nationality-conditioned lists and exemption tables are re-checked **quarterly**.
- Gazette publication dates versus operative dates are watched **monthly**.
- Every check is logged in [the changelog](changelog.md) with its date and what it touched,
  including checks that found nothing. A review that leaves no trace did not happen.

## Corrections

Corrections arrive through the **public issue tracker** or **corrections@thairulebook.com**. Both
feed one public ledger, [corrections.md](corrections.md). Nothing is edited silently: if a line
changes, the change is recorded with the reason and the date. We do not delete a corrected claim
without saying what it used to say.

## Reader correspondence

The project does not take case intake by email and does not store reader details. A message that
describes someone's personal situation gets, at most, a pointer to the relevant rule page and a
suggestion to file it as a public correction if it contains a factual error about the corpus.
Write to **contact@thairulebook.com** for anything else.

## Methodology, in one paragraph

The corpus is built and maintained by one anonymous maintainer. That is a deliberate choice, not a
shortcoming to be explained away: **verifiability replaces biography.** Every claim carries its
source and retrieval date; the evidence bytes and their hashes are described in
[sources.md](sources.md). Authority here means "you can check this line against the instrument",
not "trust the person who wrote it."

## Collection and privacy

By default the application transmits nothing: no analytics script, no fingerprinting, no cookies,
no third-party request from a shipped page. Traffic is counted only by a cookieless Cloudflare Web
Analytics beacon that loads *after* a visitor opts in, and never before — so the no-request property
is the state of every page until a person chooses otherwise, and revoking that choice restores it.
The hosting layer logs requests server-side as any web server does. That boundary is enforced by
build gates and a scoped Content-Security-Policy, not by promise alone.

## Machine-readable surfaces

`llms.txt`, the dataset export, per-rule pages and structured markup exist so developers and
answer-engine retrieval can read the corpus accurately. They are **tooling for verifiers, not a
distribution channel** — their value is that a citation resolves, not that a model repeats us.

## Freshness wording

When the corpus carries a dated, effective-date-aware source for a change before that change takes
effect, the correct statement is: *the corpus carried a dated source before the change took
effect.* It is never "we predicted it". A reference work that reads ahead of effective dates is
doing its job; claiming foresight is not that.

## Translation

The interface chrome is bilingual (English/Thai); the rules themselves are **not translated**. A
legal summary in a second language is a second document to keep in sync and to defend; the corpus
keeps one authoritative wording per rule, with the source language named.

## Legal posture

The corpus states what instruments say. It makes **no claims about the conduct or motives of any
person, office, or agency** — no accusations, no insinuations, no characterisation of officials.
Defamation provisions (Thai Penal Code ss. 326–327) and the Computer Crime Act apply to
publication; the standing disclaimer mitigates, but the content discipline is what protects: if a
sentence cannot be written as a citation of dated text, it does not get written.
