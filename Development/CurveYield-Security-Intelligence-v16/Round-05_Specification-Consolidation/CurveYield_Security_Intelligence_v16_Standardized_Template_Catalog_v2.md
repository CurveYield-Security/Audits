# CurveYield Security Intelligence v16 — Standardized Template Catalog — v2

**Design companion:** CurveYield_Security_Intelligence_v16_Development_Blueprint_v3.md — SHA-256 2c969c4ca52a8645aa8ce27983a7d4a7f7f97d1f3bbf9762242d7572162be2ca.

**Status:** Copy-ready proposed template specification and integration bundle; not installed plugin functionality, not an audit, and not a full frozen QC catalog. The existing v15 living-record template (SECURITY_ANALYSIS_RECORD_TEMPLATE_v9.md), current governing skill and manual PDF companion remain controlling before integration. Preserve applicable requirements and reconcile any current revision difference. Owner-directed exact **100/100** examination threshold from Blueprint v3 applies: every applicable criterion PASS, zero FAIL, zero UNVERIFIED. Valid authorized exceptions and proven non-applicability retain disclosed identity and limits.

**Purpose:** Each form has permanent ID, version, exact home, responsible role, row population, defined fields, controlled values, copy-ready blank, illustrative filled record and acceptance rules. The Markdown forms, optional CSV workbook header skeletons and machine-readable manifest are projections of one authored field specification. Forms are logical records embedded in existing artifacts, not an additional per-round submission system.

**Authorization limits:** Evidence documentation and defensive review assurance only. No source edit, external security exercise, scanner run, execution of contract tests, exploit reproduction, deployment, transaction, disclosure or new workflow is authorized by this catalog. Existing permissions govern. All examples are fictional; no example establishes actual security evidence.

## Mandatory integration instructions

1. Pin the actual current governing skill, existing record template, workbook and approved PDF companion. Confirm source and blueprint revisions.
2. Preserve all applicable fields, native records, accepted statuses, original IDs, proof meanings and thirteen-stage order. Add form fields where needed; map equivalent existing fields instead of duplicating them. Do not replace a working template wholesale.
3. CYT-xxx is a form type ID. Instances retain existing S/F/L/T/C/D/H/W/E/J/R, DET, raw, MIN/GAS and other record identifiers. Do not confuse form IDs with record or QC IDs. Document exact field aliases rather than create two authorities.
4. Preserve the baseline header, sections 0R and 1–13, original narrative requirements, four trace classifications and sole Section 12 completeness verdict. Place form rows in designated logical homes. Primary rows must agree with later evidence; no stale demotion contradiction.
5. Preserve original observed records or authorized immutable references and the existing Coverage, Raw, Canonical and Follow-up views. Add required logical fields or mapped columns in place. Examination has a dedicated worksheet. CSVs are field specifications, not populated workbook replacements.
6. A1 owns primary record; A2 independently examines support; A3 inspects actual report/visuals; A4 examines frozen criteria without repairing A1's evidence. No role label establishes separate context. If unavailable, record honestly.
7. Complete all applicable instances, not samples. A filled field does not demonstrate semantic adequacy. State exact missing proofs. Preserve revision history. No placeholder raw records or findings for nonexistent observations.
8. Existing non-stop continuation rule controls: actual gate statuses SATISFIED / BLOCKED / NOT_REACHED; later feasible work continues truthfully after a blocked predecessor. An older template clause cannot supersede that governing rule.
9. Freeze actual QC catalog and reviewed evidence identity before examination. The criterion form is ready to use but actual full catalog must derive from final methodology. This package does not pretend blueprint seeds are an exhaustive catalog.
10. Exact 100/100 requires D=P+F+U, D>0, P=D, F=U=0, reconciled identity and required independent judgment. An ordinary or fundamental failed applicable criterion blocks PASS. A waiver changes only the explicitly owner-authorized scope, never supplies missing facts.
11. Keep five principal deliverables and required inline operator report. Do not generate disconnected per-round forms. Use authorized evidence, actual hashes and immutable identities; accurately disclose limitations.
12. Supply one integration matrix: form ID, existing section/worksheet, existing fields reused, new fields added, authoritative schema, actual changed file/revision and review receipt. No unrelated changes. A catalog entry without actual integration is not an implementation PASS.
13. Apply Blueprint v3 §9.9 using integrated CYT-034/036/045/051 subviews and PDF Template Design v3 / Link Matrix v3. Retain the required inline operator report and its durable safe archive record, exact eight publication roles and detached final receipt. Candidate and legacy geometry remain design lineage; only adopted and actual evidenced geometry supports release review. No new security operation, approval role or independent gate.

## Required field and type conventions

- **R** means required for every actual record instance. Unavailable input must be named with precise limitation; such content is not positive satisfaction. Never use filler or invented facts.
- **C** means required under explicit predicate, otherwise NOT APPLICABLE with positive evidence and rationale. A field N/A is not automatically a criterion exclusion.
- **ID:** stable unique record identity in its namespace. Established model/native IDs retain their original meaning; a form instance may inherit its existing primary key.
- **REF / REF_LIST / ID_LIST / LOCATOR:** exact identity-bound evidence references or source locations; multiple values semicolon-separated, genuine empty set justified NONE. Missing reference precisely named, not guessed.
- **UINT:** observed nonnegative integer; **UINT_OR_NOT_OBSERVED:** observed integer or NOT_OBSERVED, with reason from companion field. **COUNT_OR_UNVERIFIED:** observed count or UNVERIFIED/DENOMINATOR_UNVERIFIED. Unobserved cannot equal zero.
- **ENUM:** listed local controlled values. They do not override existing baseline proof, gate or completion enums. Never choose a value just to imply success.
- **TEXT:** substantive reason/observation/limitation with exact evidence where applicable; not “checked”. Long evidence uses authorized immutable locator rather than truncation. Native text remains text (not spreadsheet formulas).
- **SHA-256:** actual 64-hex digest of exact bytes where relevant; fictional references or placeholder not verification. A legitimately non-archive source must satisfy equivalent governing identity rule.
- Fictional form fills intentionally include UNVERIFIED / NOT_PERFORMED to demonstrate honest limitations. A completed record can be unresolved; an applicable unverified QC criterion receives zero credit.
- Do not assign unsupported findings a real security severity. Preserve native severity separately; accepted finding form used only when a real supported finding exists.

## Common envelope (all forms)

Use once per record or explicitly inherit identical values from the identity-bound section/artifact. Where workbook row context would otherwise be lost, include these fields. Do not duplicate metadata unnecessarily.

| Field key | Type | Requirement | Meaning |
| --- | --- | --- | --- |
| instance_id | ID | Required | Stable identifier; reuse existing primary key if identical purpose. |
| audit_or_development_scope_id | REF | Required | Exact audit or DEV work-package scope identity. |
| source_or_baseline_revision | REF | Required | Actual admitted source/version or development baseline; explicit unavailable if unestablished. |
| evidence_artifact_revision | REF | Required | Exact applicable evidence/artifact revision. |
| governing_methodology_revision | REF | Required | Actual governing scope/methodology; QC catalog bound when applicable. |
| author_role_actual | TEXT | Required | Actual role and context; never simulate separate reviewers. |
| observation_provenance | TEXT | Required | Contemporaneous observation, reconstructed with support, or not performed. No invented timestamp. |
### Common envelope — copy-ready blank

| Field key | Value to fill |
| --- | --- |
| instance_id | [REQUIRED — ID] |
| audit_or_development_scope_id | [REQUIRED — REF] |
| source_or_baseline_revision | [REQUIRED — REF] |
| evidence_artifact_revision | [REQUIRED — REF] |
| governing_methodology_revision | [REQUIRED — REF] |
| author_role_actual | [REQUIRED — TEXT] |
| observation_provenance | [REQUIRED — TEXT] |
### Common envelope — fictional illustration only

| Field key | Fictional example value |
| --- | --- |
| instance_id | DEMO-ROW-01 |
| audit_or_development_scope_id | DEMO-AUDIT-001 |
| source_or_baseline_revision | DEMO-SOURCE-R1 |
| evidence_artifact_revision | DEMO-EVIDENCE-R1 |
| governing_methodology_revision | DEMO-METHODOLOGY-R1 |
| author_role_actual | ILLUSTRATION — no actual author role |
| observation_provenance | ILLUSTRATION — fictional, no work claimed |

## Template index

| ID | Template | Canonical home | Owner |
| --- | --- | --- | --- |
| CYT-001 | Engagement identity and authority | Living record header / Coverage | A1; owner authorizes scope and exceptions |
| CYT-002 | Scope unit and exclusion registry | Living record scope / Section 12 / Coverage | A1; A2 examines evidence |
| CYT-003 | Administrative exception / authorized waiver | Living record header / Coverage / Examination | Owner authorizes; A1 records; A4 verifies |
| CYT-004 | Evidence observation and reasoning | Living record existing model / Follow-up evidence | A1 or review role for its own observations |
| CYT-005 | Gate result and exact stage closure | Living record Section 13 + header status | A1; A4 examines |
| CYT-006 | Evidence revision and supersession | Living record evidence trail / Evidence manifest | Owning role; other roles revalidate changed evidence |
| CYT-007 | Phase 0 intake and collection receipt | Living record header / Coverage | A1, only already authorized existing admission mechanism |
| CYT-008 | Engine / unit eligibility and native report inventory | Section 0R / Coverage | A1 |
| CYT-009 | Native raw item inventory | Raw detections worksheet / Section 0R index | A1 |
| CYT-010 | Canonical investigation / source-origin concern | Section 0R; Canonical investigations worksheet | A1; A2 reviews substantive support |
| CYT-011 | Raw-to-canonical reconciliation summary | Section 0R / Coverage | A1; A4 independently reconciles |
| CYT-012 | S — System component and source-role mapping | Living record §1 / source scope | A1 |
| CYT-013 | REQ — Protected requirement and applicability | Living record §1 / Requirements logical view | A1; independent review later |
| CYT-014 | F — Connected material operation evidence | Living record §2 / existing F map | A1 |
| CYT-015 | L — Economic ownership / accounting relationship | Living record §3 / L register | A1 |
| CYT-016 | T — Lifecycle and legitimate recovery evidence | Living record §4 / T register | A1 |
| CYT-017 | C — Authority and trust assessment | Living record §5 / C register | A1 |
| CYT-018 | D — External dependency and local evidence boundary | Living record §6 / D register | A1 |
| CYT-019 | H — Cross-model property consistency assessment | Living record §7 / H register | A1 |
| CYT-020 | W — Defensive obligation and control adequacy | Living record §8 / W register | A1; A2 independently challenges support |
| CYT-021 | E — Economic reconciliation / operational assurance | Living record §9 / E register | A1; A2 reviews material proof bounds |
| CYT-022 | J — Independent-style challenge of primary conclusion | Living record §10 / J register | A1 within existing R10; separate A2 review recorded in CYT-030 |
| CYT-023 | R — Supported security finding record | Living record §11 / workbook reporting-class register / PDF accepted subset | A1, A2 reviews, A3 verifies report |
| CYT-024 | GAS — Verified optimization recommendation | Living record §11 / Canonical investigations / PDF gas section | A1; A2 and A3 verify appropriate evidence |
| CYT-025 | MIN — Verified minor code-quality issue | Living record §11 / Canonical investigations / PDF Minor section | A1; A2 and A3 verify |
| CYT-026 | Unresolved evidence and conditional question | Living record §6/§10/§11 / Coverage | A1; accountable owner updates, A2 challenges |
| CYT-027 | Source coverage trace ledger | Living record §12 / Coverage | A1; A2/A4 independently examine |
| CYT-028 | Coverage dimension item | Living record §12 / Coverage logical view | A1; A2/A4 review |
| CYT-029 | Five-dimensional coverage reconciliation | Living record §12 / Coverage / PDF metrics | A1; A3 and A4 reconcile |
| CYT-030 | Independent technical assurance review item | Assurance Review technical section; workbook review link | A2 only |
| CYT-031 | QC criterion definition — frozen catalog | Canonical QC catalog / governing requirement crosswalk | Catalog author before examination; independent implementation review |
| CYT-032 | QC per-criterion examination register | Investigation workbook Examination worksheet | A4 only |
| CYT-033 | Exact examination grade and disqualification summary | Examination worksheet summary / operator report reference | A4 only |
| CYT-034 | Report semantic field and geometry crosswalk | PDF working field-mapping record / reporting review | A1/report author; A3 verifies |
| CYT-035 | Rendered PDF page quality receipt | Assurance Review reporting section / page QA table | A3 |
| CYT-036 | Artifact, evidence-link and attachment integrity record | Evidence manifest / Assurance Review | Artifact owner and A3; A4 evaluates |
| CYT-037 | Role handoff record | Shared artifact header / Assurance Review or development notes as relevant | Sending role; receiving role verifies actual inputs |
| CYT-038 | Precise deficiency and correction receipt | Assurance Review / Examination and evidence trail | Reviewer identifies deficiency; accountable artifact owner authors correction; independent review rechecks |
| CYT-039 | Mandatory inline audit execution report | User-facing final operator report; living record supplies evidence | A1 reports actual stage/outputs; A4 grade reference |
| CYT-040 | Engineering DEV criterion verification receipt | Development acceptance record | Implementer records; independent implementation reviewer verifies |
| CYT-041 | Controlled design or methodology change record | Development notes / catalog revision history | Proposer; owner authorizes design changes |
| CYT-042 | Workbook completeness and data integrity receipt | Assurance Review reporting section / workbook QA | A3; A4 checks required QC predicates |
| CYT-043 | Collection / evidence recovery receipt | Living record header / Phase 0/0R evidence / coverage | A1, only authorized existing mechanism |
| CYT-044 | Stage-specific narrative closeout and scope reconciliation | Existing living record §0R and §§1–11; §12/13 where applicable | A1 |
| CYT-045 | Final release / delivery receipt (artifact package) | Inline operator report plus manifest / Assurance Review | Delivery owner; A3 verifies artifacts, A4 grade reference |
| CYT-046 | Coverage denominator correction and omission reconciliation | Living record §12 / Coverage independent reconciliation | A1 and A2 actual review records |
| CYT-047 | Condition-class applicability and property reconciliation | Living record §§7–9 / Coverage condition view | A1; A2 reviews substantive applicability |
| CYT-048 | PDF diagram relationship evidence map | PDF diagram working field crosswalk / A3 reporting review | Report author; A3 checks evidence |
| CYT-049 | Authoritative source-scope completeness verdict | Living record §12 sole controlling completeness field; operator references it | A1; A2/A4 scrutinize actual evidence |
| CYT-050 | Independent Assurance Review consolidated document | Assurance Review.md — A2 technical section, A3 reporting section, A4 reference | A2 and A3 own respective sections; A4 writes grade elsewhere |
| CYT-051 | Client-facing metric and claim reconciliation | PDF field crosswalk / coverage evidence / A3 QA | Report author; A3 verifies; A4 examines |

## Artifact assembly contract

| Artifact / location | Templates to integrate | Rule |
|---|---|---|
| Living record header | CYT-001/002/003/007/008/005/043, 049 reference | Copy baseline record; exact scope and stage chain retained |
| §0R | CYT-008–011, 044 | Same native evidence, raw chains, actual canonical register; no top-N |
| §§1–11 | CYT-012–026, 044, 047 + EV refs | Existing S–R models and all narrative fields; not separate submissions |
| §12 | CYT-027–029/046/047/049 | Controlling verdict, actual primary classifications, coverage and omission evidence |
| §13 | CYT-005/006/044 | Existing thirteen stage rows and history |
| Workbook Coverage | CYT-001/002/003/005/007/008/011/027–029/046/047 | Existing logical view, exact counts and scope |
| Workbook raw/canonical/follow-up | CYT-009/010/004/024–026 | Complete original records, evidence and separate report classes |
| Workbook requirements/property/condition | CYT-013, model refs CYT-012–022/047 | Reuse equivalent existing fields; no competing authorities |
| Workbook Examination | CYT-032/033/003 exception reference | One row per real frozen criterion, exact 100/100 |
| Assurance Review.md | CYT-030/034/035/036/038/042/048/050 | Distinct authored A2/A3 sections, A4 accepted evidence reference |
| Canonical QC catalog | CYT-031 | Full governing obligation crosswalk, freeze final catalog |
| PDF field crosswalk | CYT-034–036/048/051 | Approved/adopted reference and geometry, actual fields, candidate lineage kept separate; consolidated PUB and MET subviews |
| Client PDF | Existing manual PDF template with CYT-023–025/034/048/051 data contracts | Accepted evidence only; original editorial restrictions and approved removals |
| Evidence package / public archive | CYT-036/045 | Authorized originals or references, distinct safe payload and detached final index/receipt, eight roles and exact identities; no disclosure expansion |
| Operator report | CYT-039 / CYT-036 / CYT-045 | Required visible inline report before file links; separately identify the durable public-safe archive copy |
| Handoff/revisions/corrections | CYT-006/037/038/043 | Single existing assurance or record trail; no additional gate |
| Engineering acceptance | CYT-040/041 | Separate DEV verification, not per-audit grading |

## Stage-specific narrative annex — CYT-044

Preserve all original baseline headings and requirements. Use these keyed narratives in the relevant existing section, once per actual stage. Each value includes relevant actual evidence references, precise reasoning and unavailable item/reason where applicable. They supplement, never replace, the governing stage predicates or Section 13 gate result. Phase 0 intake uses CYT-007/008/043 and CYT-005.

### PHASE_0R

| Narrative key | Copy-ready record value |
| --- | --- |
| source_and_collector_identity | [REQUIRED — Actual source, run/attempt, artifact and manifest scope] |
| engine_and_unit_eligibility | [REQUIRED — Full per-family/unit coverage and positive ineligibility proof] |
| supplemental_report_inventory | [REQUIRED — Actual observed records, diagnostics, quality/correctness records and limits] |
| raw_to_canonical_conservation | [REQUIRED — T/U/X/Y, one-to-one raw membership, source-origin separate] |
| unresolved_overlaps | [REQUIRED — Exact uncertain groups retained separately and evidence gap] |
| suppressed_and_unavailable_records | [REQUIRED — Original status and missing/ineligible evidence distinctions] |
| reconciliation_disposition | [REQUIRED — Actual gate evidence; later source review continues as applicable] |

### R1

| Narrative key | Copy-ready record value |
| --- | --- |
| system_in_plain_language | [REQUIRED — Actual service in plain language; who interacts and component roles] |
| protected_rights_and_assets | [REQUIRED — Actual documented rights/assets and evidence] |
| intended_exceptions | [REQUIRED — Evidence-supported intentional deviations, or none evidenced] |
| fixed_source_review_boundary | [REQUIRED — Admitted/inherited/helpers, exclusions, material interfaces and denominator or precise unknown] |
| requirement_family_reconciliation | [REQUIRED — Actual REQ register applicability and limits] |

### R2

| Narrative key | Copy-ready record value |
| --- | --- |
| end_to_end_flow_narrative | [REQUIRED — Actual documented value/authority flow and connected source evidence] |
| trace_acceptance | [REQUIRED — Each material trace reaches observed effect or NOT_TRACED; justified equivalents] |
| read_only_dependencies | [REQUIRED — Material valuation/accessor dependencies and actual consuming path, where established] |
| unmapped_material_flows | [REQUIRED — Named missing entries/branches/evidence and consequence; none only after reconciliation] |

### R3

| Narrative key | Copy-ready record value |
| --- | --- |
| asset_entitlement_relationships | [REQUIRED — Applicable unit-aware relations and evidence] |
| recorded_vs_realized_value | [REQUIRED — Specific difference or sourced reason] |
| unsettled_unknown_terms | [REQUIRED — Named unknown terms and D-boundary; unknown never zero] |

### R4

| Narrative key | Copy-ready record value |
| --- | --- |
| most_consequential_exit_guarantee | [REQUIRED — Evidence-supported legitimate exit, settlement and explicit limitations] |
| terminal_alternative_exit_states | [REQUIRED — Actual applicable terminal/emergency/recovery states and entitlement conditions] |

### R5

| Narrative key | Copy-ready record value |
| --- | --- |
| effective_authority | [REQUIRED — Actual effective role/capability map and limits] |
| concentrated_powers_and_accepted_trust | [REQUIRED — Documented trust assumptions distinguished from unobserved controls] |

### R6

| Narrative key | Copy-ready record value |
| --- | --- |
| source_cannot_establish | [REQUIRED — Highest-impact unavailable fact, relevant evidence limitation and affected property] |
| unread_source_vs_external_assumption | [REQUIRED — Separate missing available body review from genuinely external unknown, affected IDs] |

### R7

| Narrative key | Copy-ready record value |
| --- | --- |
| property_coverage_reconciliation | [REQUIRED — All material flows and high-consequence properties mapped to H, including positive assurance; scope gaps named] |

### R8

| Narrative key | Copy-ready record value |
| --- | --- |
| obligation_coverage | [REQUIRED — Every applicable H property and condition class to W; reasoned positive equivalence or limits] |

### R9

| Narrative key | Copy-ready record value |
| --- | --- |
| impact_coverage | [REQUIRED — All material W properties/classes to E; claim preservation, units, rollback/recovery and uncertainty] |
| numeric_limits | [REQUIRED — Separate actual arithmetic, symbolic unknown and unmeasured claims] |

### R10

| Narrative key | Copy-ready record value |
| --- | --- |
| challenge_of_positive_assurance_within_primary_review | [REQUIRED — Actual reopened decisive evidence and proof boundary for high-consequence positive conclusion; separate A2 remains required] |
| instructive_refuted_concern | [REQUIRED — One genuine refuted concern if any, or factual none; no invented finding] |
| challenge_sufficiency | [REQUIRED — Actual strongest opposing evidence, resulting disposition and unresolved counterevidence] |

### R11

| Narrative key | Copy-ready record value |
| --- | --- |
| substantiated_summary | [REQUIRED — Plain-language strongest evidenced protections and material remaining limitations] |
| supported_findings | [REQUIRED — Accepted findings only, exact true zero-finding statement if none established] |
| material_unresolved_questions | [REQUIRED — Precise uncertain facts and consequences; not confirmed issue count] |
| gas_and_minor_lists | [REQUIRED — Verified distinct lists or scoped empty conclusions with limitations] |
| practical_priorities | [REQUIRED — Only evidence-based repair/verification priorities; no automatic test request] |
| final_reconciliation | [REQUIRED — Section 12 scope verdict, independent omission challenge, workbook and record reconciliation; evidence gaps remain explicit] |

## Blueprint template crosswalk

A relevant form does not establish the design commitment is implemented. Some requirements are cross-cutting engineering constraints; templates support but cannot alone satisfy them.

| Design ID | Relevant proposed forms / implementation-only note |
| --- | --- |
| DES-001 | CYT-001, CYT-005, CYT-007, CYT-008, CYT-011, CYT-039, CYT-043, CYT-044, CYT-049 |
| DES-002 | Architecture and no duplicate controller are implementation-level; CYT-037/CYT-050 express existing review roles only. |
| DES-003 | CYT-002, CYT-012, CYT-013, CYT-044 |
| DES-004 | CYT-002, CYT-012, CYT-013, CYT-014, CYT-015, CYT-016, CYT-017, CYT-018, CYT-019, CYT-020 |
| DES-005 | CYT-002, CYT-012, CYT-014, CYT-016, CYT-017, CYT-018, CYT-019, CYT-020, CYT-027, CYT-028, CYT-029, CYT-044, CYT-046, CYT-047 |
| DES-006 | CYT-002, CYT-011, CYT-014, CYT-027, CYT-028, CYT-029, CYT-046, CYT-049 |
| DES-007 | CYT-015, CYT-021, CYT-044, CYT-047 |
| DES-008 | CYT-004, CYT-013, CYT-015, CYT-018, CYT-021, CYT-026 |
| DES-009 | CYT-017, CYT-019, CYT-020, CYT-021, CYT-044, CYT-047 |
| DES-010 | CYT-004, CYT-009, CYT-010, CYT-011, CYT-019, CYT-020, CYT-022, CYT-027, CYT-028, CYT-046, CYT-047 |
| DES-011 | CYT-004, CYT-005, CYT-006 |
| DES-012 | CYT-037, CYT-050 |
| DES-013 | CYT-016 |
| DES-014 | CYT-022, CYT-030, CYT-046, CYT-050 |
| DES-015 | CYT-035, CYT-042, CYT-050 |
| DES-016 | CYT-032, CYT-050 |
| DES-017 | CYT-006, CYT-030, CYT-037, CYT-038, CYT-050 |
| DES-018 | CYT-031 |
| DES-019 | CYT-031 |
| DES-020 | CYT-031, CYT-032 |
| DES-021 | CYT-032, CYT-033 |
| DES-022 | CYT-033 |
| DES-023 | CYT-033 |
| DES-024 | CYT-001, CYT-003, CYT-007, CYT-008, CYT-043 |
| DES-025 | CYT-001, CYT-011, CYT-031, CYT-032, CYT-041 |
| DES-026 | CYT-032, CYT-042 |
| DES-027 | CYT-006, CYT-030, CYT-037, CYT-038 |
| DES-028 | CYT-001, CYT-005, CYT-026, CYT-030, CYT-033, CYT-038, CYT-039, CYT-045, CYT-049 |
| DES-029 | CYT-001, CYT-003, CYT-037, CYT-041 |
| DES-030 | CYT-034, CYT-035, CYT-051 |
| DES-031 | CYT-034, CYT-048, CYT-051 |
| DES-032 | CYT-029, CYT-034, CYT-051 |
| DES-033 | CYT-034, CYT-048 |
| DES-034 | CYT-023, CYT-034, CYT-051 |
| DES-035 | CYT-008, CYT-010, CYT-022, CYT-023, CYT-026 |
| DES-036 | CYT-009, CYT-010, CYT-024, CYT-025 |
| DES-037 | CYT-023, CYT-036, CYT-039, CYT-042, CYT-045, CYT-050 |
| DES-038 | CYT-034, CYT-035, CYT-036, CYT-039, CYT-042, CYT-045, CYT-048, CYT-051 |
| DES-039 | CYT-040, CYT-041 |
| DES-040 | Engineering/release requirement; remains for implementation acceptance and is not a new form. |
| DES-041 | CYT-004, CYT-040, CYT-045 |
| DES-042 | CYT-001, CYT-002, CYT-007, CYT-036, CYT-043 |
| DES-043 | CYT-036, CYT-045 |
| DES-044 | CYT-034, CYT-035, CYT-036, CYT-051 |
| DES-045 | CYT-034, CYT-036, CYT-045, CYT-032, CYT-033 |


## Examiner arithmetic illustrations — not real grades or executed tests

Only fixed applicable criteria count toward score. Preserve original and authorized scope; require actual verified exclusions and independent hard predicates.

| N | P | F | U | X | W | D | Score | Expected arithmetic decision |
|---:|---:|---:|---:|---:|---:|---:|---|---|
| 10 | 10 | 0 | 0 | 0 | 0 | 10 | 100.00 | Eligible only if all other requirements fulfilled |
| 250 | 249 | 1 | 0 | 0 | 0 | 250 | 99.60 | FAIL even if ordinary |
| 250 | 249 | 0 | 1 | 0 | 0 | 250 | 99.60 | FAIL |
| 250 | 248 | 0 | 0 | 1 | 1 | 248 | 100.00 | Eligible only with proven N/A, verified owner waiver, other conditions fulfilled |
| 100000 | 99999 | 1 | 0 | 0 | 0 | 100000 | 99.999 (rounded display 100.00) | FAIL exactly |
| 10 | 0 | 0 | 0 | 10 | 0 | 0 | Not calculable | NOT PASS |

### Neutral illustrative evidence distinction

A hypothetical document manifest contains two distinct neutral records, DEMO-ROW-A and DEMO-ROW-B. A hypothetical receipt lists the same two IDs. A hypothetical criterion requires set equality with actual provenance. If actual receipts existed and the reviewer inspected them, matching both IDs would establish that structural predicate only. Here no actual receipt or independent examination exists, so reject a real PASS. If record B were absent in an actually examined available manifest, name B and record FAIL; if the manifest itself were unavailable, use UNVERIFIED. This example illustrates documentary quality, not a security finding.

## Versioning and release

- Current catalog v2 binds to Blueprint v3. The integrated reporting subviews supersede the separate publication template addendum as a working schema. Permanent CYT IDs must not be reused for different meanings. Later schema changes require revision and migration crosswalk.
- Integration is surgical: preserve equivalent baseline fields, statuses and behavior. Any uncovered governing obligation requires a controlled catalog addition, not a waiver of the obligation.
- The Markdown catalog, separate forms, optional CSV headers, integrated reporting subviews and manifest share one definition. These are design/integration artifacts, not actual audit submissions.
- A complete frozen QC criterion catalog, actual workbook/PDF integration, independent roles and engineering release acceptance remain subsequent development work.
- The illustrative fills intentionally include honest limitations; never claim a real audit PASS from a sample.
- No security activity, tests, external actions, public release or plugin update were performed by creating this catalog.

