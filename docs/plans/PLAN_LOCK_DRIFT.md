# Plan: an unrelated locked-test change no longer restarts every pull request

Acceptance lock: not required (KITT tooling)

## Summary for David

1. **Problem.** Whenever any feature's agreed tests change on `main`, every open PR that owes test results must merge `main`, be reviewed again and run everything again. On Overhype.me that happened 20 times in 50 merges on 2026-12-23.
2. **What you get.** When a locked-test change lands, a PR keeps its passing results if nothing `main` gained since its run touches a file it also touches. Replayed on Overhype.me's recent merges, half of those restarts go away when the run is an hour old, a third when it is three hours old.
3. **What it leaves out.** A PR still restarts if it changes how the tests run, shares a file with what changed, or if the test helper every locked test uses changed on either side. A later change to `main` that touches no locked test restarts nothing, as today.
4. **Questions for David.** Q5 below.
5. **Answered on my recommendation.** The code ships to every repository through KITT, and each switches it on for itself, because it is safe only where `main` runs every test after a merge. Overhype.me goes first.
6. **How you'll check it.** Nothing to click. A PR that kept its results says on its status how many changed tests it has not run, and its report names them.
7. **Costs and risks that are yours.** Q5.

**Q5: May an unrelated new or changed locked test first run against the combined code after the merge, not before?** I told you every locked test would still have to pass before a merge. This changes that for unrelated ones. Everything a PR originally owed must still have passed, and a change to its own tests, their helpers or the shared helper still needs a fresh run. The merged code is then checked in full on `main`, as strictly as a PR is, and a failure opens an issue. The cost: two unrelated changes that clash through shared code, payment or sign-in code included, can sit on `main` until that check finishes. Publishing stays a separate decision of yours.

**1. Yes. 2. No: keep today's rule.** **Recommendation: 1**, Astra's and mine, with the check on `main` built in the same PR.

## Problem

`decideAcceptance` requires the evidence's `acceptance-lock` hash to equal the lock the PR would produce against the current base. The hash covers every manifest, spec, helper and the fixture, so any feature's change invalidates every PR's evidence.

Measured on Overhype.me, the merges from 2026-12-18 to 12-24: open PRs that owed evidence met a lock change 162 times. Replaying the rule below, 57% are spared where the tested run was 30 minutes old, 51% at 60 minutes, 36% at three hours. The rest: the PR changes how tests run (38), shares a file (27 to 42), or the fixture changed (4 to 23).

## Product Intent

- PI-1 When the lock on `main` has moved since a PR's run, its evidence is accepted if everything `main` gained since that run is disjoint from the PR. A later move of `main` that leaves the lock alone re-decides nothing, as today.
- PI-2 The status counts the locked tests that evidence does not cover, and the run's summary names each and why.
- PI-3 Off unless the overlay declares it.
- PI-4 Where it is on, every run on the default branch is reconciled against that commit's lock as a PR's is, and a failure, or missing evidence, opens an issue that stays open until a later default-branch run reconciles.

## Must Not Change

- MNC-1 Without the declaration, every verdict is what it is today.
- MNC-2 Amendments, strengthening moves, delivery and admission are judged against the current base, unchanged.
- MNC-3 Evidence is first judged whole against the revision it tested, exactly as today. A skipped, missing, duplicated or wrongly failing test fails, whatever happened to it since.
- MNC-4 Anything that cannot be established falls back to today's rule.

## Settled Decisions

- **The run says what it tested.** Playwright's JSON reports carry `config.metadata.ci.commitHash`, the merge commit GitHub built for the run; its first parent is the tested base and its second the head. Read on two Overhype.me runs (PR #2204 and #2220): right, and still answered by the API after the base had moved. A lookup by time was dropped: the lock hash cannot prove it, since it covers only locked files (Astra, A2).
- **File overlap, plus the PR's own obligations.** What a test depends on in the product cannot be read from a manifest, so overlap is judged on files under the product paths and the locked set. What a manifest does say, its specs and helpers, is used: a PR needs fresh evidence when the drift changes one of them for an item it admits, promotes or edits. In the replay this costs no saving.
- **The evidence already misses product drift.** Today a base that moves without a lock change leaves evidence standing, so the lock hash was never a proof against the newest `main`. The run on `main` after a merge is.
- Next: narrowing "changes how tests run" for a PR that only registers a new spec. Never here: a partial run of only the drifted tests, which would need new workflows in every consumer.

