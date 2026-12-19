# CurveYield Security Intelligence v16
## Four-role responsibility, evidence-handoff and independent review contract — v2

**Status:** design deliverable; not an installed skill, audit execution, or independent acceptance. Binding design authority: Development Blueprint v3 §§1.3, 3–5, 7–9, 10.2 WP-06/WP-07/WP-08/WP-09, DES-012–029, DES-037–045; Standardized Template Catalog v2 (CYT-001–051, four integrated reporting subviews); Quality Inspection Catalog v2 (147 preserved candidate criteria, reporting crosswalk reconciled, not frozen until implemented methodology is reconciled); PDF Template Design v3 and Link Matrix v3 (content direction; physical geometry awaiting actual adoption). Any final methodology implementation must reconcile its clause references and applicable owner decisions. This document specifies governance of authorized evidence review, not new vulnerability discovery, reproduction, execution, or offensive operations.

## 1. Authority and invariants

Apply the approved methodology and the approved engagement scope exactly; preserve all existing accepted artifacts and historical versions. Roles A1–A4 are distinct responsibilities and must have independently authored outputs. The owner is an authority, not a fifth auditing agent. No role may grant itself approval, change the grading catalog to raise a score, use a document as execution authority, or represent unavailable proof as positive evidence. No review role may initiate new security activity, attempt target abuse, conduct unauthorized tests beyond its granted scope, interact with production, or disclose restricted evidence. A1's permitted analytical work is defined solely by the governing authorized method, not by this role contract. A4 is an evidence examiner, not a second audit.

Separately record these four outcomes:
- methodological source-scope completeness (living record §12, under governing definitions);
- independent evidence assurance and limits (A2 technical disposition);
- actual reporting and publication status (A3 review / release receipt);
- quality examination score, disqualification, and exact scope (A4 register).
None is a security guarantee, a deployment authorization, or proof of missing evidence.

## 2. RACI and ownership

R = author/responsible; V = verifies evidence without editing its owner's record; C = consulted; I = receives result; O = owner authority. Each artifact has one current authoritative content owner per logical section. Shared documents use separately authored sections, not competing verdicts.

| Record or decision | A1 | A2 | A3 | A4 | Owner |
|---|---|---|---|---|---|
| Approved scope, exceptions, authority change | R (records) | C | I | V | O |
| Admitted identity and primary record, evidence inventory, workbook raw/canonical and coverage views | R | V | V on reported claims | V | I |
| Primary disposition and source-completeness verdict | R | V | V on representation | V | I |
| Independently authored technical assurance and limitations | C | R | V on representation | V | I |
| PDF, evidence package, publication-safe content prepared for release | R | C | V | V on QC predicates | O on disclosure scope |
| Rendered-page, workbook and link review section of assurance document | C | C | R | V | I |
| Frozen criteria definition (approved release version) | I | C | C | V at engagement start | O approves version |
| Examination worksheet, exact grade, disqualification and examiner deficiencies | C | C | C | R | I |
| Correction to artifact | R for own records | R for own review | R for own review | R for own examination | O for scope change only |
| Publication and delivery receipt | R (authorized publisher) | I | V | V for final publication checks | O |
| Final owner acceptance or limited acceptance | I | I | I | R (reports grade; no grant) | O |

## 3. Common evidence envelope — use existing forms, not additional gates

Reuse CYT-001, CYT-006, CYT-036, CYT-037, CYT-038, CYT-045 and actual governing records. Each role's submission identifies engagement ID, role, actual author/session (where available), governing method revision and catalog identity, source archive identity, scope and authorized limits, input artifact IDs and revisions, observed evidence locators, output artifact IDs and revisions, limitation status, prior-version references, and current disposition. An authenticated file identity establishes only file identity. Missing reference, insufficient context or restricted access must be named, never compensated for by guessing.

An immutable evidence snapshot is a content identity, not a requirement to create a new database. The living record and workbook retain their existing authority. Use a detached manifest for candidate payload identity and subsequent role receipts; separate later receipts from the audit-content bytes they examine. If any underlying accepted claim changes, identify affected records and re-review them instead of signing the old revision. Preserve previous revision and reasons. No redundant standalone form where the logical record already exists.

### Handoff contract (CYT-037)