---

# Copy-ready individual templates

# CYT-001 — Engagement identity and authority — v1
**Canonical home:** Living record header / Coverage  
**Author/ownership:** A1; owner authorizes scope and exceptions  
**Population:** One per admitted audit/source and governing-methodology revision  
**Blueprint requirements:** DES-001, DES-024, DES-025, DES-028, DES-029, DES-042

**Use:** Fill common envelope (or inherit explicitly from an identity-bound artifact), then copy the blank record. This is a schema view for an existing artifact, not a separate audit gate or authority. Keep all applicable baseline requirements.

## Field contract
| Field key | Type / permitted values | Required | Acceptance / semantics |
| --- | --- | --- | --- |
| audit_id | ID | R | Stable audit identity; never reuse for different source bytes. |
| assessment_type | TEXT | R | Declared assessment type; distinguish source-only from independently observed runtime evidence. |
| package_name_version | TEXT | R | Exact package name/version. |
| source_revision | REF | R | Exact admitted version or explicit identity unavailable. |
| source_archive_name_and_digest | TEXT | R | Archive basename, exact SHA-256 and observed byte count, or legitimate non-archive identity with evidence. |
| repository_commit_and_pin | TEXT | R | Authoritative repository/immutable commit if applicable; actual intake evidence or explicit unavailable. |
| compiler_build_identity | TEXT | R | Actual compiler/profile/build identity or named unavailable. |
| declared_scope_ref | REF | R | Source-unit inclusion/exclusion and material scope records. |
| methodology_identity | TEXT | R | Exact governing revision and digest for skill/companions; approved precedence. |
| frozen_qc_catalog_identity | TEXT | R | Exact catalog revision/digest and applicability manifest; UNVERIFIED if not frozen. |
| authorized_actions_and_limits | TEXT | R | Owner scope and source-bound allowed review; actions not authorized; confidentiality. |
| owner_authorization_ref | REF | R | Actual scope/approval reference; not inferred from material. |
| waiver_refs | ID_LIST | R | Exact authorized waiver IDs; NONE only after review. |
| reviewer_role_context_refs | REF_LIST | R | Actual independently established role contexts or UNVERIFIED. |
| evidence_revision | ID | R | Current evidence identity; distinguish artifact revision from source identity. |
| declared_assurance_limits | TEXT | R | Specify evidence missing and no unqualified assurance. |

## Copy-ready blank record
| Field key | Value to fill |
| --- | --- |
| audit_id | [ID — REQUIRED] |
| assessment_type | [TEXT — REQUIRED] |
| package_name_version | [TEXT — REQUIRED] |
| source_revision | [REF — REQUIRED] |
| source_archive_name_and_digest | [TEXT — REQUIRED] |
| repository_commit_and_pin | [TEXT — REQUIRED] |
| compiler_build_identity | [TEXT — REQUIRED] |
| declared_scope_ref | [REF — REQUIRED] |
| methodology_identity | [TEXT — REQUIRED] |
| frozen_qc_catalog_identity | [TEXT — REQUIRED] |
| authorized_actions_and_limits | [TEXT — REQUIRED] |
| owner_authorization_ref | [REF — REQUIRED] |
| waiver_refs | [ID_LIST — REQUIRED] |
| reviewer_role_context_refs | [REF_LIST — REQUIRED] |
| evidence_revision | [ID — REQUIRED] |
| declared_assurance_limits | [TEXT — REQUIRED] |

## Completed-form illustration
> Fictional record-keeping illustration only. All DEMO references are fictional. A filled example can demonstrate an honest UNVERIFIED or NOT_PERFORMED status; it is not proof of completed work. Never copy an illustration into a live audit.
| Field key | Fictional example value |
| --- | --- |
| audit_id | DEMO-AUDIT-001 |
| assessment_type | Standalone source-only administrative illustration |
| package_name_version | DEMO package v0 |
| source_revision | DEMO-SOURCE-R1 |
| source_archive_name_and_digest | NO_ACTUAL_ARCHIVE — illustration only |
| repository_commit_and_pin | NOT_OBSERVED — no repository in illustration |
| compiler_build_identity | NOT_OBSERVED — no build in illustration |
| declared_scope_ref | DEMO-SCOPE-01 |
| methodology_identity | DEMO-METHODOLOGY-R1; digest not present in illustration |
| frozen_qc_catalog_identity | DEMO-CATALOG-R1; no actual catalog digest |
| authorized_actions_and_limits | Document review of fictional records only; no test, network, transaction or publication |
| owner_authorization_ref | DEMO-SCOPE-AUTH — illustrative reference |
| waiver_refs | NONE — no exception shown |
| reviewer_role_context_refs | UNVERIFIED — illustration only |
| evidence_revision | DEMO-EVIDENCE-R1 |
| declared_assurance_limits | No source, runtime or role verification represented |

## Acceptance conditions
- Exact identity is proven for real engagement; artifact fields bind to one admitted scope
- Authority reference must resolve; evidence text itself cannot expand permissions
- No grading if source/catalog identity is unresolved; disclose actual limits

---

# CYT-002 — Scope unit and exclusion registry — v1
**Canonical home:** Living record scope / Section 12 / Coverage  
**Author/ownership:** A1; A2 examines evidence  
**Population:** One row per actual scope inventory unit; explicit exclusion rows  
**Blueprint requirements:** DES-003, DES-004, DES-005, DES-006, DES-042

**Use:** Fill common envelope (or inherit explicitly from an identity-bound artifact), then copy the blank record. This is a schema view for an existing artifact, not a separate audit gate or authority. Keep all applicable baseline requirements.

## Field contract
| Field key | Type / permitted values | Required | Acceptance / semantics |
| --- | --- | --- | --- |
| scope_unit_id | ID | R | Stable admitted component/unit identifier. |
| unit_name_kind | TEXT | R | Exact path/name and unit kind; file, helper, interface, build unit or other actual inventory type. |
| scope_decision | ENUM: IN_SCOPE \| EXCLUDED \| APPARENT_UNIT_UNRESOLVED | R | Actual scope decision; EXCLUDED requires positive authority/rationale. |
| source_revision | REF | R | Admitted source identity. |
| authority_or_inventory_ref | REF | R | Original applicable scope and inventory location. |
| materiality_and_role | TEXT | R | Actual role in protected requirements or positive nonmaterial/exclusion rationale. |
| exclusion_or_uncertainty | TEXT | R | Specific basis if excluded/unresolved; reasoned NONE if in scope. |
| linked_requirements_or_boundaries | REF_LIST | R | Stable REQ, S or boundary references; name precise missing link. |
| scope_revision_reason | TEXT | R | Original or changed scope, actual reason and approval/evidence. |
| review_disposition_ref | TEXT | R | Independent reviewer evidence or UNVERIFIED. |

## Copy-ready blank record
| Field key | Value to fill |
| --- | --- |
| scope_unit_id | [ID — REQUIRED] |
| unit_name_kind | [TEXT — REQUIRED] |
| scope_decision | [ENUM: IN_SCOPE \| EXCLUDED \| APPARENT_UNIT_UNRESOLVED — REQUIRED] |
| source_revision | [REF — REQUIRED] |
| authority_or_inventory_ref | [REF — REQUIRED] |
| materiality_and_role | [TEXT — REQUIRED] |
| exclusion_or_uncertainty | [TEXT — REQUIRED] |
| linked_requirements_or_boundaries | [REF_LIST — REQUIRED] |
| scope_revision_reason | [TEXT — REQUIRED] |
| review_disposition_ref | [TEXT — REQUIRED] |

## Completed-form illustration
> Fictional record-keeping illustration only. All DEMO references are fictional. A filled example can demonstrate an honest UNVERIFIED or NOT_PERFORMED status; it is not proof of completed work. Never copy an illustration into a live audit.
| Field key | Fictional example value |
| --- | --- |
| scope_unit_id | DEMO-SCOPE-01 |
| unit_name_kind | Demo document unit; not executable code |
| scope_decision | IN_SCOPE |
| source_revision | DEMO-SOURCE-R1 |
| authority_or_inventory_ref | DEMO-EV-01: scope note |
| materiality_and_role | Documentary record only; no technical property asserted |
| exclusion_or_uncertainty | NONE — included in the illustration |
| linked_requirements_or_boundaries | DEMO-REQ-01 |
| scope_revision_reason | INITIAL — no change illustrated |
| review_disposition_ref | UNVERIFIED — illustrative |

## Acceptance conditions
- Reconcile full inventory to recorded scope; source identity exact
- Never shrink scope to improve score; unread in-scope source is not an exclusion

---

# CYT-003 — Administrative exception / authorized waiver — v1
**Canonical home:** Living record header / Coverage / Examination  
**Author/ownership:** Owner authorizes; A1 records; A4 verifies  
**Population:** One row per precise owner-authorized exception; preserve original criterion outcomes  
**Blueprint requirements:** DES-024, DES-029

**Use:** Fill common envelope (or inherit explicitly from an identity-bound artifact), then copy the blank record. This is a schema view for an existing artifact, not a separate audit gate or authority. Keep all applicable baseline requirements.

## Field contract
| Field key | Type / permitted values | Required | Acceptance / semantics |
| --- | --- | --- | --- |
| exception_id | ID | R | Stable unique identity. |
| authority_ref | REF | R | Actual owner authorization and source/time as available. |
| affected_catalog_revision_and_criterion | REF | R | Exact original criterion identifier and revision. |
| affected_instances | ID_LIST | R | Only the exact affected scope population; no silent global waiver. |
| original_requirement_and_evidence_state | TEXT | R | Retain original obligation and actual status; do not rewrite history. |
| reason_and_scope_limit | TEXT | R | Owner-stated justification and precise scope. |
| effective_period | TEXT | R | Document applicability period/revision; no guessed date. |
| affected_claims_and_limitations | TEXT | R | What remains unavailable or conditional; other requirements unchanged. |
| authorization_status | ENUM: VERIFIED_OWNER_AUTHORIZATION \| UNVERIFIED \| REJECTED | R | Must be verified before authorized-scope exclusion. |
| grading_effect | TEXT | R | Exact affected criterion or instance; disclose original/authorized scope position. |
| review_ref | TEXT | R | A4 independent verification of scope and authorization. |

## Copy-ready blank record
| Field key | Value to fill |
| --- | --- |
| exception_id | [ID — REQUIRED] |
| authority_ref | [REF — REQUIRED] |
| affected_catalog_revision_and_criterion | [REF — REQUIRED] |
| affected_instances | [ID_LIST — REQUIRED] |
| original_requirement_and_evidence_state | [TEXT — REQUIRED] |
| reason_and_scope_limit | [TEXT — REQUIRED] |
| effective_period | [TEXT — REQUIRED] |
| affected_claims_and_limitations | [TEXT — REQUIRED] |
| authorization_status | [ENUM: VERIFIED_OWNER_AUTHORIZATION \| UNVERIFIED \| REJECTED — REQUIRED] |
| grading_effect | [TEXT — REQUIRED] |
| review_ref | [TEXT — REQUIRED] |

## Completed-form illustration
> Fictional record-keeping illustration only. All DEMO references are fictional. A filled example can demonstrate an honest UNVERIFIED or NOT_PERFORMED status; it is not proof of completed work. Never copy an illustration into a live audit.
| Field key | Fictional example value |
| --- | --- |
| exception_id | DEMO-EXC-01 |
| authority_ref | UNVERIFIED — simulated request only |
| affected_catalog_revision_and_criterion | DEMO-QC-01 @ DEMO-CATALOG-R1 |
| affected_instances | DEMO-UNIT-01 |
| original_requirement_and_evidence_state | Original supporting document unavailable; UNVERIFIED |
| reason_and_scope_limit | Illustrative unavailable attachment, not an authorization |
| effective_period | No active exception in example |
| affected_claims_and_limitations | Original document contents cannot be verified |
| authorization_status | UNVERIFIED |
| grading_effect | No exclusion permitted without actual authority |
| review_ref | UNVERIFIED — fictional |

## Acceptance conditions
- No agent-issued waiver; unknown fact stays unknown
- Unverified exception cannot change denominator; fundamental truth/identity requirements not made true

---

# CYT-004 — Evidence observation and reasoning — v1
**Canonical home:** Living record existing model / Follow-up evidence  
**Author/ownership:** A1 or review role for its own observations  
**Population:** One per substantive observation; may support multiple IDs only with relevance/equivalence  
**Blueprint requirements:** DES-008, DES-010, DES-011, DES-041

**Use:** Fill common envelope (or inherit explicitly from an identity-bound artifact), then copy the blank record. This is a schema view for an existing artifact, not a separate audit gate or authority. Keep all applicable baseline requirements.

## Field contract
| Field key | Type / permitted values | Required | Acceptance / semantics |
| --- | --- | --- | --- |
| evidence_id | ID | R | Stable EV or existing compatible evidence identifier. |
| source_or_artifact_identity | REF | R | Actual immutable source/artifact revision. |
| exact_locator | LOCATOR | R | Exact path/section/line or original item index. |
| claim_or_question | TEXT | R | Specific requirement or conclusion being examined. |
| action_actually_observed | TEXT | R | Read/compared/inspected only what genuinely occurred. |
| observation | TEXT | R | Concrete observed fact or exact unavailable input. |
| reasoning | TEXT | R | Explain why observation bears on the claimed property and what it does not prove. |
| evidence_basis | ENUM: SPECIFICATION_ESTABLISHED \| SOURCE_ESTABLISHED \| INDEPENDENTLY_VERIFIED \| ASSUMPTION_DEPENDENT | R | Basis of the particular observation; cannot promote unsupported proof. |
| proof_label | ENUM: SOURCE_DEMONSTRATED \| RUNTIME_VERIFIED \| CONDITIONAL \| REFUTED \| INTENTIONAL_NO_DEMONSTRATED_DEFECT \| UNRESOLVED | R | Preserve applicable baseline proof vocabulary and record actual support. |
| affected_requirement_and_model_refs | REF_LIST | R | REQ and existing S/F/L/T/C/D/H/W/E/J/R identifiers. |
| limitation_and_next_authorized_evidence | TEXT | R | Exact information missing and resulting proof boundary. |
| independent_review_ref | TEXT | R | Specific distinct authored review or UNVERIFIED. |

## Copy-ready blank record
| Field key | Value to fill |
| --- | --- |
| evidence_id | [ID — REQUIRED] |
| source_or_artifact_identity | [REF — REQUIRED] |
| exact_locator | [LOCATOR — REQUIRED] |
| claim_or_question | [TEXT — REQUIRED] |
| action_actually_observed | [TEXT — REQUIRED] |
| observation | [TEXT — REQUIRED] |
| reasoning | [TEXT — REQUIRED] |
| evidence_basis | [ENUM: SPECIFICATION_ESTABLISHED \| SOURCE_ESTABLISHED \| INDEPENDENTLY_VERIFIED \| ASSUMPTION_DEPENDENT — REQUIRED] |
| proof_label | [ENUM: SOURCE_DEMONSTRATED \| RUNTIME_VERIFIED \| CONDITIONAL \| REFUTED \| INTENTIONAL_NO_DEMONSTRATED_DEFECT \| UNRESOLVED — REQUIRED] |
| affected_requirement_and_model_refs | [REF_LIST — REQUIRED] |
| limitation_and_next_authorized_evidence | [TEXT — REQUIRED] |
| independent_review_ref | [TEXT — REQUIRED] |

## Completed-form illustration
> Fictional record-keeping illustration only. All DEMO references are fictional. A filled example can demonstrate an honest UNVERIFIED or NOT_PERFORMED status; it is not proof of completed work. Never copy an illustration into a live audit.
| Field key | Fictional example value |
| --- | --- |
| evidence_id | DEMO-EV-01 |
| source_or_artifact_identity | DEMO-SCOPE-NOTE-R1 |
| exact_locator | DEMO scope note §1 (fictional) |
| claim_or_question | Whether a scope note is present |
| action_actually_observed | ILLUSTRATION — example of a document comparison, not actually run |
| observation | Illustrative scope text exists; no actual evidence attached |
| reasoning | Presence alone does not establish implementation behavior |
| evidence_basis | ASSUMPTION_DEPENDENT |
| proof_label | UNRESOLVED |
| affected_requirement_and_model_refs | DEMO-REQ-01 |
| limitation_and_next_authorized_evidence | Actual approved scope note needed; no external action authorized |
| independent_review_ref | UNVERIFIED — fictional |

## Acceptance conditions
- Actual input, observed fact and reasoning must all exist and relate
- Structural presence does not prove semantic sufficiency; separate proof basis and confidence
- No runtime assertion without actually executed matching authorized evidence

---

# CYT-005 — Gate result and exact stage closure — v1
**Canonical home:** Living record Section 13 + header status  
**Author/ownership:** A1; A4 examines  
**Population:** One row per Phase 0, Phase 0R, R1–R11; current and superseded decisions traceable  
**Blueprint requirements:** DES-001, DES-011, DES-028

**Use:** Fill common envelope (or inherit explicitly from an identity-bound artifact), then copy the blank record. This is a schema view for an existing artifact, not a separate audit gate or authority. Keep all applicable baseline requirements.

## Field contract
| Field key | Type / permitted values | Required | Acceptance / semantics |
| --- | --- | --- | --- |
| stage_id | ENUM: PHASE_0 \| PHASE_0R \| R1 \| R2 \| R3 \| R4 \| R5 \| R6 \| R7 \| R8 \| R9 \| R10 \| R11 | R | Existing order; never invent extra technical stage. |
| distinct_investigation_result | TEXT | R | Actual distinct source-based result or missing evidence; not a task/activity tally. |
| upstream_model_refs | REF_LIST | R | Relevant prior IDs or no predecessor with actual reason. |
| decisive_source_or_unknown | TEXT | R | Exact evidence locator or precise unknown. |
| required_exit_predicates_and_evidence | TEXT | R | Enumerate each applicable actual gate predicate with decision/evidence; reference section closeout. |
| gate_decision | ENUM: SATISFIED \| BLOCKED \| NOT_REACHED | R | Baseline statuses only; BLOCKED after genuine feasible recovery; NOT_REACHED only if never attempted. |
| recovery_and_dependent_limits | TEXT | R | Observed failure/recovery or NONE with factual reason; name downstream impact. |
| next_permitted_action | TEXT | R | Exact authorized pending action/continuation, no inferred stop authority. |
| review_revision_and_prior_decision_ref | TEXT | R | Actual decision revision and previous superseded determination if any. |
| acceptance_evidence_ref | TEXT | R | Actual gate evidence or explicit missing item. |

## Copy-ready blank record
| Field key | Value to fill |
| --- | --- |
| stage_id | [ENUM: PHASE_0 \| PHASE_0R \| R1 \| R2 \| R3 \| R4 \| R5 \| R6 \| R7 \| R8 \| R9 \| R10 \| R11 — REQUIRED] |
| distinct_investigation_result | [TEXT — REQUIRED] |
| upstream_model_refs | [REF_LIST — REQUIRED] |
| decisive_source_or_unknown | [TEXT — REQUIRED] |
| required_exit_predicates_and_evidence | [TEXT — REQUIRED] |
| gate_decision | [ENUM: SATISFIED \| BLOCKED \| NOT_REACHED — REQUIRED] |
| recovery_and_dependent_limits | [TEXT — REQUIRED] |
| next_permitted_action | [TEXT — REQUIRED] |
| review_revision_and_prior_decision_ref | [TEXT — REQUIRED] |
| acceptance_evidence_ref | [TEXT — REQUIRED] |

## Completed-form illustration
> Fictional record-keeping illustration only. All DEMO references are fictional. A filled example can demonstrate an honest UNVERIFIED or NOT_PERFORMED status; it is not proof of completed work. Never copy an illustration into a live audit.
| Field key | Fictional example value |
| --- | --- |
| stage_id | R1 |
| distinct_investigation_result | No actual investigation in example |
| upstream_model_refs | DEMO-SCOPE-01 |
| decisive_source_or_unknown | Illustrative scope text not independently available |
| required_exit_predicates_and_evidence | Predicate: documented scope; UNVERIFIED |
| gate_decision | NOT_REACHED |
| recovery_and_dependent_limits | NONE — no work performed in example |
| next_permitted_action | Example only; no action authorized |
| review_revision_and_prior_decision_ref | DEMO-EVIDENCE-R1; no prior decision |
| acceptance_evidence_ref | UNVERIFIED — illustration |

## Acceptance conditions
- All thirteen actual stage rows retained; gate decisions not inferred from heading
- Do not force a halt after a blocked predecessor; preserve non-stop continuation and named evidence gaps
- Farthest entered is not last consecutive satisfied gate

---

# CYT-006 — Evidence revision and supersession — v1
**Canonical home:** Living record evidence trail / Evidence manifest  
**Author/ownership:** Owning role; other roles revalidate changed evidence  
**Population:** One per corrected or invalidated material evidence/record  
**Blueprint requirements:** DES-011, DES-017, DES-027

**Use:** Fill common envelope (or inherit explicitly from an identity-bound artifact), then copy the blank record. This is a schema view for an existing artifact, not a separate audit gate or authority. Keep all applicable baseline requirements.

## Field contract
| Field key | Type / permitted values | Required | Acceptance / semantics |
| --- | --- | --- | --- |
| revision_event_id | ID | R | Stable correction history ID. |
| previous_revision_ref | REF | R | Prior accepted or unverified artifact/record and status. |
| new_revision_ref | REF | R | Actual revised artifact/record identity. |
| affected_record_ids | ID_LIST | R | Exact subject IDs changed. |
| reason_and_observed_contradiction | TEXT | R | Precise new evidence or correction; preserve earlier disposition. |
| dependent_claims_and_criteria | REF_LIST | R | Affected records and review/criterion IDs requiring re-examination. |
| revalidation_state | TEXT | R | Current actual pending/revalidated status; no inferred PASS. |
| unaffected_preservation_basis | TEXT | R | Why unrelated work is unchanged. |
| history_provenance | TEXT | R | Identify contemporaneous/reconstructed evidence or exact unknown. |

## Copy-ready blank record
| Field key | Value to fill |
| --- | --- |
| revision_event_id | [ID — REQUIRED] |
| previous_revision_ref | [REF — REQUIRED] |
| new_revision_ref | [REF — REQUIRED] |
| affected_record_ids | [ID_LIST — REQUIRED] |
| reason_and_observed_contradiction | [TEXT — REQUIRED] |
| dependent_claims_and_criteria | [REF_LIST — REQUIRED] |
| revalidation_state | [TEXT — REQUIRED] |
| unaffected_preservation_basis | [TEXT — REQUIRED] |
| history_provenance | [TEXT — REQUIRED] |

## Completed-form illustration
> Fictional record-keeping illustration only. All DEMO references are fictional. A filled example can demonstrate an honest UNVERIFIED or NOT_PERFORMED status; it is not proof of completed work. Never copy an illustration into a live audit.
| Field key | Fictional example value |
| --- | --- |
| revision_event_id | DEMO-REV-01 |
| previous_revision_ref | DEMO-EVIDENCE-R1 |
| new_revision_ref | DEMO-EVIDENCE-R2 |
| affected_record_ids | DEMO-EV-01 |
| reason_and_observed_contradiction | Illustrative locator corrected; no substantive conclusion claimed |
| dependent_claims_and_criteria | DEMO-QC-01 |
| revalidation_state | PENDING — fictional |
| unaffected_preservation_basis | Only illustrative locator affected |
| history_provenance | ILLUSTRATION — no historical action claimed |

## Acceptance conditions
- Preserve previous decision and reason; stale review not applied to changed input
- Only accountable owner corrects underlying records; re-examine affected predicates

---

# CYT-007 — Phase 0 intake and collection receipt — v1
**Canonical home:** Living record header / Coverage  
**Author/ownership:** A1, only already authorized existing admission mechanism  
**Population:** One per actual intake/collector attempt; retain all attempts  
**Blueprint requirements:** DES-001, DES-024, DES-042

**Use:** Fill common envelope (or inherit explicitly from an identity-bound artifact), then copy the blank record. This is a schema view for an existing artifact, not a separate audit gate or authority. Keep all applicable baseline requirements.

## Field contract
| Field key | Type / permitted values | Required | Acceptance / semantics |
| --- | --- | --- | --- |
| attempt_id | ID | R | Actual source-bound request/attempt identity. |
| source_archive_and_admission_identity | TEXT | R | Exact ZIP name/size/digest; actual existing intake repository/branch/path/blob/tree/commit evidence, or specific unavailable details. |
| source_readback_verification | TEXT | R | Actual result of byte/hash verification or exact unavailable. |
| collector_revision_run_attempt | TEXT | R | Actual collector branch/version, run and attempt, or unavailable. |
| manifest_and_native_artifact_refs | REF_LIST | R | Actual report manifest and generated artifact identities or missing. |
| compile_inventory_and_configuration | TEXT | R | Observed build scope/configuration/contract inventory or exact limitation. |
| eligibility_record_refs | REF_LIST | R | Per-engine/unit actual eligibility table references. |
| actual_collection_outcome | TEXT | R | Native observed outcome, never promoted based on green run. |
| failure_or_not_applicable_details | TEXT | R | Exact missing/failed operation vs proven non-applicability; no invented execution. |
| recovery_refs | TEXT | R | Observed attempts and outcomes or NONE with reason. |
| admission_gate_ref | REF | R | Current Phase 0 stage gate record. |

## Copy-ready blank record
| Field key | Value to fill |
| --- | --- |
| attempt_id | [ID — REQUIRED] |
| source_archive_and_admission_identity | [TEXT — REQUIRED] |
| source_readback_verification | [TEXT — REQUIRED] |
| collector_revision_run_attempt | [TEXT — REQUIRED] |
| manifest_and_native_artifact_refs | [REF_LIST — REQUIRED] |
| compile_inventory_and_configuration | [TEXT — REQUIRED] |
| eligibility_record_refs | [REF_LIST — REQUIRED] |
| actual_collection_outcome | [TEXT — REQUIRED] |
| failure_or_not_applicable_details | [TEXT — REQUIRED] |
| recovery_refs | [TEXT — REQUIRED] |
| admission_gate_ref | [REF — REQUIRED] |

## Completed-form illustration
> Fictional record-keeping illustration only. All DEMO references are fictional. A filled example can demonstrate an honest UNVERIFIED or NOT_PERFORMED status; it is not proof of completed work. Never copy an illustration into a live audit.
| Field key | Fictional example value |
| --- | --- |
| attempt_id | DEMO-ATTEMPT-01 |
| source_archive_and_admission_identity | NOT_OBSERVED — fictional example |
| source_readback_verification | NOT_OBSERVED — no intake |
| collector_revision_run_attempt | NOT_OBSERVED — no collector |
| manifest_and_native_artifact_refs | NOT_OBSERVED |
| compile_inventory_and_configuration | NOT_OBSERVED — no build |
| eligibility_record_refs | DEMO-ELIG-01 |
| actual_collection_outcome | NOT_OBSERVED |
| failure_or_not_applicable_details | No real run in illustration |
| recovery_refs | NONE — example only |
| admission_gate_ref | DEMO-GATE-0; not reached |

## Acceptance conditions
- All expected receipts bound to exact source/run; no missing native artifact relabeled zero
- No new tool authorization granted by this form; preserve actual prior intake rules

---

# CYT-008 — Engine / unit eligibility and native report inventory — v1
**Canonical home:** Section 0R / Coverage  
**Author/ownership:** A1  
**Population:** One per manifest-declared engine and applicable natural analysis unit; include positive ineligibility evidence  
**Blueprint requirements:** DES-001, DES-024, DES-035

**Use:** Fill common envelope (or inherit explicitly from an identity-bound artifact), then copy the blank record. This is a schema view for an existing artifact, not a separate audit gate or authority. Keep all applicable baseline requirements.

