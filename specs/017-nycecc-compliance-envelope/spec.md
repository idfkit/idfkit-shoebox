# Feature Specification: Code-compliant model in one click, and the room the code leaves you

**Feature Branch**: `017-nycecc-compliance-envelope`

**Created**: 2026-12-10

**Status**: Draft

**Input**: User description: "quickly create a code compliant model, starting with New York City Energy Conservation Code in one click and also see, as a designer, what is your design envelop to stay inside compliance."

## Overview

The register already lets a reader apply a published standard to the desk in one press: Passivhaus, EnerPHit, LETI, CIBSE TM59. The survey already draws a standard's published limit across the ground it cuts. None of those is an energy *code*, the document a building in a given jurisdiction is legally checked against. A designer working in New York City starts every project from the New York City Energy Conservation Code (NYCECC), and today the sheet has no way to say "start me from what the code requires here".

This feature does two things.

1. **One press, a code-minimum building.** A new entry in the register, the NYCECC, puts the desk into a building that meets the code's prescriptive envelope requirements for New York City's climate zone. That covers the opaque envelope, the fenestration, the window-to-wall and skylight-to-roof limits, and the air leakage, wherever the desk has a control for them. Every figure is cited to its section and table, and the conversion from the code's units to the control's is printed beside it, as the existing standards do.

2. **The room the code leaves you.** A code is not a point; it is a region. A prescriptive table does not say "the wall is R-13 + R-7.5 c.i."; it says "the wall is *at least* that". The code also lets a weaker component be traded against a stronger one, provided the envelope as a whole loses no more heat than the same envelope built at the code minimums. The existing standards are judged by exact match: move a slider and the clause is "adrift". That is right for a published specification and wrong for a code. Under this feature, each control the code governs shows on its own face the stretch of travel that keeps the desk compliant, given where every other control stands. The register says which route the desk passes on, which clause binds, and by how much.

**What decides compliance, and what does not.** Both routes this feature checks are arithmetic on the building's own components and areas: a fixed limit per component, and a total of area times U-factor against a reference envelope. Neither needs a simulation, and neither depends on how the building is zoned, so a one-zone box answers them faithfully. The simulation's part is different. It shows the energy, load and comfort consequences of each position *inside* the compliant region, so the designer can see where in the room the code leaves them the building performs best. The code's whole-building performance route is out of scope (see Assumptions): it needs real HVAC systems and code-prescribed zoning, which a one-zone ideal-loads box does not have.

The sheet's governing rule holds throughout. Every band edge is the code's published figure converted into the control's units. Every area in the trade-off is read off the model document. Whether the desk is inside the region is re-read from the desk on every change, never remembered from the press.

## Clarifications

### Session 2026-12-18

- Q: Would this work for a single-zone model? → A: For the prescriptive and envelope trade-off routes, yes. Both are judged on components and areas, not on zoning or simulated energy. The whole-building performance route is not, because it needs real HVAC systems, code-prescribed zoning, service hot water and an unmet-hours limit; it is out of scope.
- Q: Which compliance route defines "inside compliance"? → A: The prescriptive limits plus the code's envelope trade-off. A component may pass its own prescriptive figure when the envelope as a whole still matches the code-minimum reference envelope.
- Q: When are the compliant bands shown on the sliders? → A: Only after the reader applies the NYCECC, until another entry is applied or the NYCECC is withdrawn.
- Q: Does the survey find the compliant region from simulated readings? → A: No. The region comes from the code's rules (a rectangle for fixed limits, a curve for the trade-off) and is drawn over whatever reading the survey is cut against.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Start from a code-minimum building in one press (Priority: P1)

A designer opening the sheet for a New York City project wants a starting model that already meets the energy code, rather than setting twenty controls by hand from the code's tables. They open the register and choose the NYCECC. The desk moves to a code-minimum building: every governed control at the figure the code requires, each one cited.

**Why this priority**: It is the literal request and the minimum viable slice. On its own it saves the designer the tables and gives them a defensible baseline to argue from.

**Independent Test**: From a default desk, apply the NYCECC entry. Every control the entry governs now sits at a code-compliant position, the register reports the desk as meeting the provisions it checks, each clause letters its code section and the conversion that produced the value, and the model solves without an EnergyPlus fatal.

**Acceptance Scenarios**:

1. **Given** a desk at its defaults, **When** the reader applies the NYCECC entry, **Then** every governed control moves to the code's prescriptive figure for the jurisdiction's climate zone, controls the code says nothing about keep their values, and the register reports every clause as met.
2. **Given** the NYCECC has been applied, **When** the reader opens any clause in the register, **Then** it names the code edition, the section or table it comes from, the figure in the code's own units, and the arithmetic that turned that figure into the control's value.
3. **Given** the NYCECC has been applied, **When** the model solves, **Then** it completes without a fatal error and the sheet letters its readings as for any other desk.
4. **Given** the NYCECC has been applied, **When** the reader copies the link and opens it elsewhere, **Then** the same desk, the same verdict and the same numbers come back.

---

### User Story 2 - See the compliant band on every governed control (Priority: P1)

Having started from the code minimum, the designer wants to know how much room they have. The code governs wall and roof resistance, glazing U-factor and solar heat gain, window-to-wall ratio, skylight ratio and air leakage. On each of those controls the face shows which stretch of its travel keeps the desk compliant and which does not. For the current position, the register says which route the desk passes on, which clause binds, and how far the desk is from the edge.

**Why this priority**: This is the second half of the request and the part no existing standard on the sheet offers. Without it the reader has a compliant point and no idea how far they can move from it, which is the question a designer actually asks.

**Independent Test**: With the NYCECC applied, read the compliant band off each governed face and check each edge against the cited table and the trade-off arithmetic. Move one control inside its band and confirm the register still reports the desk as compliant. Move it past the edge and confirm the register names what broke and by how much.

**Acceptance Scenarios**:

1. **Given** the NYCECC is applied and every control is at its prescriptive figure, **When** the reader looks at a governed control's face, **Then** the face shows two marks: the control's own prescriptive figure, and the furthest the control can go under the trade-off with every other control where it stands. Each mark is lettered with its figure and its basis.
2. **Given** a governed control at a position better than its prescriptive figure, **When** the reader moves it to another position that is still at least as good, **Then** the register continues to report the desk as compliant on the prescriptive route. A better-than-minimum position is never reported as drift.
3. **Given** the reader worsens one component past its prescriptive figure while improving another, **When** the envelope's total heat loss still does not exceed the reference envelope's, **Then** the register reports the desk as compliant on the trade-off route, names the component that is past its own figure, and letters the proposed and reference totals.
4. **Given** the reader worsens a component until the envelope total exceeds the reference, **When** they read the register, **Then** it reports the desk as not meeting the provisions it checks, names the clause or total that failed, and letters the code's figure, the current value and the difference.
5. **Given** a governed control's trade-off edge, **When** the reader improves a *different* control, **Then** the first control's trade-off edge moves to give it more room, without any solve.
6. **Given** the reader has moved several governed controls, **When** they read the register, **Then** they can see in one place which clauses or totals currently bind (at the edge, or within one step of it) and which have slack, without opening a fold.

---

### User Story 3 - See the compliant region across two controls, over what it costs (Priority: P2)

Some limits only make sense together: a larger window is acceptable with a better glass, a thinner wall with a better roof. A designer wants to see, for two governed controls at once, the region of combinations that stays compliant, drawn over a reading they care about: heating demand, a peak load, overheating hours, the bill. They run a design space survey across the two controls. The ground shows the code's region as a boundary, computed from the code's rules, laid over the measured reading, so they can find where in the compliant region the building performs best.

**Why this priority**: It turns the per-control bands into the trade-off a designer actually negotiates, and it is where the simulation earns its place. It depends on Story 2 and on the existing survey, so it comes after them.

**Independent Test**: With the NYCECC applied, survey window-to-wall ratio against glazing U-factor, cut against any reading. The ground shows the code's compliant region bounded where the code's rules put it, whatever the reading is. A point chosen from inside the region and set on the desk is reported compliant by the register.

**Acceptance Scenarios**:

1. **Given** a survey across two governed controls, **When** the survey is drawn, **Then** the code's compliant region is drawn on the ground as a distinguished boundary with the compliant side picked out, in the manner the survey already uses for a published limit, and it is told apart from any standard's limit drawn for the reading.
2. **Given** that survey, **When** the reader changes the reading the ground is cut against, **Then** the code's region stays where it was, because it does not depend on the reading, and no further runs are needed to redraw it.
3. **Given** that survey, **When** the reader takes a combination from inside the drawn region and sets it on the desk, **Then** the register reports the desk as compliant.
4. **Given** a survey across two controls of which only one is governed, **When** the survey is drawn, **Then** the boundary reflects only the governed one, and the sheet states in words that the other is not limited by the code.

---

### User Story 4 - Know what the code asks that this sheet cannot judge (Priority: P2)