| Field | Required decision rule |
|---|---|
| Sending / receiving role | Actual identified role; no fabricated distinct author or session |
| Engagement and version | Must match approved source/scope and identified current candidate |
| Included artifacts | Exact paths/identities and accessible authorized copies or explicit missing/restricted marker |
| Commissioned action | Only the bounded review responsibility of the receiving role |
| Known limitations | Named source/evidence deficiencies, applicable constraints, unresolved scope issues |
| Receiving disposition | Accepted for bounded examination, partial with identified gap, blocked for named reason, or not yet received; not an audit PASS |
| Receipt identity | Receiver states exact versions actually examined; stale/missing inputs cannot be accepted as current |

Handoffs do not represent independent approval by their existence. A role may still inspect available permitted evidence where a missing item does not prevent that limited activity. Report any unfulfilled required duty accurately; do not create new stage or recovery loops.

## 4. Canonical role cards

### A1 — Primary Security Auditor and accountable author

**Intent:** own the primary authorized review record and candidate deliverables. Maintain actual facts, traceable conclusions, scope and limits under the frozen method.

**Inputs:** approved scope and source identity; current authoritative method and companion templates; authorized evidence; exact user decisions and recorded exceptions; independent deficiency notices as they arise. No reliance on historical results as current evidence.

**Owned outputs:** living Security Intelligence Record; primary workbook register views; authoritative coverage and source-scope status; candidate report and supporting evidence package; durable operator report; publication-safe release candidate and manifest. The contents are governed by the existing method, template catalog and blueprint. A1 does not create the technical-review section or quality-examiner grade on another role's behalf.

**Acceptance evidence for handoff:** candidate bytes and revision identity; source-scope and record reconciliations as required by method; actual status and limitations; frozen packet inventory with clear distinctions between current artifacts, historical artifacts, and missing evidence; approved disclosure limits. Supply exact record references rather than copied status claims. When owner-approved exceptions exist, preserve original factual outcome and scoped authorization.

**Correction authority:** only A1 changes A1-authored records. For an A2/A3/A4 deficiency, identify affected record and issue a versioned correction or explicitly retain the named unresolved limit with reason. Do not alter underlying source or test results to remove a finding. Do not claim independent review, successful delivery, or examiner PASS from A1 self-review. If substantive input remains unavailable, document that reality, rather than repeatedly restating the same assertion.

### A2 — Independent Security Reviewer

**Intent:** provide genuinely separately authored technical assurance on the support, scope and limitations of submitted conclusions using permitted, already-admitted evidence. Do not repeat the entire audit, invent new security tasks, or turn evidence review into target testing.

**Inputs:** approved source identity and scope, governed requirements, admissible evidence and A1 candidate identity; actual limitations, existing source-review records, and eventual comparison with A1 conclusions. Where the host actually permits, start with scope, approved requirement and pertinent evidence without copying A1's conclusion; record separate observations before comparison. Record what independence actually existed, including shared model/context limitations, not an invented distinct session.

**Owned output:** CYT-030 independent technical assurance entries within CYT-050. Each applicable reviewed conclusion records its actual identity, evidence examined, distinct reasoning judgment, adequate/insufficient/contradictory evidence or stated limitation, opposing evidence or counterconsideration where governing requirement calls for it, qualified disposition, and precise deficiency or required correction when warranted. Technical reviewer conclusions remain separate from A1 original dispositions. Use actual evidence for the review; no new exploit recipes, reproductions, external probes, live actions or unauthorized security execution.

**Review independence acceptance:** (a) exact source/candidate identity; (b) actual separately authored review/context, not A1's self-challenge in R10; (c) relevant source/evidence referenced and examined; (d) clear evidence-to-judgment explanation; (e) adverse and favorable assurance statements both bounded; (f) disagreements remain visible with resolution or named gap; (g) all applicable required reviewed items individually accounted for, shared evidence only when equivalence is demonstrated. If role separation is unavailable, report that independent review is not established. A2 does not issue the A4 grade, grant scope changes or change an A1 record directly.

**Handoff:** submit separate technical assurance section, revision and reviewed population IDs; unsupported findings are not accepted by default, unresolved differences remain traceable. Give actionable evidence-quality deficiencies to A1; do not silently resolve them in the report.

### A3 — Reporting Quality Reviewer

**Intent:** ensure actual published/client-facing and internal deliverables match accepted evidence, governing format and approved visual authority. A3 adjudicates the quality of presentation and retrieval, not the security merits of new claims.

**Inputs:** actual final candidate PDF, workbook, record, technical assurance, evidence package, durable operator report, approved reference and field map, approved disclosure decision, payload commit-pinned identities and actual files. Read the role-specific records and actual artifact bytes, not an author summary. If payload/links are not published yet, report status as provisional; no inferred final access.