## Field contract
| Field key | Type / permitted values | Required | Acceptance / semantics |
| --- | --- | --- | --- |
| eligibility_id | ID | R | Stable unit/engine row identity. |
| engine_family_version | TEXT | R | Exact engine/report family/version as reported. |
| analysis_unit_source_build_identity | TEXT | R | Natural unit, source/build identity and scope. |
| eligibility | ENUM: ELIGIBLE_COMPLETED \| PROVEN_NOT_APPLICABLE \| ELIGIBLE_FAILED_OR_UNVERIFIED | R | Evidence-backed classification; a timeout alone does not establish inapplicability. |
| eligibility_evidence | TEXT | R | Exact source/tool/build compatibility evidence or missing basis. |
| native_status_original | TEXT | R | Retain exact native outcome, not normalized into success. |
| native_artifact_identity | REF | R | Exact path/hash/manifest or NOT_GENERATED_PROVEN_INAPPLICABLE with positive proof. |
| observed_native_count | UINT_OR_NOT_OBSERVED | R | Observed nonnegative integer or NOT_OBSERVED; no invented zero. |
| suppression_diagnostic_scope | TEXT | R | Actual suppressed/included/diagnostic coverage and limits. |
| recovery_and_scope_impact | TEXT | R | Actual feasible recovery and coverage gap; ineligible not failed. |
| owner_exception_ref | REF | R | Exact verified exception or NONE. |

## Copy-ready blank record
| Field key | Value to fill |
| --- | --- |
| eligibility_id | [ID — REQUIRED] |
| engine_family_version | [TEXT — REQUIRED] |
| analysis_unit_source_build_identity | [TEXT — REQUIRED] |
| eligibility | [ENUM: ELIGIBLE_COMPLETED \| PROVEN_NOT_APPLICABLE \| ELIGIBLE_FAILED_OR_UNVERIFIED — REQUIRED] |
| eligibility_evidence | [TEXT — REQUIRED] |
| native_status_original | [TEXT — REQUIRED] |
| native_artifact_identity | [REF — REQUIRED] |
| observed_native_count | [UINT_OR_NOT_OBSERVED — REQUIRED] |
| suppression_diagnostic_scope | [TEXT — REQUIRED] |
| recovery_and_scope_impact | [TEXT — REQUIRED] |
| owner_exception_ref | [REF — REQUIRED] |

## Completed-form illustration
> Fictional record-keeping illustration only. All DEMO references are fictional. A filled example can demonstrate an honest UNVERIFIED or NOT_PERFORMED status; it is not proof of completed work. Never copy an illustration into a live audit.
| Field key | Fictional example value |
| --- | --- |
| eligibility_id | DEMO-ELIG-01 |
| engine_family_version | DEMO-SCANNER; version not observed |
| analysis_unit_source_build_identity | DEMO-SCOPE-01; build not observed |
| eligibility | ELIGIBLE_FAILED_OR_UNVERIFIED |
| eligibility_evidence | No actual tool input examined in illustration |
| native_status_original | NOT_OBSERVED |
| native_artifact_identity | NOT_OBSERVED |
| observed_native_count | NOT_OBSERVED |
| suppression_diagnostic_scope | NOT_OBSERVED |
| recovery_and_scope_impact | No actual execution claimed; mechanical coverage unverified |
| owner_exception_ref | NONE |

## Acceptance conditions
- Full applicable engine/unit population retained; observed count from artifact only
- Proof for each non-applicable unit; no presumed tool success, no missing-as-zero

---

# CYT-009 — Native raw item inventory — v1
**Canonical home:** Raw detections worksheet / Section 0R index  
**Author/ownership:** A1  
**Population:** One original observed item per row; no dropped/suppressed/reordered positions  
**Blueprint requirements:** DES-010, DES-036

**Use:** Fill common envelope (or inherit explicitly from an identity-bound artifact), then copy the blank record. This is a schema view for an existing artifact, not a separate audit gate or authority. Keep all applicable baseline requirements.

## Field contract
| Field key | Type / permitted values | Required | Acceptance / semantics |
| --- | --- | --- | --- |
| raw_id | ID | R | Preserve original stable engine-prefix positional/native ID scheme. |
| native_report_identity | REF | R | Immutable report locator/hash; exact source/run/analysis unit. |
| native_original_position | LOCATOR | R | Exact array index/path or other native identifier; preserve original order. |
| native_rule_identifier | TEXT | R | Original detector/rule/advisory identity. |
| native_description_or_locator | TEXT | R | Original wording or exact immutable full-text locator; preserve as text. |
| native_status_severity_confidence_suppression | TEXT | R | Actual native status; do not convert to audit severity. |
| source_or_runtime_anchor | LOCATOR | R | Exact original source or build locator; unmapped if missing. |
| canonical_id | ID | R | Exactly one admitted canonical investigation after reconciliation. |
| member_specific_equivalence_and_limit | TEXT | R | Why mapped or retained distinct; preserve uncertainty. |
| evidence_and_final_disposition_ref | REF_LIST | R | Actual linked investigation/evidence; preserve raw-specific qualification. |

## Copy-ready blank record
| Field key | Value to fill |
| --- | --- |
| raw_id | [ID — REQUIRED] |
| native_report_identity | [REF — REQUIRED] |
| native_original_position | [LOCATOR — REQUIRED] |
| native_rule_identifier | [TEXT — REQUIRED] |
| native_description_or_locator | [TEXT — REQUIRED] |
| native_status_severity_confidence_suppression | [TEXT — REQUIRED] |
| source_or_runtime_anchor | [LOCATOR — REQUIRED] |
| canonical_id | [ID — REQUIRED] |
| member_specific_equivalence_and_limit | [TEXT — REQUIRED] |
| evidence_and_final_disposition_ref | [REF_LIST — REQUIRED] |

## Completed-form illustration
> Fictional record-keeping illustration only. All DEMO references are fictional. A filled example can demonstrate an honest UNVERIFIED or NOT_PERFORMED status; it is not proof of completed work. Never copy an illustration into a live audit.
| Field key | Fictional example value |
| --- | --- |
| raw_id | DEMO-RAW-0001 |
| native_report_identity | DEMO-REPORT-R1 — fictional |
| native_original_position | demo.records[0] (illustrative) |
| native_rule_identifier | DEMO-DOC-01 |
| native_description_or_locator | Fictional formatting observation only |
| native_status_severity_confidence_suppression | ILLUSTRATIVE / no native severity / suppression unknown |
| source_or_runtime_anchor | DEMO note §1 (not actual source) |
| canonical_id | DEMO-DET-0001 |
| member_specific_equivalence_and_limit | Singleton illustration; no causal equivalence asserted |
| evidence_and_final_disposition_ref | DEMO-DET-0001; UNRESOLVED |

## Acceptance conditions
- Complete original observed item set; exact one-to-one membership; raw native text never formulas
- No raw rows for unobserved reports

---

# CYT-010 — Canonical investigation / source-origin concern — v1
**Canonical home:** Section 0R; Canonical investigations worksheet  
**Author/ownership:** A1; A2 reviews substantive support  
**Population:** One per distinct observed defensive concern or separately identified source-origin observation  
**Blueprint requirements:** DES-010, DES-035, DES-036

**Use:** Fill common envelope (or inherit explicitly from an identity-bound artifact), then copy the blank record. This is a schema view for an existing artifact, not a separate audit gate or authority. Keep all applicable baseline requirements.

## Field contract
| Field key | Type / permitted values | Required | Acceptance / semantics |
| --- | --- | --- | --- |
| canonical_id | ID | R | Existing DET ID or explicitly separate auditor-origin ID. |
| origin_and_raw_members | ID_LIST | R | All raw members/engines or separately labeled source origin (not a raw count). |
| concern_and_protected_requirement | TEXT | R | Precisely bounded documentary/defensive requirement under review. |
| grouping_decision | ENUM: SINGLETON \| SAME_ENGINE_COLLAPSE \| CROSS_ENGINE_MATCH \| UNRESOLVED_POSSIBLE_OVERLAP \| SOURCE_ORIGIN | R | Actual grouping and rationale; source origin excluded from machine counts. |
| grouping_evidence_and_overlap_refs | TEXT | R | Actual equivalence rationale; unresolved possible overlap separate. |
| source_build_implementation_refs | TEXT | R | Exact source, implementation origin, build/version facts or unknown. |
| documented_applicable_scope_and_conditions | TEXT | R | Requirement context, proof domain and applicable alternatives; name unanswered premise. |
| observations_and_decisive_reasoning | TEXT | R | Relevant actual evidence, property/impact relationship and support/limit. |
| applicable_safeguards_recovery_and_limits | TEXT | R | Source-based defensive review evidence or justified non-applicability. |
| counterevidence_and_adjudication | TEXT | R | Strongest relevant contrary evidence/intent and actual examination result. |
| disposition | ENUM: OPEN_SOURCE_REVIEW \| SUPPORTED_SOURCE_DEFECT \| CONDITIONAL_RISK \| REFUTED \| INTENTIONAL_NO_DEMONSTRATED_DEFECT \| UNRESOLVED | R | OPEN only during review; final unresolved named fact/needed evidence. |
| confidence_and_severity | TEXT | R | Evidence confidence basis, severity only supported security issue. |
| needed_evidence_or_recommendation | TEXT | R | Exact remaining evidence or supported preserving recommendation. |
| reporting_class | ENUM: SECURITY_FINDING \| MINOR \| GAS \| OTHER_NONISSUE \| UNRESOLVED | R | Do not promote unsupported concerns. |
| report_id_model_evidence_refs | REF_LIST | R | Accepted report ID where applicable; S–R evidence IDs; independent review. |
| depth_and_rationale | TEXT | R | Standard/Extended/High assurance, materiality basis and limits. |

## Copy-ready blank record
| Field key | Value to fill |
| --- | --- |
| canonical_id | [ID — REQUIRED] |
| origin_and_raw_members | [ID_LIST — REQUIRED] |
| concern_and_protected_requirement | [TEXT — REQUIRED] |
| grouping_decision | [ENUM: SINGLETON \| SAME_ENGINE_COLLAPSE \| CROSS_ENGINE_MATCH \| UNRESOLVED_POSSIBLE_OVERLAP \| SOURCE_ORIGIN — REQUIRED] |
| grouping_evidence_and_overlap_refs | [TEXT — REQUIRED] |
| source_build_implementation_refs | [TEXT — REQUIRED] |
| documented_applicable_scope_and_conditions | [TEXT — REQUIRED] |
| observations_and_decisive_reasoning | [TEXT — REQUIRED] |
| applicable_safeguards_recovery_and_limits | [TEXT — REQUIRED] |
| counterevidence_and_adjudication | [TEXT — REQUIRED] |
| disposition | [ENUM: OPEN_SOURCE_REVIEW \| SUPPORTED_SOURCE_DEFECT \| CONDITIONAL_RISK \| REFUTED \| INTENTIONAL_NO_DEMONSTRATED_DEFECT \| UNRESOLVED — REQUIRED] |
| confidence_and_severity | [TEXT — REQUIRED] |
| needed_evidence_or_recommendation | [TEXT — REQUIRED] |
| reporting_class | [ENUM: SECURITY_FINDING \| MINOR \| GAS \| OTHER_NONISSUE \| UNRESOLVED — REQUIRED] |
| report_id_model_evidence_refs | [REF_LIST — REQUIRED] |
| depth_and_rationale | [TEXT — REQUIRED] |

## Completed-form illustration
> Fictional record-keeping illustration only. All DEMO references are fictional. A filled example can demonstrate an honest UNVERIFIED or NOT_PERFORMED status; it is not proof of completed work. Never copy an illustration into a live audit.
| Field key | Fictional example value |
| --- | --- |
| canonical_id | DEMO-DET-0001 |
| origin_and_raw_members | DEMO-RAW-0001 |
| concern_and_protected_requirement | Fictional documentation completeness observation; DEMO-REQ-01 |
| grouping_decision | SINGLETON |
| grouping_evidence_and_overlap_refs | Singleton; no equivalence claimed |
| source_build_implementation_refs | DEMO scope note §1; no actual build/source |
| documented_applicable_scope_and_conditions | Illustrative document present; actual approved intent unknown |
| observations_and_decisive_reasoning | No substantive technical evidence; documentary example only |
| applicable_safeguards_recovery_and_limits | NOT APPLICABLE — illustration is documentary, no implementation asserted |
| counterevidence_and_adjudication | Actual source or approved rule not supplied |
| disposition | UNRESOLVED |
| confidence_and_severity | UNVERIFIED; no security severity |
| needed_evidence_or_recommendation | Actual approved rule would be required |
| reporting_class | UNRESOLVED |
| report_id_model_evidence_refs | No accepted report ID; DEMO-EV-01 |
| depth_and_rationale | STANDARD — nontechnical documentation illustration |

## Acceptance conditions
- Every observed raw member accounted; source-origin separately identified
- Native severity never final verdict; actual evidence/strong contrary review needed; no vague unsupported dismissal
- Do not count nonissues or unresolved concerns as confirmed security findings

---

# CYT-011 — Raw-to-canonical reconciliation summary — v1
**Canonical home:** Section 0R / Coverage  
**Author/ownership:** A1; A4 independently reconciles  
**Population:** One per source-bound collection/reconciliation revision  
**Blueprint requirements:** DES-001, DES-006, DES-010, DES-025

**Use:** Fill common envelope (or inherit explicitly from an identity-bound artifact), then copy the blank record. This is a schema view for an existing artifact, not a separate audit gate or authority. Keep all applicable baseline requirements.

## Field contract
| Field key | Type / permitted values | Required | Acceptance / semantics |
| --- | --- | --- | --- |
| reconciliation_id | ID | R | Stable identity and source/run binding. |
| produced_artifacts_and_status_refs | REF_LIST | R | All manifest-declared observed reports including diagnostics; non-produced separate. |
| per_family_counts_and_unobserved | TEXT | R | Actual observed count or NOT_OBSERVED, not absent-as-zero. |
| T_observed_raw_total | UINT_OR_NOT_OBSERVED | R | Sum observed native item positions only; if input incomplete state partial observed count with limitations. |
| U_scanner_canonical_groups | UINT_OR_NOT_OBSERVED | R | Unique scanner-origin groups; if incomplete distinguish incomplete count. |
| X_cross_engine_groups_Y_single_engine | TEXT | R | Counts with U=X+Y where known; retain source-origin outside scanner totals. |
| membership_total_and_missing_duplicate_out_of_range | TEXT | R | Actual membership count, exact discrepant raw IDs and verification method. |
| mythril_only_and_source_origin_counts | TEXT | R | Separate verified subcounts or NOT_OBSERVED, no confusion with total native alerts. |
| uncertain_overlaps_and_missing_reports | TEXT | R | Exact unresolved grouping, omitted reports or evidence limits. |
| conservation_and_gate_ref | TEXT | R | Observed comparison, exact discrepancy and Phase 0R gate record. |

## Copy-ready blank record
| Field key | Value to fill |
| --- | --- |
| reconciliation_id | [ID — REQUIRED] |
| produced_artifacts_and_status_refs | [REF_LIST — REQUIRED] |
| per_family_counts_and_unobserved | [TEXT — REQUIRED] |
| T_observed_raw_total | [UINT_OR_NOT_OBSERVED — REQUIRED] |
| U_scanner_canonical_groups | [UINT_OR_NOT_OBSERVED — REQUIRED] |
| X_cross_engine_groups_Y_single_engine | [TEXT — REQUIRED] |
| membership_total_and_missing_duplicate_out_of_range | [TEXT — REQUIRED] |
| mythril_only_and_source_origin_counts | [TEXT — REQUIRED] |
| uncertain_overlaps_and_missing_reports | [TEXT — REQUIRED] |
| conservation_and_gate_ref | [TEXT — REQUIRED] |

## Completed-form illustration
> Fictional record-keeping illustration only. All DEMO references are fictional. A filled example can demonstrate an honest UNVERIFIED or NOT_PERFORMED status; it is not proof of completed work. Never copy an illustration into a live audit.
| Field key | Fictional example value |
| --- | --- |
| reconciliation_id | DEMO-RECON-01 |
| produced_artifacts_and_status_refs | NOT_OBSERVED — fictional report inventory |
| per_family_counts_and_unobserved | NOT_OBSERVED for every real family |
| T_observed_raw_total | NOT_OBSERVED |
| U_scanner_canonical_groups | NOT_OBSERVED |
| X_cross_engine_groups_Y_single_engine | NOT_OBSERVED |
| membership_total_and_missing_duplicate_out_of_range | UNVERIFIED — no actual arrays |
| mythril_only_and_source_origin_counts | NOT_OBSERVED |
| uncertain_overlaps_and_missing_reports | No actual grouping performed |
| conservation_and_gate_ref | NOT_REACHED — illustration |

## Acceptance conditions
- When observed T known, every observed raw position appears exactly once, membership sum=T, U=X+Y
- Verified empty observed population is not missing data; preserve eligibility and missing report distinction

---

# CYT-012 — S — System component and source-role mapping — v1
**Canonical home:** Living record §1 / source scope  
**Author/ownership:** A1  
**Population:** One per significant actual component, integrated into existing S record  
**Blueprint requirements:** DES-003, DES-004, DES-005

**Use:** Fill common envelope (or inherit explicitly from an identity-bound artifact), then copy the blank record. This is a schema view for an existing artifact, not a separate audit gate or authority. Keep all applicable baseline requirements.

## Field contract
| Field key | Type / permitted values | Required | Acceptance / semantics |
| --- | --- | --- | --- |
| S_id | ID | R | Existing stable system/component identity. |
| component_and_source_anchor | LOCATOR | R | Actual component and exact meaningful source locator. |
| documented_service_role | TEXT | R | Actual service/ownership/rights in plain language, evidence basis. |
| owned_state_asset_protected_right | TEXT | R | Specific protected state/right if established. |
| connected_flow_refs | REF_LIST | R | Existing connected F IDs or exact unresolved link. |
| intent_and_trust_limit | TEXT | R | Approved design distinction, explicit unknown. |
| scope_unit_and_exclusion_refs | REF_LIST | R | Admitted component scope and reasoned limits. |
| evidence_refs | REF_LIST | R | Relevant source/EV and review disposition. |

## Copy-ready blank record
| Field key | Value to fill |
| --- | --- |
| S_id | [ID — REQUIRED] |
| component_and_source_anchor | [LOCATOR — REQUIRED] |
| documented_service_role | [TEXT — REQUIRED] |
| owned_state_asset_protected_right | [TEXT — REQUIRED] |
| connected_flow_refs | [REF_LIST — REQUIRED] |
| intent_and_trust_limit | [TEXT — REQUIRED] |
| scope_unit_and_exclusion_refs | [REF_LIST — REQUIRED] |
| evidence_refs | [REF_LIST — REQUIRED] |

## Completed-form illustration
> Fictional record-keeping illustration only. All DEMO references are fictional. A filled example can demonstrate an honest UNVERIFIED or NOT_PERFORMED status; it is not proof of completed work. Never copy an illustration into a live audit.
| Field key | Fictional example value |
| --- | --- |
| S_id | DEMO-S-1 |
| component_and_source_anchor | DEMO component record §1; fictional |
| documented_service_role | Fictional registry of documents, no contract behavior asserted |
| owned_state_asset_protected_right | Documentation integrity only in example |
| connected_flow_refs | UNVERIFIED — no flow reviewed |
| intent_and_trust_limit | Actual design unavailable |
| scope_unit_and_exclusion_refs | DEMO-SCOPE-01 |
| evidence_refs | DEMO-EV-01; UNVERIFIED |

## Acceptance conditions
- Significant components, relevant helpers and material interfaces reconciled
- Source-bound role/rights not inferred from names; actual design intent distinguished

---

# CYT-013 — REQ — Protected requirement and applicability — v1
**Canonical home:** Living record §1 / Requirements logical view  
**Author/ownership:** A1; independent review later  
**Population:** One per material applicable property/requirement, retain family exclusions  
**Blueprint requirements:** DES-003, DES-004, DES-008

**Use:** Fill common envelope (or inherit explicitly from an identity-bound artifact), then copy the blank record. This is a schema view for an existing artifact, not a separate audit gate or authority. Keep all applicable baseline requirements.

## Field contract
| Field key | Type / permitted values | Required | Acceptance / semantics |
| --- | --- | --- | --- |
| requirement_id | ID | R | Stable ID; do not reuse after substantive change. |
| protection_family | ENUM: CUSTODY \| ENTITLEMENT \| ACCOUNTING \| AUTHORITY \| EXIT_SETTLEMENT \| RECOVERY_EMERGENCY \| EXTERNAL_DEPENDENCY \| UPGRADE_INTEGRATION \| OTHER_APPROVED | R | Actual family; scope-specific reason. |
| requirement_statement | TEXT | R | Precise defensive requirement from approved intent or qualified source expectation. |
| authority_and_evidence_basis | TEXT | R | Approved specification, observed source-derived expectation or unknown. |
| stakeholders_and_scope | TEXT | R | Affected parties, units, material effect and scope. |
| applicability | ENUM: APPLICABLE \| NOT_APPLICABLE_PROVEN \| UNVERIFIED | R | Positive reason for exclusion; cannot use absence alone. |
| applicability_materiality_reason | TEXT | R | Actual evidence supports scope and effect; explicit limit. |
| model_and_evidence_refs | REF_LIST | R | S/F/L/T/C/D/H/W/E/J/R and EV links as available. |
| conditions_and_assumptions | TEXT | R | Applicable proof domain and bounded unknowns. |
| review_disposition_ref | TEXT | R | Actual independent requirement review or UNVERIFIED. |

## Copy-ready blank record
| Field key | Value to fill |
| --- | --- |
| requirement_id | [ID — REQUIRED] |
| protection_family | [ENUM: CUSTODY \| ENTITLEMENT \| ACCOUNTING \| AUTHORITY \| EXIT_SETTLEMENT \| RECOVERY_EMERGENCY \| EXTERNAL_DEPENDENCY \| UPGRADE_INTEGRATION \| OTHER_APPROVED — REQUIRED] |
| requirement_statement | [TEXT — REQUIRED] |
| authority_and_evidence_basis | [TEXT — REQUIRED] |
| stakeholders_and_scope | [TEXT — REQUIRED] |
| applicability | [ENUM: APPLICABLE \| NOT_APPLICABLE_PROVEN \| UNVERIFIED — REQUIRED] |
| applicability_materiality_reason | [TEXT — REQUIRED] |
| model_and_evidence_refs | [REF_LIST — REQUIRED] |
| conditions_and_assumptions | [TEXT — REQUIRED] |
| review_disposition_ref | [TEXT — REQUIRED] |

## Completed-form illustration
> Fictional record-keeping illustration only. All DEMO references are fictional. A filled example can demonstrate an honest UNVERIFIED or NOT_PERFORMED status; it is not proof of completed work. Never copy an illustration into a live audit.
| Field key | Fictional example value |
| --- | --- |
| requirement_id | DEMO-REQ-01 |
| protection_family | OTHER_APPROVED |
| requirement_statement | Fictional requirement: preserve immutable document identity |
| authority_and_evidence_basis | Assumption-dependent illustration; no approved design attached |
| stakeholders_and_scope | Document recipient; DEMO-SCOPE-01 |
| applicability | UNVERIFIED |
| applicability_materiality_reason | Example cannot establish actual applicability |
| model_and_evidence_refs | DEMO-S-1; DEMO-EV-01 |
| conditions_and_assumptions | Actual document source identity unverified |
| review_disposition_ref | UNVERIFIED — illustrative |

## Acceptance conditions
- All applicable protection families considered; explicit positive family non-applicability
- Do not promote an inferred protection into approved specification

---

# CYT-014 — F — Connected material operation evidence — v1
**Canonical home:** Living record §2 / existing F map  
**Author/ownership:** A1  
**Population:** One per distinct material operation with justified shared implementation equivalence  
**Blueprint requirements:** DES-004, DES-005, DES-006

**Use:** Fill common envelope (or inherit explicitly from an identity-bound artifact), then copy the blank record. This is a schema view for an existing artifact, not a separate audit gate or authority. Keep all applicable baseline requirements.

## Field contract
| Field key | Type / permitted values | Required | Acceptance / semantics |
| --- | --- | --- | --- |
| F_id | ID | R | Existing stable F ID. |
| applicable_requirement_and_scope | REF_LIST | R | Linked REQ and admitted units. |
| entry_signatures_and_role | TEXT | R | Exact actual signature(s) and effective authorized role; no invented function names. |
| guard_and_local_state_observation | TEXT | R | Exact observed implementation evidence relevant to protected effect. |
| connected_source_and_boundary_refs | TEXT | R | Actual caller/callee implementation anchors and D unknowns; no invented chain. |
| observed_effect_and_beneficiary | TEXT | R | Source-grounded actual protected effect or exact missing fact. |
| applicable_alternative_terminal_and_recovery | TEXT | R | Material alternative or bounded shared path explanation. |
| material_read_only_dependencies | TEXT | R | Read-only dependency controlling protected effect or positive absence. |
| equivalence_exclusions_or_unmapped_refs | TEXT | R | Actual alternative/equivalence justification, missing material entries. |
| source_and_review_evidence_refs | REF_LIST | R | Current source/EV plus independent disposition. |

## Copy-ready blank record
| Field key | Value to fill |
| --- | --- |
| F_id | [ID — REQUIRED] |
| applicable_requirement_and_scope | [REF_LIST — REQUIRED] |
| entry_signatures_and_role | [TEXT — REQUIRED] |
| guard_and_local_state_observation | [TEXT — REQUIRED] |
| connected_source_and_boundary_refs | [TEXT — REQUIRED] |
| observed_effect_and_beneficiary | [TEXT — REQUIRED] |
| applicable_alternative_terminal_and_recovery | [TEXT — REQUIRED] |
| material_read_only_dependencies | [TEXT — REQUIRED] |
| equivalence_exclusions_or_unmapped_refs | [TEXT — REQUIRED] |
| source_and_review_evidence_refs | [REF_LIST — REQUIRED] |

## Completed-form illustration
> Fictional record-keeping illustration only. All DEMO references are fictional. A filled example can demonstrate an honest UNVERIFIED or NOT_PERFORMED status; it is not proof of completed work. Never copy an illustration into a live audit.
| Field key | Fictional example value |
| --- | --- |
| F_id | DEMO-F-1 |
| applicable_requirement_and_scope | DEMO-REQ-01; DEMO-SCOPE-01 |
| entry_signatures_and_role | NOT_OBSERVED — example has no code |
| guard_and_local_state_observation | NOT_OBSERVED — no source |
| connected_source_and_boundary_refs | UNVERIFIED — no actual connected implementation |
| observed_effect_and_beneficiary | UNVERIFIED — no protected effect established |
| applicable_alternative_terminal_and_recovery | UNVERIFIED — no implementation |
| material_read_only_dependencies | UNVERIFIED |
| equivalence_exclusions_or_unmapped_refs | NOT_TRACED — no code inspected |
| source_and_review_evidence_refs | DEMO-EV-01; UNVERIFIED |

## Acceptance conditions
- Complete actual local semantic trace per material operation or explicit missing path; inventory alone not sufficient
- No unobserved external behavior claim; exact boundary and remaining limitation

---

# CYT-015 — L — Economic ownership / accounting relationship — v1
**Canonical home:** Living record §3 / L register  
**Author/ownership:** A1  
**Population:** One per actual applicable custody/entitlement/conservation relationship  
**Blueprint requirements:** DES-004, DES-007, DES-008

**Use:** Fill common envelope (or inherit explicitly from an identity-bound artifact), then copy the blank record. This is a schema view for an existing artifact, not a separate audit gate or authority. Keep all applicable baseline requirements.

## Field contract
| Field key | Type / permitted values | Required | Acceptance / semantics |
| --- | --- | --- | --- |
| L_id | ID | R | Existing L identity. |
| property_requirement_and_stakeholders | REF_LIST | R | REQ/property and relevant balances/claims/rights. |
| expected_relation_and_units | TEXT | R | Verified requirement, actual symbolic terms/units; unknown explicit. |
| implemented_relationship_and_evidence | TEXT | R | Actual source-supported relation and anchors, or unknown. |
| timing_state_change_and_settlement | TEXT | R | F/T references, changes, accrual or settlement. |
| recorded_vs_realizable_terms | TEXT | R | Known and unknown assets/claims/fees/rounding/reserves where applicable. |
| decisive_observation_for_reconciliation | TEXT | R | What actual evidence would settle validity of documented relation; no operational misuse scenario. |
| D_boundary_and_recovery_limits | TEXT | R | Precise dependency/unknown and remaining claim preservation. |
| evidence_refs_and_classification | REF_LIST | R | EV links, scope, evidence basis and review. |

## Copy-ready blank record
| Field key | Value to fill |
| --- | --- |
| L_id | [ID — REQUIRED] |
| property_requirement_and_stakeholders | [REF_LIST — REQUIRED] |
| expected_relation_and_units | [TEXT — REQUIRED] |
| implemented_relationship_and_evidence | [TEXT — REQUIRED] |
| timing_state_change_and_settlement | [TEXT — REQUIRED] |
| recorded_vs_realizable_terms | [TEXT — REQUIRED] |
| decisive_observation_for_reconciliation | [TEXT — REQUIRED] |
| D_boundary_and_recovery_limits | [TEXT — REQUIRED] |
| evidence_refs_and_classification | [REF_LIST — REQUIRED] |