A designer must not read a passing verdict on a shoebox as a code approval. Beside what it checks, the NYCECC entry lists every requirement it does not check and why. That includes the whole-building performance route, the mandatory provisions, and the requirements that need a real building, a real HVAC or lighting system, or documentation rather than a model.

**Why this priority**: The existing standards carry exactly this list, and it is what separates a design tool from a compliance claim. For a legal code the stakes are higher than for a voluntary standard.

**Independent Test**: Apply the NYCECC and read the entry's unjudged list and caveat. Confirm the provisions the desk cannot assess are named with a reason, and that no part of the interface calls the result a code approval.

**Acceptance Scenarios**:

1. **Given** the NYCECC is applied, **When** the reader opens its entry, **Then** they find a list of code requirements this sheet does not judge, each with a one-line reason, including the whole-building performance route.
2. **Given** the desk passes every check, **When** the reader looks at the verdict, **Then** it states that the desk meets the prescriptive envelope provisions it checks, on the route it names, and does not state or imply that the building complies with the code.

---

### Edge Cases

- **A control's whole travel is compliant, or none of it is.** If an edge lies outside a control's range, the face says so in words rather than drawing a band that covers the whole face or none of it without explanation. Two examples: a resistance the slider cannot reach, or a ratio the code permits beyond the slider's maximum. If the minimum the code asks cannot be reached at all, applying the entry is refused, naming the control, rather than writing the nearest reachable value.
- **The code's figure falls between step positions.** The applied value is the nearest step on the compliant side of the edge, never the nearest step overall, and the conversion line says so. A trade-off edge likewise sits on the last compliant step.
- **A clause the code does not let be traded.** Some requirements are fixed whatever the rest of the envelope does; the air-leakage requirement is the likely case. Such a clause shows only its fixed limit, and improving another component never moves it.
- **Fenestration area in the trade-off.** The reference envelope takes the designer's own geometry with code-minimum components, and its glazed area is capped at the prescriptive window-to-wall and skylight limits. Glazing beyond those limits is therefore a cost the rest of the envelope has to pay for. The sheet letters the reference's capped areas beside the proposed ones.
- **A clause depends on another control.** Some limits change with the state of the desk. A skylight allowance widens with daylight controls, fenestration limits differ with the aperture arrangement, and an air-leakage figure applies only on one air model. The band drawn is the one that applies to the desk as it stands, and it moves when the controlling setting moves.
- **A surface without an outside.** A face set adiabatic, by its boundary or by Fabric being out of the path, has no heat loss to trade and no limit to meet. It is left out of both totals and its clauses are reported as not judged, with that reason.
- **A governed channel is bypassed.** Its clauses are reported as not judged, with that reason, not as met and not as broken. The trade-off totals say which surfaces they leave out.
- **Imperial units.** The code publishes in imperial units. In IP every band edge reads as the code's own figure; in SI it reads as the converted figure, with no rounding drift between the two.
- **The weather is not New York City.** The code's tables are by climate zone. If the desk is solving against a station or file outside the zone the entry is written for, the register says so beside the verdict. The envelope clauses are still judged, because they are properties of the building, not of the run.
- **A link from before the feature.** Links that carry no NYCECC state open exactly as before.

## Requirements *(mandatory)*

### Functional Requirements

**The entry**

- **FR-001**: The register MUST offer the New York City Energy Conservation Code as an entry that can be applied in a single action, alongside the existing standards and kept schemes.
- **FR-002**: The entry MUST be a new kind, a *code*, distinct from a published voluntary standard and from one of the sheet's own partis, and labelled as such wherever entries are listed.
- **FR-003**: The entry MUST name the edition of the NYCECC it is written against, its issuing authority, and the climate zone and building category whose provisions it carries.
- **FR-004**: Applying the entry MUST set every control the code governs to its prescriptive figure, and MUST leave every control it does not govern at its current value. Like the existing standards, the entry is an overlay.
- **FR-005**: Every value the entry sets MUST carry the code section or table it comes from, the figure in the code's own units, and the conversion to the control's units, lettered beside the value in the register.
- **FR-006**: Where the code's figure falls between step positions, the applied value MUST be the nearest step that still satisfies the code, and the conversion line MUST say the value was rounded toward compliance.
- **FR-007**: Where a code minimum cannot be reached by the control at all, applying the entry MUST be refused whole, naming the control and the figure, rather than applying the nearest reachable value.

**The prescriptive route**

- **FR-008**: A clause of a code MUST be expressible as a *bound* (at least, at most, or between), not only as an exact value. A governed control satisfies its clause anywhere inside the bound.
- **FR-009**: The register MUST judge every clause against the current desk on every change, never from a remembered press. For each clause it reports whether it is met, the code's figure, and the margin by which the current value clears or misses it.
- **FR-010**: Moving a governed control to any position inside its bound MUST NOT be reported as drift; only leaving the bound breaks the clause.

