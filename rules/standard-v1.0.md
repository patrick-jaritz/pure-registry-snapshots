# PURE — Authenticity Standard v1.0

> **Document version:** 1.0
> **In force:** yes
> **Status:** in force from 1 January 2027 for every application from that date. Adopted by the management of PURE Media Certification GmbH (decision D-185) during the trial phase, without the 30-day public consultation of PS-GOV-04; the Fachbeirat's opinion is pending. The registry binds new applications and declarations to this version from its release in the system; a case pinned to an earlier version keeps it.
> **Supersedes:** v0.1, v0.2 and the v0.3 draft. Certificates already issued stay bound to the version they were issued under and are **not** re-labelled.
> **Canonical URL:** `/standard/v1.0` (and via API `GET /api/standard/current`)
> **Hash:** computed at runtime over this document's exact text and recorded on every attestation (`attestations.standard_version` + `standard_hash`).
> **Diff:** `GET /api/standard/v1.0/diff/v0.2` shows the line-level delta from v0.2.

---

## 1. Purpose

This Standard defines what PURE certifies, what every applicant discloses and how
the examination decides. Adherence to this Standard is the basis for issuance;
breach of its terms is a basis for revocation.

PURE certifies the **process** by which a work was made, the way an organic label
certifies how food was produced. PURE does **not** detect AI in a finished work and
never claims to: no tool can do that reliably. What decides is the applicant's
disclosure, the evidence of the process and the judgement of independent people.

The Standard is intentionally narrow. It does not police literary quality, factual
accuracy or editorial choices, only the **provenance of the human or non-human
labour** that produced the work.

### 1.1 · Principles of interpretation

Where this Standard is ambiguous, it is read in favour of *disclosure over
concealment*, *the reader's ability to verify over the applicant's convenience*, and
*the narrow reading of what the seal claims*. A certificate says nothing about
literary quality, factual accuracy or editorial choice, nothing about the quality of
a company or the effect of an advertisement, and nothing about whether a work is free
of third-party rights.

### 1.2 · Scope

This Standard covers **works**: texts, books, journalism, images, audio, video and
the other work types the registry offers at application. Campaigns, services and
organisations are not covered by this version; any certification of them is governed
by its own programme and is not a certificate under this Standard.

---

## 2. What PURE certifies: one category

PURE certifies works in exactly **one** category:

| Display (DE) | Display (EN) | `declared_category` |
|---|---|---|
| **Maßgeblich menschlich** | **Substantially human-made** | `human_authored` |

**Principle: AI may help a person; it must not do the actual work.** A work is
substantially human-made when people had the idea and the concept, people did the
core work of the work type and took the creative decisions, and every part an AI
generated is subordinate, disclosed and evidenced.

There is no partial badge, no score, no percentage and no grading within the
category. A work either meets the four audit questions of § 2.3 or it is not
certified.

### 2.1 · Help on the human work (guideline)

The following uses are **help** on work a person did. They are examples, not a closed
list; the auditors judge comparable uses by the same rule of thumb.

- Spell-checking and grammar-checking of text the human composed
- Style suggestions accepted or rejected **per clause** by the author, and smoothing
  of **individual sentences** the human wrote, each checked by the author, where
  content and structure stay the author's
- Single-word or short-phrase machine translation of a quoted foreign source already
  in the work
- Keyword extraction or full-text search across the author's own notes
- OCR / handwriting-to-text conversion of the author's own manuscripts
- Reference look-ups and bibliographic search **returning links the human then
  reads**
- Image background removal, colour correction, exposure normalisation, format
  conversion, **denoising and resolution upscaling** of photographs the human captured
  or lawfully licensed
- Removing noise and interference from the author's own audio recordings
- Auto-generated alt-text, **reviewed and edited by the human author before
  publication**
- Audio-to-text transcription of the author's own voice recordings, where the human
  then edits the transcript into the work

**Not help:** whole paragraphs, passages or a text drafted from keywords; generative
fill, outpainting, object insertion or object removal in an image; any content an AI
produced that was never in the human version. These are AI-generated parts (§ 2.2).

**Rule of thumb for borderline cases:** *did the human version exist before the AI
intervened, and does it keep its content and structure?* Then it is help.

Help beyond plain spelling and grammar checks is disclosed in the questionnaire
(tools table, field `editing_assist`, § 4). It owes no evidence and never decides the
result on its own.

### 2.2 · AI-generated parts

Every part of the result that an AI generated is ticked in the questionnaire and
receives a colour from the auditors:

- **Green**: help on the human work (§ 2.1).
- **Yellow**: AI generated a **subordinate** element that is not the core work, for
  example a narrator's voice over the author's own text, or clearly named minor parts.
  Certifiable when P1, P2 and P4 are clearly met. A yellow part is named on the
  public verification page as a disclosed field.
- **Red**: AI generated the core work, or a part that carries it. Not certifiable.

Yellow never covers the core of the work.

### 2.3 · The four audit questions

Two independent auditors each answer four published questions, each with a reason of
at least one sentence:

- **P1** Did the idea and the concept come from people?
- **P2** Did people do the core work of the work type and take the creative
  decisions?
- **P3** Are AI parts subordinate, disclosed and named on the verification page?
- **P4** Are the statements plausible and evidenced?

An approval needs four yeses and no red part. An auditor who answers any question
with no, or marks a part red, cannot approve.

### 2.4 · What the category is about: scope within the work

The category describes the **expressive content of the work itself**: the text of a
book or article, the frames of a photo essay, the footage of a film. Two things are
deliberately outside it:

**Packaging and cover art.** A cover, jacket or promotional image is a publishing
decision, not authorship, and different editions of the identical text routinely
carry different covers. AI-generated cover or packaging art is therefore
**disclosed** (`cover_art_gen`) and shown on the certificate, but it does not decide
the result.

**Who the human was.** This Standard certifies that people made the work, not *which*
people. Ghostwriting, collaboration, work-for-hire and pseudonymity raise attribution
questions, not AI questions, and the seal makes no claim about the name on the cover.

### 2.5 · Material from others

A work may contain material its applicant did not make: bought stock images,
commissioned photos, licensed music, graphics, texts or footage by third parties.
Such material is part of the work and is held to the same standard as the rest of it:

1. **Disclosed with its origin.** The applicant states what the material is, where it
   comes from (supplier, agency, image or licence number, link) and what they know
   about how it was made.
2. **The supplier signs nothing.** The applicant's attestation covers the whole work,
   including what they bought or commissioned, to the best of their knowledge. A
   supplier's own statement is evidence, not a second attestation.
3. **The source is enough where files may not be passed on.** Where a licence forbids
   passing on the files, the auditors are given the source (link, image number,
   invoice) instead of the material.
4. **The material itself must be substantially human-made.** Material an AI generated
   is an AI part of the work like any other (§ 2.2). Material whose origin cannot be
   stated at all does not meet P4 until it is clarified.

The answer about material from others is read by the auditors only; nothing on the
certificate or the verification page changes because of it.

### 2.6 · Not certified

PURE does **not** certify:

- works whose core an AI generated (red, § 2.2), including works where a person only
  cleaned up AI output
- anonymous works (a named natural person must attest)
- works whose authorship is genuinely disputed at the time of application

### 2.7 · Former categories

Up to v0.2, and in the trial under the v0.3 draft, PURE also issued certificates in the
categories `human_assisted` and `human_led`. They are no longer issued. Certificates
issued in them stay valid under the version they were issued under; their signed value
does not change, and they are shown as "(former category)" / "(frühere Kategorie)".

---

## 3. Identity assurance is a separate axis

The category (§ 2) says how the work was made. The **assurance level** says how
strongly the applicant's identity is verified. They are two different facts and are
never expressed with the same label:

- **AA**: the applicant is a registered account holder who signed the attestation.
- **AAA**: in addition, the applicant's identity was verified by an identity
  procedure.

No identity procedure is offered today, so certificates are issued at **AA**. Where an
identity procedure is introduced, it is a rule-based attribute shown beside the
category, never merged into its name.

---

## 4. Disclosure profile (`ai_disclosure`)

Every certification records a structured disclosure profile. Each field is `true`
when the applicant disclosed that use. The profile is part of the signed certificate.

| Field | Meaning |
|---|---|
| `text_gen` | AI generated text that appears in the final work |
| `translation_gen` | AI generated the published-edition translation |
| `image_gen` | AI generated images that appear in the final work |
| `code_gen` | AI generated code that appears as content (not as authoring tool) |
| `audio_gen` | AI generated audio or music in the final work |
| `voice_clone` | AI synthesised or cloned a human voice in the work |
| `video_gen` | AI generated moving-image content in the final work |
| `cover_art_gen` | AI generated the cover, jacket or packaging art (§ 2.4) |
| `editing_assist` | help on the human work beyond spelling and grammar (§ 2.1); disclosed only |
| `research`, `translation`, `planning`, `analysis` | used by the yes/no questionnaires before this version; kept so older certificates stay readable |