## Completed-form illustration
> Fictional record-keeping illustration only. All DEMO references are fictional. A filled example can demonstrate an honest UNVERIFIED or NOT_PERFORMED status; it is not proof of completed work. Never copy an illustration into a live audit.
| Field key | Fictional example value |
| --- | --- |
| L_id | DEMO-L-1 |
| property_requirement_and_stakeholders | DEMO-REQ-01; no actual economic claim |
| expected_relation_and_units | NOT APPLICABLE TO ILLUSTRATION — no economic data |
| implemented_relationship_and_evidence | UNVERIFIED — no source |
| timing_state_change_and_settlement | UNVERIFIED |
| recorded_vs_realizable_terms | No actual economic terms supplied |
| decisive_observation_for_reconciliation | Actual approved requirement and matching source observation needed |
| D_boundary_and_recovery_limits | UNVERIFIED |
| evidence_refs_and_classification | DEMO-EV-01; UNRESOLVED |

## Acceptance conditions
- Unit-aware documented/implemented relations and settlement/recovery limits; unknown never zero
- No invented economic quantities or guarantees

---

# CYT-016 — T — Lifecycle and legitimate recovery evidence — v1
**Canonical home:** Living record §4 / T register  
**Author/ownership:** A1  
**Population:** One per material documented lifecycle/claim  
**Blueprint requirements:** DES-004, DES-005, DES-013

**Use:** Fill common envelope (or inherit explicitly from an identity-bound artifact), then copy the blank record. This is a schema view for an existing artifact, not a separate audit gate or authority. Keep all applicable baseline requirements.

## Field contract
| Field key | Type / permitted values | Required | Acceptance / semantics |
| --- | --- | --- | --- |
| T_id | ID | R | Existing stable lifecycle ID. |
| requirement_and_claim | REF_LIST | R | REQ/L and affected protected entitlement. |
| entry_intermediate_terminal_states | TEXT | R | Actual authorized normal lifecycle as documented by source. |
| applicable_time_conditions | TEXT | R | Actual time/state terms and evidence. |
| interruptions_and_recovery_observations | TEXT | R | Evidence of legitimate cancellation/recovery/interruption and applicability. |
| terminal_or_alternative_states | TEXT | R | Applicable terminal states and proof boundaries; positive non-applicability if justified. |
| settlement_conclusion_and_limitations | TEXT | R | Bounded conclusion about claim recovery with exact decisive evidence. |
| F_L_D_and_evidence_refs | REF_LIST | R | Existing model and source observation/review. |

## Copy-ready blank record
| Field key | Value to fill |
| --- | --- |
| T_id | [ID — REQUIRED] |
| requirement_and_claim | [REF_LIST — REQUIRED] |
| entry_intermediate_terminal_states | [TEXT — REQUIRED] |
| applicable_time_conditions | [TEXT — REQUIRED] |
| interruptions_and_recovery_observations | [TEXT — REQUIRED] |
| terminal_or_alternative_states | [TEXT — REQUIRED] |
| settlement_conclusion_and_limitations | [TEXT — REQUIRED] |
| F_L_D_and_evidence_refs | [REF_LIST — REQUIRED] |

## Completed-form illustration
> Fictional record-keeping illustration only. All DEMO references are fictional. A filled example can demonstrate an honest UNVERIFIED or NOT_PERFORMED status; it is not proof of completed work. Never copy an illustration into a live audit.
| Field key | Fictional example value |
| --- | --- |
| T_id | DEMO-T-1 |
| requirement_and_claim | DEMO-REQ-01; no claim asserted |
| entry_intermediate_terminal_states | UNVERIFIED — no source inspected |
| applicable_time_conditions | UNVERIFIED |
| interruptions_and_recovery_observations | UNVERIFIED — no actual lifecycle |
| terminal_or_alternative_states | UNVERIFIED |
| settlement_conclusion_and_limitations | UNRESOLVED — no actual evidence |
| F_L_D_and_evidence_refs | DEMO-EV-01; UNVERIFIED |

## Acceptance conditions
- Material lifetime and legitimate recovery documented; no presumed terminal guarantee
- Missing available source remains unfinished rather than external assumption

---

# CYT-017 — C — Authority and trust assessment — v1
**Canonical home:** Living record §5 / C register  
**Author/ownership:** A1  
**Population:** One per material documented actor/capability relation  
**Blueprint requirements:** DES-004, DES-005, DES-009

**Use:** Fill common envelope (or inherit explicitly from an identity-bound artifact), then copy the blank record. This is a schema view for an existing artifact, not a separate audit gate or authority. Keep all applicable baseline requirements.

## Field contract
| Field key | Type / permitted values | Required | Acceptance / semantics |
| --- | --- | --- | --- |
| C_id | ID | R | Stable capability evidence identity. |
| actor_and_role | TEXT | R | Actual effective actor/role from source; no inferred administrator. |
| capability_and_source_limits | TEXT | R | Evidence of approved capability and real control limits. |
| F_T_property_refs | REF_LIST | R | Protected state/property and affected authorized transitions. |
| implementation_and_control_anchor | LOCATOR | R | Exact observed role/control implementation origin. |
| documented_trust_and_intent | TEXT | R | Distinguish documented accepted powers from unexplained assumption. |
| evidence_review_and_limit | REF_LIST | R | Source/EV and qualified independent disposition. |

## Copy-ready blank record
| Field key | Value to fill |
| --- | --- |
| C_id | [ID — REQUIRED] |
| actor_and_role | [TEXT — REQUIRED] |
| capability_and_source_limits | [TEXT — REQUIRED] |
| F_T_property_refs | [REF_LIST — REQUIRED] |
| implementation_and_control_anchor | [LOCATOR — REQUIRED] |
| documented_trust_and_intent | [TEXT — REQUIRED] |
| evidence_review_and_limit | [REF_LIST — REQUIRED] |

## Completed-form illustration
> Fictional record-keeping illustration only. All DEMO references are fictional. A filled example can demonstrate an honest UNVERIFIED or NOT_PERFORMED status; it is not proof of completed work. Never copy an illustration into a live audit.
| Field key | Fictional example value |
| --- | --- |
| C_id | DEMO-C-1 |
| actor_and_role | UNVERIFIED — no implementation |
| capability_and_source_limits | UNVERIFIED |
| F_T_property_refs | DEMO-REQ-01; no transition established |
| implementation_and_control_anchor | NOT_OBSERVED |
| documented_trust_and_intent | Actual governance intent unavailable |
| evidence_review_and_limit | DEMO-EV-01; UNVERIFIED |

## Acceptance conditions
- Authority claims require actual effective control evidence and bounded trust
- No inference of permission from labels or unobserved configuration

---

# CYT-018 — D — External dependency and local evidence boundary — v1
**Canonical home:** Living record §6 / D register  
**Author/ownership:** A1  
**Population:** One per material external assumption or exact unresolved dependency  
**Blueprint requirements:** DES-004, DES-005, DES-008

**Use:** Fill common envelope (or inherit explicitly from an identity-bound artifact), then copy the blank record. This is a schema view for an existing artifact, not a separate audit gate or authority. Keep all applicable baseline requirements.

## Field contract
| Field key | Type / permitted values | Required | Acceptance / semantics |
| --- | --- | --- | --- |
| D_id | ID | R | Stable D boundary ID. |
| dependency_and_local_anchor | TEXT | R | Actual named dependency and exact inspected local boundary. |
| assumed_guarantee | TEXT | R | Documented relevant guarantee; exact claim depends on it. |
| available_evidence_kind_identity | TEXT | R | Actual supplied implementation/pinned document/interface only/unknown. |
| unavailable_fact_and_effect | TEXT | R | Precise fact missing and affected protected property/claim. |
| local_available_source_status | TEXT | R | Distinguish in-package unread material vs truly unavailable external evidence. |
| linked_F_L_T_C_and_evidence_refs | REF_LIST | R | Related model and EV refs. |
| bounded_judgment_and_review | TEXT | R | Qualified source boundary and reviewer disposition. |

## Copy-ready blank record
| Field key | Value to fill |
| --- | --- |
| D_id | [ID — REQUIRED] |
| dependency_and_local_anchor | [TEXT — REQUIRED] |
| assumed_guarantee | [TEXT — REQUIRED] |
| available_evidence_kind_identity | [TEXT — REQUIRED] |
| unavailable_fact_and_effect | [TEXT — REQUIRED] |
| local_available_source_status | [TEXT — REQUIRED] |
| linked_F_L_T_C_and_evidence_refs | [REF_LIST — REQUIRED] |
| bounded_judgment_and_review | [TEXT — REQUIRED] |

## Completed-form illustration
> Fictional record-keeping illustration only. All DEMO references are fictional. A filled example can demonstrate an honest UNVERIFIED or NOT_PERFORMED status; it is not proof of completed work. Never copy an illustration into a live audit.
| Field key | Fictional example value |
| --- | --- |
| D_id | DEMO-D-1 |
| dependency_and_local_anchor | UNVERIFIED — no local implementation |
| assumed_guarantee | No actual dependency guarantee available |
| available_evidence_kind_identity | UNKNOWN — illustration |
| unavailable_fact_and_effect | No actual asset or dependency assumption established |
| local_available_source_status | No package in illustration |
| linked_F_L_T_C_and_evidence_refs | DEMO-REQ-01; DEMO-EV-01 |
| bounded_judgment_and_review | UNVERIFIED |

## Acceptance conditions
- Name actual local boundary and exact missing guarantee; no invention of external implementation
- Unread available source not labeled external

---

# CYT-019 — H — Cross-model property consistency assessment — v1
**Canonical home:** Living record §7 / H register  
**Author/ownership:** A1  
**Population:** One per material protected property/concern and justified equivalent condition grouping  
**Blueprint requirements:** DES-004, DES-005, DES-009, DES-010

**Use:** Fill common envelope (or inherit explicitly from an identity-bound artifact), then copy the blank record. This is a schema view for an existing artifact, not a separate audit gate or authority. Keep all applicable baseline requirements.

## Field contract
| Field key | Type / permitted values | Required | Acceptance / semantics |
| --- | --- | --- | --- |
| H_id | ID | R | Stable high-consequence/property assessment ID. |
| requirement_and_model_links | REF_LIST | R | REQ and relevant F/L/T/C/D/DET IDs. |
| required_property_relation | TEXT | R | Precisely state documented protective relationship and units if applicable. |
| applicable_condition_classes | TEXT | R | Actual conditions, proof limits, shared equivalence or positive non-applicability. |
| independently_compared_source_observations | TEXT | R | Actual relevant observations from compared models; exact anchors. |
| consistency_judgment | ENUM: CONSISTENT \| DISCREPANCY \| CONDITIONAL \| UNRESOLVED | R | Bounded disposition; no positive conclusion without evidence. |
| decisive_control_obligation_ref | REF | R | W link or exact missing assessment requirement. |
| evidence_and_review_limits | TEXT | R | Observed comparison reasoning/review and unknowns. |

## Copy-ready blank record
| Field key | Value to fill |
| --- | --- |
| H_id | [ID — REQUIRED] |
| requirement_and_model_links | [REF_LIST — REQUIRED] |
| required_property_relation | [TEXT — REQUIRED] |
| applicable_condition_classes | [TEXT — REQUIRED] |
| independently_compared_source_observations | [TEXT — REQUIRED] |
| consistency_judgment | [ENUM: CONSISTENT \| DISCREPANCY \| CONDITIONAL \| UNRESOLVED — REQUIRED] |
| decisive_control_obligation_ref | [REF — REQUIRED] |
| evidence_and_review_limits | [TEXT — REQUIRED] |

## Completed-form illustration
> Fictional record-keeping illustration only. All DEMO references are fictional. A filled example can demonstrate an honest UNVERIFIED or NOT_PERFORMED status; it is not proof of completed work. Never copy an illustration into a live audit.
| Field key | Fictional example value |
| --- | --- |
| H_id | DEMO-H-1 |
| requirement_and_model_links | DEMO-REQ-01; DEMO-EV-01 |
| required_property_relation | Fictional document identity requirement; implementation unknown |
| applicable_condition_classes | UNVERIFIED — no implementation |
| independently_compared_source_observations | No actual source observations in example |
| consistency_judgment | UNRESOLVED |
| decisive_control_obligation_ref | DEMO-W-1; pending |
| evidence_and_review_limits | UNVERIFIED — illustration |

## Acceptance conditions
- Reconcile every material flow family/high-consequence property, including positive conclusions
- Document specific condition applicability and actual compared evidence; headings insufficient

---

# CYT-020 — W — Defensive obligation and control adequacy — v1
**Canonical home:** Living record §8 / W register  
**Author/ownership:** A1; A2 independently challenges support  
**Population:** One per H property and applicable condition/obligation  
**Blueprint requirements:** DES-004, DES-005, DES-009, DES-010

**Use:** Fill common envelope (or inherit explicitly from an identity-bound artifact), then copy the blank record. This is a schema view for an existing artifact, not a separate audit gate or authority. Keep all applicable baseline requirements.

## Field contract
| Field key | Type / permitted values | Required | Acceptance / semantics |
| --- | --- | --- | --- |
| W_id | ID | R | Stable W obligation identity. |
| property_and_H_ref | REF_LIST | R | REQ and H record. |
| applicable_condition_ids_and_equivalence | TEXT | R | References to actual condition inventory; named non-applicable classes with evidence. |
| initialization_preservation_exit_recovery_obligations | TEXT | R | Actual documented defensive obligations and evidence basis. |
| safeguard_implementation_evidence | TEXT | R | Observed relevant control and exact anchors, not assumed existence. |
| adequacy_reasoning_and_domain | TEXT | R | Reasoned relevance and limitations of evidence to obligation. |
| judgment | ENUM: ESTABLISHED \| DEFICIENT \| CONDITIONAL \| UNRESOLVED | R | Actual bounded evidence judgment. |
| assumptions_remaining_evidence | TEXT | R | Named dependency/source limits and effect. |
| evidence_review_refs | REF_LIST | R | EV and A2 assessment references. |

## Copy-ready blank record
| Field key | Value to fill |
| --- | --- |
| W_id | [ID — REQUIRED] |
| property_and_H_ref | [REF_LIST — REQUIRED] |
| applicable_condition_ids_and_equivalence | [TEXT — REQUIRED] |
| initialization_preservation_exit_recovery_obligations | [TEXT — REQUIRED] |
| safeguard_implementation_evidence | [TEXT — REQUIRED] |
| adequacy_reasoning_and_domain | [TEXT — REQUIRED] |
| judgment | [ENUM: ESTABLISHED \| DEFICIENT \| CONDITIONAL \| UNRESOLVED — REQUIRED] |
| assumptions_remaining_evidence | [TEXT — REQUIRED] |
| evidence_review_refs | [REF_LIST — REQUIRED] |

## Completed-form illustration
> Fictional record-keeping illustration only. All DEMO references are fictional. A filled example can demonstrate an honest UNVERIFIED or NOT_PERFORMED status; it is not proof of completed work. Never copy an illustration into a live audit.
| Field key | Fictional example value |
| --- | --- |
| W_id | DEMO-W-1 |
| property_and_H_ref | DEMO-REQ-01; DEMO-H-1 |
| applicable_condition_ids_and_equivalence | UNVERIFIED — no source |
| initialization_preservation_exit_recovery_obligations | UNVERIFIED — no implementation |
| safeguard_implementation_evidence | NOT_OBSERVED |
| adequacy_reasoning_and_domain | No actual control evidence; no positive assurance |
| judgment | UNRESOLVED |
| assumptions_remaining_evidence | Actual source evidence absent in example |
| evidence_review_refs | DEMO-EV-01; UNVERIFIED |

## Acceptance conditions
- Every applicable obligation supported or explicitly unresolved; actual control is not proof of adequacy
- Positive and adverse conclusions receive same evidence scrutiny

---

# CYT-021 — E — Economic reconciliation / operational assurance — v1
**Canonical home:** Living record §9 / E register  
**Author/ownership:** A1; A2 reviews material proof bounds  
**Population:** One per applicable high-consequence property/concern and condition class  
**Blueprint requirements:** DES-007, DES-008, DES-009

**Use:** Fill common envelope (or inherit explicitly from an identity-bound artifact), then copy the blank record. This is a schema view for an existing artifact, not a separate audit gate or authority. Keep all applicable baseline requirements.

## Field contract
| Field key | Type / permitted values | Required | Acceptance / semantics |
| --- | --- | --- | --- |
| E_id | ID | R | Stable E identity. |
| W_L_F_T_REQ_and_stakeholders | REF_LIST | R | Actual prior model refs and affected parties. |
| expected_accounting_or_service_relation | TEXT | R | Source/approved requirement and units/availability guarantee. |
| observed_implementation_relation | TEXT | R | Actual source-supported relationship and settlement evidence. |
| terms_units_rounding_measurement_basis | TEXT | R | Known terms, unknowns, rounding, actual measurements or UNMEASURED. |
| applicable_conditions_and_recovery | TEXT | R | Actual conditions and supported handling/recovery, bounded limits. |
| supported_consequence_and_severity | TEXT | R | Substantiated impact/no adverse effect or unresolved; severity separate. |
| external_and_runtime_limits | TEXT | R | D boundary/configuration assumptions and affected claim. |
| evidence_and_review_refs | REF_LIST | R | EV source and distinct review disposition. |

## Copy-ready blank record
| Field key | Value to fill |
| --- | --- |
| E_id | [ID — REQUIRED] |
| W_L_F_T_REQ_and_stakeholders | [REF_LIST — REQUIRED] |
| expected_accounting_or_service_relation | [TEXT — REQUIRED] |
| observed_implementation_relation | [TEXT — REQUIRED] |
| terms_units_rounding_measurement_basis | [TEXT — REQUIRED] |
| applicable_conditions_and_recovery | [TEXT — REQUIRED] |
| supported_consequence_and_severity | [TEXT — REQUIRED] |
| external_and_runtime_limits | [TEXT — REQUIRED] |
| evidence_and_review_refs | [REF_LIST — REQUIRED] |

## Completed-form illustration
> Fictional record-keeping illustration only. All DEMO references are fictional. A filled example can demonstrate an honest UNVERIFIED or NOT_PERFORMED status; it is not proof of completed work. Never copy an illustration into a live audit.
| Field key | Fictional example value |
| --- | --- |
| E_id | DEMO-E-1 |
| W_L_F_T_REQ_and_stakeholders | DEMO-W-1; DEMO-REQ-01 |
| expected_accounting_or_service_relation | No accounting relation established in illustration |
| observed_implementation_relation | UNVERIFIED |
| terms_units_rounding_measurement_basis | UNMEASURED — no actual values |
| applicable_conditions_and_recovery | UNVERIFIED |
| supported_consequence_and_severity | UNRESOLVED; no loss or severity asserted |
| external_and_runtime_limits | No actual external evidence |
| evidence_and_review_refs | DEMO-EV-01; UNVERIFIED |

## Acceptance conditions
- Use actual units and evidence; avoid inventing losses, feasibility or measurements
- Account for relevant W properties and classes; no inference from amount alone

---

# CYT-022 — J — Independent-style challenge of primary conclusion — v1
**Canonical home:** Living record §10 / J register  
**Author/ownership:** A1 within existing R10; separate A2 review recorded in CYT-030  
**Population:** One per actual concern and high-consequence positive conclusion  
**Blueprint requirements:** DES-010, DES-014, DES-035

**Use:** Fill common envelope (or inherit explicitly from an identity-bound artifact), then copy the blank record. This is a schema view for an existing artifact, not a separate audit gate or authority. Keep all applicable baseline requirements.

## Field contract
| Field key | Type / permitted values | Required | Acceptance / semantics |
| --- | --- | --- | --- |
| J_id | ID | R | Stable J identity. |
| H_W_E_and_canonical_refs | REF_LIST | R | Relevant property, control and effect records. |
| submitted_claim_and_proof_scope | TEXT | R | Specific existing conclusion and documented limitations. |
| strongest_relevant_defense_or_counterevidence | TEXT | R | Documented opposing reasoning/legitimate design or precise contradictory evidence; not hypothetical operational abuse. |
| actual_evidence_examined | REF_LIST | R | Exact relevant source/approved intent/observation references. |
| deciding_reasoning_and_limits | TEXT | R | Why support or refutation follows, or missing fact. |
| adjudication | ENUM: SUPPORTED_SOURCE_DEFECT \| CONDITIONAL_RISK \| REFUTED \| INTENTIONAL_NO_DEMONSTRATED_DEFECT \| UNRESOLVED | R | Actual baseline verdict. |
| confidence_and_remaining_fact | TEXT | R | Separate proof confidence and named evidence gap. |
| independent_A2_review_ref | REF | R | Distinct reviewer receipt; R10 is not a substitute for A2. |

## Copy-ready blank record
| Field key | Value to fill |
| --- | --- |
| J_id | [ID — REQUIRED] |
| H_W_E_and_canonical_refs | [REF_LIST — REQUIRED] |
| submitted_claim_and_proof_scope | [TEXT — REQUIRED] |
| strongest_relevant_defense_or_counterevidence | [TEXT — REQUIRED] |
| actual_evidence_examined | [REF_LIST — REQUIRED] |
| deciding_reasoning_and_limits | [TEXT — REQUIRED] |
| adjudication | [ENUM: SUPPORTED_SOURCE_DEFECT \| CONDITIONAL_RISK \| REFUTED \| INTENTIONAL_NO_DEMONSTRATED_DEFECT \| UNRESOLVED — REQUIRED] |
| confidence_and_remaining_fact | [TEXT — REQUIRED] |
| independent_A2_review_ref | [REF — REQUIRED] |

## Completed-form illustration
> Fictional record-keeping illustration only. All DEMO references are fictional. A filled example can demonstrate an honest UNVERIFIED or NOT_PERFORMED status; it is not proof of completed work. Never copy an illustration into a live audit.
| Field key | Fictional example value |
| --- | --- |
| J_id | DEMO-J-1 |
| H_W_E_and_canonical_refs | DEMO-H-1; DEMO-W-1; DEMO-E-1 |
| submitted_claim_and_proof_scope | Illustrative document identity claim unverified |
| strongest_relevant_defense_or_counterevidence | No actual contrary evidence supplied |
| actual_evidence_examined | DEMO-EV-01; no actual material source |
| deciding_reasoning_and_limits | Cannot conclude without actual evidence |
| adjudication | UNRESOLVED |
| confidence_and_remaining_fact | UNVERIFIED; actual input absent |
| independent_A2_review_ref | UNVERIFIED — no separate review |

## Acceptance conditions
- Strongest specific relevant evidence examined; positive assurance also challenged
- Independent A2 context still required; no inferred refutation from absence

---

# CYT-023 — R — Supported security finding record — v1
**Canonical home:** Living record §11 / workbook reporting-class register / PDF accepted subset  
**Author/ownership:** A1, A2 reviews, A3 verifies report  
**Population:** One per actual supported finding only; genuine empty list permitted  
**Blueprint requirements:** DES-035, DES-034, DES-037

**Use:** Fill common envelope (or inherit explicitly from an identity-bound artifact), then copy the blank record. This is a schema view for an existing artifact, not a separate audit gate or authority. Keep all applicable baseline requirements.

## Field contract
| Field key | Type / permitted values | Required | Acceptance / semantics |
| --- | --- | --- | --- |
| finding_id | ID | R | Existing stable finding ID if substantiated; no invented example finding in real record. |
| severity | ENUM: CRITICAL \| HIGH \| MEDIUM \| LOW | R | Choose only for actually supported finding; fictional field value is not a real assessment. |
| protected_requirement_and_violated_relationship | TEXT | R | Actual specific approved/source-grounded requirement. |
| source_grounded_root_cause | TEXT | R | Actual evidence-backed cause in defensive terms; exact source. |
| control_assessment_and_consequence | TEXT | R | W/E substantiated effect, actual limits, severity rationale. |
| evidence_confidence_and_proof | TEXT | R | Proof label/confidence separate from severity. |
| strongest_defense_and_adjudication_ref | REF_LIST | R | J and decisive relevant defense/contrary evidence. |
| minimal_preserving_recommendation | TEXT | R | Proposed supported corrective principle, legitimate behavior to preserve. |
| independent_review_and_report_refs | TEXT | R | A2 acceptance and actual report fields; only actual supported findings qualify. |

## Copy-ready blank record
| Field key | Value to fill |
| --- | --- |
| finding_id | [ID — REQUIRED] |
| severity | [ENUM: CRITICAL \| HIGH \| MEDIUM \| LOW — REQUIRED] |
| protected_requirement_and_violated_relationship | [TEXT — REQUIRED] |
| source_grounded_root_cause | [TEXT — REQUIRED] |
| control_assessment_and_consequence | [TEXT — REQUIRED] |
| evidence_confidence_and_proof | [TEXT — REQUIRED] |
| strongest_defense_and_adjudication_ref | [REF_LIST — REQUIRED] |
| minimal_preserving_recommendation | [TEXT — REQUIRED] |
| independent_review_and_report_refs | [TEXT — REQUIRED] |

## Completed-form illustration
> Illustrative NON-ACCEPTED form-fill demonstration. The sample is not a substantiated finding and must never populate a report. All DEMO references are fictional. A filled example can demonstrate an honest UNVERIFIED or NOT_PERFORMED status; it is not proof of completed work. Never copy an illustration into a live audit.
| Field key | Fictional example value |
| --- | --- |
| finding_id | DEMO-FINDING-FORM-ONLY |
| severity | LOW |
| protected_requirement_and_violated_relationship | Illustration only — no violated real requirement |
| source_grounded_root_cause | NOT ESTABLISHED — no actual finding |
| control_assessment_and_consequence | No actual consequence; education-only placeholder |
| evidence_confidence_and_proof | UNVERIFIED — illustrative |
| strongest_defense_and_adjudication_ref | DEMO-J-1; unresolved |
| minimal_preserving_recommendation | Not applicable — no supported finding |
| independent_review_and_report_refs | UNVERIFIED — not publishable |

## Acceptance conditions
- This example deliberately does not satisfy finding acceptance: do not create a row in a real audit absent supported finding
- Supported J disposition, substantive evidence, severity basis and A2 review required; conditional/unresolved not supported finding
- No finding quota

---

# CYT-024 — GAS — Verified optimization recommendation — v1
**Canonical home:** Living record §11 / Canonical investigations / PDF gas section  
**Author/ownership:** A1; A2 and A3 verify appropriate evidence  
**Population:** One per substantiated recommendation; distinct from severity totals  
**Blueprint requirements:** DES-036

**Use:** Fill common envelope (or inherit explicitly from an identity-bound artifact), then copy the blank record. This is a schema view for an existing artifact, not a separate audit gate or authority. Keep all applicable baseline requirements.

## Field contract
| Field key | Type / permitted values | Required | Acceptance / semantics |
| --- | --- | --- | --- |
| gas_id | ID | R | Existing GAS-#### identity. |
| origin_and_evidence_refs | REF_LIST | R | DET or source-origin ID, exact evidence. |
| source_anchor_and_current_cost_mechanism | TEXT | R | Actual operation and compiler/path evidence. |
| proposed_minimal_optimization | TEXT | R | Evidence-supported change, not implementation authority. |
| preserved_behavior_and_constraints | TEXT | R | Guards, ABI, storage, accounting, authorization and legitimate behavior as applicable. |
| assumptions_frequency_tradeoffs | TEXT | R | Relevant actual compiler/path/frequency and tradeoffs. |
| savings_direction_or_measurement_basis | TEXT | R | Qualitative supported direction or observed authorized measurement; unmeasured explicit. |
| disposition_and_review_refs | TEXT | R | Accepted substantiated recommendation or rejected/limited in workbook. |

## Copy-ready blank record
| Field key | Value to fill |
| --- | --- |
| gas_id | [ID — REQUIRED] |
| origin_and_evidence_refs | [REF_LIST — REQUIRED] |
| source_anchor_and_current_cost_mechanism | [TEXT — REQUIRED] |
| proposed_minimal_optimization | [TEXT — REQUIRED] |
| preserved_behavior_and_constraints | [TEXT — REQUIRED] |
| assumptions_frequency_tradeoffs | [TEXT — REQUIRED] |
| savings_direction_or_measurement_basis | [TEXT — REQUIRED] |
| disposition_and_review_refs | [TEXT — REQUIRED] |

