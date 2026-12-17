# Extraction and source notes

**Source:** Ryan Singer, *Shape Up: Stop Running in Circles and Ship Work that Matters*, Basecamp, 2019. The source PDF identifies itself as v1.8 of the 2019 edition. References use the 1-based page index of the 133-page PDF examined. [Official book](https://basecamp.com/shapeup)

The PDF text layer was indexed across all 133 pages. The table of contents and chapter openings established the page ranges below. Unlimited OCR ran in 19 four-page batches covering the 74 pages with embedded images and two pages with vector material. The model returned four page markers in each batch. Apple Vision OCR provided a second read of embedded figures on 29 selected pages. The text, figure labels, nearby explanations, and captions informed the diagram-dependent skills. The PDF and intermediate captures stayed local.

## Extraction passes

A skill needed a clear trigger, a reusable sequence, and an output or decision distinct enough to invoke on its own. The audit counted variations as inputs or checks inside a skill when they served the same decision.

| Pass | Material examined | New skills |
| --- | --- | ---: |
| 1. Main method | The principal shaping, betting, building, and release workflows across all 15 chapters | 20 |
| 2. Decisions inside the method | Subsections, difficult cases, boundaries, and alternatives within those workflows | 14 |
| 3. Application and figures | Adoption routes, team size, Basecamp configuration, case study visuals, and the post-release feedback path | 5 |
| 4. Coverage and overlap audit | Every chapter mapped to included procedures, with glossary terms, diagrams, and adoption options checked for unrepresented techniques | 0 |

## Chapter coverage

The [skill index](../README.md#skill-index) lists the full names. This table omits the common shapeup- prefix.

| Chapter and PDF pages | Skills and operational coverage |
| --- | --- |
| Front matter, 1–9 | Edition, scope of the method, and attribution. |
| 1. Introduction, 10–14 | Cycle length, work prepared in advance, team ownership, and shipping risk inform separate-shaping-and-building, protect-the-cycle, kick-off-a-bet, and check-shaped-readiness. |
| 2. Principles of Shaping, 15–20 | Rough, solved, bounded work and separate tracks inform check-shaped-readiness, set-appetite, and separate-shaping-and-building. The calendar case illustrates the boundary between required behavior and design discretion. |
| 3. Set Boundaries, 21–25 | Time appetite, variable scope, raw request intake, narrow problems, and grab-bags inform set-appetite, narrow-the-problem, and set-no-gos. |
| 4. Find the Elements, 26–35 | Low-fidelity comparison, places and affordances, spatial sketches, and the transition from exploration to essential elements inform breadboard-a-flow, sketch-with-fat-marker, extract-solution-elements, and check-shaped-readiness. |
| 5. Risks and Rabbit Holes, 36–42 | Oversized schedule risk, slow walkthroughs, risky assumptions, narrowing behavior, exclusions, and expert review inform find-rabbit-holes, set-no-gos, and review-technical-feasibility. |
| 6. Write the Pitch, 43–54 | Pitch ingredients, visual annotations, technical feedback, and preparing for selection inform write-a-pitch, review-technical-feasibility, and prepare-potential-bets. |
| 7. Bets, Not Backlogs, 55–57 | A few current candidates, active advocates for older pitches, and the choice to release unselected proposals inform prepare-potential-bets and reshape-release-feedback. |
| 8. The Betting Table, 58–63 | Team and cycle capacity, cool-down, the decision meeting, interruption handling, bug routing, and the circuit breaker inform run-betting-table, staff-small-batch, protect-the-cycle, plan-cool-down, triage-bugs-between-bets, and apply-circuit-breaker. |
| 9. Place Your Bets, 64–70 | Existing and new product modes, questions for the table, staffing realism, and kickoff inform choose-product-mode, run-betting-table, staff-small-batch, and kick-off-a-bet. |
| 10. Hand Over Responsibility, 71–76 | Team ownership, orientation, deployment as completion, and task discovery inform kick-off-a-bet, discover-tasks-in-the-work, and close-the-bet. |
| 11. Get One Piece Done, 77–84 | First integrated slice, rough working interface, pragmatic scaffolding, and selection of the core interaction inform pick-first-slice, build-affordances-and-scaffolding, and spike-uphill. |
| 12. Map the Scopes, 85–97 | Scope discovery, named independent pieces, layer cakes, icebergs, loose tasks, and optional work inform map-scopes, refactor-scopes, and hammer-scope. |
| 13. Show Progress, 98–108 | Unknown work versus known execution, motion and history, misleading scope boundaries, building through uncertainty, and putting scary work first inform update-hill-chart, diagnose-stalled-scope, refactor-scopes, spike-uphill, and sequence-risky-work. |
| 14. Decide When to Stop, 109–114 | Customer baseline, scope cuts, edge-case QA, and a narrow exception to the time limit inform hammer-scope, triage-edge-case-qa, decide-cycle-extension, apply-circuit-breaker, and close-the-bet. |
| 15. Move On, 115 | Reaction to a release, recurring feedback, and fresh bets inform move-on-after-shipping and reshape-release-feedback. |
| Conclusion, 116 | Cross-check of key terms against the skill set. |
| Basecamp appendix, 117–124 | A small shaping area, pitch messages, one project per bet, scope lists, and Hill Chart history inform set-up-basecamp-cycle. Current UI details are linked to Basecamp’s own documentation in the skill. |
| Team size and adoption appendices, 125–129 | The constraints of small teams, specialization, one-cycle pilots, shaping-first or cycle-first adoption, and shipping evidence inform adapt-to-team-size, choose-adoption-entry, run-one-cycle-pilot, and separate-shaping-and-building. |
| Glossary and author, 130–133 | Vocabulary cross-check and bibliographic context. |

## Final pass decisions

- **Proof versus order.** Picking the first slice chooses a small central interaction. Spiking uphill resolves a particular unknown. Sequencing risky work decides which essential uncertainty to tackle next across several scopes.
- **Progress versus map repair.** A Hill Chart update communicates observed status. Stalled-scope diagnosis uses the history to decide where to help. Scope refactoring changes the structure of the work.
- **Operational boundaries.** The circuit breaker owns the default stop decision. An extension review owns the exceptional case. Scope hammering can preserve a coherent release before either decision.
- **Inputs versus commitments.** Raw idea intake, post-release feedback, and a slate of pitches have different entry points. Local idea notes and returning ideas fit the potential-bets skill. There is no separate backlog-grooming practice to extract.
- **Format variants.** Annotated pitch illustrations are covered by the pitch and sketch workflows. Basecamp setup is a separate implementation adapter. The older screenshot click paths informed the mapping and were checked against current documentation.
- **Adjacent skills.** Broad product discovery, release workflow, and the installed Continuous Discovery Habits library address different questions. This collection keeps Shape Up-specific triggers and deliverables under one prefix.

The [worked example](worked-example.md) gives a synthetic project to exercise the shaping, betting, first-slice, progress, and closeout decisions together.