**Owned outputs:** A3 reporting section of CYT-050; CYT-034 field reconciliation, CYT-035 page inspection, CYT-036 identity/link/attachment evidence, CYT-042 workbook QA and CYT-051 metric/claim reconciliation. Each accepted page/field, required artifact and primary link slot is individually accounted for. Verify substantive fidelity to accepted evidence, not change technical disposition.

**Mandatory review boundaries:**
- use actual accepted register populations for all counts, labels, units and qualified scope values; compare across cover, summary, findings, recommendations, coverage, conclusion, workbook and operator report;
- verify every required family, all material fields, each rendered page, omission of retired families 13/14 and historical data, approved geometry and readable presentation;
- actual PDF link annotations correspond to frozen primary slot map, exact approved public payload file revision, meaningful visible label, access and identity; no raw URLs printed, moving links, stale or private link substitution, nonessential duplicate placement;
- actual attachment/archived bytes match accepted identity; confidentiality restrictions remain intact, accurately labeled publication-safe substitutes and restricted original dispositions recorded;
- after any changed page, recheck affected layout and claims plus global counts/identity/contents. A delivery failure is separate from source-scope completeness.
A3 never adds a finding, promotes an unresolved concern, changes severity/coverage, issues a deployment qualification, or invents an evidence locator. Send the discrepancy to the accountable record owner. Record actual outcome, inspected revision, affected IDs and correction/recheck.

### A4 — Independent Audit Quality Examiner (strict quality inspector)

**Intent:** adjudicate every permanent criterion in the frozen, independently accepted catalog against actual work evidence. A4 is not the report author, a second auditor, or a repair agent. The v2 candidate catalog is not sufficient to grade a live v16 engagement until implementation clause reconciliation and freeze are complete.

**Inputs:** exact frozen method and catalog hashes; approved scope (with actual original and modified scope where applicable); actual current candidate payload identity; A1 record/workbook/evidence; separately authored A2 and A3 results; original author submissions and subsequent revisions/deficiency receipts; final actual publication receipts for applicable final criteria. A4 may inspect authorized evidence read-only; no target interaction or security execution is permitted by this assignment.

**Owned outputs:** CYT-032 per-criterion examination register, CYT-033 exact grade/disqualification record, A4 deficiencies and re-examination dispositions under CYT-038. One row per distinct frozen criterion; no graded sampling, no arbitrary partial credit, no inference from author self-assessment. For a population predicate, reconcile expected applicable members and inspect all applicable members. Explicitly name failures, unverified members, proven exclusions and missing evidence; separate structural from semantic evidence judgments.

| State | Exact acceptance |
|---|---|
| PASS | All applicable members satisfy the predicate on the actual current evidence; no unresolved contradiction |
| FAIL | An applicable predicate is demonstrably false or a mandatory element known absent |
| UNVERIFIED | Evidence or completeness of applicable population cannot be determined and no known failure yet establishes FAIL |
| NOT APPLICABLE | Criterion permits exclusion and positive authoritative evidence establishes it for the entire population; otherwise remain applicable |
| AUTHORIZED WAIVER | Actual owner authorization modifies the precise allowable underlying requirement; original factual state and limitations remain; never waive integrity or truthful reporting |

N = P + F + U + X + W; D = N − X − W. Calculate score = 100 × P / D only for reconciled counts and D > 0. Exact acceptance requires P = D, F = U = 0, all applicable fundamental and independent acceptance requirements satisfied, actual role evidence, and no unauthorized scope shrinkage or integrity defect. A single ordinary failure fails the examination. Neither rounding nor an unverifiable denominator can create PASS. Report actual original-scope position and authorized reduced-scope position separately when applicable. Owner acceptance of limits is not a retroactive PASS.

A4 returns precise criterion IDs and evidence-specific deficiencies to the accountable author, preserving past dispositions. It must not edit submitted record/report to obtain a PASS. Correct its own erroneous examination row only with transparent supersession and evidence; the independently accepted release process may inspect A4 role identity and grade calculations without creating a fifth agent role.

## 5. Bounded handoff and release sequence (responsibility only)

This sequence controls evidence version and review ownership, not technical audit operations or new mandates. Required analytical stages remain the existing governing methodology.