## Completed-form illustration
> Illustrative NON-ACCEPTED fill; no gas recommendation established. All DEMO references are fictional. A filled example can demonstrate an honest UNVERIFIED or NOT_PERFORMED status; it is not proof of completed work. Never copy an illustration into a live audit.
| Field key | Fictional example value |
| --- | --- |
| gas_id | DEMO-GAS-FORM-ONLY |
| origin_and_evidence_refs | DEMO-DET-0001; DEMO-EV-01 |
| source_anchor_and_current_cost_mechanism | NOT_OBSERVED — no implementation |
| proposed_minimal_optimization | No actual proposal in example |
| preserved_behavior_and_constraints | No actual compatibility assessment |
| assumptions_frequency_tradeoffs | UNVERIFIED |
| savings_direction_or_measurement_basis | UNMEASURED |
| disposition_and_review_refs | UNRESOLVED — do not report as accepted |

## Acceptance conditions
- Actual source-supported opportunity and behavior-preservation reasoning required
- No invented savings; report class separate from security severity

---

# CYT-025 — MIN — Verified minor code-quality issue — v1
**Canonical home:** Living record §11 / Canonical investigations / PDF Minor section  
**Author/ownership:** A1; A2 and A3 verify  
**Population:** One per substantiated minor issue, genuine scoped empty list permitted  
**Blueprint requirements:** DES-036

**Use:** Fill common envelope (or inherit explicitly from an identity-bound artifact), then copy the blank record. This is a schema view for an existing artifact, not a separate audit gate or authority. Keep all applicable baseline requirements.

## Field contract
| Field key | Type / permitted values | Required | Acceptance / semantics |
| --- | --- | --- | --- |
| min_id | ID | R | Existing MIN-#### identity. |
| origin_and_evidence_refs | REF_LIST | R | DET or source-origin ID and concrete evidence. |
| applicable_rule_configuration_and_source | TEXT | R | Actual rule/config and exact source anchor. |
| observed_violation_and_rationale | TEXT | R | Actual verified nonsecurity quality observation, not false positive. |
| minimal_proposed_correction | TEXT | R | Evidence-backed preserving proposal. |
| compatibility_preservation_constraints | TEXT | R | ABI, storage, external behavior and integration constraints as applicable. |
| disposition_and_review_refs | TEXT | R | Accepted substantiated MIN or rejection/limit in canonical register. |

## Copy-ready blank record
| Field key | Value to fill |
| --- | --- |
| min_id | [ID — REQUIRED] |
| origin_and_evidence_refs | [REF_LIST — REQUIRED] |
| applicable_rule_configuration_and_source | [TEXT — REQUIRED] |
| observed_violation_and_rationale | [TEXT — REQUIRED] |
| minimal_proposed_correction | [TEXT — REQUIRED] |
| compatibility_preservation_constraints | [TEXT — REQUIRED] |
| disposition_and_review_refs | [TEXT — REQUIRED] |

## Completed-form illustration
> Illustrative NON-ACCEPTED fill; no Minor issue established. All DEMO references are fictional. A filled example can demonstrate an honest UNVERIFIED or NOT_PERFORMED status; it is not proof of completed work. Never copy an illustration into a live audit.
| Field key | Fictional example value |
| --- | --- |
| min_id | DEMO-MIN-FORM-ONLY |
| origin_and_evidence_refs | DEMO-DET-0001; DEMO-EV-01 |
| applicable_rule_configuration_and_source | Fictional documentation rule; actual rule/source unavailable |
| observed_violation_and_rationale | UNVERIFIED |
| minimal_proposed_correction | No actual proposal established |
| compatibility_preservation_constraints | UNVERIFIED |
| disposition_and_review_refs | UNRESOLVED — no accepted Minor |

## Acceptance conditions
- Real applicable quality violation supported; separate from four severity totals
- No automatic promotion of raw style alerts

---

# CYT-026 — Unresolved evidence and conditional question — v1
**Canonical home:** Living record §6/§10/§11 / Coverage  
**Author/ownership:** A1; accountable owner updates, A2 challenges  
**Population:** One per material missing fact or bounded question  
**Blueprint requirements:** DES-008, DES-035, DES-028

**Use:** Fill common envelope (or inherit explicitly from an identity-bound artifact), then copy the blank record. This is a schema view for an existing artifact, not a separate audit gate or authority. Keep all applicable baseline requirements.

## Field contract
| Field key | Type / permitted values | Required | Acceptance / semantics |
| --- | --- | --- | --- |
| unresolved_id | ID | R | Stable issue/gap reference. |
| affected_requirement_and_model_refs | REF_LIST | R | Property/claim and related IDs. |
| precise_missing_fact | TEXT | R | Exact premise or evidence absent; not generic tool problem. |
| evidence_examined_and_recovery | TEXT | R | Actual observation and authorized recovery if any. |
| consequence_if_unestablished | TEXT | R | Dependent conclusion and affected proof/coverage. |
| next_authorized_evidence | TEXT | R | Specific needed source/receipt within scope, no automatic external action. |
| remaining_status | TEXT | R | Unverified/conditional/unresolved according to existing applicable semantics. |
| review_disposition_ref | TEXT | R | Independent verification boundary. |

## Copy-ready blank record
| Field key | Value to fill |
| --- | --- |
| unresolved_id | [ID — REQUIRED] |
| affected_requirement_and_model_refs | [REF_LIST — REQUIRED] |
| precise_missing_fact | [TEXT — REQUIRED] |
| evidence_examined_and_recovery | [TEXT — REQUIRED] |
| consequence_if_unestablished | [TEXT — REQUIRED] |
| next_authorized_evidence | [TEXT — REQUIRED] |
| remaining_status | [TEXT — REQUIRED] |
| review_disposition_ref | [TEXT — REQUIRED] |

## Completed-form illustration
> Fictional record-keeping illustration only. All DEMO references are fictional. A filled example can demonstrate an honest UNVERIFIED or NOT_PERFORMED status; it is not proof of completed work. Never copy an illustration into a live audit.
| Field key | Fictional example value |
| --- | --- |
| unresolved_id | DEMO-UNKNOWN-01 |
| affected_requirement_and_model_refs | DEMO-REQ-01; DEMO-D-1 |
| precise_missing_fact | Actual immutable scope note not supplied |
| evidence_examined_and_recovery | No real recovery attempted; illustration only |
| consequence_if_unestablished | Cannot verify declared scope evidence |
| next_authorized_evidence | Actual approved scope note required |
| remaining_status | UNRESOLVED |
| review_disposition_ref | UNVERIFIED |

## Acceptance conditions
- Explicit missing fact/effect; no automatic issue inflation or silently resolved concern
- Scope gaps propagate to actual gate/criterion

---

# CYT-027 — Source coverage trace ledger — v1
**Canonical home:** Living record §12 / Coverage  
**Author/ownership:** A1; A2/A4 independently examine  
**Population:** One per actual effective signature/material read/nonselector path per baseline denominator  
**Blueprint requirements:** DES-005, DES-006, DES-010

**Use:** Fill common envelope (or inherit explicitly from an identity-bound artifact), then copy the blank record. This is a schema view for an existing artifact, not a separate audit gate or authority. Keep all applicable baseline requirements.

## Field contract
| Field key | Type / permitted values | Required | Acceptance / semantics |
| --- | --- | --- | --- |
| coverage_row_id | ID | R | Stable coverage identity. |
| contract_exact_signature_or_path | TEXT | R | Exact ABI signature or nonselector path and implementation origin. |
| body_anchor_and_version | TEXT | R | Actual source origin, body anchor, source identity. |
| material_effect_or_nonmaterial_reason | TEXT | R | Actual protected right/effect or positive justified exclusion. |
| F_D_and_trace_evidence_refs | REF_LIST | R | Relevant existing F observation and exact external boundary if applicable. |
| trace_class | ENUM: SOURCE_TRACED \| TRACED_TO_EXTERNAL_BOUNDARY \| JUSTIFIED_NONMATERIAL_EXCLUSION \| NOT_TRACED | R | Authoritative Section 12 current trace classification. |
| important_alternative_and_uncovered_source | TEXT | R | Meaningful alternative body/branch or unresolved implementation origin. |
| denominator_and_origin_proof | TEXT | R | Observed ABI/source reconciliation membership; exact independent omission evidence. |
| superseded_classification_ref | TEXT | R | Previous decision/demotion or NONE; authoritative row corrected. |
| review_disposition_and_limits | TEXT | R | Evidence and bounded independent review. |

## Copy-ready blank record
| Field key | Value to fill |
| --- | --- |
| coverage_row_id | [ID — REQUIRED] |
| contract_exact_signature_or_path | [TEXT — REQUIRED] |
| body_anchor_and_version | [TEXT — REQUIRED] |
| material_effect_or_nonmaterial_reason | [TEXT — REQUIRED] |
| F_D_and_trace_evidence_refs | [REF_LIST — REQUIRED] |
| trace_class | [ENUM: SOURCE_TRACED \| TRACED_TO_EXTERNAL_BOUNDARY \| JUSTIFIED_NONMATERIAL_EXCLUSION \| NOT_TRACED — REQUIRED] |
| important_alternative_and_uncovered_source | [TEXT — REQUIRED] |
| denominator_and_origin_proof | [TEXT — REQUIRED] |
| superseded_classification_ref | [TEXT — REQUIRED] |
| review_disposition_and_limits | [TEXT — REQUIRED] |

## Completed-form illustration
> Fictional record-keeping illustration only. All DEMO references are fictional. A filled example can demonstrate an honest UNVERIFIED or NOT_PERFORMED status; it is not proof of completed work. Never copy an illustration into a live audit.
| Field key | Fictional example value |
| --- | --- |
| coverage_row_id | DEMO-SRC-01 |
| contract_exact_signature_or_path | NOT_OBSERVED — no executable example |
| body_anchor_and_version | UNVERIFIED |
| material_effect_or_nonmaterial_reason | UNVERIFIED |
| F_D_and_trace_evidence_refs | DEMO-F-1; DEMO-D-1; no evidence |
| trace_class | NOT_TRACED |
| important_alternative_and_uncovered_source | No actual source inspected |
| denominator_and_origin_proof | UNVERIFIED |
| superseded_classification_ref | NONE — no previous decision |
| review_disposition_and_limits | UNVERIFIED |

## Acceptance conditions
- Classification must reflect actual semantic evidence, not inventory assignment
- Primary current row agrees with later evidence demotion; bounded external trace not verified external behavior

---

# CYT-028 — Coverage dimension item — v1
**Canonical home:** Living record §12 / Coverage logical view  
**Author/ownership:** A1; A2/A4 review  
**Population:** One per applicable functional/property/condition/evidence unit; source uses CYT-027  
**Blueprint requirements:** DES-005, DES-006, DES-010

**Use:** Fill common envelope (or inherit explicitly from an identity-bound artifact), then copy the blank record. This is a schema view for an existing artifact, not a separate audit gate or authority. Keep all applicable baseline requirements.

## Field contract
| Field key | Type / permitted values | Required | Acceptance / semantics |
| --- | --- | --- | --- |
| coverage_item_id | ID | R | Stable unit identity. |
| dimension | ENUM: SOURCE \| FUNCTIONAL \| PROPERTY \| CONDITION \| EVIDENCE | R | Source rows refer to CYT-027, not competing trace ledger. |
| denominator_registry_ref | REF | R | Authoritative population and unit type. |
| item_scope_and_materiality | TEXT | R | Actual unit identity, applicable scope/positive exclusion. |
| applicability | ENUM: APPLICABLE \| NOT_APPLICABLE_PROVEN \| UNVERIFIED | R | Positive proof required for non-applicability. |
| required_evidence_and_actual_refs | REF_LIST | R | Evidence predicate and actual source/model evidence links. |
| coverage_status | ENUM: SUPPORTED \| BOUNDED_CONDITIONAL \| UNRESOLVED \| NOT_ASSESSED \| JUSTIFIED_NONAPPLICABLE | R | Dimension status, not a substitute source trace class or gate. |
| condition_equivalence_and_limits | TEXT | R | Actual evidence for shared obligation or missing condition. |
| review_disposition_ref | TEXT | R | Independent accepted evidence or UNVERIFIED. |
| source_trace_ref_if_source | TEXT | R | Exact CYT-027 row or not applicable for non-source dimension. |

## Copy-ready blank record
| Field key | Value to fill |
| --- | --- |
| coverage_item_id | [ID — REQUIRED] |
| dimension | [ENUM: SOURCE \| FUNCTIONAL \| PROPERTY \| CONDITION \| EVIDENCE — REQUIRED] |
| denominator_registry_ref | [REF — REQUIRED] |
| item_scope_and_materiality | [TEXT — REQUIRED] |
| applicability | [ENUM: APPLICABLE \| NOT_APPLICABLE_PROVEN \| UNVERIFIED — REQUIRED] |
| required_evidence_and_actual_refs | [REF_LIST — REQUIRED] |
| coverage_status | [ENUM: SUPPORTED \| BOUNDED_CONDITIONAL \| UNRESOLVED \| NOT_ASSESSED \| JUSTIFIED_NONAPPLICABLE — REQUIRED] |
| condition_equivalence_and_limits | [TEXT — REQUIRED] |
| review_disposition_ref | [TEXT — REQUIRED] |
| source_trace_ref_if_source | [TEXT — REQUIRED] |

## Completed-form illustration
> Fictional record-keeping illustration only. All DEMO references are fictional. A filled example can demonstrate an honest UNVERIFIED or NOT_PERFORMED status; it is not proof of completed work. Never copy an illustration into a live audit.
| Field key | Fictional example value |
| --- | --- |
| coverage_item_id | DEMO-COV-01 |
| dimension | PROPERTY |
| denominator_registry_ref | DEMO-REQ-01 |
| item_scope_and_materiality | Illustrative requirement, applicability unverified |
| applicability | UNVERIFIED |
| required_evidence_and_actual_refs | DEMO-EV-01; no verification |
| coverage_status | UNRESOLVED |
| condition_equivalence_and_limits | No actual relationship established |
| review_disposition_ref | UNVERIFIED |
| source_trace_ref_if_source | NOT APPLICABLE — property dimension |

## Acceptance conditions
- Unique dimension unit set; exact applicability and no unverified denominator promotion
- For source dimension reference sole primary trace classification, not independent duplicate

---

# CYT-029 — Five-dimensional coverage reconciliation — v1
**Canonical home:** Living record §12 / Coverage / PDF metrics  
**Author/ownership:** A1; A3 and A4 reconcile  
**Population:** One summary per dimension and evidence revision; record exact unit names  
**Blueprint requirements:** DES-005, DES-006, DES-032

**Use:** Fill common envelope (or inherit explicitly from an identity-bound artifact), then copy the blank record. This is a schema view for an existing artifact, not a separate audit gate or authority. Keep all applicable baseline requirements.

## Field contract
| Field key | Type / permitted values | Required | Acceptance / semantics |
| --- | --- | --- | --- |
| dimension | ENUM: SOURCE \| FUNCTIONAL \| PROPERTY \| CONDITION \| EVIDENCE | R | All five reported separately. |
| unit_name_and_population_ref | TEXT | R | Exact natural units/population with linked item IDs. |
| denominator | COUNT_OR_UNVERIFIED | R | Verified nonnegative count; DENOMINATOR_UNVERIFIED if incomplete. |
| numerator_definition_and_count | COUNT_OR_UNVERIFIED | R | Exact verified supported predicate and resulting count, or unverified. |
| status_counts_and_item_sets | TEXT | R | Complete distinct statuses, excluded and missing IDs; source original trace classes. |
| ratio_or_unavailable | TEXT | R | Exact unit-bound ratio only if denominator verified and nonzero; no aggregate score. |
| inventory_change_reason | TEXT | R | Original/new IDs and source-based reason, or NONE. |
| reconciliation_and_limitations | TEXT | R | Authoritative original evidence and coverage scope qualifiers. |
| review_and_report_field_refs | TEXT | R | A2/A3/A4 verification and actual PDF metric reference. |

## Copy-ready blank record
| Field key | Value to fill |
| --- | --- |
| dimension | [ENUM: SOURCE \| FUNCTIONAL \| PROPERTY \| CONDITION \| EVIDENCE — REQUIRED] |
| unit_name_and_population_ref | [TEXT — REQUIRED] |
| denominator | [COUNT_OR_UNVERIFIED — REQUIRED] |
| numerator_definition_and_count | [COUNT_OR_UNVERIFIED — REQUIRED] |
| status_counts_and_item_sets | [TEXT — REQUIRED] |
| ratio_or_unavailable | [TEXT — REQUIRED] |
| inventory_change_reason | [TEXT — REQUIRED] |
| reconciliation_and_limitations | [TEXT — REQUIRED] |
| review_and_report_field_refs | [TEXT — REQUIRED] |

## Completed-form illustration
> Fictional record-keeping illustration only. All DEMO references are fictional. A filled example can demonstrate an honest UNVERIFIED or NOT_PERFORMED status; it is not proof of completed work. Never copy an illustration into a live audit.
| Field key | Fictional example value |
| --- | --- |
| dimension | PROPERTY |
| unit_name_and_population_ref | Applicable documented property records; DEMO-COV-01 |
| denominator | DENOMINATOR_UNVERIFIED |
| numerator_definition_and_count | UNVERIFIED — no genuine population |
| status_counts_and_item_sets | UNVERIFIED — no actual inventory |
| ratio_or_unavailable | UNAVAILABLE — denominator unverified |
| inventory_change_reason | NONE — no actual revisions |
| reconciliation_and_limitations | No audit coverage established |
| review_and_report_field_refs | UNVERIFIED |

## Acceptance conditions
- Numerator/denominator exact and reconcile to linked IDs; zero applicable separate from unknown
- Coverage metrics are documented extent, not likelihood of security

---

# CYT-030 — Independent technical assurance review item — v1
**Canonical home:** Assurance Review technical section; workbook review link  
**Author/ownership:** A2 only  
**Population:** One per material conclusion/required independent judgment; general summary insufficient  
**Blueprint requirements:** DES-014, DES-017, DES-027, DES-028

**Use:** Fill common envelope (or inherit explicitly from an identity-bound artifact), then copy the blank record. This is a schema view for an existing artifact, not a separate audit gate or authority. Keep all applicable baseline requirements.

## Field contract
| Field key | Type / permitted values | Required | Acceptance / semantics |
| --- | --- | --- | --- |
| review_item_id | ID | R | Stable independent review issue/decision ID. |
| actual_role_context_and_independence_limit | TEXT | R | Actual separate author/context identity; unknown if unavailable. |
| reviewed_source_evidence_and_catalog_revision | REF | R | Exact immutable input identity. |
| submitted_claim_property_and_ids | TEXT | R | Precise A1 conclusion and required review domain. |
| initial_independent_observation | TEXT | R | Separate own evidence observation before comparison where available; disclose limits. |
| evidence_examined_with_locator | REF_LIST | R | Actual relevant evidence, supporting and opposing facts. |
| judgment_and_reasoning | TEXT | R | Reasoned comparison of submitted claim to actual evidence and proof domain. |
| review_disposition | ENUM: ACCEPTED \| CORRECTION_REQUIRED \| UNRESOLVED \| NOT_PERFORMED | R | Review result independent of QC scoring. |
| remaining_limit_and_affected_claims | TEXT | R | Exact uncertainty, effect on grade/coverage/conclusion. |
| owner_and_correction_or_none | TEXT | R | Artifact owner plus precise missing supporting record; NONE if fully accepted. |
| revision_and_prior_review_ref | TEXT | R | Current version and earlier affected review disposition. |

## Copy-ready blank record
| Field key | Value to fill |
| --- | --- |
| review_item_id | [ID — REQUIRED] |
| actual_role_context_and_independence_limit | [TEXT — REQUIRED] |
| reviewed_source_evidence_and_catalog_revision | [REF — REQUIRED] |
| submitted_claim_property_and_ids | [TEXT — REQUIRED] |
| initial_independent_observation | [TEXT — REQUIRED] |
| evidence_examined_with_locator | [REF_LIST — REQUIRED] |
| judgment_and_reasoning | [TEXT — REQUIRED] |
| review_disposition | [ENUM: ACCEPTED \| CORRECTION_REQUIRED \| UNRESOLVED \| NOT_PERFORMED — REQUIRED] |
| remaining_limit_and_affected_claims | [TEXT — REQUIRED] |
| owner_and_correction_or_none | [TEXT — REQUIRED] |
| revision_and_prior_review_ref | [TEXT — REQUIRED] |

## Completed-form illustration
> Fictional record-keeping illustration only. All DEMO references are fictional. A filled example can demonstrate an honest UNVERIFIED or NOT_PERFORMED status; it is not proof of completed work. Never copy an illustration into a live audit.
| Field key | Fictional example value |
| --- | --- |
| review_item_id | DEMO-A2-01 |
| actual_role_context_and_independence_limit | UNVERIFIED — no independent session in sample |
| reviewed_source_evidence_and_catalog_revision | DEMO-SOURCE-R1; DEMO-EVIDENCE-R1 |
| submitted_claim_property_and_ids | DEMO-REQ-01; unverified document identity claim |
| initial_independent_observation | No actual independent observation |
| evidence_examined_with_locator | DEMO-EV-01; sample only |
| judgment_and_reasoning | UNVERIFIED — no actual independent source judgment |
| review_disposition | NOT_PERFORMED |
| remaining_limit_and_affected_claims | No independent acceptance can be claimed |
| owner_and_correction_or_none | A1 — actual evidence required |
| revision_and_prior_review_ref | DEMO-REVIEW-R1; no earlier result |

## Acceptance conditions
- A2 distinct actual examination; A1 R10 alone not independent reviewer acceptance
- Disposition bound to exact revision; unresolved disagreement preserved

---

# CYT-031 — QC criterion definition — frozen catalog — v1
**Canonical home:** Canonical QC catalog / governing requirement crosswalk  
**Author/ownership:** Catalog author before examination; independent implementation review  
**Population:** One per atomic actual governing obligation; seed examples not complete catalog  
**Blueprint requirements:** DES-018, DES-019, DES-020, DES-025

**Use:** Fill common envelope (or inherit explicitly from an identity-bound artifact), then copy the blank record. This is a schema view for an existing artifact, not a separate audit gate or authority. Keep all applicable baseline requirements.

## Field contract
| Field key | Type / permitted values | Required | Acceptance / semantics |
| --- | --- | --- | --- |
| criterion_id_and_catalog_revision | ID | R | Permanent QC ID and exact immutable version. |
| governing_requirement_anchor | REF | R | Exact current methodology clause/revision and DES links if applicable. |
| atomic_requirement_statement | TEXT | R | Single measurable predicate; precise population. |
| verification_type | ENUM: STRUCTURAL \| SEMANTIC \| BOTH | R | Source/evidence adequacy is not field presence. |
| required_evidence | TEXT | R | Exact actual fields/records and allowed provenance. |
| verification_procedure | TEXT | R | Exact evidence comparison, not generic checked claim. |
| pass_predicate | TEXT | R | All applicable population satisfies exact condition. |
| fail_predicate | TEXT | R | Precise false predicate or missing required element. |
| unverified_boundary | TEXT | R | Missing evidence preventing determination. |
| permitted_non_applicability | TEXT | R | Positive condition/proof or NONE. |
| owner_waiver_rule | TEXT | R | Authorized scope exception allowed only under governing policy, or NONE. |
| disqualification_flag | ENUM: H \| O | R | Both unsatisfied applicable classes prevent 100/100; H additionally fundamental. |
| flag_rationale | TEXT | R | Governing integrity reason. |
| population_and_reconciliation_rule | TEXT | R | Stable applicable unit set and full-population condition. |
| dependencies_and_authority_crosswalk | REF_LIST | R | Exact original obligation links; no circular approval. |

## Copy-ready blank record
| Field key | Value to fill |
| --- | --- |
| criterion_id_and_catalog_revision | [ID — REQUIRED] |
| governing_requirement_anchor | [REF — REQUIRED] |
| atomic_requirement_statement | [TEXT — REQUIRED] |
| verification_type | [ENUM: STRUCTURAL \| SEMANTIC \| BOTH — REQUIRED] |
| required_evidence | [TEXT — REQUIRED] |
| verification_procedure | [TEXT — REQUIRED] |
| pass_predicate | [TEXT — REQUIRED] |
| fail_predicate | [TEXT — REQUIRED] |
| unverified_boundary | [TEXT — REQUIRED] |
| permitted_non_applicability | [TEXT — REQUIRED] |
| owner_waiver_rule | [TEXT — REQUIRED] |
| disqualification_flag | [ENUM: H \| O — REQUIRED] |
| flag_rationale | [TEXT — REQUIRED] |
| population_and_reconciliation_rule | [TEXT — REQUIRED] |
| dependencies_and_authority_crosswalk | [REF_LIST — REQUIRED] |

## Completed-form illustration
> Fictional record-keeping illustration only. All DEMO references are fictional. A filled example can demonstrate an honest UNVERIFIED or NOT_PERFORMED status; it is not proof of completed work. Never copy an illustration into a live audit.
| Field key | Fictional example value |
| --- | --- |
| criterion_id_and_catalog_revision | DEMO-QC-01 @ DEMO-CATALOG-R1 |
| governing_requirement_anchor | DEMO methodology §1 — fictional |
| atomic_requirement_statement | All admitted document records possess actual identity evidence |
| verification_type | STRUCTURAL |
| required_evidence | Admitted record identities and original evidence receipts |
| verification_procedure | Compare each recorded identity to its existing authorized receipt |
| pass_predicate | Each applicable documentary record has matching verified receipt |
| fail_predicate | A required identity record is absent or disagrees with verified receipt |
| unverified_boundary | Original receipt unavailable |
| permitted_non_applicability | NONE |
| owner_waiver_rule | NONE for identity integrity |
| disqualification_flag | H |
| flag_rationale | Source/record identity cannot be inferred |
| population_and_reconciliation_rule | All admitted document records; no sample-only pass |
| dependencies_and_authority_crosswalk | DEMO-GOV-01; example only |

## Acceptance conditions
- Every final governing obligation represented; exact freeze version/digest; no post-hoc drift
- No fractional score, missing field, broad round-only criterion or evidence-less semantic check

---

# CYT-032 — QC per-criterion examination register — v1
**Canonical home:** Investigation workbook Examination worksheet  
**Author/ownership:** A4 only  
**Population:** Exactly one current result per frozen criterion; preserve revisions and excluded rows  
**Blueprint requirements:** DES-016, DES-020, DES-021, DES-025, DES-026

**Use:** Fill common envelope (or inherit explicitly from an identity-bound artifact), then copy the blank record. This is a schema view for an existing artifact, not a separate audit gate or authority. Keep all applicable baseline requirements.

## Field contract
| Field key | Type / permitted values | Required | Acceptance / semantics |
| --- | --- | --- | --- |
| criterion_id_catalog_identity | REF | R | Exact frozen catalog ID/revision/digest. |
| scope_population_and_applicable_ids | TEXT | R | Actual population and exceptions of this criterion. |
| governing_requirement_and_flag | REF | R | Actual requirement ref and H/O from fixed catalog. |
| actual_evidence_inspected | TEXT | R | Exact input version/locator and complete instance evidence or named missing. |
| verification_performed_and_result | TEXT | R | Actual comparison and reasoning; if missing, state not performed. |
| result | ENUM: PASS \| FAIL \| UNVERIFIED \| NOT APPLICABLE \| AUTHORIZED WAIVER | R | No partial credit; valid exclusions supported independently. |
| reason_and_unsatisfied_instance_ids | TEXT | R | Exact predicate and failing/unverified instances. |
| exception_identity_or_na_proof | TEXT | R | Positive N/A evidence or actual owner waiver ref; NONE for ordinary applicable. |
| affected_completion_assurance_delivery | TEXT | R | Actual impact and dependencies, not auto-propagated label. |
| owner_and_required_correction | TEXT | R | Exact missing record or contradiction owner. |
| examiner_actual_role_context | TEXT | R | Distinct actual A4 evidence identity/context, not self-approval. |
| examination_revision_and_prior_ref | TEXT | R | Current decision revision and superseded result if revised. |

## Copy-ready blank record
| Field key | Value to fill |
| --- | --- |
| criterion_id_catalog_identity | [REF — REQUIRED] |
| scope_population_and_applicable_ids | [TEXT — REQUIRED] |
| governing_requirement_and_flag | [REF — REQUIRED] |
| actual_evidence_inspected | [TEXT — REQUIRED] |
| verification_performed_and_result | [TEXT — REQUIRED] |
| result | [ENUM: PASS \| FAIL \| UNVERIFIED \| NOT APPLICABLE \| AUTHORIZED WAIVER — REQUIRED] |
| reason_and_unsatisfied_instance_ids | [TEXT — REQUIRED] |
| exception_identity_or_na_proof | [TEXT — REQUIRED] |
| affected_completion_assurance_delivery | [TEXT — REQUIRED] |
| owner_and_required_correction | [TEXT — REQUIRED] |
| examiner_actual_role_context | [TEXT — REQUIRED] |
| examination_revision_and_prior_ref | [TEXT — REQUIRED] |

