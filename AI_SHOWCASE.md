# AI Workflow Story — Fearless Draft Lab

Cloud9 x JetBrains: Sky's The Limit Hackathon 2026
Category 2: LoL Macro Scouting & Draft Management

## The problem we set the AI on

Fearless draft turns every pick into a deletion: a champion played in Game 1
is gone for the rest of the series. Coaching staff plan that shrinking pool
on spreadsheets, while the evidence for what to ban, pick, and deny sits
inside 2.7 GB of raw GRID series feeds. The workflow question was: can an
AI agent turn that feed into a live draft-planning tool — honestly, with
every number traceable to a sample size — without ever committing licensed
raw data?

## How the workflow actually ran

The project was built in three agent-driven phases, each ending in a
verification gate before the next began. A human set the direction, the
constraints, and the honesty rules; the agent wrote the code, ran the
checks, and reported the numbers — including the unflattering ones.

### Phase 1 — data pipeline (21 Nov 2026)

The agent first inspected the feed schema, then wrote a streaming extractor
that byte-prefilters each envelope line before JSON parsing, so the huge
`seriesState` snapshots are never parsed. The interesting work was the
edge cases the agent found by reconciling feed data against the meta CSVs:

- Draft events arrive **before** their game's start event, so they are
  buffered and flushed on the started-game event; 9 abandoned rollbacks
  were detected and discarded.
- Champion-select remakes appear as negation events — 461 handled. Ignoring
  them inflated pick counts to as many as 15 events per team per game.
- One game's draft attribution was swapped between the two teams; the
  extractor detects the swap against roster picks and flips the ban
  attribution.
- A registered substitute who never played, and a missing roster champion,
  were corrected from the verified feed and counted in the aggregates'
  `meta` block.

Verification gate: exact invariants over 744 series and 1,737 finished
games — 17,370 picks (10 × 1,737), 8,685 wins (5 × 1,737), 3,474
team-games — plus a byte-identical re-run of the aggregates. All 568
multi-game series proved to be Fearless format, with locked champions per
game of exactly 10 / 20 / 30 / 40 for Games 2–5.

### Phase 2 — win-rate model and full app (21 Nov 2026)

The agent trained an L2-regularised logistic regression in pure Python
(sparse features: 10 picks per game, no numpy/sklearn needed) on 1,732
games with complete rosters, picking lambda on an inner validation split.

The honest result: **52.6% held-out accuracy** (n=346) against a 50.6%
majority baseline, with late-game accuracy falling to 40.9% (G4, n=22) and
33.3% (G5, n=9). Instead of hiding that, the app labels the prediction a
*directional signal, not a forecast*, shows every suggested pick's season
win rate and sample size, and flags n<20. Rare-pick champions carry large
weights (Rek'Sai +0.86, Mel −0.90), so the UI surfaces that uncertainty
instead of presenting the swing as truth.

The same phase shipped the full draft board: live win-rate bar, clickable
pick/deny-ban suggestions ranked by swing, Fearless locks with per-game
provenance, opponent pool-depth tables, patch/event filters, and four
insight families — every insight carrying its sample size. A 30-check
headless smoke test passed with zero JS errors, including a full 20-action
Game 1 draft and exactly 10 champions locking into Game 2.

### Phase 3 — coach brief and demo readiness (11 Dec 2026)

A one-click Coach Brief export turns a finished series plan into a Markdown
prep document: format, score, per-game picks/bans, model read, and Fearless
locks. A sub-three-minute English demo script was written against the real
app flow, with the model's limits stated on screen rather than edited out.

## Where JetBrains tooling fits — stated plainly

Registration included All Products Pack and AI Ultimate codes (2 months
each, received 24 Nov 2026). Junie CLI was the planned Phase 3 polish tool:
the binary runs and the auth token is accepted locally, but in this build
environment the CLI's network path to JetBrains hosts is blocked by the
sandbox network guard, so Junie runs fail with "Connection failed" and no
files were changed by Junie.

We did not fabricate `.idea/` or `.junie/` evidence folders. The build log
(`BUILD-NOTE.md`) records exactly which tools were used in each phase, and
the Junie polish pass remains the first task once a working network path to
JetBrains is available. An AI workflow story that invents its own tooling
evidence would defeat the point of the exercise.

## Guardrails the workflow enforced

- **Data license:** the GRID starter repo lives beside the project, never
  inside it; only aggregate statistics are committed. A pre-commit check
  greps for raw-data file types and must print nothing.
- **No invented numbers:** every insight shows its sample size; model
  accuracy is reported per game number, including where it is weak.
- **Verification before claims:** pipeline invariants, byte-identical
  re-runs, and headless smoke tests gate each phase.
- **Human in the loop:** direction, constraints, and final submission stay
  with the entrant; the agent does the building, checking, and reporting.

## What the AI changed about the outcome

Without the agent workflow, the realistic scope in the available time was a
static tendency dashboard. With it, the project ships a verified data
pipeline over 744 series, a trained (and honestly bounded) draft model,
counter-strategy insights with sample sizes, and a coach-ready export —
each step checked against the raw data rather than asserted.
