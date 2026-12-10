# Feature Specification: Code-compliant model in one click, and the room the code leaves you

**Feature Branch**: `017-nycecc-compliance-envelope`

**Created**: 2026-12-10

**Status**: Draft

**Input**: User description: "quickly create a code compliant model, starting with New York City Energy Conservation Code in one click and also see, as a designer, what is your design envelop to stay inside compliance."

## Overview

The register already lets a reader lay a published standard over the desk in one press — Passivhaus, EnerPHit, LETI, CIBSE TM59 — and the survey already draws a standard's published limit across the ground it cuts. None of those is an energy *code*: the document a building in a given jurisdiction is legally checked against. A designer working in New York City starts every project from the New York City Energy Conservation Code (NYCECC), and today the sheet has no way to say "start me from what the code requires here".

This feature does two things.

1. **One press, a code-minimum building.** A new entry in the register, the NYCECC, puts the desk into a building that meets the code's prescriptive requirements for New York City's climate zone: the opaque envelope, the fenestration, the window-to-wall and skylight-to-roof limits, the air leakage and the other provisions the desk has a control for. Every figure is cited to its section and table, with the conversion from the code's own units to the control's printed beside it, exactly as the existing standards do.

2. **The room the code leaves you.** A code is not a point, it is a region. A prescriptive table does not say "the wall is R-13 + R-7.5 c.i."; it says "the wall is *at least* that". The existing standards are judged by equality — move a slider and the clause is "adrift" — which is right for a published specification and wrong for a code. Under this feature, each control the code governs shows, on its own face, the band of positions that remains compliant, and the register says which clause each position satisfies or breaks and by how much. The designer sees, before moving anything, how far the glazing can grow, how far the wall can thin, and what the binding clause is when they hit the edge.

The governing rule of the sheet holds throughout: the compliant band on each face is the code's published figure converted through the control's own units, and whether the desk is inside it is read off the desk on every change, never remembered from the press.

## Clarifications

_None yet. Two scope questions are open as markers in the requirements below (FR-010 and FR-015)._

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Start from a code-minimum building in one press (Priority: P1)

A designer opening the sheet for a New York City project wants a starting model that already meets the energy code, rather than setting twenty controls by hand from the code's tables. They open the register, choose the NYCECC, and the desk moves to a code-minimum building: every governed control at the figure the code requires, each one cited.

**Why this priority**: It is the literal request and the minimum viable slice. On its own it saves the designer the tables and gives them a defensible baseline to argue from.

**Independent Test**: From a default desk, apply the NYCECC entry. Confirm every control the entry governs now sits at a code-compliant position, the register reports the desk as conforming, each clause letters its code section and the conversion that produced the value, and the model solves without an EnergyPlus fatal.

**Acceptance Scenarios**:

1. **Given** a desk at its defaults, **When** the reader applies the NYCECC entry, **Then** every governed control moves to the code's prescriptive figure for the jurisdiction's climate zone, controls the code says nothing about keep their values, and the register reports every clause as met.
2. **Given** the NYCECC has been applied, **When** the reader opens any clause in the register, **Then** it names the code edition, the section or table it comes from, the figure in the code's own units, and the arithmetic that turned that figure into the control's value.
3. **Given** the NYCECC has been applied, **When** the model solves, **Then** it completes without a fatal error and the sheet letters its readings as for any other desk.
4. **Given** the NYCECC has been applied, **When** the reader copies the link and opens it elsewhere, **Then** the same desk, the same conformance verdict and the same numbers come back.

---

### User Story 2 - See the compliant band on every governed control (Priority: P1)

Having started from the code minimum, the designer wants to know how much room they have. On each control the code governs — wall and roof resistance, glazing U-factor and solar heat gain, window-to-wall ratio, skylight ratio, air leakage — the face shows which stretch of its travel is inside the code and which is outside, and the register says, for the current position, which clause holds and how far from the edge it is.

**Why this priority**: This is the second half of the request and the part no existing standard on the sheet offers. Without it the reader has a compliant point but no idea how far they can move from it, which is the question a designer actually asks.

**Independent Test**: With the NYCECC applied, read the compliant band off each governed face and check each edge against the cited table; move one control inside its band and confirm the register still reports the clause as met; move it past the edge and confirm the clause is reported as broken, by how much, and with the code's figure.