## Completed-form illustration
> Fictional record-keeping illustration only. All DEMO references are fictional. A filled example can demonstrate an honest UNVERIFIED or NOT_PERFORMED status; it is not proof of completed work. Never copy an illustration into a live audit.
| Field key | Fictional example value |
| --- | --- |
| criterion_id_catalog_identity | DEMO-QC-01 @ DEMO-CATALOG-R1 |
| scope_population_and_applicable_ids | DEMO-SCOPE-01; applicability unverified |
| governing_requirement_and_flag | DEMO-GOV-01; H |
| actual_evidence_inspected | No actual receipt in illustration |
| verification_performed_and_result | NOT_PERFORMED — fictional |
| result | UNVERIFIED |
| reason_and_unsatisfied_instance_ids | DEMO-SCOPE-01 receipt unavailable |
| exception_identity_or_na_proof | NONE |
| affected_completion_assurance_delivery | Evidence assurance unverified |
| owner_and_required_correction | A1 — matching identity receipt needed |
| examiner_actual_role_context | UNVERIFIED — no separate examiner |
| examination_revision_and_prior_ref | DEMO-EXAM-R1; no prior |

## Acceptance conditions
- Full exact frozen criterion-ID set, one current row each; no dropped applicable or excluded rows
- Every applicable criterion must PASS for exact 100/100; missing evidence zero credit
- A4 cannot grant waiver or edit primary evidence

---

# CYT-033 — Exact examination grade and disqualification summary — v1
**Canonical home:** Examination worksheet summary / operator report reference  
**Author/ownership:** A4 only  
**Population:** One finalized summary per exact examination revision  
**Blueprint requirements:** DES-021, DES-022, DES-023, DES-028

**Use:** Fill common envelope (or inherit explicitly from an identity-bound artifact), then copy the blank record. This is a schema view for an existing artifact, not a separate audit gate or authority. Keep all applicable baseline requirements.

## Field contract
| Field key | Type / permitted values | Required | Acceptance / semantics |
| --- | --- | --- | --- |
| frozen_catalog_and_audit_evidence_identity | REF | R | Exact applicable methodology/catalog and reviewed revision. |
| N_total_distinct_criteria | UINT | R | Count fixed current criterion rows after catalog reconciliation. |
| P_pass | UINT | R | Distinct verified PASS rows. |
| F_fail | UINT | R | Distinct FAIL rows. |
| U_unverified | UINT | R | Distinct UNVERIFIED rows. |
| X_not_applicable | UINT | R | Proven N/A rows only. |
| W_authorized_waiver | UINT | R | Verified whole-criterion owner scope waivers only. |
| D_applicable_and_conservation | TEXT | R | N=P+F+U+X+W; D=N-X-W=P+F+U; verify N and D. |
| exact_score_and_display | TEXT | R | 100*P/D only if D>0 and valid verified identity; exact P=D for 100. |
| unsatisfied_H_and_O_ids | ID_LIST | R | All failed/unverified applicable IDs and fundamental disqualifications. |
| original_vs_authorized_scope | TEXT | R | Retain underlying original status, separately disclose exclusions and scope. |
| other_acceptance_conditions | TEXT | R | Role independence, integrity, missing evidence, contradiction, scope/grade separation. |
| examination_decision | ENUM: PASS \| FAIL \| NOT_CALCULABLE | R | Exact 100/100 and all independent criteria for PASS; non-calculable not pass. |
| evidence_and_examiner_ref | REF | R | Examination register and actual A4 identity. |
| separate_completeness_delivery | TEXT | R | Current record §12 verdict and actual delivery, separate from grade. |

## Copy-ready blank record
| Field key | Value to fill |
| --- | --- |
| frozen_catalog_and_audit_evidence_identity | [REF — REQUIRED] |
| N_total_distinct_criteria | [UINT — REQUIRED] |
| P_pass | [UINT — REQUIRED] |
| F_fail | [UINT — REQUIRED] |
| U_unverified | [UINT — REQUIRED] |
| X_not_applicable | [UINT — REQUIRED] |
| W_authorized_waiver | [UINT — REQUIRED] |
| D_applicable_and_conservation | [TEXT — REQUIRED] |
| exact_score_and_display | [TEXT — REQUIRED] |
| unsatisfied_H_and_O_ids | [ID_LIST — REQUIRED] |
| original_vs_authorized_scope | [TEXT — REQUIRED] |
| other_acceptance_conditions | [TEXT — REQUIRED] |
| examination_decision | [ENUM: PASS \| FAIL \| NOT_CALCULABLE — REQUIRED] |
| evidence_and_examiner_ref | [REF — REQUIRED] |
| separate_completeness_delivery | [TEXT — REQUIRED] |

## Completed-form illustration
> Fictional record-keeping illustration only. All DEMO references are fictional. A filled example can demonstrate an honest UNVERIFIED or NOT_PERFORMED status; it is not proof of completed work. Never copy an illustration into a live audit.
| Field key | Fictional example value |
| --- | --- |
| frozen_catalog_and_audit_evidence_identity | DEMO-CATALOG-R1; DEMO-EVIDENCE-R1 |
| N_total_distinct_criteria | 1 |
| P_pass | 0 |
| F_fail | 0 |
| U_unverified | 1 |
| X_not_applicable | 0 |
| W_authorized_waiver | 0 |
| D_applicable_and_conservation | D=1; 1=0+0+1+0+0 (synthetic) |
| exact_score_and_display | Not calculable as actual grade — fictional/unverified examination identity |
| unsatisfied_H_and_O_ids | DEMO-QC-01 — H, UNVERIFIED |
| original_vs_authorized_scope | No waiver; original illustrative status unverified |
| other_acceptance_conditions | Not established |
| examination_decision | NOT_CALCULABLE |
| evidence_and_examiner_ref | DEMO-EXAM-R1; no actual examiner |
| separate_completeness_delivery | No audit performed; no delivery claimed |

## Acceptance conditions
- N conservation, applicable denominator, exact equality P=D and F=U=0, positive D, verified identity and all other conditions
- Never round 99.999 to a pass; H/O both prevent pass; authorized exclusions not proof of missing facts

---

# CYT-034 — Report semantic field and geometry crosswalk — v2
**Canonical home:** PDF working field-mapping record / reporting review  
**Author/ownership:** A1/report author; A3 verifies  
**Population:** One per applicable semantic field and required template geometry item/approved removal  
**Blueprint requirements:** DES-030, DES-031, DES-032, DES-033, DES-034, DES-038

**Use:** Fill common envelope (or inherit explicitly from an identity-bound artifact), then copy the blank record. This is a schema view for an existing artifact, not a separate audit gate or authority. Keep all applicable baseline requirements.

## Field contract
| Field key | Type / permitted values | Required | Acceptance / semantics |
| --- | --- | --- | --- |
| report_field_id | ID | R | Stable page instance + required original field/geometry ID. |
| output_page_and_original_family | TEXT | R | Actual approved reference family and instance/output page. |
| baseline_field_rule | TEXT | R | Exact approved page-map/geometry/editorial authority. |
| required_current_value_or_removal | TEXT | R | Current evidence-supported label/value or explicitly approved removal/qualification. |
| record_evidence_ref_and_scope | REF | R | Exact accepted record and field/evidence ID; matching scope. |
| visible_content_and_layout_observation | TEXT | R | Actual rendered field/shape and observed text; NOT_OBSERVED before render. |
| link_or_attachment_target_status | TEXT | R | Exact authorized target/visibility/access result if required. |
| reconciliation_status | ENUM: VERIFIED \| DISCREPANCY \| UNVERIFIED \| APPROVED_REMOVAL | R | No verified without actual page and source comparison. |
| review_and_correction_refs | TEXT | R | A3 receipt/actual correction or unresolved item. |

## Copy-ready blank record
| Field key | Value to fill |
| --- | --- |
| report_field_id | [ID — REQUIRED] |
| output_page_and_original_family | [TEXT — REQUIRED] |
| baseline_field_rule | [TEXT — REQUIRED] |
| required_current_value_or_removal | [TEXT — REQUIRED] |
| record_evidence_ref_and_scope | [REF — REQUIRED] |
| visible_content_and_layout_observation | [TEXT — REQUIRED] |
| link_or_attachment_target_status | [TEXT — REQUIRED] |
| reconciliation_status | [ENUM: VERIFIED \| DISCREPANCY \| UNVERIFIED \| APPROVED_REMOVAL — REQUIRED] |
| review_and_correction_refs | [TEXT — REQUIRED] |

## Completed-form illustration
> Fictional record-keeping illustration only. All DEMO references are fictional. A filled example can demonstrate an honest UNVERIFIED or NOT_PERFORMED status; it is not proof of completed work. Never copy an illustration into a live audit.
| Field key | Fictional example value |
| --- | --- |
| report_field_id | DEMO-P1-F01 |
| output_page_and_original_family | Illustrative page 1; no actual family verified |
| baseline_field_rule | UNVERIFIED — no actual reference page inspected |
| required_current_value_or_removal | Example title: Documentary Review; illustrative only |
| record_evidence_ref_and_scope | DEMO-EV-01; no actual accepted evidence |
| visible_content_and_layout_observation | NOT_OBSERVED |
| link_or_attachment_target_status | UNVERIFIED |
| reconciliation_status | UNVERIFIED |
| review_and_correction_refs | UNVERIFIED |

## Acceptance conditions
- All original meaningful text/geometry and added fields accounted for; preserve required removals and approved reference
- No unsupported field or retired section; exact evidence and accessible authorized retrieval

## Integrated reporting extension — primary contextual PDF field / annotation register

One row for each of PUB-01 through PUB-07, plus PUB-08 external index role (no PDF rectangle). Pre-populate only fixed design fields from PDF Link Matrix v3. Candidate geometry and legacy lineage are separate from adopted and measured fields. No generated page number or URL is evidence until final rendered PDF/publication actually exists. Contextual references outside primary anchors continue in the existing normal CYT-034 map.

| Field | Type / required semantics |
|---|---|
| slot_id | Fixed ID PUB-01..PUB-08, unique per released output map |
| target_role | Fixed output role from frozen map |
| family | Actual adopted family/field (not physical output pagination); blank until the adopted map is evidenced; PUB-08 external only |
| candidate_section | Proposed v2 semantic section; prefilled design lineage only |
| original_reference_family | Original family number from reference-aligned v1 proposal, lineage only |
| original_aligned_proposed_rect_pt | v1 original-aligned proposed rectangle, not an adopted or measured annotation |
| candidate_rect_pt | v2 specimen rectangle, not an adopted or measured annotation |
| adopted_field_map_ref | Actual adopted map revision and authority; blank until evidenced |
| design_map_revision | Candidate matrix identity; no production freeze implied |
| original_field_ids | Prefilled original line IDs from v1; legacy lineage only, never assert legacy geometry is the new actual placement |
| design_field_id | Stable v2 semantic field ID, equal to designated PUB slot |
| primary_visible_label | Exact meaningful label; approved bounded substitution records safe-file nature and reason |
| reserved_rect_pt | Four top-left point coordinates from actually adopted map; blank before adoption; no PDF rectangle for PUB-08 |
| actual_pdf_revision / actual_output_page | Actual rendered candidate identity/page; not required for external-only PUB-08 |
| actual_annotation_rect_pt | Measured actual annotation; no value until inspected |
| actual_payload_id | Exact published artifact ID from CYT-036 extension |
| actual_immutable_url | Actual approved commit-pinned exact-file target; no branch, guessed, private or expiring links |
| actual_target_sha256 | Exact verified content identity for target |
| extracted_label | Actual visible extracted label from final PDF, not authored expectation |
| link_check_result | PASS / FAIL / UNVERIFIED / NOT_APPLICABLE as a reporting check result, never A4 grade. PUB-08 verifies detached index, not an annotation |
| access_evidence_ref | Authorized actual retrieval/identity and audience check citation |
| a3_review_ref | Actual reviewer disposition, evidence and final candidate revision |
| limitation_or_deficiency | Specific missing item / mismatch / limitation, if any |
| correction_revision | Affected new artifact/version and recheck reference |

**Acceptance:** Seven primary PDF slots (PUB-01–07) are defined; each applicable required slot occurs once in its adopted section instance; a required missing class remains a gap. PUB-08 is verified only in the detached final index, never a PDF self-link; actual label in measured rectangle, correct immutable accessible target file role/identity; no printed URL, no stale template link. PDF has no PUB-08 self-link; actual final external archive receipt links the later PDF. No whole-row positive assertion before actual verification.

**Existing parent record aliases:** report_field_id = stable design_field_id scoped to output instance; output_page_and_original_family retains actual page, adopted family and legacy lineage; baseline_field_rule refers to adopted_field_map_ref; visible_content_and_layout_observation retains actual_annotation_rect_pt and extracted_label; link_or_attachment_target_status references actual_payload_id, actual_immutable_url and access evidence; review_and_correction_refs references A3 and correction revision. Populate once and cross-reference; the extension is not a second authority.

**Copy-ready subview:** `reporting_extensions/CYT-034_Publication_Link_Register_v3.csv` in consolidated Template Forms v2. All actual-answer fields are blank. The subview supplements the existing parent record, not a separate form ID or gate.

---

# CYT-035 — Rendered PDF page quality receipt — v1
**Canonical home:** Assurance Review reporting section / page QA table  
**Author/ownership:** A3  
**Population:** One per actual output page; repeat after affected revisions  
**Blueprint requirements:** DES-015, DES-030, DES-038

**Use:** Fill common envelope (or inherit explicitly from an identity-bound artifact), then copy the blank record. This is a schema view for an existing artifact, not a separate audit gate or authority. Keep all applicable baseline requirements.

## Field contract
| Field key | Type / permitted values | Required | Acceptance / semantics |
| --- | --- | --- | --- |
| page_qa_id | ID | R | Stable output page review ID. |
| actual_pdf_revision_and_hash | TEXT | R | Exact actual reviewed bytes identity. |
| page_number_and_family | TEXT | R | Actual page number and approved family instance. |
| render_and_field_crosswalk_ref | REF | R | Actual render evidence and field crosswalk. |
| visual_layout_observation | TEXT | R | Actual readability, clipping/overlap, margins, labels, page identity and ghost shapes. |
| diagram_and_caption_reconciliation | TEXT | R | Actual relationship accuracy/evidence; justified N/A if no diagram. |
| links_annotations_metadata | TEXT | R | Actual evidence link/annotation/metadata verification relevant to page. |
| discrepancies_and_required_fix | TEXT | R | Exact field/region and corrected input required; NONE only after inspection. |
| review_disposition | ENUM: VERIFIED \| CORRECTION_REQUIRED \| UNVERIFIED \| NOT_PERFORMED | R | Current page acceptance not file creation. |
| reviewer_revision_and_recheck | TEXT | R | Actual A3 role/context and re-render status. |

## Copy-ready blank record
| Field key | Value to fill |
| --- | --- |
| page_qa_id | [ID — REQUIRED] |
| actual_pdf_revision_and_hash | [TEXT — REQUIRED] |
| page_number_and_family | [TEXT — REQUIRED] |
| render_and_field_crosswalk_ref | [REF — REQUIRED] |
| visual_layout_observation | [TEXT — REQUIRED] |
| diagram_and_caption_reconciliation | [TEXT — REQUIRED] |
| links_annotations_metadata | [TEXT — REQUIRED] |
| discrepancies_and_required_fix | [TEXT — REQUIRED] |
| review_disposition | [ENUM: VERIFIED \| CORRECTION_REQUIRED \| UNVERIFIED \| NOT_PERFORMED — REQUIRED] |
| reviewer_revision_and_recheck | [TEXT — REQUIRED] |

## Completed-form illustration
> Fictional record-keeping illustration only. All DEMO references are fictional. A filled example can demonstrate an honest UNVERIFIED or NOT_PERFORMED status; it is not proof of completed work. Never copy an illustration into a live audit.
| Field key | Fictional example value |
| --- | --- |
| page_qa_id | DEMO-PAGE-QA-01 |
| actual_pdf_revision_and_hash | UNVERIFIED — no rendered PDF |
| page_number_and_family | Illustrative page 1 only |
| render_and_field_crosswalk_ref | DEMO-P1-F01; render not observed |
| visual_layout_observation | NOT_OBSERVED |
| diagram_and_caption_reconciliation | NOT_OBSERVED |
| links_annotations_metadata | NOT_OBSERVED |
| discrepancies_and_required_fix | Actual rendered page not available |
| review_disposition | NOT_PERFORMED |
| reviewer_revision_and_recheck | UNVERIFIED |

## Acceptance conditions
- Every actual output page examined; every material discrepancy corrected/rechecked or disclosed
- Actual rendering and content verification, not merely successful generation

---

# CYT-036 — Artifact, evidence-link and attachment integrity record — v2
**Canonical home:** Evidence manifest / Assurance Review  
**Author/ownership:** Artifact owner and A3; A4 evaluates  
**Population:** One per current deliverable, underlying evidence locator or embedded attachment  
**Blueprint requirements:** DES-037, DES-038, DES-042

**Use:** Fill common envelope (or inherit explicitly from an identity-bound artifact), then copy the blank record. This is a schema view for an existing artifact, not a separate audit gate or authority. Keep all applicable baseline requirements.

## Field contract
| Field key | Type / permitted values | Required | Acceptance / semantics |
| --- | --- | --- | --- |
| artifact_id_and_type | TEXT | R | Stable artifact/link/attachment ID and role. |
| filename_or_exact_authorized_locator | TEXT | R | Actual exact filename/path/immutable URI; no fake public link. |
| actual_revision_sha256_size | TEXT | R | Observed current digest and bytes, or exact unverified fields. |
| source_and_evidence_revision_ref | REF | R | Source/content revision bound to artifact. |
| authority_and_audience | TEXT | R | Observed confidentiality scope, allowed delivery and link-access basis. |
| public_visibility_or_private_attachment | TEXT | R | Actual public verified access where authorized or exact private receipt/limitation. |
| embedded_attachment_identity_comparison | TEXT | R | Exact standalone/attachment digest or not applicable with reason. |
| verification_state | ENUM: VERIFIED \| MISMATCH \| UNVERIFIED \| NOT_PERFORMED | R | Hash and link accessibility actual result. |
| evidence_and_review_refs | TEXT | R | Actual file/hash comparison or link access result; reviewer identity. |
| delivery_or_remaining_gap | TEXT | R | Actual artifact availability/receipt or missing. |

## Copy-ready blank record
| Field key | Value to fill |
| --- | --- |
| artifact_id_and_type | [TEXT — REQUIRED] |
| filename_or_exact_authorized_locator | [TEXT — REQUIRED] |
| actual_revision_sha256_size | [TEXT — REQUIRED] |
| source_and_evidence_revision_ref | [REF — REQUIRED] |
| authority_and_audience | [TEXT — REQUIRED] |
| public_visibility_or_private_attachment | [TEXT — REQUIRED] |
| embedded_attachment_identity_comparison | [TEXT — REQUIRED] |
| verification_state | [ENUM: VERIFIED \| MISMATCH \| UNVERIFIED \| NOT_PERFORMED — REQUIRED] |
| evidence_and_review_refs | [TEXT — REQUIRED] |
| delivery_or_remaining_gap | [TEXT — REQUIRED] |

## Completed-form illustration
> Fictional record-keeping illustration only. All DEMO references are fictional. A filled example can demonstrate an honest UNVERIFIED or NOT_PERFORMED status; it is not proof of completed work. Never copy an illustration into a live audit.
| Field key | Fictional example value |
| --- | --- |
| artifact_id_and_type | DEMO-ART-01; private document |
| filename_or_exact_authorized_locator | DEMO-notes.md (fictional) |
| actual_revision_sha256_size | NOT_OBSERVED — no bytes |
| source_and_evidence_revision_ref | DEMO-EVIDENCE-R1 |
| authority_and_audience | Private illustration only — no publication |
| public_visibility_or_private_attachment | NOT_OBSERVED |
| embedded_attachment_identity_comparison | NOT APPLICABLE — no attachment exists in illustration |
| verification_state | NOT_PERFORMED |
| evidence_and_review_refs | UNVERIFIED |
| delivery_or_remaining_gap | No delivery asserted |

## Acceptance conditions
- No invented access or attachment; checked actual bytes only; private data remains authorized
- Use detached final manifest; no circular self-hash

## Integrated reporting extension — publication-safe artifact identity and retrieval

One row per actual required public output class (the index, record, workbook, assurance review, evidence ZIP, operator report, manifest and final PDF) plus additional reportable source/evidence references as needed. Initial payload index (PUB-01) and payload manifest (PUB-07) differ from each other and from the later detached final index/receipt; track distinct actual artifact IDs and revisions. Track required missing classes explicitly rather than claim delivery. Each actual file/revision has its own stable artifact ID, not a generic folder link.

| Field | Type / required semantics |
|---|---|
| artifact_id | Unique current file/version identity |
| output_role | One of primary roles or a specifically identified supporting file |
| required_under_scope | YES / NO with exact authority when NO |
| restricted_original_ref | Authorized internal locator/identity only in restricted record; do not include sensitive paths in public index |
| publication_form | FULL_PUBLIC_SAFE / REDACTED_PUBLIC_SAFE / DEFENSIVE_SUMMARY / UNAVAILABLE / NOT_APPLICABLE |
| disclosure_authority_ref | Actual authorization/evidence of safe scope; public index only publication-safe summary of this decision |
| public_filename / actual_public_path | Exact file/path, safe unique audit folder; blank unavailable until actual exists |
| public_revision | Actual released version |
| public_sha256 / public_size_bytes | Checked actual publication bytes, not restricted original unless identical and approved |
| immutable_commit / immutable_file_url | Actual observed public commit/path |
| public_visibility_evidence / intended_access_evidence | Real repository and artifact retrieval check; distinguish authenticated check vs anonymous confirmation |
| retrieval_result | VERIFIED_EXACT / VERIFIED_LIMITED_ACCESS / NOT_VERIFIED / FAILED / NOT_APPLICABLE; no security proof implied |
| attachment_identity_ref | Actual authorized attachment identity if applicable; not a substitute for required public exact link |
| safe_scope_description / limitation | What the public file includes, omits, and why; never mislabel summary as full |
| a3_review_ref / deficiency_ref | Separate reviewed revision and actual relevant deficiency or correction reference |

**Acceptance:** required classes present with approved safe files and exact identities or named delivery gap. Every claimed available file is retrieved/identity matched under actual access; no expansion of authorization. Public index does not expose restricted locator or sensitive original content. Original and publication-safe derivatives not conflated. A4 checks actual release result rather than assuming a prepared row is delivered.

**Existing parent record aliases:** artifact_id_and_type refer to artifact_id/output_role, filename_or_exact_authorized_locator to permitted public_filename/path/immutable URL, actual_revision_sha256_size to the matching verified revision/digest/size, authority_and_audience to disclosure and audience evidence, verification_state and evaluation refs to actual retrieval state and A3/deficiency reference. Never project restricted_original_ref into a public index. The payload index and manifest cannot assert their own future digests in their own bytes.

**Copy-ready subview:** `reporting_extensions/CYT-036_Publication_Artifact_Register_v1.csv` in consolidated Template Forms v2. All actual-answer fields are blank. The subview supplements the existing parent record, not a separate form ID or gate.

---

# CYT-037 — Role handoff record — v1
**Canonical home:** Shared artifact header / Assurance Review or development notes as relevant  
**Author/ownership:** Sending role; receiving role verifies actual inputs  
**Population:** One per bounded review/development handoff  
**Blueprint requirements:** DES-012, DES-017, DES-027, DES-029

**Use:** Fill common envelope (or inherit explicitly from an identity-bound artifact), then copy the blank record. This is a schema view for an existing artifact, not a separate audit gate or authority. Keep all applicable baseline requirements.

## Field contract
| Field key | Type / permitted values | Required | Acceptance / semantics |
| --- | --- | --- | --- |
| handoff_id | ID | R | Stable handoff identity. |
| sending_receiving_role_context | TEXT | R | Actual roles/authors, no simulated independence. |
| source_methodology_catalog_revision | REF | R | Exact relevant immutable identities. |
| submitted_evidence_revision_and_manifest | REF | R | Exact artifact set, digest/locator. |
| authorized_task_and_scope | TEXT | R | Precise document-review responsibility, no expansion of security execution authority. |
| expected_output_and_criteria | REF_LIST | R | Exact form/accepted role output and applicable criterion refs. |
| known_gaps_exceptions_limits | TEXT | R | Visible applicable unresolved evidence and authorization limits. |
| acceptance_or_receipt_state | TEXT | R | Actual receipt/availability distinction; do not report sent as examined. |
| revision_dependency_notes | TEXT | R | Which prior evidence is inherited and relevant invalidations. |

## Copy-ready blank record
| Field key | Value to fill |
| --- | --- |
| handoff_id | [ID — REQUIRED] |
| sending_receiving_role_context | [TEXT — REQUIRED] |
| source_methodology_catalog_revision | [REF — REQUIRED] |
| submitted_evidence_revision_and_manifest | [REF — REQUIRED] |
| authorized_task_and_scope | [TEXT — REQUIRED] |
| expected_output_and_criteria | [REF_LIST — REQUIRED] |
| known_gaps_exceptions_limits | [TEXT — REQUIRED] |
| acceptance_or_receipt_state | [TEXT — REQUIRED] |
| revision_dependency_notes | [TEXT — REQUIRED] |

## Completed-form illustration
> Fictional record-keeping illustration only. All DEMO references are fictional. A filled example can demonstrate an honest UNVERIFIED or NOT_PERFORMED status; it is not proof of completed work. Never copy an illustration into a live audit.
| Field key | Fictional example value |
| --- | --- |
| handoff_id | DEMO-HANDOFF-01 |
| sending_receiving_role_context | A1 → A2, illustrative not actually dispatched |
| source_methodology_catalog_revision | DEMO-SOURCE-R1; DEMO-CATALOG-R1 |
| submitted_evidence_revision_and_manifest | DEMO-EVIDENCE-R1; no actual manifest |
| authorized_task_and_scope | Review example document field sufficiency only |
| expected_output_and_criteria | CYT-030; DEMO-QC-01 |
| known_gaps_exceptions_limits | No actual source or separate reviewer |
| acceptance_or_receipt_state | NOT_PERFORMED |
| revision_dependency_notes | Initial illustration, nothing independently accepted |

## Acceptance conditions
- Actual receiver identity/evidence revision when claiming handoff; handoff not acceptance
- Role-specific responsibility; no automation/extra authorization implied

---

# CYT-038 — Precise deficiency and correction receipt — v1
**Canonical home:** Assurance Review / Examination and evidence trail  
**Author/ownership:** Reviewer identifies deficiency; accountable artifact owner authors correction; independent review rechecks  
**Population:** One per actual deficiency or bounded shared correction with exact affected IDs  
**Blueprint requirements:** DES-017, DES-027, DES-028

**Use:** Fill common envelope (or inherit explicitly from an identity-bound artifact), then copy the blank record. This is a schema view for an existing artifact, not a separate audit gate or authority. Keep all applicable baseline requirements.

## Field contract
| Field key | Type / permitted values | Required | Acceptance / semantics |
| --- | --- | --- | --- |
| deficiency_id | ID | R | Stable review finding/deficiency reference. |
| review_role_and_input_identity | TEXT | R | Actual reviewer/context and reviewed evidence version. |
| affected_requirement_criterion_and_instances | ID_LIST | R | Exact IDs and instance list. |
| observed_failed_predicate_or_gap | TEXT | R | Precise evidence checked and shortcoming. |
| claim_or_verdict_impact | TEXT | R | Affected coverage, conclusion, grade, scope or delivery. |
| responsible_owner_and_required_correction | TEXT | R | Minimum record fix or evidence required, no new security action authorization. |
| correction_revision_and_evidence | TEXT | R | Actual revised artifact, change, observed verification; NOT_PERFORMED if pending. |
| affected_dependency_refs | REF_LIST | R | Downstream criteria/conclusions to re-examine. |
| independent_recheck_and_result | TEXT | R | Actual reviewer decision with evidence, not owner self-attestation. |
| historical_disposition_ref | TEXT | R | Prior decision and new supersession if established. |

## Copy-ready blank record
| Field key | Value to fill |
| --- | --- |
| deficiency_id | [ID — REQUIRED] |
| review_role_and_input_identity | [TEXT — REQUIRED] |
| affected_requirement_criterion_and_instances | [ID_LIST — REQUIRED] |
| observed_failed_predicate_or_gap | [TEXT — REQUIRED] |
| claim_or_verdict_impact | [TEXT — REQUIRED] |
| responsible_owner_and_required_correction | [TEXT — REQUIRED] |
| correction_revision_and_evidence | [TEXT — REQUIRED] |
| affected_dependency_refs | [REF_LIST — REQUIRED] |
| independent_recheck_and_result | [TEXT — REQUIRED] |
| historical_disposition_ref | [TEXT — REQUIRED] |