The profile is **derived by the registry** from the questionnaire answers (§ 5). A
field map sent by a client is never authoritative. An unanswered question is never
read as a "no": an incomplete questionnaire is refused.

---

## 5. Questionnaire and evidence

### 5.1 · One questionnaire for every work type

Every application answers one questionnaire (`universal.v1`) in the applicant's own
words: the work, the people involved and their roles, material from others, the idea
and the concept, the human working steps, the programs with AI functions and what
they were used for, the parts an AI generated (or an explicit "none"), the creative
decisions, who checked the result and takes responsibility for it, and the documents
that show how the work was made. The wording and character limits are published
(`docs/questionnaire-universal.md`).

The questionnaire prepares the examination by people. It never decides on its own,
and nothing is refused automatically because of an answer. An answer that is too long
is refused, never cut.

Applications answered on the yes/no questionnaires per medium before this version keep
their questionnaire and the rule of the version they were pinned to.

### 5.2 · Evidence of the process

Every application backs its **process**, whatever it discloses:

- a description of how the work was made, and
- at least one labelled process document (drafts, version history, raw files, project
  files, sketches, recordings or comparable), or a written reason why none exists.

In addition, **every disclosed AI part owes evidence** of that part (for example the
prompt history, the original before the AI step, a content-credentials manifest). Help
(§ 2.1) needs no evidence.

Evidence is seen by the auditors of the case only. It is never published.

### 5.3 · Cryptographic and watermark signals

Where an evidence file carries C2PA Content Credentials or other signed provenance
data, the registry reads them. If they report AI generation for a part the applicant
did **not** disclose, the case is flagged for **deep audit** and cannot be issued until
the contradiction is resolved (the part is disclosed and judged, or the evidence is
replaced). Credentials that report AI only for parts the applicant disclosed are no
contradiction.

The absence of Content Credentials is informationless: most upload pipelines strip
metadata, and a missing manifest never penalises an applicant.

Watermarks of AI vendors (for example SynthID) are at most an **optional hint** to the
auditors that can prompt a deeper look. They are never a criterion for issuance or
refusal and never a label on the certificate, the seal or the verification page. A
missing watermark proves nothing.

---

## 6. Examination and decision

1. **Two independent auditors** examine every case and answer the audit questions of
   § 2.3 with reasons and a colour per disclosed AI part.
2. **Majority of two.** Two approvals certify; two refusals refuse. If the two
   auditors disagree, a **third auditor** who has not seen the case decides. The
   Fachbeirat never decides a case at first instance.
3. **Separate decision.** The certification decision is taken by a person who has not
   examined the case. That person confirms that the examination is complete and the
   process plausible, and the decision is recorded with date, decider and reasons.
4. **Findings for the applicant.** Every refusal and every request for more
   information states findings the applicant can act on.

PURE orients itself on selected principles of ISO/IEC 17065 and is not accredited.

---

## 7. Attestation

Every certification requires an attestation signed by the applicant. It records:

- the exact version of this Standard (`attestations.standard_version` +
  `standard_hash`)
- the exact Mark Usage License version accepted
- a timestamp, IP and identity reference
- a SHA-256 hash of the canonical attestation statement

The applicant attests that the disclosure and the answers are complete and true to the
best of their knowledge, and undertakes to keep the process documents for five years.
False attestation is a basis for revocation (§ 10).

---

## 8. Public registry and seal

A certificate appears in the public registry at `/v/<cert_id>` with:

- the certificate ID and current status (`valid` / `revoked`)
- the category "Maßgeblich menschlich" / "Substantially human-made" and the assurance
  level (§ 3)
- the work type and the work's fingerprint (SHA-256 of the canonical text content)
- for image, audio and video works: the SHA-256 of the work file, computed in the
  applicant's browser; the file itself is not transmitted. Anyone holding the file can
  recompute it and compare it with the signed value
- the disclosed AI parts in plain language (not a score)
- issuance timestamp and ledger position
- the Ed25519 JWS for offline verification
- a link to the exact Standard version and Mark Usage License version under which the
  certificate was issued

The registry never publishes personal data of the applicant (identity, IP addresses,
evidence file names, signer details) on the verification page unless the holder chose
to show their name.

The machine value `human_authored` is data, not display copy, and is never localised.

---

## 9. Ongoing confirmation by the holder

Certificates **do not expire.** There is no certificate term.

Every **two years**, counted from issuance, the holder is asked to re-confirm that the
certified work is unchanged within the meaning of § 9.1. The confirmation is a
**re-attestation by the holder**, not a verification by the registry: PURE holds only
fingerprints of the work, not the work itself. Where the holder supplies the content
again, the registry compares its fingerprint and shows a divergence.

