# REPORT-3 - Dynamic findings pagination, design addendum v1

**Owner direction:** five or more findings activate the dynamic presentation. Four findings per page are permitted **only if all four fit correctly in the approved layout**. Do not force four onto every page. The prior proposed limit of three is superseded. This addendum concerns presentation of already prepared report entries only; it does not change how entries are produced, classified, investigated, or verified.

## Binding layout rules

1. Preserve the existing findings register, individual finding detail treatment, remediation and verification presentation, theme, and all other report sections.
2. For zero through four findings, preserve the existing short-report layout: a register for the supplied entries and dedicated individual detail presentation. A long entry can still occupy additional pages.
3. For five or more findings, both the register and individual finding pages are grouped by the severity already recorded in the report. The order is Critical, High, Medium, Low. Preserve the established distinction between findings and separate categories of observations or recommendations.
4. **At most four distinct finding IDs on any dynamic findings page. Exactly one severity group on each such page.** Start a new page for a different severity even if the previous page has unused space. Do not create empty severity pages.
5. Determine capacity from the measured rendered content, not a fixed row count or text-length estimate. A page may contain one, two, three, or four entries. Keep the approved standard font size, line spacing, margins, card padding, and inter-card spacing. If the next complete entry does not fit, move it to another page.
6. Never truncate, omit, summarize away, or shrink a finding to make it fit. When one entry is longer than the available height of a full page, give it dedicated continuation pages with the same ID, severity, and a visible part indicator. A continuation does not become an additional finding in summary totals. Metadata must wrap or continue without truncation.
7. No upper limit on the number of pages in the findings register, details, or continuation sequence. Retain every supplied finding once in the register and its complete detail in the detail section. Preserve the associated remediation/verification presentation and existing references; no change to the underlying content.
8. The document contents, register-to-detail links, existing contextual links and page labels must be generated or updated after final pagination. Links must target the correct actual rendered pages. Visible link text remains integrated into the presentation.

## Exact presentation acceptance criteria

All of the following must be true for an accepted rendering:

| ID | Criterion |
|---|---|
| PAG-01 | Dynamic mode is used if and only if the supplied finding count is at least five. The short-report treatment is retained at zero through four. |
| PAG-02 | For every dynamic register or detail page, the distinct finding-ID count is between one and four and the distinct severity count is exactly one. |
| PAG-03 | No finding ID is absent from the register or appears more than once in the register. Every supplied detail is represented in the corresponding complete detail page(s). |
| PAG-04 | Each page contains complete entries that fit at the normal approved typography, fixed spacing and page margins. All bounding boxes remain inside their permitted regions. |
| PAG-05 | A finding exceeding a full page is presented in consecutive identified continuation pages, with no detail text lost or resized to force a fit. |
| PAG-06 | No fixed upper limit on page count or number of entries exists in the presentation rules. The severity order and entry ordering remain deterministic. |
| PAG-07 | Register totals, severity totals and unique detail IDs reconcile, without counting continuation fragments as additional findings. |
| PAG-08 | Every existing and added internal navigational link targets the correct rendered page after pagination; page labels, contents and references are consistent. |
| PAG-09 | Existing non-findings sections and the approved visual theme are preserved; there is no change to audit content or underlying procedures. |

## Private layout demonstration

A separate fictional PDF illustrates ten neutral display records: four High, five Medium and one Low. The High detail entries occupy pages in a 3+1 distribution because the fourth is longer. The Medium detail entries fit in a 4+1 distribution. The Low entry receives its own page. The example shows the layout decision only; it does not supply or assert actual audit findings.

The specimen-only reference renderer is not a production integration. Its compact display metadata limits must be replaced by measured wrapping/continuation in a production rendering integration. The approved one-finding specimen v4 is retained unchanged.