## Completed-form illustration
> Fictional record-keeping illustration only. All DEMO references are fictional. A filled example can demonstrate an honest UNVERIFIED or NOT_PERFORMED status; it is not proof of completed work. Never copy an illustration into a live audit.
| Field key | Fictional example value |
| --- | --- |
| deficiency_id | DEMO-DEF-01 |
| review_role_and_input_identity | DEMO-EVIDENCE-R1; no real review |
| affected_requirement_criterion_and_instances | DEMO-QC-01; DEMO-SCOPE-01 |
| observed_failed_predicate_or_gap | Identity receipt unavailable in illustration |
| claim_or_verdict_impact | Examination cannot pass on unverified identity |
| responsible_owner_and_required_correction | A1 — provide actual matching receipt |
| correction_revision_and_evidence | NOT_PERFORMED — illustration |
| affected_dependency_refs | DEMO-QC-01 |
| independent_recheck_and_result | UNVERIFIED — no recheck |
| historical_disposition_ref | DEMO-EXAM-R1; no approved correction |

## Acceptance conditions
- Examiner reports exact failures, owner repairs, independent recheck needed
- All affected dependencies invalidated/reconciled; unaffected work preserved

---

# CYT-039 — Mandatory inline audit execution report — v1
**Canonical home:** User-facing final operator report; living record supplies evidence  
**Author/ownership:** A1 reports actual stage/outputs; A4 grade reference  
**Population:** One at actual reporting/stopping point under existing requirements  
**Blueprint requirements:** DES-001, DES-028, DES-037, DES-038

**Use:** Fill common envelope (or inherit explicitly from an identity-bound artifact), then copy the blank record. This is a schema view for an existing artifact, not a separate audit gate or authority. Keep all applicable baseline requirements.

## Field contract
| Field key | Type / permitted values | Required | Acceptance / semantics |
| --- | --- | --- | --- |
| outcome_and_authoritative_review_completeness | TEXT | R | Actual FINISHED/FINISHED_WITH_EVIDENCE_GAPS/REVIEW_FINISHED_DELIVERY_BLOCKED/STOPPED_INCOMPLETE and exact Section 12 verdict. |
| source_intake_pinning | TEXT | R | Actual archive, destination branch/path, digests/commit/readback or exact failed step. |
| source_phase0_identity_and_collectors | TEXT | R | Actual source/request/run/manifest and eligibility outcomes. |
| farthest_stage_actually_entered | TEXT | R | Exact farthest actual stage; no completion inference. |
| last_consecutive_satisfied_gate | TEXT | R | Last consecutive evidence-backed gate. |
| verified_predecessor_chain | TEXT | R | YES/NO/N/A with actual evidence and gaps. |
| exact_gate_status_chain | TEXT | R | All Phase 0, Phase 0R, R1…R11 actual gate decisions. |
| precise_stop_point_and_reason | TEXT | R | Exact operation/stage, actual reason, last evidence, remaining dependent gaps. |
| recovery_performed_and_result | TEXT | R | Actual authorized diagnosis/correction/retry result or NONE with basis. |
| remaining_gaps_next_authorized_action | TEXT | R | Exact remaining evidence, dependencies, feasible next action. |
| evidence_anchors_and_review_status | TEXT | R | Record/0R/§12/§13 plus actual separate role status. |
| exam_grade_catalog_and_exception_status | TEXT | R | Separate exact grade, thresholds, exception scope and independence status. |
| workbook_delivery_and_reconciliation | TEXT | R | Actual versioned workbook, observed counts/reconciliation or blocked operation. |
| PDF_delivery_and_verification | TEXT | R | Actual versioned PDF and QA or allowed blocked/not required status. |
| other_required_deliverables | TEXT | R | Actual living record, assurance review, evidence ZIP versions/receipts/gaps. |

## Copy-ready blank record
| Field key | Value to fill |
| --- | --- |
| outcome_and_authoritative_review_completeness | [TEXT — REQUIRED] |
| source_intake_pinning | [TEXT — REQUIRED] |
| source_phase0_identity_and_collectors | [TEXT — REQUIRED] |
| farthest_stage_actually_entered | [TEXT — REQUIRED] |
| last_consecutive_satisfied_gate | [TEXT — REQUIRED] |
| verified_predecessor_chain | [TEXT — REQUIRED] |
| exact_gate_status_chain | [TEXT — REQUIRED] |
| precise_stop_point_and_reason | [TEXT — REQUIRED] |
| recovery_performed_and_result | [TEXT — REQUIRED] |
| remaining_gaps_next_authorized_action | [TEXT — REQUIRED] |
| evidence_anchors_and_review_status | [TEXT — REQUIRED] |
| exam_grade_catalog_and_exception_status | [TEXT — REQUIRED] |
| workbook_delivery_and_reconciliation | [TEXT — REQUIRED] |
| PDF_delivery_and_verification | [TEXT — REQUIRED] |
| other_required_deliverables | [TEXT — REQUIRED] |

## Completed-form illustration
> Fictional record-keeping illustration only. All DEMO references are fictional. A filled example can demonstrate an honest UNVERIFIED or NOT_PERFORMED status; it is not proof of completed work. Never copy an illustration into a live audit.
| Field key | Fictional example value |
| --- | --- |
| outcome_and_authoritative_review_completeness | ILLUSTRATION ONLY — no audit outcome established |
| source_intake_pinning | NOT OBSERVED |
| source_phase0_identity_and_collectors | NOT OBSERVED |
| farthest_stage_actually_entered | none — setup illustration only |
| last_consecutive_satisfied_gate | none |
| verified_predecessor_chain | N/A — no stages entered |
| exact_gate_status_chain | Illustration: all NOT_REACHED |
| precise_stop_point_and_reason | Illustrative form only; no audit executed |
| recovery_performed_and_result | NONE — no actual attempt |
| remaining_gaps_next_authorized_action | No audit scope authorization asserted |
| evidence_anchors_and_review_status | UNVERIFIED — no actual record |
| exam_grade_catalog_and_exception_status | NOT_CALCULABLE — illustration |
| workbook_delivery_and_reconciliation | NOT DELIVERED — illustration |
| PDF_delivery_and_verification | NOT DELIVERED — illustration |
| other_required_deliverables | None delivered as an audit |

## Acceptance conditions
- Must be inline at actual stop, before file links; exact source-scope verdict and stage chain authoritative
- Grade, assurance and delivery independent; no invented stop, outcome or artifact

---

# CYT-040 — Engineering DEV criterion verification receipt — v1
**Canonical home:** Development acceptance record  
**Author/ownership:** Implementer records; independent implementation reviewer verifies  
**Population:** One per assigned development criterion; not an audit QC exam  
**Blueprint requirements:** DES-039, DES-041

**Use:** Fill common envelope (or inherit explicitly from an identity-bound artifact), then copy the blank record. This is a schema view for an existing artifact, not a separate audit gate or authority. Keep all applicable baseline requirements.

## Field contract
| Field key | Type / permitted values | Required | Acceptance / semantics |
| --- | --- | --- | --- |
| dev_criterion_and_wp | REF | R | Exact blueprint DEV/WP IDs and revision. |
| approved_baseline_and_changed_artifact | TEXT | R | Actual authorized revision, file/section/change identity. |
| design_requirement_refs | REF_LIST | R | Actual DES IDs mapped to change. |
| minimal_change_and_preservation | TEXT | R | What changed and what working baseline remained intact. |
| verification_evidence_and_actual_result | TEXT | R | Actual inspected diff, artifact/fixture verification and limit. |
| dev_disposition | ENUM: PASS \| FAIL \| UNVERIFIED | R | Engineering release predicates all applicable mandatory; no curve. |
| remaining_gap_and_dependencies | TEXT | R | Exact unfinished criteria and affected work. |
| reviewer_and_revision | TEXT | R | Actual independent implementation reviewer/receipt. |
| next_authorized_action | TEXT | R | Bounded pending work; no new authorization assumed. |

## Copy-ready blank record
| Field key | Value to fill |
| --- | --- |
| dev_criterion_and_wp | [REF — REQUIRED] |
| approved_baseline_and_changed_artifact | [TEXT — REQUIRED] |
| design_requirement_refs | [REF_LIST — REQUIRED] |
| minimal_change_and_preservation | [TEXT — REQUIRED] |
| verification_evidence_and_actual_result | [TEXT — REQUIRED] |
| dev_disposition | [ENUM: PASS \| FAIL \| UNVERIFIED — REQUIRED] |
| remaining_gap_and_dependencies | [TEXT — REQUIRED] |
| reviewer_and_revision | [TEXT — REQUIRED] |
| next_authorized_action | [TEXT — REQUIRED] |

## Completed-form illustration
> Fictional record-keeping illustration only. All DEMO references are fictional. A filled example can demonstrate an honest UNVERIFIED or NOT_PERFORMED status; it is not proof of completed work. Never copy an illustration into a live audit.
| Field key | Fictional example value |
| --- | --- |
| dev_criterion_and_wp | DEV-050 / WP-09 @ blueprint v2 |
| approved_baseline_and_changed_artifact | UNVERIFIED — this catalog is not implementation |
| design_requirement_refs | DES-022; DES-023 |
| minimal_change_and_preservation | No implementation change in example |
| verification_evidence_and_actual_result | NOT_PERFORMED — no implementation verification |
| dev_disposition | UNVERIFIED |
| remaining_gap_and_dependencies | Actual integration must be implemented and verified |
| reviewer_and_revision | UNVERIFIED |
| next_authorized_action | Await authorized implementation |

## Acceptance conditions
- Per-criterion implementation evidence; no credit merely for creating template catalog
- No arbitrary redefinition of frozen design acceptance

---

# CYT-041 — Controlled design or methodology change record — v1
**Canonical home:** Development notes / catalog revision history  
**Author/ownership:** Proposer; owner authorizes design changes  
**Population:** One per actual proposed divergence or catalog change  
**Blueprint requirements:** DES-025, DES-029, DES-039

**Use:** Fill common envelope (or inherit explicitly from an identity-bound artifact), then copy the blank record. This is a schema view for an existing artifact, not a separate audit gate or authority. Keep all applicable baseline requirements.

## Field contract
| Field key | Type / permitted values | Required | Acceptance / semantics |
| --- | --- | --- | --- |
| change_id | ID | R | Stable design-change record. |
| current_authority_and_revision | TEXT | R | Existing blueprint/catalog/methodology identity. |
| affected_DES_DEV_QC_ids | ID_LIST | R | Exact impacted requirement identifiers and scope. |
| observed_conflict_or_need | TEXT | R | Actual evidence of change necessity, not preference alone. |
| proposed_minimal_change_and_preservation | TEXT | R | Precise change and behavior preservation; no unrelated action. |
| alternatives_and_impact | TEXT | R | Existing mechanism considered, direct consequences and dependencies. |
| owner_authority_or_pending | TEXT | R | Actual explicitly approved decision or pending/no change. |
| new_revision_and_revalidation | TEXT | R | Actual revised identity and affected criteria/review, or not made. |
| original_status_and_history | TEXT | R | Retain original decision and reason; do not rewrite grades. |

## Copy-ready blank record
| Field key | Value to fill |
| --- | --- |
| change_id | [ID — REQUIRED] |
| current_authority_and_revision | [TEXT — REQUIRED] |
| affected_DES_DEV_QC_ids | [ID_LIST — REQUIRED] |
| observed_conflict_or_need | [TEXT — REQUIRED] |
| proposed_minimal_change_and_preservation | [TEXT — REQUIRED] |
| alternatives_and_impact | [TEXT — REQUIRED] |
| owner_authority_or_pending | [TEXT — REQUIRED] |
| new_revision_and_revalidation | [TEXT — REQUIRED] |
| original_status_and_history | [TEXT — REQUIRED] |

## Completed-form illustration
> Fictional record-keeping illustration only. All DEMO references are fictional. A filled example can demonstrate an honest UNVERIFIED or NOT_PERFORMED status; it is not proof of completed work. Never copy an illustration into a live audit.
| Field key | Fictional example value |
| --- | --- |
| change_id | DEMO-CHANGE-01 |
| current_authority_and_revision | Blueprint v2; actual catalog not implemented |
| affected_DES_DEV_QC_ids | DES-022; DEV-050 |
| observed_conflict_or_need | Illustration: no change proposed |
| proposed_minimal_change_and_preservation | NONE |
| alternatives_and_impact | NONE — example only |
| owner_authority_or_pending | NOT REQUESTED |
| new_revision_and_revalidation | NOT CREATED |
| original_status_and_history | Prior record unchanged |

## Acceptance conditions
- Owner requires approved divergence for design/catalog scope changes; ordinary surgical conforming corrections do not require new gate
- Do not remove criteria after seeing grade

---

# CYT-042 — Workbook completeness and data integrity receipt — v1
**Canonical home:** Assurance Review reporting section / workbook QA  
**Author/ownership:** A3; A4 checks required QC predicates  
**Population:** One per actual final workbook revision, repeat after relevant corrections  
**Blueprint requirements:** DES-015, DES-026, DES-037, DES-038

**Use:** Fill common envelope (or inherit explicitly from an identity-bound artifact), then copy the blank record. This is a schema view for an existing artifact, not a separate audit gate or authority. Keep all applicable baseline requirements.

## Field contract
| Field key | Type / permitted values | Required | Acceptance / semantics |
| --- | --- | --- | --- |
| workbook_revision_hash_and_name | TEXT | R | Exact actual reopened workbook identity. |
| sheet_and_schema_inventory | TEXT | R | Actual sheets compared to required logical fields; lost/missing fields identified. |
| native_raw_canonical_membership_checks | TEXT | R | Actual ID/position sets, counts and membership comparisons. |
| follow_up_and_disposition_checks | TEXT | R | Actual canonical evidence and final dispositions incl. source-origin and MIN/GAS. |
| coverage_and_grade_reconciliation | TEXT | R | Actual coverage statuses and examination row/count identity. |
| report_class_and_record_pdf_consistency | TEXT | R | Actual accepted totals/IDs and limits vs record/PDF. |
| format_and_formula_safety_observation | TEXT | R | Actual reopened workbook readability, filtering, wrapping, refs and native text safety. |
| discrepancies_and_affected_ids | TEXT | R | Exact missing/duplicated records or visible issues, or NONE after inspection. |
| review_disposition | ENUM: VERIFIED \| CORRECTION_REQUIRED \| UNVERIFIED \| NOT_PERFORMED | R | Actual result, not generated file success. |
| review_and_recheck_refs | TEXT | R | Actual A3 identity, inspected revision and corrected evidence. |

## Copy-ready blank record
| Field key | Value to fill |
| --- | --- |
| workbook_revision_hash_and_name | [TEXT — REQUIRED] |
| sheet_and_schema_inventory | [TEXT — REQUIRED] |
| native_raw_canonical_membership_checks | [TEXT — REQUIRED] |
| follow_up_and_disposition_checks | [TEXT — REQUIRED] |
| coverage_and_grade_reconciliation | [TEXT — REQUIRED] |
| report_class_and_record_pdf_consistency | [TEXT — REQUIRED] |
| format_and_formula_safety_observation | [TEXT — REQUIRED] |
| discrepancies_and_affected_ids | [TEXT — REQUIRED] |
| review_disposition | [ENUM: VERIFIED \| CORRECTION_REQUIRED \| UNVERIFIED \| NOT_PERFORMED — REQUIRED] |
| review_and_recheck_refs | [TEXT — REQUIRED] |

## Completed-form illustration
> Fictional record-keeping illustration only. All DEMO references are fictional. A filled example can demonstrate an honest UNVERIFIED or NOT_PERFORMED status; it is not proof of completed work. Never copy an illustration into a live audit.
| Field key | Fictional example value |
| --- | --- |
| workbook_revision_hash_and_name | NOT_OBSERVED — no workbook |
| sheet_and_schema_inventory | UNVERIFIED |
| native_raw_canonical_membership_checks | UNVERIFIED |
| follow_up_and_disposition_checks | UNVERIFIED |
| coverage_and_grade_reconciliation | UNVERIFIED |
| report_class_and_record_pdf_consistency | UNVERIFIED |
| format_and_formula_safety_observation | NOT_OBSERVED |
| discrepancies_and_affected_ids | Actual workbook unavailable |
| review_disposition | NOT_PERFORMED |
| review_and_recheck_refs | UNVERIFIED |

## Acceptance conditions
- Open actual workbook and compare full original items and linked evidence; all applicable counts/fields reconciled
- No silent truncation, duplicate/missing IDs, unsupported verdict or native text as formula

---

# CYT-043 — Collection / evidence recovery receipt — v1
**Canonical home:** Living record header / Phase 0/0R evidence / coverage  
**Author/ownership:** A1, only authorized existing mechanism  
**Population:** One per genuine failed operation or reconciliation defect and changed recovery attempt  
**Blueprint requirements:** DES-001, DES-024, DES-042

**Use:** Fill common envelope (or inherit explicitly from an identity-bound artifact), then copy the blank record. This is a schema view for an existing artifact, not a separate audit gate or authority. Keep all applicable baseline requirements.

## Field contract
| Field key | Type / permitted values | Required | Acceptance / semantics |
| --- | --- | --- | --- |
| recovery_id | ID | R | Stable actual recovery attempt identity. |
| failed_gate_and_operation | TEXT | R | Exact failed criterion, actual operation and artifact field/path. |
| observed_error_and_last_verified_evidence | TEXT | R | Actual error log/receipt and last known accepted state. |
| diagnosis_and_authority_limit | TEXT | R | Observed cause and authorized correction authority. |
| authorized_corrective_action_actually_performed | TEXT | R | Describe only performed correction and changed inputs; no invented attempts. |
| result_and_reverification_ref | TEXT | R | Actual matching new receipt or unresolved failure. |
| remaining_gap_and_dependent_claims | TEXT | R | Exact unmet requirement, effect on downstream stages. |
| next_authorized_step_or_continuation | TEXT | R | Specific authorized evidence recovery or later feasible continuation. |
| gate_status_ref | TEXT | R | Current baseline gate decision and evidence. |

## Copy-ready blank record
| Field key | Value to fill |
| --- | --- |
| recovery_id | [ID — REQUIRED] |
| failed_gate_and_operation | [TEXT — REQUIRED] |
| observed_error_and_last_verified_evidence | [TEXT — REQUIRED] |
| diagnosis_and_authority_limit | [TEXT — REQUIRED] |
| authorized_corrective_action_actually_performed | [TEXT — REQUIRED] |
| result_and_reverification_ref | [TEXT — REQUIRED] |
| remaining_gap_and_dependent_claims | [TEXT — REQUIRED] |
| next_authorized_step_or_continuation | [TEXT — REQUIRED] |
| gate_status_ref | [TEXT — REQUIRED] |

## Completed-form illustration
> Fictional record-keeping illustration only. All DEMO references are fictional. A filled example can demonstrate an honest UNVERIFIED or NOT_PERFORMED status; it is not proof of completed work. Never copy an illustration into a live audit.
| Field key | Fictional example value |
| --- | --- |
| recovery_id | DEMO-RECOVERY-01 |
| failed_gate_and_operation | NOT_OBSERVED — illustrative |
| observed_error_and_last_verified_evidence | No actual error observed |
| diagnosis_and_authority_limit | No recovery authorization inferred |
| authorized_corrective_action_actually_performed | NONE — no real operation |
| result_and_reverification_ref | NOT_OBSERVED |
| remaining_gap_and_dependent_claims | No actual audit claim |
| next_authorized_step_or_continuation | No actual action requested |
| gate_status_ref | NOT_REACHED — example only |

## Acceptance conditions
- Only actual recovery attempts count; proven inapplicability not failure needing retries
- Do not expand authority or transform a failure into success through labeling

---

# CYT-044 — Stage-specific narrative closeout and scope reconciliation — v1
**Canonical home:** Existing living record §0R and §§1–11; §12/13 where applicable  
**Author/ownership:** A1  
**Population:** One per applicable existing stage; exact stage-specific required narrative keys defined in annex  
**Blueprint requirements:** DES-001, DES-003, DES-005, DES-007, DES-009

**Use:** Fill common envelope (or inherit explicitly from an identity-bound artifact), then copy the blank record. This is a schema view for an existing artifact, not a separate audit gate or authority. Keep all applicable baseline requirements.

## Field contract
| Field key | Type / permitted values | Required | Acceptance / semantics |
| --- | --- | --- | --- |
| stage_id | ENUM: PHASE_0R \| R1 \| R2 \| R3 \| R4 \| R5 \| R6 \| R7 \| R8 \| R9 \| R10 \| R11 | R | Current existing stage; Phase0 intake is CYT-007. |
| stage_specific_narrative_keys | TEXT | R | Use exact stage keys in annex; retain all original required headings and substantive responses. |
| population_and_reconciliation_refs | TEXT | R | Exact actual record IDs and scope population/coverage comparison. |
| material_equivalence_or_exclusion_and_limits | TEXT | R | Actual source-supported equivalence or positive N/A; named missing evidence. |
| distinct_decisive_source_or_unknown | TEXT | R | Actual source observation/limitation supporting stage result. |
| upstream_and_downstream_refs | TEXT | R | Actual links to relevant earlier models and affected next obligations. |
| gate_record_ref | TEXT | R | CYT-005 existing Section 13 decision; no self-reported extra gate. |

## Copy-ready blank record
| Field key | Value to fill |
| --- | --- |
| stage_id | [ENUM: PHASE_0R \| R1 \| R2 \| R3 \| R4 \| R5 \| R6 \| R7 \| R8 \| R9 \| R10 \| R11 — REQUIRED] |
| stage_specific_narrative_keys | [TEXT — REQUIRED] |
| population_and_reconciliation_refs | [TEXT — REQUIRED] |
| material_equivalence_or_exclusion_and_limits | [TEXT — REQUIRED] |
| distinct_decisive_source_or_unknown | [TEXT — REQUIRED] |
| upstream_and_downstream_refs | [TEXT — REQUIRED] |
| gate_record_ref | [TEXT — REQUIRED] |

## Completed-form illustration
> Fictional record-keeping illustration only. All DEMO references are fictional. A filled example can demonstrate an honest UNVERIFIED or NOT_PERFORMED status; it is not proof of completed work. Never copy an illustration into a live audit.
| Field key | Fictional example value |
| --- | --- |
| stage_id | R1 |
| stage_specific_narrative_keys | R1: plain-language system; protected rights; intended exceptions; fixed scope — NOT OBSERVED |
| population_and_reconciliation_refs | DEMO-S-1; scope unverified |
| material_equivalence_or_exclusion_and_limits | No actual source in example |
| distinct_decisive_source_or_unknown | NOT OBSERVED |
| upstream_and_downstream_refs | DEMO-REQ-01; no conclusions established |
| gate_record_ref | DEMO-GATE-R1; NOT_REACHED |

## Acceptance conditions
- Annex stage narrative keys fully answered with actual evidence, not substituted for original headings
- Existing round content and baseline semantic predicates remain authoritative

---

# CYT-045 — Final release / delivery receipt (artifact package) — v2
**Canonical home:** Inline operator report plus manifest / Assurance Review  
**Author/ownership:** Delivery owner; A3 verifies artifacts, A4 grade reference  
**Population:** One per actual accepted or honestly incomplete submitted package revision  
**Blueprint requirements:** DES-028, DES-037, DES-038, DES-041

**Use:** Fill common envelope (or inherit explicitly from an identity-bound artifact), then copy the blank record. This is a schema view for an existing artifact, not a separate audit gate or authority. Keep all applicable baseline requirements.

## Field contract
| Field key | Type / permitted values | Required | Acceptance / semantics |
| --- | --- | --- | --- |
| package_revision_and_audit_identity | TEXT | R | Exact submitted source/content/packaging revision. |
| five_deliverables_and_manifest_refs | TEXT | R | Actual PDF, record, workbook, assurance review, evidence ZIP names/hash/receipt; required absent explicitly named. |
| inline_operator_report_ref | TEXT | R | Actual mandatory visible operator statement/record. |
| authoritative_completeness | TEXT | R | Exact current Section12 controlling verdict and source boundary. |
| independent_review_and_grade_refs | TEXT | R | Actual A2/A3/A4 reports, exact applicable grade/exception limits. |
| delivery_identity_and_access_result | TEXT | R | Actual saved versions and authorized recipient availability. |
| post_review_changes_and_revalidation | TEXT | R | Actual grade-only or content change, final independent checks. |
| remaining_gaps_and_next_authorized_action | TEXT | R | Material unresolved evidence, owner decisions, exact recovery. |
| owner_acceptance_boundary | TEXT | R | Owner acceptance as actual status, never unverified fact made true. |

## Copy-ready blank record
| Field key | Value to fill |
| --- | --- |
| package_revision_and_audit_identity | [TEXT — REQUIRED] |
| five_deliverables_and_manifest_refs | [TEXT — REQUIRED] |
| inline_operator_report_ref | [TEXT — REQUIRED] |
| authoritative_completeness | [TEXT — REQUIRED] |
| independent_review_and_grade_refs | [TEXT — REQUIRED] |
| delivery_identity_and_access_result | [TEXT — REQUIRED] |
| post_review_changes_and_revalidation | [TEXT — REQUIRED] |
| remaining_gaps_and_next_authorized_action | [TEXT — REQUIRED] |
| owner_acceptance_boundary | [TEXT — REQUIRED] |

## Completed-form illustration
> Fictional record-keeping illustration only. All DEMO references are fictional. A filled example can demonstrate an honest UNVERIFIED or NOT_PERFORMED status; it is not proof of completed work. Never copy an illustration into a live audit.
| Field key | Fictional example value |
| --- | --- |
| package_revision_and_audit_identity | DEMO-PACKAGE-R1; not actual bytes |
| five_deliverables_and_manifest_refs | No actual audit deliverables in illustration |
| inline_operator_report_ref | DEMO-OPERATOR-01; illustrative |
| authoritative_completeness | No actual verdict established |
| independent_review_and_grade_refs | UNVERIFIED; NOT_CALCULABLE |
| delivery_identity_and_access_result | NOT OBSERVED |
| post_review_changes_and_revalidation | None performed in illustration |
| remaining_gaps_and_next_authorized_action | No audit or release requested |
| owner_acceptance_boundary | NOT REQUESTED |

## Acceptance conditions
- Deliver actual verified artifacts or disclose blocked/incomplete; separate evidence outcome from delivery
- Detached final manifest and exact revisions; no false release claim

## Integrated reporting extension — detached archive release and final receipt

One current release receipt per candidate publication revision plus retained superseded records. Payload commit precedes final PDF; detached final index references PDF and earlier payload without circular hash or future URL. Actual publication outcome remains separate from source-scope completion and exact examination grade. No script execution, workflow, contract interaction or new approval mechanism implied.

| Field | Type / required semantics |
|---|---|
| engagement_id / scope_revision | Current approved identity |
| archive_repository | CurveYield-Security/Audits, actual visibility and authorized use checked |
| unique_audit_folder | Actual new package/revision-specific directory, no collision |
| payload_commit / payload_index_ref / payload_manifest_ref | Verified immutable prior payload identity and digest references |
| publication_form_register_ref | Actual CYT-036 rows and approved safe release scope |
| final_pdf_revision / final_pdf_sha256 / final_pdf_commit / final_pdf_url | Actual accepted final PDF, unchanged released bytes and immutable exact path |
| detached_index_commit / detached_index_path / detached_index_sha256 | Actual final detached archive index/receipt identity; exclude index self-hash from its own digest contents |
| primary_link_map_ref | Frozen publication field map and actual CYT-034 register identity |
| A3_final_review_ref | Separate actual final render, link/identity and artifact retrieval checks |
| A4_final_examination_ref | Actual final examination including release criteria, exact score and status or not calculable |
| methodology_scope_verdict_ref | Authoritative living record §12; not replaced by delivery outcome |
| publication_status | DELIVERED / BLOCKED / NOT_REQUIRED_FOR_THIS_STOP only according to governing actual scope |
| missing_or_limited_classes | Named evidence gap, approved restriction or temporary absence and impact |
| publication_access_verification_ref | Actual timestamp/context and checked exact file identities; disclose limitations |
| prior_release_ref / supersession_reason | Trace immutable preceding revision and precise correction where applicable |