A completed confirmation is recorded in the ledger, and the verification page shows the
date of the last confirmation, or that a confirmation is overdue. Non-response causes
no automatic status change. Any sanction for non-response is governed by the
governance documents and decided separately.

### 9.1 · Changes after certification

A certificate describes the version of the work that was examined. Its fingerprints
bind it to that exact version: any change, even a single character, gives a different
fingerprint, and that alone says nothing about how the work was made. What decides is
whether the change touches what the auditors judged.

**No new examination is needed** when the content the auditors judged stays the same,
for example:

- corrections of spelling, punctuation and typing errors, and of single facts (a date,
  a name, a figure) in single places;
- typesetting, layout, page format, image size or a new file format of the same
  content, including print and e-book editions of the same text;
- a new cover or new packaging (§ 2.4); AI involvement in it is still disclosed;
- metadata, imprint, blurb or price;
- removing parts, as long as what remains was examined.

The seal may then be used on the changed version. The certificate keeps naming the
examined version.

**A new examination is needed** when something the auditors judged changes, for
example:

- new or rewritten passages, chapters, images, scenes or tracks beyond single
  corrections, or a new edition with substantial revision;
- a new translation, or an adaptation into another medium (an audiobook of a book, a
  film of a script): the new performance is new core work;
- any new AI part, or a use of AI other than the one disclosed;
- core work by people other than those named, or new material from others (§ 2.5).

Rule of thumb: *would an honest answer to the questionnaire, or the evidence, now be
different?* Then it is a new examination. The changed version is submitted as a new
work and receives its own certificate; the existing certificate stays valid for the
version it names. Using the seal on a version that needs a new examination is use on a
work other than the certified one.

**Works certified before publication.** The holder compares the published version with
the certificate on the public page *Werk prüfen* (`/registry/werk-pruefen`). A match
shows it is the examined version. After any change there is no match; the holder then
checks the two lists above and, in doubt, asks PURE before using the seal.

---

## 10. Revocation

The registry may revoke a certificate when:

1. a new fact shows that the attestation was false (for example an undisclosed AI part
   that carries the work);
2. the holder requests revocation;
3. a court of competent jurisdiction orders revocation;
4. the holder's licence to use the PURE mark is terminated under the Mark Usage
   License.

Revocation is a **registry signal**, not a content takedown. The work continues to
exist; the certificate is marked as revoked in the public registry, with an immutable
ledger entry recording the reason and the time.

---

## 11. Amendments

Future versions of this Standard are published at new versioned URLs. **Certificates
remain bound to the Standard version they were issued under.** A change to the Standard
does not change existing certificates. Each new version publishes a line-level diff
against the prior version at `GET /api/standard/<new>/diff/<old>`.

A holder may have an unchanged work examined again under a newer version
(recertification); it is a new examination and, if passed, a new certificate.

---

## 12. Changes from v0.2

1. **One category instead of two.** PURE certifies only "Maßgeblich menschlich" /
   "Substantially human-made" (§ 2). The former categories are no longer issued (§ 2.7).
2. **People decide, by published questions.** Four audit questions (P1–P4) with reasons
   and a colour per AI part replace the fixed category rule (§ 2.2, § 2.3).
3. **One questionnaire for every work type**, in the applicant's own words (§ 5.1).
4. **Every application backs its process**, not only disclosed AI uses (§ 5.2).
5. **Material from others** is held to the same standard (§ 2.5).
6. **Category and identity assurance are separate** (§ 3).
7. **C2PA contradicts only what was not disclosed**; vendor watermarks are only a hint
   (§ 5.3).
8. **Majority of two, third auditor on a split, separate decider** (§ 6).
9. **Work type and work-file fingerprint** on the certificate (§ 8).
10. **Ongoing confirmation and changes after certification** (§ 9).

---

## 13. References

- [C2PA · Coalition for Content Provenance and Authenticity](https://c2pa.org/)
- [IPTC Photo Metadata digital-source type codes](http://cv.iptc.org/newscodes/digitalsourcetype/)
- [RFC 8032 — Ed25519 Signature Scheme](https://datatracker.ietf.org/doc/html/rfc8032)
- [RFC 7515 — JWS](https://datatracker.ietf.org/doc/html/rfc7515)

---

## Responsible for this Standard

| | |
|---|---|
| **Technical responsibility** | Patrick Jaritz, Technical Lead |
| **Legal responsibility** | Silvia Wirnsberger, Managing Director |
| **Release** | Management, PURE Media Certification GmbH |
