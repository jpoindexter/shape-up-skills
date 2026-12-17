# Shape Up skills for Codex

39 practical skills adapted from Ryan Singer’s *Shape Up* (2019), covering shaping, betting, building, release decisions, and adoption. Each skill includes a trigger, steps, a usable output, and a chapter and PDF page reference. [Official book](https://basecamp.com/shapeup)

Start with the project decision you’re facing. For example, use the appetite skill while deciding the time investment, a breadboard while shaping a workflow, or the circuit breaker when a bet can no longer finish within its time limit.

## Install

Clone the repository where you want it to live, then link its skill directories into your Codex user skill directory.

```sh
gh repo clone jpoindexter/shape-up-skills
cd shape-up-skills
python3 install.py
```

The installer uses `${CODEX_HOME:-$HOME/.codex}/skills`. It can be rerun and reports a conflict if another skill already occupies a destination. Keep the checkout in place so the linked skill files remain available.

In the Codex composer, type `$shapeup-` and choose a skill. Your installed `$use` runner can discover the set on its next live inventory sweep.

> $shapeup-write-a-pitch Turn this outline into a shaped two-week bet. Include a customer situation, rough solution, rabbit holes, and no-gos.

[Extraction and source notes](notes/extraction.md) · [Worked example](notes/worked-example.md)

## Skill index

### Shaping

- [`shapeup-set-appetite`](skills/shapeup-set-appetite/SKILL.md) · Set the appetite
- [`shapeup-narrow-the-problem`](skills/shapeup-narrow-the-problem/SKILL.md) · Narrow a feature request to a specific problem
- [`shapeup-breadboard-a-flow`](skills/shapeup-breadboard-a-flow/SKILL.md) · Breadboard an interaction
- [`shapeup-sketch-with-fat-marker`](skills/shapeup-sketch-with-fat-marker/SKILL.md) · Shape a spatial idea with a fat marker
- [`shapeup-extract-solution-elements`](skills/shapeup-extract-solution-elements/SKILL.md) · Extract the essential elements from a rough solution
- [`shapeup-check-shaped-readiness`](skills/shapeup-check-shaped-readiness/SKILL.md) · Check whether work is shaped enough to bet on
- [`shapeup-find-rabbit-holes`](skills/shapeup-find-rabbit-holes/SKILL.md) · Find and patch shaping rabbit holes
- [`shapeup-review-technical-feasibility`](skills/shapeup-review-technical-feasibility/SKILL.md) · Review feasibility before betting
- [`shapeup-set-no-gos`](skills/shapeup-set-no-gos/SKILL.md) · Set no-gos for a shaped bet
- [`shapeup-write-a-pitch`](skills/shapeup-write-a-pitch/SKILL.md) · Write a Shape Up pitch

### Betting and cycle capacity

- [`shapeup-prepare-potential-bets`](skills/shapeup-prepare-potential-bets/SKILL.md) · Prepare a small slate of potential bets
- [`shapeup-run-betting-table`](skills/shapeup-run-betting-table/SKILL.md) · Run the betting table
- [`shapeup-staff-small-batch`](skills/shapeup-staff-small-batch/SKILL.md) · Staff a small-batch cycle
- [`shapeup-protect-the-cycle`](skills/shapeup-protect-the-cycle/SKILL.md) · Protect an uninterrupted cycle
- [`shapeup-plan-cool-down`](skills/shapeup-plan-cool-down/SKILL.md) · Plan a Shape Up cool-down
- [`shapeup-triage-bugs-between-bets`](skills/shapeup-triage-bugs-between-bets/SKILL.md) · Triage bugs without consuming the cycle
- [`shapeup-apply-circuit-breaker`](skills/shapeup-apply-circuit-breaker/SKILL.md) · Apply the Shape Up circuit breaker
- [`shapeup-choose-product-mode`](skills/shapeup-choose-product-mode/SKILL.md) · Choose the Shape Up betting mode

### Building and showing progress

- [`shapeup-kick-off-a-bet`](skills/shapeup-kick-off-a-bet/SKILL.md) · Kick off a shaped bet and hand over responsibility
- [`shapeup-discover-tasks-in-the-work`](skills/shapeup-discover-tasks-in-the-work/SKILL.md) · Discover tasks through actual work
- [`shapeup-pick-first-slice`](skills/shapeup-pick-first-slice/SKILL.md) · Pick and integrate the first vertical slice
- [`shapeup-build-affordances-and-scaffolding`](skills/shapeup-build-affordances-and-scaffolding/SKILL.md) · Coordinate rough affordances and backend scaffolding
- [`shapeup-map-scopes`](skills/shapeup-map-scopes/SKILL.md) · Map the scopes of a project
- [`shapeup-refactor-scopes`](skills/shapeup-refactor-scopes/SKILL.md) · Refactor scopes that hide real progress
- [`shapeup-update-hill-chart`](skills/shapeup-update-hill-chart/SKILL.md) · Update a Hill Chart
- [`shapeup-diagnose-stalled-scope`](skills/shapeup-diagnose-stalled-scope/SKILL.md) · Diagnose a stalled Hill Chart scope
- [`shapeup-spike-uphill`](skills/shapeup-spike-uphill/SKILL.md) · Build your way uphill
- [`shapeup-sequence-risky-work`](skills/shapeup-sequence-risky-work/SKILL.md) · Sequence the scariest necessary work first

### Finishing and feedback

- [`shapeup-hammer-scope`](skills/shapeup-hammer-scope/SKILL.md) · Hammer scope without lowering quality
- [`shapeup-triage-edge-case-qa`](skills/shapeup-triage-edge-case-qa/SKILL.md) · Triage edge-case QA within the cycle
- [`shapeup-decide-cycle-extension`](skills/shapeup-decide-cycle-extension/SKILL.md) · Decide whether a cycle extension is justified
- [`shapeup-close-the-bet`](skills/shapeup-close-the-bet/SKILL.md) · Close a bet with release evidence
- [`shapeup-move-on-after-shipping`](skills/shapeup-move-on-after-shipping/SKILL.md) · Move on after shipping
- [`shapeup-reshape-release-feedback`](skills/shapeup-reshape-release-feedback/SKILL.md) · Reshape repeated release feedback

### Adoption and tool setup

- [`shapeup-separate-shaping-and-building`](skills/shapeup-separate-shaping-and-building/SKILL.md) · Separate shaping and building tracks
- [`shapeup-adapt-to-team-size`](skills/shapeup-adapt-to-team-size/SKILL.md) · Adapt Shape Up to team size
- [`shapeup-choose-adoption-entry`](skills/shapeup-choose-adoption-entry/SKILL.md) · Choose a starting point for Shape Up
- [`shapeup-run-one-cycle-pilot`](skills/shapeup-run-one-cycle-pilot/SKILL.md) · Run a one-cycle Shape Up pilot
- [`shapeup-set-up-basecamp-cycle`](skills/shapeup-set-up-basecamp-cycle/SKILL.md) · Set up a Shape Up cycle in Basecamp

## Attribution

Ryan Singer, *Shape Up: Stop Running in Circles and Ship Work that Matters*, Basecamp, 2019. This independent adaptation provides operating instructions and an original worked example. The book provides the author’s complete method and illustrations. [Read Shape Up](https://basecamp.com/shapeup)