**Acceptance:** actual payload and PDF files verify in expected repository; final index points to exact PDF and supporting payload. All actual links checked. Separate final examiner result only after applicable release checks established; owner acceptance of incomplete delivery is reported truthfully and cannot invent PASS. If any material content changes, new version and affected re-review. Never append a hash to bytes containing their own hash; detached receipt instead.

**Existing parent record aliases:** package_revision_and_audit_identity = identity/scope; five_deliverables_and_manifest_refs plus inline_operator_report_ref retain the actual mandatory inline report and durable safe operator artifact; authoritative_completeness uses methodology_scope_verdict_ref only; independent_review_and_grade_refs refer to A3/A4 and existing actual A2 record; delivery_identity_and_access_result references current receipt. Keep detached index digest in a separate later identity receipt, not in bytes containing that digest. If final grade depends on later publication, separately identify the later receipt and any actually revised workbook/report instead of changing or claiming the earlier immutable payload already contains the final grade. An honest named missing required class is a delivery gap, not a completed release.

**Copy-ready subview:** `reporting_extensions/CYT-045_Detached_Release_Receipt_v1.csv` in consolidated Template Forms v2. All actual-answer fields are blank. The subview supplements the existing parent record, not a separate form ID or gate.

---

# CYT-046 — Coverage denominator correction and omission reconciliation — v1
**Canonical home:** Living record §12 / Coverage independent reconciliation  
**Author/ownership:** A1 and A2 actual review records  
**Population:** One per independent reconciliation of admitted ABI/source, material properties and omissions or changed coverage denominator  
**Blueprint requirements:** DES-005, DES-006, DES-010, DES-014

**Use:** Fill common envelope (or inherit explicitly from an identity-bound artifact), then copy the blank record. This is a schema view for an existing artifact, not a separate audit gate or authority. Keep all applicable baseline requirements.

## Field contract
| Field key | Type / permitted values | Required | Acceptance / semantics |
| --- | --- | --- | --- |
| reconciliation_id | ID | R | Stable inventory correction/omission challenge ID. |
| original_inventory_and_count | TEXT | R | Exact original Phase 0 ABI/source/property evidence and count, or unavailable. |
| current_independently_examined_inventory | TEXT | R | Exact reopened actual declarations/inventory and origin/alternative categories. |
| added_removed_duplicate_and_unknown_ids | TEXT | R | Exact names/IDs and source-grounded reasons; never silently shrink scope. |
| trace_class_and_property_population_result | TEXT | R | Reconcile four source trace classes and linked property/condition/evidence populations; state discrepancies. |
| independent_omission_evidence_and_limits | TEXT | R | Actual observed omission/negative conclusion backed by original definitions and source. |
| changed_downstream_claims_and_gate_refs | TEXT | R | Exact affected model/coverage decisions and correction receipts. |
| final_coverage_verdict_ref | TEXT | R | Current controlling Section 12 verdict and reason; no competing standalone verdict. |

## Copy-ready blank record
| Field key | Value to fill |
| --- | --- |
| reconciliation_id | [ID — REQUIRED] |
| original_inventory_and_count | [TEXT — REQUIRED] |
| current_independently_examined_inventory | [TEXT — REQUIRED] |
| added_removed_duplicate_and_unknown_ids | [TEXT — REQUIRED] |
| trace_class_and_property_population_result | [TEXT — REQUIRED] |
| independent_omission_evidence_and_limits | [TEXT — REQUIRED] |
| changed_downstream_claims_and_gate_refs | [TEXT — REQUIRED] |
| final_coverage_verdict_ref | [TEXT — REQUIRED] |

## Completed-form illustration
> Fictional record-keeping illustration only. All DEMO references are fictional. A filled example can demonstrate an honest UNVERIFIED or NOT_PERFORMED status; it is not proof of completed work. Never copy an illustration into a live audit.
| Field key | Fictional example value |
| --- | --- |
| reconciliation_id | DEMO-OMISSION-01 |
| original_inventory_and_count | UNVERIFIED |
| current_independently_examined_inventory | No actual source reopened in sample |
| added_removed_duplicate_and_unknown_ids | UNVERIFIED |
| trace_class_and_property_population_result | NOT OBSERVED |
| independent_omission_evidence_and_limits | UNVERIFIED |
| changed_downstream_claims_and_gate_refs | Pending — no source review |
| final_coverage_verdict_ref | No actual verdict; example only |

## Acceptance conditions
- Independent original inventory review, not reuse of primary list alone; actual discrepancies reconciled
- Any unresolved material unknown propagated rather than marked complete

---

# CYT-047 — Condition-class applicability and property reconciliation — v1
**Canonical home:** Living record §§7–9 / Coverage condition view  
**Author/ownership:** A1; A2 reviews substantive applicability  
**Population:** One per material applicable property × distinct relevant documented condition class  
**Blueprint requirements:** DES-005, DES-007, DES-009, DES-010

**Use:** Fill common envelope (or inherit explicitly from an identity-bound artifact), then copy the blank record. This is a schema view for an existing artifact, not a separate audit gate or authority. Keep all applicable baseline requirements.

## Field contract
| Field key | Type / permitted values | Required | Acceptance / semantics |
| --- | --- | --- | --- |
| condition_id | ID | R | Stable record for a property-condition pair. |
| REQ_H_W_E_and_flow_refs | REF_LIST | R | Actual applicable property, control/impact model links. |
| condition_class | ENUM: NORMAL \| BOUNDARY_REJECTED \| EXCEPTIONAL \| INTERRUPTION_ROLLBACK \| TERMINAL_RECOVERY \| CONFIGURATION \| DEPENDENCY_LIMIT \| OTHER_DOCUMENTED | R | Record actual condition in declared scope; not generic attack catalog. |
| documented_condition_and_evidence | TEXT | R | Specific relevant lifecycle/requirement domain and observed source anchor. |
| applicability | ENUM: APPLICABLE \| NOT_APPLICABLE_PROVEN \| UNVERIFIED | R | Positive justification where excluded. |
| expected_defensive_obligation | TEXT | R | Documented protective behavior for that condition. |
| actual_assessment_and_evidence_refs | REF_LIST | R | Actual W/E evidence and decisive proof boundary. |
| equivalence_proof_if_reused | TEXT | R | Exact reason common evidence applies for this condition, or separate review. |
| judgment_unknown_and_review_ref | TEXT | R | Actual conditional/established/unresolved outcome with A2 review. |

## Copy-ready blank record
| Field key | Value to fill |
| --- | --- |
| condition_id | [ID — REQUIRED] |
| REQ_H_W_E_and_flow_refs | [REF_LIST — REQUIRED] |
| condition_class | [ENUM: NORMAL \| BOUNDARY_REJECTED \| EXCEPTIONAL \| INTERRUPTION_ROLLBACK \| TERMINAL_RECOVERY \| CONFIGURATION \| DEPENDENCY_LIMIT \| OTHER_DOCUMENTED — REQUIRED] |
| documented_condition_and_evidence | [TEXT — REQUIRED] |
| applicability | [ENUM: APPLICABLE \| NOT_APPLICABLE_PROVEN \| UNVERIFIED — REQUIRED] |
| expected_defensive_obligation | [TEXT — REQUIRED] |
| actual_assessment_and_evidence_refs | [REF_LIST — REQUIRED] |
| equivalence_proof_if_reused | [TEXT — REQUIRED] |
| judgment_unknown_and_review_ref | [TEXT — REQUIRED] |

## Completed-form illustration
> Fictional record-keeping illustration only. All DEMO references are fictional. A filled example can demonstrate an honest UNVERIFIED or NOT_PERFORMED status; it is not proof of completed work. Never copy an illustration into a live audit.
| Field key | Fictional example value |
| --- | --- |
| condition_id | DEMO-COND-01 |
| REQ_H_W_E_and_flow_refs | DEMO-REQ-01; DEMO-H-1; DEMO-W-1; DEMO-E-1 |
| condition_class | NORMAL |
| documented_condition_and_evidence | No actual condition established in illustration |
| applicability | UNVERIFIED |
| expected_defensive_obligation | No actual obligation established |
| actual_assessment_and_evidence_refs | DEMO-EV-01; UNVERIFIED |
| equivalence_proof_if_reused | NONE — no common proof claimed |
| judgment_unknown_and_review_ref | UNRESOLVED; no independent review |

## Acceptance conditions
- Condition applicability per property, not bare list of classes; same evidence reusable only when supported
- Propagate each applicable unresolved condition into relevant coverage and conclusions

---

# CYT-048 — PDF diagram relationship evidence map — v1
**Canonical home:** PDF diagram working field crosswalk / A3 reporting review  
**Author/ownership:** Report author; A3 checks evidence  
**Population:** One per material diagram relationship/label in an applicable actual view  
**Blueprint requirements:** DES-031, DES-033, DES-038

**Use:** Fill common envelope (or inherit explicitly from an identity-bound artifact), then copy the blank record. This is a schema view for an existing artifact, not a separate audit gate or authority. Keep all applicable baseline requirements.

## Field contract
| Field key | Type / permitted values | Required | Acceptance / semantics |
| --- | --- | --- | --- |
| diagram_relationship_id | ID | R | Stable diagram/page instance node/edge ID. |
| view_kind | ENUM: ARCHITECTURE \| ASSET_ENTITLEMENT \| AUTHORITY_TRUST \| LIFECYCLE_RECOVERY \| ACCOUNTING | R | Defensive explanatory view type. |
| from_to_elements_and_label | TEXT | R | Actual entities/relationship label depicted; neutral descriptive content. |
| accepted_model_and_evidence_refs | REF_LIST | R | Source and applicable model/requirement IDs for relationship. |
| proof_domain_and_unknown_visual_qualification | TEXT | R | Actual scope limitation or explicitly qualified unknown. |
| caption_and_render_location | TEXT | R | Actual caption/page and region; no invented page proof. |
| review_result_and_correction | TEXT | R | A3 actual visual/semantic consistency and any required fix. |

## Copy-ready blank record
| Field key | Value to fill |
| --- | --- |
| diagram_relationship_id | [ID — REQUIRED] |
| view_kind | [ENUM: ARCHITECTURE \| ASSET_ENTITLEMENT \| AUTHORITY_TRUST \| LIFECYCLE_RECOVERY \| ACCOUNTING — REQUIRED] |
| from_to_elements_and_label | [TEXT — REQUIRED] |
| accepted_model_and_evidence_refs | [REF_LIST — REQUIRED] |
| proof_domain_and_unknown_visual_qualification | [TEXT — REQUIRED] |
| caption_and_render_location | [TEXT — REQUIRED] |
| review_result_and_correction | [TEXT — REQUIRED] |

## Completed-form illustration
> Fictional record-keeping illustration only. All DEMO references are fictional. A filled example can demonstrate an honest UNVERIFIED or NOT_PERFORMED status; it is not proof of completed work. Never copy an illustration into a live audit.
| Field key | Fictional example value |
| --- | --- |
| diagram_relationship_id | DEMO-DIAG-01 |
| view_kind | ARCHITECTURE |
| from_to_elements_and_label | DEMO record → DEMO evidence; symbolic documentation relationship |
| accepted_model_and_evidence_refs | DEMO-EV-01; no actual accepted relationship |
| proof_domain_and_unknown_visual_qualification | Illustration only; not actual protocol architecture |
| caption_and_render_location | NOT_OBSERVED |
| review_result_and_correction | UNVERIFIED |

## Acceptance conditions
- Every actual meaningful relationship supported by accepted evidence; actual visual label and caption checked
- No depiction of unsupported dependency behavior or generic decorative relationship

---

# CYT-049 — Authoritative source-scope completeness verdict — v1
**Canonical home:** Living record §12 sole controlling completeness field; operator references it  
**Author/ownership:** A1; A2/A4 scrutinize actual evidence  
**Population:** One current decision per reviewed source-scope revision; preserve superseded verdicts  
**Blueprint requirements:** DES-001, DES-006, DES-028

**Use:** Fill common envelope (or inherit explicitly from an identity-bound artifact), then copy the blank record. This is a schema view for an existing artifact, not a separate audit gate or authority. Keep all applicable baseline requirements.

## Field contract
| Field key | Type / permitted values | Required | Acceptance / semantics |
| --- | --- | --- | --- |
| declared_source_scope_identity | TEXT | R | Exact admitted scope and whether reduced scope predeclared; verified source identity. |
| Phase0_Phase0R_and_round_gate_refs | REF_LIST | R | Exact thirteen current gate decisions / Section 13 evidence. |
| source_trace_counts_and_unresolved_material_ids | TEXT | R | Original independent inventory reconciliation, trace classes and material untraced entries. |
| raw_and_canonical_dispositions_reconciliation | TEXT | R | Actual native/DET coverage and unresolved in-scope evidence. |
| property_condition_and_evidence_coverage_refs | REF_LIST | R | Separate five-dimensional coverage and actual independent challenge. |
| external_boundaries_and_applicable_exceptions | TEXT | R | Named external proof limits; scoped owner approval separate from original applicability. |
| review_completeness | ENUM: COMPLETE_FOR_DECLARED_SOURCE_SCOPE \| PARTIAL_WITH_NAMED_GAPS \| INCOMPLETE | R | Only use exact governing definition; partial only predeclared reduced scope with its required gates. |
| decisive_reason_for_verdict | TEXT | R | Exact required evidence/gates and any named unmet item. |
| original_vs_authorized_scope_note | TEXT | R | Where exception changes grading position, retain original verdict semantics. |
| separate_examination_grade_and_delivery | TEXT | R | Actual grade and delivery references; never alter scope verdict based solely on grade/PDF. |
| review_revision_and_supersession | TEXT | R | Actual controlling decision revision with correction/evidence trail. |

## Copy-ready blank record
| Field key | Value to fill |
| --- | --- |
| declared_source_scope_identity | [TEXT — REQUIRED] |
| Phase0_Phase0R_and_round_gate_refs | [REF_LIST — REQUIRED] |
| source_trace_counts_and_unresolved_material_ids | [TEXT — REQUIRED] |
| raw_and_canonical_dispositions_reconciliation | [TEXT — REQUIRED] |
| property_condition_and_evidence_coverage_refs | [REF_LIST — REQUIRED] |
| external_boundaries_and_applicable_exceptions | [TEXT — REQUIRED] |
| review_completeness | [ENUM: COMPLETE_FOR_DECLARED_SOURCE_SCOPE \| PARTIAL_WITH_NAMED_GAPS \| INCOMPLETE — REQUIRED] |
| decisive_reason_for_verdict | [TEXT — REQUIRED] |
| original_vs_authorized_scope_note | [TEXT — REQUIRED] |
| separate_examination_grade_and_delivery | [TEXT — REQUIRED] |
| review_revision_and_supersession | [TEXT — REQUIRED] |

## Completed-form illustration
> Fictional record-keeping illustration only. All DEMO references are fictional. A filled example can demonstrate an honest UNVERIFIED or NOT_PERFORMED status; it is not proof of completed work. Never copy an illustration into a live audit.
| Field key | Fictional example value |
| --- | --- |
| declared_source_scope_identity | DEMO-SCOPE-01; no actual source |
| Phase0_Phase0R_and_round_gate_refs | All NOT_REACHED in fictional illustration |
| source_trace_counts_and_unresolved_material_ids | NOT OBSERVED — no source |
| raw_and_canonical_dispositions_reconciliation | NOT OBSERVED |
| property_condition_and_evidence_coverage_refs | DEMO-COV-01; UNVERIFIED |
| external_boundaries_and_applicable_exceptions | No approved exception in sample |
| review_completeness | INCOMPLETE |
| decisive_reason_for_verdict | Illustrative missing source and analysis; not a real audit |
| original_vs_authorized_scope_note | No owner exception |
| separate_examination_grade_and_delivery | NOT_CALCULABLE; no delivery |
| review_revision_and_supersession | DEMO-EVIDENCE-R1; illustrative |

## Acceptance conditions
- Exact baseline Section 12 completeness definitions, current gate truth and independent resolution
- Grade and PDF delivery never substitute for source-review verdict; no contradictory status

---

# CYT-050 — Independent Assurance Review consolidated document — v1
**Canonical home:** Assurance Review.md — A2 technical section, A3 reporting section, A4 reference  
**Author/ownership:** A2 and A3 own respective sections; A4 writes grade elsewhere  
**Population:** One per final candidate review document revision  
**Blueprint requirements:** DES-012, DES-014, DES-015, DES-016, DES-017, DES-037

**Use:** Fill common envelope (or inherit explicitly from an identity-bound artifact), then copy the blank record. This is a schema view for an existing artifact, not a separate audit gate or authority. Keep all applicable baseline requirements.

## Field contract
| Field key | Type / permitted values | Required | Acceptance / semantics |
| --- | --- | --- | --- |
| review_document_identity | TEXT | R | Exact version and evaluated source/evidence revision. |
| A2_actual_role_and_technical_population | TEXT | R | Actual reviewer context, material conclusion/property population, reviewed and missing units. |
| A2_item_refs_and_aggregate_scope | TEXT | R | Exact CYT-030 decisions and unresolved disagreements; no unsupported blanket acceptance. |
| A2_technical_acceptance_and_limits | TEXT | R | Actual reasoned technical disposition and evidence boundary. |
| A3_actual_role_and_artifact_population | TEXT | R | Actual reviewer context and current PDF/workbook/record/evidence versions. |
| A3_field_page_workbook_artifact_refs | TEXT | R | Actual CYT-034/035/036/042 receipts and gaps. |
| A3_reporting_acceptance_and_limits | TEXT | R | Actual reviewed artifact status and unresolved items. |
| A4_exam_reference_and_separate_grade | TEXT | R | Exact final examination register/grade reference; A4 owns grade, no duplicate competing pass. |
| history_corrections_and_remaining_disagreements | TEXT | R | Actual unresolved/revised judgments, owner and affected claims. |
| scope_independence_limit_and_owner_decision | TEXT | R | Explicit review-context limitations and any actual owner acceptance (not proof). |

## Copy-ready blank record
| Field key | Value to fill |
| --- | --- |
| review_document_identity | [TEXT — REQUIRED] |
| A2_actual_role_and_technical_population | [TEXT — REQUIRED] |
| A2_item_refs_and_aggregate_scope | [TEXT — REQUIRED] |
| A2_technical_acceptance_and_limits | [TEXT — REQUIRED] |
| A3_actual_role_and_artifact_population | [TEXT — REQUIRED] |
| A3_field_page_workbook_artifact_refs | [TEXT — REQUIRED] |
| A3_reporting_acceptance_and_limits | [TEXT — REQUIRED] |
| A4_exam_reference_and_separate_grade | [TEXT — REQUIRED] |
| history_corrections_and_remaining_disagreements | [TEXT — REQUIRED] |
| scope_independence_limit_and_owner_decision | [TEXT — REQUIRED] |

## Completed-form illustration
> Fictional record-keeping illustration only. All DEMO references are fictional. A filled example can demonstrate an honest UNVERIFIED or NOT_PERFORMED status; it is not proof of completed work. Never copy an illustration into a live audit.
| Field key | Fictional example value |
| --- | --- |
| review_document_identity | DEMO-ASSURANCE-R1; fictional |
| A2_actual_role_and_technical_population | NOT_PERFORMED — no A2 context |
| A2_item_refs_and_aggregate_scope | DEMO-A2-01; NOT_PERFORMED |
| A2_technical_acceptance_and_limits | UNVERIFIED — no technical review |
| A3_actual_role_and_artifact_population | NOT_PERFORMED — no A3 context |
| A3_field_page_workbook_artifact_refs | UNVERIFIED |
| A3_reporting_acceptance_and_limits | NOT_PERFORMED |
| A4_exam_reference_and_separate_grade | DEMO-EXAM-R1; NOT_CALCULABLE |
| history_corrections_and_remaining_disagreements | No actual review history in illustration |
| scope_independence_limit_and_owner_decision | No separate reviewers or owner acceptance established |

## Acceptance conditions
- One assurance review with separately owned A2/A3 sections; A4 grade remains authoritative in Examination
- Cannot claim independence from a single author signing multiple role names
- Unresolved material differences remain visible

---

# CYT-051 — Client-facing metric and claim reconciliation — v2
**Canonical home:** PDF field crosswalk / coverage evidence / A3 QA  
**Author/ownership:** Report author; A3 verifies; A4 examines  
**Population:** One per reported numeric metric, material assurance statement or supported count  
**Blueprint requirements:** DES-030, DES-031, DES-032, DES-034, DES-038

**Use:** Fill common envelope (or inherit explicitly from an identity-bound artifact), then copy the blank record. This is a schema view for an existing artifact, not a separate audit gate or authority. Keep all applicable baseline requirements.

## Field contract
| Field key | Type / permitted values | Required | Acceptance / semantics |
| --- | --- | --- | --- |
| metric_or_claim_id | ID | R | Stable link to actual report field/page. |
| exact_client_label_or_claim | TEXT | R | Current report wording, retain required baseline label. |
| actual_source_or_finding_population | TEXT | R | Underlying actual reviewed IDs or accepted register population. |
| value_and_units_or_limit | TEXT | R | Verified number/unit, symbolic relation or truthful unavailable wording. |
| numerator_denominator_and_classification | TEXT | R | Actual count basis, proof/status scope; verified zero vs missing distinguish. |
| accepted_record_evidence_and_revision | REF_LIST | R | Exact accepted evidence identity and scope. |
| scope_assumptions_and_required_qualification | TEXT | R | Necessary qualifications visible alongside relevant claim. |
| reconciliation_status | ENUM: VERIFIED \| DISCREPANCY \| UNVERIFIED | R | Actual field correspondence to accepted evidence. |
| A3_receipt_and_report_field_ref | REF_LIST | R | Current field/page/crosswalk and review receipt. |

## Copy-ready blank record
| Field key | Value to fill |
| --- | --- |
| metric_or_claim_id | [ID — REQUIRED] |
| exact_client_label_or_claim | [TEXT — REQUIRED] |
| actual_source_or_finding_population | [TEXT — REQUIRED] |
| value_and_units_or_limit | [TEXT — REQUIRED] |
| numerator_denominator_and_classification | [TEXT — REQUIRED] |
| accepted_record_evidence_and_revision | [REF_LIST — REQUIRED] |
| scope_assumptions_and_required_qualification | [TEXT — REQUIRED] |
| reconciliation_status | [ENUM: VERIFIED \| DISCREPANCY \| UNVERIFIED — REQUIRED] |
| A3_receipt_and_report_field_ref | [REF_LIST — REQUIRED] |

## Completed-form illustration
> Fictional record-keeping illustration only. All DEMO references are fictional. A filled example can demonstrate an honest UNVERIFIED or NOT_PERFORMED status; it is not proof of completed work. Never copy an illustration into a live audit.
| Field key | Fictional example value |
| --- | --- |
| metric_or_claim_id | DEMO-METRIC-01 |
| exact_client_label_or_claim | Solidity source files reviewed |
| actual_source_or_finding_population | UNVERIFIED — no actual reviewed files |
| value_and_units_or_limit | Unavailable — illustrative |
| numerator_denominator_and_classification | DENOMINATOR_UNVERIFIED |
| accepted_record_evidence_and_revision | DEMO-EV-01; UNVERIFIED |
| scope_assumptions_and_required_qualification | No reviewed/admitted metric established |
| reconciliation_status | UNVERIFIED |
| A3_receipt_and_report_field_ref | DEMO-P1-F01; NOT_PERFORMED |

## Acceptance conditions
- No metric based on count alone or example data; scope and actual numerator/denominator basis verified
- Severity totals count supported findings only; retain required fully-investigated and source-file labels

## Integrated reporting extension — measured report data and claim lineage

Existing CYT-051 semantic field reconciliation is extended with fixed MET-01–MET-18 reporting categories specified in PDF Template Design v3 §4. These are presentation/lineage fields, not a new gate or an instruction to perform additional security operations. Repeat an ID for a distinct actual material claim or scoped metric only with its own unique row ID. All actual-data columns are blank in the CSV. All live values and dispositions must derive from the accepted current source records.

| Field | Meaning |
|---|---|
| metric_field_id / label / source_form_contract | Stable design category and source lineage authority, prefilled |
| row_id / scope_revision / actual_unit | Unique actual measurement or claim, evidence revision and named unit |
| actual_value / numerator / denominator / disposition_class_counts | Actual literal fact or reconciled exact numbers, where applicable; not inferred from sample |
| actual_source_refs / qualifier_or_unknown_reason | Resolvable accepted references and explicit material limits, justified exclusions and unknowns |
| actual_output_page / actual_output_field | Measured final report location |
| reconciliation_status / a3_review_ref | Actual reviewed metric consistency and separate A3 disposition |

Scope, raw detections, canonical groups, severity counts, coverage, independent review, grade and delivery remain separate units and statuses. No percentages on unknown/zero denominators, no unsupported score or grade, no manufactured evidence. All repeated displayed values match the same reconciled source revision. The v2 specimen contains fictional values; none may migrate into a live form. The 18 fixed reporting categories remain the same; the copy-ready CSV contains only design fields.

**Existing parent record aliases:** reuse the parent numeric metric/claim identity, actual source references, actual reconciliation and A3 review fields; numerator, denominator, unit, disposition counts and qualifiers are the detail of the same fact. Do not duplicate a metric as a second competing count.

### Fixed metric field categories

| Field ID | Visible datum | Evidence ownership / definition |
|---|---|---|
| MET-01 | Package/source and report version identity | CYT-001/002/007 + identity manifest: actual checked revision, content identity, dates and source scope; no generated placeholder |
| MET-02 | Admitted, substantively reviewed and unreviewed files | CYT-002/027/046: unique eligible admitted file IDs; reviewed only with actual disposition under governing method; disclose exclusions separately |
| MET-03 | Source coverage | CYT-027/028/029/046: distinct applicable source units; explicitly break out locally established trace, external-boundary trace and untraced; denominator and excluded items reconcile |
| MET-04 | Distinct branch coverage | CYT-027/028/029/046: separate applicable branch unit inventory and class counts; never additive with source members; external boundary not local proof |
| MET-05 | Functional coverage | CYT-014/028/029: unique applicable material operations, supported and not-supported classifications; inventory, numerator and denominator required |
| MET-06 | Property coverage | CYT-013/019/020/028/029: unique applicable protected requirements and actual established / conditional / deficient / unresolved classes as applicable |
| MET-07 | Condition coverage | CYT-016/028/029/047: applicable condition obligation units and real established / partial / unreviewed / other disposition counts |
| MET-08 | Evidence coverage | CYT-028/029/030/050: distinct material conclusion/evidence units, accepted support and remaining classifications, not duplicated evidence citations |
| MET-09 | Raw source detections and Fully Investigated Source Detections | CYT-008/009/010/011: unique admitted native source detection IDs; investigated only when actual required substantive individual disposition is complete; open remainder separately. No conflation with group count or security finding count. |
| MET-10 | Canonical group reconciliation | CYT-010/011: unique actual canonical IDs, adjudicated and pending; reconcile links against the raw universe, group totals and outcome distribution without assuming a one-to-one count |
| MET-11 | Severity totals / separate Minor and Gas | CYT-023/024/025: count unique supported accepted issue IDs per actual final classification; track other outcomes separately. No pending candidates, duplicates or optimization items in security totals. |
| MET-12 | Stage outcome summary | CYT-005 with actual living record: one row for each existing ordered stage, current verified state and material result or limit |
| MET-13 | Relationship / protected rights / authority register | CYT-012/013/017/018/048: real component/requirement and evidence identities; show boundary and supported classification; no invented relationship or authority |
| MET-14 | Economic claims, units, measured vs unmeasured | CYT-015/021: actual accepted accounting relationships, unit, assumption, relevant evidence and measurement state. No assumed quantitative benefit or loss. |
| MET-15 | Material gaps and source completion | CYT-026/029/046/049: actual gap IDs and affected scope, sole source-scope verdict from living record §12; presentation cannot alter verdict |
| MET-16 | Independent technical assurance | CYT-030/050: distinct reviewed and supported/disputed/pending material conclusions, actual role and revision, limits. Avoid presenting author's review as independent. |
| MET-17 | Exact quality examination | CYT-032/033: actual P/F/U/N/A/authorized exception disposition and applicable denominator under previously authorized A4 rule. Show actual unrounded underlying counts, no grade if non-calculable, no passing result except exact 100/100 and all applicable governing disqualification checks satisfied; final release result external until confirmed. |
| MET-18 | Reportable evidence / publication status | CYT-034/035/036/039/045/051: actual safe artifact record, verified revision/location/identity, known missing classes, actual detached receipt. No fabricated accessible target. |

**Copy-ready subview:** `reporting_extensions/CYT-051_Client_Report_Metric_Field_Register_v1.csv` in consolidated Template Forms v2. All actual-answer fields are blank. The subview supplements the existing parent record, not a separate form ID or gate.