## Proposed Design

**Overlay.** `- Lock drift: disjoint`, optional, in *Acceptance lock*. Its meaning in section 9: this repository's evidence workflow runs every locked test on every push to the default branch whose tree was not already tested whole.

**`acceptance-lock.mjs`, pure.** `decideAcceptance` takes an optional `a.tested = { base: tree, result: tree, drift: [paths], complete: bool }`. When the evidence's hash is not the expected one, the exception applies only if all hold:

1. The overlay declares `disjoint`, in the current and the tested base.
2. The whole evidence reconciles against `tested.result`, by the existing `reconcile` with its own hash and manifests.
3. `drift` is complete.
4. The PR changes no execution path.
5. The fixture has the same path and contents in both bases, and the PR does not change it.
6. No path is in both the PR's changes and `drift`, among product paths and either base's locked set.
7. For every manifest the PR changes, or one of whose specs or helpers it changes, in the tested or current result: `drift` touches neither the manifest nor any spec or helper it lists.

The mapped tests of the current result whose state, spec or helpers differ from the tested result are then listed as not covered. Everything else in the decision still reads the current base.

**`review-gate.mjs`.** Only when the hash differs and the declaration is on: read `commitHash` from every report (all present, all the same), the commit's parents (exactly two, the second the PR's head), the comparison of the first parent with the current base (`ahead`, under 300 files, both names of a rename), and the tested base's lock files, taking from the current base each file the comparison does not list. Anything missing or contradictory is today's rule. The success status gains `N changed tests not run`, before the trailing base lock.

**The check on the default branch.** A job of its own in `review-gate.yml`, the only one there given `issues: write` on `workflow_run`, runs when the evidence workflow completes for a push to the default branch and the overlay at that commit has the declaration. It reconciles the run's whole evidence against that commit's lock.
- *No reports in the run:* the results were reused only if proved so. The merged PR's own successful run must hold reports whose recorded merge commit has the same git tree as the commit on `main`; those reports are then reconciled. Otherwise it is missing evidence. (Read on Overhype.me run 51463540182, which reused PR #2206's run 51458260467: both trees are `72afc6e2`.)
- *Failed, or unreadable:* reported as such. *Cancelled:* reported unless a newer default-branch commit's run has replaced it, which then answers for both.
- The issue has its own title and label, separate from a consumer's `main is red`, which closes on green jobs and knows nothing of this verdict. Only a later run that reconciles closes it.

**Switching it off** re-evaluates every open PR, as a lock change does, and withdraws a success that rested on it.

**Contract.** Section 9's *Evidence must name the lock it tested* gains the exception. `close-out` step 1 is unchanged.

## Testing Plan

Unit tests over trees and a fake API, each seen to fail with its condition removed: each of the seven conditions failing alone falls back to today's failure; a test since promoted, edited or removed whose original result was skipped, missing or failed outside its obligation still fails; a valid pending failure since promoted is listed as not covered; a PR promoting an item whose helper drifted, and one editing a helper whose spec drifted, need fresh evidence; an implementation PR for one feature with drift in another passes; no declaration gives the same verdicts over every existing case; 300 files, a diverged history, missing or mixed `commitHash` and a head that does not match fall back; a PR that changes the fixture under a valid amendment needs fresh evidence; switching off withdraws a standing success; the count and base lock survive the status length cap. On the default branch: a full push, a proved reuse, missing reports without proof, and a green run holding an invalid pending failure, the last two opening one issue that a consumer's closer leaves alone; and the workflow file's routing and permissions for that job. Both copies of `review-gate.yml` change together. Then a dry run against Overhype.me's real PRs and runs, read only, showing a restart spared, an overlap refused, and both push shapes above.

## Implementation Steps

1. KITT PR: scripts, tests, section 9.
2. Sync the fleet. Overhype.me's declaration line goes in its sync's follow-up PR.

## Risks and Mitigations

- **A clash through shared code reaches `main`.** The check there finds it at the end of `main`'s next complete run, however long the queue makes that.
- **The declaration is one line to remove**, and the gate reads it from the base at once.

## Questions for David

Q5: answered 1 by David on 2026-12-23, which approves this plan.

## Definition of Done

The rule live in KITT and in every consumer, on in Overhype.me, and a PR there seen to keep its results across an unrelated locked-test change.