**Acceptance Scenarios**:

1. **Given** the NYCECC is applied, **When** the reader looks at a governed control's face, **Then** the compliant stretch of its travel is drawn on the face, its edge sits at the code's figure converted into the control's units, and the edge is lettered with that figure and its citation.
2. **Given** a governed control inside its compliant band, **When** the reader moves it to another position still inside the band, **Then** the register continues to report that clause as met — moving to a *better*-than-minimum position is never reported as drift.
3. **Given** a governed control inside its compliant band, **When** the reader moves it past the edge, **Then** the register reports that clause as not met, names it, letters the code's figure beside the current one and the difference between them, and the overall verdict changes to "not built to the code".
4. **Given** the reader has moved several governed controls, **When** they read the register, **Then** they can see in one place which clauses currently bind (the control is at or within one step of the edge) and which have slack, without opening any fold.

---

### User Story 3 - See the compliant region across two controls at once (Priority: P2)

Some code limits only make sense together: a larger window is acceptable with a better glass, a thinner wall with a better roof. A designer wants to see, for two controls at once, the region of combinations that stays compliant. They run a design space survey across two governed controls and the ground shows the code's limit as a boundary, with the compliant region picked out.

**Why this priority**: It turns the per-control bands into the trade-off a designer actually negotiates. It depends on Story 2's notion of a compliant band and on the existing survey, so it comes after them.

**Independent Test**: With the NYCECC applied, survey window-to-wall ratio against glazing U-factor (or any two governed controls). Confirm the surveyed ground shows the compliant region bounded where the code puts its limits, and that a point chosen from inside the region, set on the desk, is reported as compliant by the register.

**Acceptance Scenarios**:

1. **Given** a survey across two controls the code governs, **When** the survey completes, **Then** the ground distinguishes the combinations that meet the code from those that do not, drawn in the same manner the survey already uses for a standard's published limit.
2. **Given** that survey, **When** the reader takes a combination from inside the compliant region and sets it on the desk, **Then** the register reports the desk as built to the code for the clauses those two controls carry.
3. **Given** a survey across two controls of which only one is governed, **When** the survey completes, **Then** the boundary is drawn only for the governed one, and the sheet says in words that the other is not limited by the code.

---

### User Story 4 - Know what the code asks that this sheet cannot judge (Priority: P2)

A designer must not read a green verdict on a shoebox as a code approval. The NYCECC entry lists, beside what it checks, every requirement it does not check and why — the provisions that need a real building, a real HVAC system or documentation rather than a simulation.

**Why this priority**: The existing standards carry exactly this list and it is what separates a design tool from a compliance claim. For a legal code the stakes are higher than for a voluntary standard.

**Independent Test**: Apply the NYCECC and read the entry's unjudged list and caveat. Confirm the mandatory provisions the desk has no control for are named with a reason, and that no part of the interface calls the result a code approval.

**Acceptance Scenarios**:

1. **Given** the NYCECC is applied, **When** the reader opens its entry, **Then** they find a list of code requirements this sheet does not judge, each with a one-line reason.
2. **Given** every governed clause is met, **When** the reader looks at the verdict, **Then** it states that the desk meets the prescriptive provisions it checks and does not state or imply that the building complies with the code.

---

### Edge Cases

- **A control's whole travel is compliant or none of it is.** If the code's figure lies outside a control's range (a resistance the slider cannot reach, a ratio the code permits up to a value above the slider's maximum), the face says so in words rather than drawing a band that is the whole face or none of it without explanation. If the minimum the code asks cannot be reached at all, applying the entry is refused, naming the control, rather than writing the nearest reachable value.
- **The code's figure falls between step positions.** The applied value is the nearest step on the compliant side of the edge, never the nearest step overall, and the conversion line says so.
- **A clause depends on another control.** Some limits change with the state of the desk — a skylight allowance that widens with daylight controls, fenestration limits that differ with the aperture arrangement, an air-leakage figure that applies only on one air model. The band drawn is the one that applies to the desk as it stands, and it moves when the controlling setting moves.
- **A governed channel is bypassed.** If the reader takes a governed channel out of the path, the clauses on that channel are reported as not judged with that reason, not as met and not as broken.
- **Imperial units.** The code publishes in imperial units. The edge of every band must read as the code's own figure when the sheet is in IP, and as the converted figure when it is in SI, with no rounding drift between the two.
- **The weather is not New York City.** The code's tables are by climate zone. If the desk is solving against a station or file outside the zone the entry is written for, the register says so beside the verdict; the prescriptive clauses are still judged, because they are properties of the building, not of the run.
- **A link from before the feature.** Links that carry no NYCECC state open exactly as before.

