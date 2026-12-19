# CurveYield Security Intelligence v16
## Publication, hyperlink and detached release receipt — standardized template addendum v2

**Design candidate.** Supplements the Standardized Template Catalog v1 for Blueprint v3 §9.9 and the proposed v2 client-report redesign. The original forms remain authoritative for unrelated fields and workflow. These are logical extensions to CYT-034, CYT-036, CYT-045 and CYT-051, not new review rounds, new gates, mandatory duplicated deliverables or an automated publisher. Existing fields must be reused and cross-referenced rather than duplicated. The final implementation reconciles and freezes these extensions against actual v16 forms and accepted method. Use the accompanying blank CSV extensions and fixed slot matrix; no audit has been executed.

## Common field convention

Blank means not yet populated, never completed, zero, non-applicable, or PASS. Exact version/identity requires checked actual evidence. Record immutable Git commit and exact path only after observed publication, never constructed future URL. Retain explicit evidence limits. Every field that is inapplicable must state the governing reason and actual proved scope. Do not add private material or secrets to any public record. Never represent a redacted public-safe derivative as the unrestricted original; restricted originals remain available only to authorized recipient.

All rows share the existing engagement, owner/author, revision and scope envelope (CYT-001 and CYT-006). References must resolve in the accepted candidate revision. Publication-safe artifacts are determined by actual approved disclosure and materialized files, not by the presence of a row.

## A. CYT-034 extension — primary contextual PDF field / annotation register

One row for each of PUB-01 through PUB-07, plus PUB-08 external index role (no PDF rectangle). Pre-populate only fixed design fields from the candidate matrix. No generated page number or URL is evidence until final rendered PDF/publication actually exists. Contextual references outside primary anchors continue in the existing normal CYT-034 map.

| Field | Type / required semantics |
|---|---|
| slot_id | Fixed ID PUB-01..PUB-08, unique per released output map |
| target_role | Fixed output role from frozen map |
| family | Proposed v2 semantic section (not physical output pagination); PUB-08 external index |
| design_map_revision | Candidate matrix identity; no production freeze implied |
| original_field_ids | Legacy lineage only when applicable; never assert legacy geometry is the new actual placement |
| design_field_id | Stable v2 semantic field ID, equal to designated PUB slot |
| primary_visible_label | Exact meaningful label; approved bounded substitution records safe-file nature and reason |
| reserved_rect_pt | Four top-left point coordinates from adopted map; candidate values prepopulated for design review, blank only PUB-08 |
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

**Acceptance:** Each designated primary slot occurs exactly once in the applicable section instance; actual label in measured rectangle, correct immutable accessible target file role/identity; no printed URL, no stale template link. PDF has no PUB-08 self-link; actual final external archive receipt links the later PDF. No whole-row positive assertion before actual verification.

## B. CYT-036 extension — publication-safe artifact identity and retrieval

One row per actual required public output class (the index, record, workbook, assurance review, evidence ZIP, operator report, manifest and final PDF) plus additional reportable source/evidence references as needed. Each actual file/revision has its own stable artifact ID, not a generic folder link.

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

## C. CYT-045 extension — detached archive release and final receipt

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

## D. Copy-ready blank CSV companions

- `CYT-034_Publication_Link_Register_v2.csv`: seven primary anchors plus external final-PDF role, only fixed design fields populated; all live fields blank.
- `CYT-036_Publication_Artifact_Register_v1.csv`: eight expected output role rows, all actual data blank; add distinct authorized supporting artifact rows as needed.
- `CYT-045_Detached_Release_Receipt_v1.csv`: one blank receipt, exact repository fixed by owner; rest populated only from actual evidence.
- `CYT-051_Client_Report_Metric_Field_Register_v1.csv`: 18 fixed reporting data categories; all actual values, counts, evidence and dispositions blank.

Use approved templates in existing authoritative record homes. The source specimen builder included in the bundle is a design-only demonstrator requiring the exact approved original privately available; it is not a report generator/publisher and performs no audit. The example PDF's internal GOTO annotations deliberately point to the design key rather than a fabricated evidence URL.

## E. Crosswalk / gate boundaries

DES-043–045 / DEV-063–067; QC candidate 129–137, 144–145; exact publication slot role, authorized content, immutable target and final delivery. CYT-034/036/045 supplement these preexisting records; CYT-035 final page QA, CYT-042 workbook QA, CYT-050 assurance review, CYT-032/033 quality examination and CYT-039 execution report remain as already defined. No new gate or automated security execution. Final governing methodology and forms must reconcile references and freeze independently before live use.


## F. CYT-051 extension — measured report data and claim lineage

Existing CYT-051 semantic field reconciliation is extended with fixed MET-01–MET-18 reporting categories specified in PDF Template Design v2 §4. These are presentation/lineage fields, not a new gate or an instruction to perform additional security operations. Repeat an ID for a distinct actual material claim or scoped metric only with its own unique row ID. All actual-data columns are blank in the CSV. All live values and dispositions must derive from the accepted current source records.

| Field | Meaning |
|---|---|
| metric_field_id / label / source_form_contract | Stable design category and source lineage authority, prefilled |
| row_id / scope_revision / actual_unit | Unique actual measurement or claim, evidence revision and named unit |
| actual_value / numerator / denominator / disposition_class_counts | Actual literal fact or reconciled exact numbers, where applicable; not inferred from sample |
| actual_source_refs / qualifier_or_unknown_reason | Resolvable accepted references and explicit material limits, justified exclusions and unknowns |
| actual_output_page / actual_output_field | Measured final report location |
| reconciliation_status / a3_review_ref | Actual reviewed metric consistency and separate A3 disposition |

Scope, raw detections, canonical groups, severity counts, coverage, independent review, grade and delivery remain separate units and statuses. No percentages on unknown/zero denominators, no unsupported score or grade, no manufactured evidence. All repeated displayed values match the same reconciled source revision. The v2 specimen contains fictional values; none may migrate into a live form. Retain CYT-036 and CYT-045 v1 CSVs byte-for-byte because the payload roles and release relationships did not change.