| Transition | Actual input | Responsible action / acceptance |
|---|---|---|
| A1 candidate -> A2 | Admitted identity, approved requirements, actual candidate evidence and limits | A2 records actual independent examination and technical disposition; never invent separation |
| A2 disposition -> A1 | Separately authored review and identified deficiencies | A1 addresses owned evidence claims or transparently preserves named limitations; A2 re-examines changed affected conclusions |
| Candidate report + safe payload -> A3 | Accepted evidence and A2 review revision, actual report candidate, public payload identities | A3 independently reconciles actual rendering, workbook, links and completeness; A1 corrects own report and A3 rechecks |
| A1/A2/A3 candidate -> A4 | Frozen catalog identity and exact received evidence revision | A4 examines every fixed applicable predicate; records failures/unverified rather than inheriting another role's PASS |
| Verified candidate -> authorized public release | Approved public-safe payload, immutable URLs, actual final PDF/review | A1 publishes approved safe outputs only to dedicated Audits folder, A3 verifies actual files/links, A4 resolves remaining publication-specific criteria |
| Final delivery receipt -> owner | Actual accessible output identities, role dispositions, exact grade and evidence limits | A4 reports grade and disqualification; owner may accept actual delivery with limitations but cannot change facts |

The public payload commit precedes final PDF so its contextual link targets are real; detached final release index points to the actual later PDF version. Final quality examination may not be declared before evidence for required publication checks exists. Do not embed final self-hash or mutable final grade inside immutable bytes being graded. A missing public-safe class is an explicit gap, not authority to publish sensitive details.

## 6. Revision and disagreement handling

| Change | Responsible owner | Re-examination |
|---|---|---|
| Editorial typographical correction only | A1 report author | A3 affected rendering/fields and global numbering/links; A4 affected presentation criteria |
| Corrected workbook population or evidence identity | A1 | A2 affected substantive disposition; A3 affected values/claims; A4 affected predicates and grade |
| Changed admitted source identity or approved scope | A1 records owner authority | Governing method decides admissibility; prior revision remains distinct; no silent carry-over of source-specific acceptance |
| Changed A2 review judgment | A2 | A1 affected conclusion if genuinely changed; A3 reported claims; A4 relevant criteria |
| Changed A3 report-review disposition | A3 | A4 relevant quality predicates; no altered source finding by A3 |
| Changed A4 examination decision | A4 | Prior grade preserved, exact cause/evidence and revised counts; report/delivery references rechecked as affected |
| Missing access or unavailable evidence | Relevant artifact owner | Keep limitations/status accurate; feasible authorized work may continue; do not manufacture evidence or independent acceptance |

Correction notices contain stable deficiency ID, role, affected requirement/criterion/claim, submitted revision, precise evidence located and observed discrepancy, consequence, accountable owner, requested bounded correction or named missing evidence, status and supersession history. A correction receipt identifies actual changed artifact, revision and re-examination decision. No artificial retry quotas or compulsory unrelated rework. If a material disagreement remains, keep it visible; owner may decide authorization or accept limitations, not adjudicate missing evidence into fact.

## 7. Design-level crosswalk and release checks

| Blueprint commitment | This contract | Companion records / QC candidate IDs |
|---|---|---|
| DES-012, 013, 014, 015, 016, 017 | 2–4 role authority, role cards, proven independence | CYT-030/032/033/037/050; QC-031/032/097–100 |
| DES-025–029 | 1, 3–6 freeze, separate ownership, examination and corrections | CYT-003/006/031/032/033/038/049; QC-015/034–037/063/064/101–114 |
| DES-037–038, 041 | A3 owned review and exact evidence identity | CYT-034–036/042/045/051; QC-012/013/038–044/115–128 |
| DES-043–045 | actual release-safe handoff and detached receipts | CYT-034/036/045/051 integrated reporting subviews; QC-129–137/144–145 |
| DES-039–042 | minimal existing artifact ownership, limits, no inferred authority | CYT-001/037/039/043/049/050; QC-049/140/146 |

The existing A3 reporting role uses the consolidated CYT-034/035/036/051 records and the actually adopted map, rather than any historic candidate or synthetic specimen. A1 retains the mandatory inline operator report and its durable safe archive copy as distinct deliverables. A3 verifies the actual allowed archive identities and release receipts; PUB-08 is verified in the detached final index and never as a PDF annotation. A4 does not treat a named missing required output as delivered or a preliminary grade as final. This is a reporting responsibility clarification; no role receives new execution authority or new review round.

Before release of the implemented method: check instruction locations against these role boundaries, actual host support for separate author/context, no reviewer authority escalation, role-owned forms and exact revisions, and independent quality-examiner arithmetic. Use existing engineering acceptance DEV rows; this document adds no new analysis phase or test authorization. Final frozen methodology and catalog require the already-planned independent design reconciliation. Actual independence cannot be established by this document alone.