## Requirements *(mandatory)*

### Functional Requirements

**The entry**

- **FR-001**: The register MUST offer the New York City Energy Conservation Code as an entry that can be applied in a single action, alongside the existing standards and kept schemes.
- **FR-002**: The entry MUST be a new kind, a *code*, distinct from a published voluntary standard and from one of the sheet's own partis, and labelled as such wherever entries are listed.
- **FR-003**: The entry MUST name the edition of the NYCECC it is written against, its issuing authority, and the climate zone and building category whose provisions it carries.
- **FR-004**: Applying the entry MUST set every control the code governs to a position that satisfies the code, and MUST leave every control it does not govern at its current value (an overlay, as existing standards are).
- **FR-005**: Every value the entry sets MUST carry the code section or table it comes from, the figure in the code's own units, and the conversion to the control's units, lettered beside the value in the register.
- **FR-006**: Where the code's figure lies between step positions, the applied value MUST be the nearest step that still satisfies the code, and the conversion line MUST say the value was rounded toward compliance.
- **FR-007**: Where a code minimum cannot be reached by the control at all, applying the entry MUST be refused whole, naming the control and the figure, rather than applying the nearest reachable value.

**The compliant band**

- **FR-008**: A clause of a code MUST be expressible as a *bound* — at least, at most, or between — and not only as an exact value. A governed control satisfies its clause anywhere inside the bound.
- **FR-009**: Each control the entry governs MUST show on its own face the stretch of its travel that satisfies the code, with the edge at the code's figure converted to the control's units and lettered with that figure and its citation. This band MUST be visible whenever the entry has been applied and the desk is still governed by it, and MUST NOT require hovering to read.
- **FR-010**: The compliant band MUST be drawn [NEEDS CLARIFICATION: Should the bands be shown only after the reader applies the NYCECC (and disappear if they apply a different entry), or permanently on every governed face as a reference, whatever entry is applied?].
- **FR-011**: The register MUST judge each clause of the code against the current desk on every change, never from a remembered press, and report for each clause whether it is met, by how much the current value clears or misses the code's figure, and the code's figure.
- **FR-012**: Moving a governed control to any position inside its band MUST NOT be reported as drift; only leaving the band breaks the clause.
- **FR-013**: The register MUST distinguish binding clauses (at the edge, or within one step of it) from clauses with slack, in view, without opening a fold.
- **FR-014**: Where a clause's limit depends on another control's setting, the band drawn and the judgment made MUST follow the setting the desk currently has.
- **FR-015**: The design envelope MUST cover [NEEDS CLARIFICATION: Which compliance route defines "inside compliance" — (A) the prescriptive limits only, each control judged on its own; (B) also the code's envelope trade-off, where a worse component is allowed when the envelope as a whole still matches the prescriptive building; or (C) also the whole-building performance route, where any design passes whose simulated energy cost does not exceed a code reference building?].
- **FR-016**: When a governed channel is out of the path, its clauses MUST be reported as not judged, with that reason, and MUST NOT count toward the verdict either way.

**Across two controls**

- **FR-017**: A design space survey across governed controls MUST show the code's compliant region on the surveyed ground, using the survey's existing convention for a published limit (a distinguished boundary and the passing side picked out).
- **FR-018**: Where only one of the two surveyed controls is governed, only its boundary is drawn and the sheet states in words that the other is not limited by the code.
- **FR-019**: A combination read from inside the drawn compliant region and set on the desk MUST be reported by the register as satisfying the corresponding clauses.

**Honesty about scope**

- **FR-020**: The entry MUST list the code requirements this sheet does not judge, each with a reason, in the same manner as existing standards, including at least the mandatory provisions that need a real building, a real HVAC or lighting system, or documentation.
- **FR-021**: No verdict anywhere on the sheet may state or imply that the building complies with the NYCECC; it MUST say the desk meets the prescriptive provisions it checks.
- **FR-022**: When the desk is solving against weather outside the climate zone the entry is written for, the register MUST say so beside the verdict.

**Units, links and determinism**

- **FR-023**: Every band edge and every code figure MUST read as the code's published imperial figure in IP and as the exact converted figure in SI, with the SI sheet unchanged character for character from what it would be without the unit switch.
- **FR-024**: Applying the entry and every subsequent move MUST be carried by the link as for any other desk, and a link MUST reproduce the same desk, the same clause judgments and the same verdict.
- **FR-025**: Links made before this feature MUST open exactly as before.

### Key Entities

- **Code**: A jurisdiction's legally adopted energy code, as a register entry. Carries its edition, issuing authority, the climate zone and building category its provisions are written for, its clauses, the requirements it does not judge, and a caveat. Distinguished from a voluntary standard and from a parti.
- **Clause**: One requirement of a code that a single control answers. Carries the control it governs, the bound (at least, at most, between) in the control's units, the code's own figure and unit, the section or table it cites, the conversion arithmetic, and — where the limit depends on another setting — what it depends on.
- **Compliant band**: For one control and the current desk, the stretch of the control's travel that satisfies its clause. Derived from the clause, never stored.
- **Clause judgment**: For one clause and the current desk, whether it is met, not met or not judged; the current value, the code's figure, the margin between them, and whether the clause is binding.
- **Unjudged requirement**: A requirement of the code this sheet cannot assess, with the reason.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: From a default desk, a designer reaches a desk that meets every prescriptive provision the entry checks in one action and in under 5 seconds, compared with setting each governed control by hand from the code tables.
- **SC-002**: 100 % of the values the entry sets, and 100 % of the band edges it draws, trace to a named section or table of the cited NYCECC edition, and a reviewer checking them against the code finds no figure without a citation.
- **SC-003**: For every governed control, a designer can state the code's limit and how far the current position is from it by reading the sheet, without consulting the code, on the first attempt.
- **SC-004**: Across 20 random moves of governed controls, the register's verdict matches a by-hand check against the code tables in 20 of 20 cases, including positions exactly at a band edge.
- **SC-005**: The code-minimum desk solves without a fatal error for both a design-day run and a full-year run.
- **SC-006**: A link to a desk built from the entry and then adjusted reproduces the same clause-by-clause verdict in a second browser.
- **SC-007**: In a survey across two governed controls, every surveyed point inside the drawn compliant region is reported compliant when set on the desk, and every point outside it is not.

## Assumptions

- **Jurisdiction and climate zone.** The entry is written for New York City, which the code places in a single climate zone (4A); one set of prescriptive figures applies across the five boroughs.
- **Edition.** The entry is written against the NYCECC edition in force when the feature is built, and names it. Moving to a later edition is a new entry or a revision of this one, with its own citations, not a silent change of figures.
- **Building category.** The entry carries the code's commercial provisions. The sheet's bill and rate tables are already non-residential, and a single-zone shoebox with ideal loads is closer to the commercial prescriptive path than to the residential one. A residential entry is out of scope for this feature.
- **Prescriptive figures in the code's units.** Code tables publish assembly U-factors, R-values with and without continuous insulation, fenestration U and SHGC, and ratios. Converting them to the controls' units follows the same open conversions the register already uses (for example, taking surface films off an assembly U-factor), printed beside the value.
- **Only what has a control.** Clauses are written only for provisions the desk has a control for. Everything else goes on the unjudged list rather than being approximated.
- **"Starting with" NYCECC.** The request says "starting with", so the structure (a code entry with bounded clauses and compliant bands) is expected to take other codes later. Only the NYCECC is delivered by this feature.
- **The weather is separate.** Applying the entry does not by itself change the station or weather file, consistent with every existing register entry being an overlay on controls only; FR-022 covers a desk solving elsewhere.
- **The survey and the register are reused.** The one-press application, the clause list, the unjudged list and the survey's limit drawing already exist for standards; this feature extends them to bounded clauses rather than building a parallel mechanism.