**The envelope trade-off route**

- **FR-011**: The entry MUST carry the code's envelope trade-off. It compares the proposed envelope's total heat loss (each surface's area times its U-factor, summed over every surface with an outside) against a reference envelope with the same geometry, every component at its prescriptive figure, and glazed areas capped at the prescriptive limits.
- **FR-012**: Every area in both totals MUST be read off the model document, not from control values. The two totals MUST be lettered side by side in the register, with the surfaces each one counts.
- **FR-013**: The desk MUST be reported compliant when every clause is met (the prescriptive route), or when the proposed total does not exceed the reference total and every clause the code does not allow to be traded is met (the trade-off route). The register MUST name which route the desk passes on.
- **FR-014**: Clauses the code does not allow to be traded MUST be declared as such, with their citation, and MUST be judged on their fixed limit whatever the totals say.

**The compliant band**

- **FR-015**: Each control the entry governs MUST show on its own face the stretch of its travel that keeps the desk compliant with every other control where it stands. The face carries two edges: the control's prescriptive figure, and its trade-off limit. Each edge is lettered with its figure and its basis, and neither may be readable only on hover. When the bands are drawn is governed by FR-016.
- **FR-016**: The compliant bands MUST be drawn from the moment the reader applies the NYCECC until they apply another register entry or withdraw it, and at no other time. Which entry is showing its bands is a display choice: it reaches no model object and no solve, the link carries it so a shared desk opens with the same bands, and it is never evidence of compliance. The verdict is still re-read from the desk on every change, so a desk showing the bands can be reported as not compliant.
- **FR-017**: A control's trade-off limit MUST follow the rest of the desk. Moving any other governed control moves it, and no simulation is needed to redraw it.
- **FR-018**: The register MUST distinguish binding clauses and totals (at the edge, or within one step of it) from those with slack, in view, without opening a fold.
- **FR-019**: Where a clause's limit depends on another control's setting, the band drawn and the judgment made MUST follow the setting the desk currently has.
- **FR-020**: When a governed channel is out of the path, or a surface has no outside, the affected clauses MUST be reported as not judged, with the reason, and MUST NOT count toward the verdict either way.

**Across two controls**

- **FR-021**: A design space survey across governed controls MUST draw the code's compliant region on the surveyed ground, computed from the code's rules and not from the simulated reading. It uses the survey's existing convention for a published limit (a distinguished boundary, the compliant side picked out), distinguished from any standard's limit drawn for the reading.
- **FR-022**: The code's region MUST stay unchanged when the reading the ground is cut against changes, and drawing it MUST NOT add simulation runs to the survey.
- **FR-023**: Where only one of the two surveyed controls is governed, the boundary reflects only that control, and the sheet states in words that the other is not limited by the code.
- **FR-024**: A combination read from inside the drawn region and set on the desk MUST be reported compliant by the register.

**Honesty about scope**

- **FR-025**: The entry MUST list the code requirements this sheet does not judge, each with a reason, in the same manner as existing standards. The list MUST include at least the whole-building performance route and the mandatory provisions that need a real building, a real HVAC or lighting system, or documentation.
- **FR-026**: No verdict anywhere on the sheet may state or imply that the building complies with the NYCECC. It MUST say that the desk meets the prescriptive envelope provisions it checks, and on which route.
- **FR-027**: When the desk is solving against weather outside the climate zone the entry is written for, the register MUST say so beside the verdict.

**Units, links and determinism**

- **FR-028**: In IP, every band edge, code figure and trade-off total MUST read as the code's published imperial figure. In SI it MUST read as the exact converted figure, and the SI sheet MUST be character for character what it would be without the unit switch.
- **FR-029**: Applying the entry and every subsequent move MUST be carried by the link as for any other desk. A link MUST reproduce the same desk, the same clause judgments, the same totals and the same verdict.
- **FR-030**: Links made before this feature MUST open exactly as before.

### Key Entities

- **Code**: A jurisdiction's legally adopted energy code, as a register entry. It carries its edition, issuing authority, the climate zone and building category its provisions are written for, its clauses, its trade-off, the requirements it does not judge, and a caveat. It is distinguished from a voluntary standard and from a parti.
- **Clause**: One requirement of a code that a single control answers. It carries the control it governs, the bound (at least, at most, between) in the control's units, the code's own figure and unit, the section or table it cites, the conversion arithmetic, and whether the code allows it to be traded. Where the limit depends on another setting, it also records what it depends on.
- **Reference envelope**: The designer's own geometry with every component at its prescriptive figure and glazed areas capped at the prescriptive limits. Derived from the model document on every change, never stored.
- **Envelope total**: For the proposed or the reference envelope, the sum of area times U-factor over every surface with an outside, together with the list of surfaces counted.
- **Compliant band**: For one control and the current desk, its prescriptive edge and its trade-off edge. Derived from the clause, the totals and the rest of the desk, never stored.
- **Judgment**: For the current desk, each clause's state (met, not met or not judged) with its margin, the two totals, the route the desk passes on if any, and what binds.
- **Unjudged requirement**: A requirement of the code this sheet cannot assess, with the reason.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: From a default desk, a designer reaches a desk that meets every prescriptive envelope provision the entry checks, in one action and in under 5 seconds. The alternative is setting each governed control by hand from the code tables.
- **SC-002**: 100 % of the values the entry sets, and 100 % of the prescriptive band edges it draws, trace to a named section or table of the cited NYCECC edition. A reviewer checking them against the code finds no figure without a citation.
- **SC-003**: For every governed control, a designer can state, from the sheet alone, how far the control can move before the desk stops being compliant, on the first attempt.
- **SC-004**: Across 20 random moves of governed controls, including trade-offs and positions exactly at an edge, the register's verdict and route match a by-hand check against the code tables and the area-times-U arithmetic in 20 of 20 cases.
- **SC-005**: A control's trade-off edge redraws within the same frame as the move of another control that changes it, with no solve.
- **SC-006**: The code-minimum desk solves without a fatal error for both a design-day run and a full-year run.
- **SC-007**: A link to a desk built from the entry and then adjusted reproduces the same verdict, route and totals in a second browser.
- **SC-008**: In a survey across two governed controls, every surveyed point inside the drawn compliant region is reported compliant when set on the desk, and every point outside it is not. Changing the reading the survey is cut against leaves the region unmoved.

## Assumptions

- **A single zone is enough for what this feature judges.** The prescriptive limits and the envelope trade-off depend on components and areas, not on zoning or simulated energy, so the one-zone desk answers them faithfully. The simulation shows consequences inside the region; it does not decide the region.
- **The whole-building performance route is out of scope.** It requires the proposed and reference buildings to be modelled with real HVAC systems, the code's assigned system types and efficiencies, code-prescribed zoning, lighting and service hot water, and an unmet-hours limit. A one-zone, ideal-loads, no-hot-water box would produce a pass or fail that means nothing. The route is named on the unjudged list instead.
- **The ASHRAE 90.1 alternative is out of scope.** The NYCECC also lets commercial buildings comply through ASHRAE 90.1 as amended. This feature carries the NYCECC's own commercial provisions only.
- **Jurisdiction and climate zone.** The entry is written for New York City, which the code places in a single climate zone (4A); one set of prescriptive figures applies across the five boroughs.
- **Edition.** The entry is written against the NYCECC edition in force when the feature is built, and it names that edition. Moving to a later edition means a new entry or a revision of this one with its own citations, never a silent change of figures.
- **Building category.** The entry carries the code's commercial provisions. The sheet's bill and rate tables are already non-residential, and a one-zone shoebox is closer to the commercial envelope path than to the residential one. A residential entry is out of scope for this feature.
- **Prescriptive figures in the code's units.** Code tables publish assembly U-factors, R-values with and without continuous insulation, fenestration U-factor and SHGC, and ratios. They are converted to the controls' units with the open conversions the register already uses, such as taking surface films off an assembly U-factor, and the arithmetic is printed beside each value.
- **Which clauses may be traded.** The planning phase settles, with citations, which clauses the code's trade-off allows to vary and which stay fixed, and whether solar heat gain enters the trade-off. The spec requires only that each clause declares which it is.
- **Only what has a control.** Clauses are written only for provisions the desk has a control for. Everything else goes on the unjudged list rather than being approximated.
- **"Starting with" NYCECC.** The request says "starting with", so the structure (a code entry with bounded clauses, a trade-off and compliant bands) is expected to take other codes later. Only the NYCECC is delivered by this feature.
- **The weather is separate.** Applying the entry does not change the station or weather file, consistent with every existing register entry being an overlay on controls only. FR-027 covers a desk solving elsewhere.
- **The survey and the register are reused.** The one-press application, the clause list, the unjudged list and the survey's limit drawing already exist for standards. This feature extends them to bounded clauses and a computed region rather than building a parallel mechanism.
