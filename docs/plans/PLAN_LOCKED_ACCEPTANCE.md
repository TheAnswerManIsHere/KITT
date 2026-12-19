# Plan — locked acceptance tests, "the Shell" (KITT #370, change 1)

*The Shell* is KITT's molecular bonded shell: the armour that keeps what is inside intact. Plainly: the acceptance lock.

## Summary for David

1. **Problem** — Today, whether a feature does what we agreed is judged by the same agent that built it, after it has built it.
2. **What you get** — For every production-phase feature, each line of "what it should do" and "what must not change" in its approved plan becomes an automated test that uses the product the way a user would. Those tests land in their own pull request before any building starts, and each is assigned to the build step that must deliver it. From then on:
   - a build pull request cannot merge until its step's tests pass;
   - a pull request that weakens, deletes or skips a test, or stops it running, cannot merge unless Astra and the Fable assessor both agree to that exact change, recorded on the pull request (your Q2 answer).
   Overhype.me is the pilot. DojoOS gets the machinery, but nothing changes there until it opts in.
3. **What it leaves out** — Bug fixes, prototypes, display fixes and other small classes; converting features already built; DojoOS's opt-in.
4. **Questions for David** — none open. **Q4** (answered by David, 2026-12-19): speed first, unless overlaps are common. Measured over Overhype.me's last 199 merged pull requests (8–19 December): 44% merged after another merge had landed, so option 2 would have made them update and re-run. Only one of the 199 shared a test file with a pull request merged in between. So overlaps that touch tests are rare, and the answer is option 1. On the rare occasion it happens, the gate's check on every push to `main` flags any merged change to a locked test that lacks both agreements, and it opens an issue so it gets dealt with.
   The plan also comes to you because it changes merge rules shared by every repository.
5. **Answered on my recommendation** — When a plan line is a matter of taste ("a visitor wants to share it"), the test locks what can be observed, and your judgement stays where it is today, in UAT. This follows the existing UAT rule that judgement is yours.
6. **How you'll check it** — On the next Overhype.me feature you'll see an extra pull request, "Acceptance tests for …", merge before the build. Each build pull request then shows its tests passing. Until that feature has gone through, the pilot stays open on #370.
7. **Costs and risks that are yours** —
   - **Your Q2 choice, restated:** the builder can change its own pass mark when both assessors agree, and I dissented.
   - **What the lock can and can't stop:** like the review gate today, it catches mistakes, not a builder determined to get round it.
   - **Extra work per feature:** one more pull request before building starts.
   - **A broken locked test can hold other product work** until it is fixed. Fixing it needs both assessors to agree, so it waits if either can't run.
   - **The rare gap you chose to accept (Q4):** an overlapping merge could change a locked test without both agreements. It is flagged after the merge, not prevented.
   - **Overlapping work pays a re-run.** Every finished build step changes the lock, so other open pull requests must take in the latest `main` and re-run Build before they merge.

## Problem
The oracle a builder is held to is prose it interprets itself, read after it has built. Nothing executable stands between the agreed intent and the merge.

## Direction
Agreed intent becomes executable before the build, and out of the builder's ordinary reach.

## Product Intent
- PI-1: For each production-phase feature in an enabled repository, every Product Intent and Must Not Change item of its approved plan has at least one automated test that drives the product as a user would, mapped to it by id.
- PI-2: Those tests merge, in an acceptance PR, before implementation starts.
- PI-3: Each item is assigned to the implementation increment that delivers it. An increment's PR cannot merge until its items' tests, and every earlier increment's, pass.
- PI-4: Once merged, tests are locked. A PR that removes, weakens, skips or stops running a locked test fails the required Review gate, unless it carries both assessors' explicit agreement to that exact change.
- PI-5: KITT holds the rule and the lock; Overhype.me is the pilot; DojoOS is unaffected until it opts in.

## Must Not Change
- MNC-1: Prototype-phase features, bug fixes, display fixes, Trivial, Documentation, sync and registry PRs gain no ceremony.
- MNC-2: The review loop, the review gate's existing decisions, and David's authority over scope.
- MNC-3: No required check is relaxed, and no ruleset is edited.

## Settled Decisions
- Q1: 1 and Q2: 2, both David's, 2026-12-18. Q2 overrides my recommendation (only David, by label); my dissent goes into `docs/decisions.md` with the override.
- The lock's trust model is the review gate's (`review-gate.mjs` lines 17–21): it catches the builder's mistakes and outsiders' interference, not deliberate builder bypass (`agents-core.md`, *Important product principles*).
- Ruled out (KITT #370): code owners, human review tiers, a REVIEW.md, Claude Ship / Steward / Approvals, Projects with coordinator threads.

## Source-of-Truth Analysis
- **Requirements**: the approved plan's numbered PI-*n* / MNC-*n* items. `PLANS.md` gains the numbering and a per-item increment assignment, for production-phase plans.
- **Obligations**: one manifest per feature, `.agents/acceptance/<feature>.json`. It holds the plan file and the digest of each admitted plan revision; per item, the test ids, spec files, increment, and state (`pending` or `required`); and `builtThrough`, the last increment merged. The manifest is locked.
- **What is locked**: computed by `review-gate.mjs` from the manifests on the base branch. The PR's changes to that set are validated as strengthening moves or as an authorised amendment, and execution is then reconciled against the resulting obligations. A new manifest the PR adds is admitted, not trusted.
- **The locked set** is, per manifest: its spec files; the acceptance helpers it lists (an obligation's decisive assertions live only in its spec or in a listed helper); the repository's acceptance fixture that implements the obligation-step expected-failure rule and writes the results file (named in the overlay declaration); and the manifest itself. Ordinary lane selection and shared Playwright helpers stay unlocked: reconciliation catches a test that disappears.
- **Whether tests ran**: the acceptance results artifact (Playwright JSON) of the PR head's E2E Smoke run, read by the gate through the API. It is never a summary the PR's own code prints.
- **The decision**: `review-gate.mjs`, run from the default branch via `pull_request_target`, already required on every `main` (verified: Overhype.me's Protect Main ruleset requires `Review gate` and `E2E Smoke`, pinned to GitHub Actions). The lock itself needs no ruleset edit.

## Proposed Design

### States, and the one free move
- `pending`: not built yet. The runner expects the test to **fail inside its obligation step** (`test.step("<item id> obligation")`). A failure anywhere else (fixture, login, unrelated assertion), or an unexpected pass, fails the run.
- `required`: must pass.

The acceptance PR sets each item's initial state from demonstrated behaviour, not by section. A Must Not Change invariant already violated starts `pending`, and behaviour inherited from a prototype starts `required`. CI proves each initial state on that PR. The only change to a locked file that needs no agreement is a strengthening move: `pending → required`, or `builtThrough` k → k+1. Every other locked change is an *amendment*.

### Admission (the acceptance PR)
The gate checks, from the PR tree:
- the manifest names a plan committed in the same PR, at the digest in its `Oracle source:` line;
- every PI/MNC id in that plan maps to at least one test;
- every listed spec and helper exists;
- each item's increment equals the one the plan assigns it;
- the head's acceptance results show each item in its declared state.

A plan that failed the disclosure check (private path) is not in the tree. Its manifest is checked for internal completeness only, and the PR body says so.

### Delivery (each implementation PR)
In an enabled repository, a non-exempt PR that changes a product path must carry an `Oracle source:` line that resolves. One of:
- a bugfix tier, or `no plan`: delivery checks do not apply;
- a plan file that exists, whose manifest is on the base;
- a plan file that exists and has no `Acceptance lock: required` header. This covers plans approved before activation, which carry no header. Every plan written under the new `PLANS.md` template carries it.

A missing line, a plan file that does not exist, or a plan marked `Acceptance lock: required` with no admitted manifest fails. Phased features cite the parent's plan file, as they already do. A private-path plan resolves through its manifest's `private` entry.

A PR resolving to a manifest must cite a digest the manifest has admitted. A plan revision David approves mid-build (a new digest, same file) is first admitted by a revised acceptance PR, which maps and tests the changed obligations. Until then, PRs citing the new digest fail, and the old coverage is never inherited silently. Existing locked obligations keep their amendment protection. A PR resolving to a manifest must also carry `Acceptance: <feature> increment <k>`. It must have k = base `builtThrough` + 1, and must set `builtThrough: k` with every item of increment ≤ k `required`. The gate checks the head's results, and those items must pass. A PR citing such a plan without the line fails. Items of later increments, and other features' items, stay `pending` and are unaffected. Increments are assigned in the locked manifest, so moving an item to a later increment is an amendment.

### Execution evidence
For any non-exempt PR in an enabled repository that changes a product path (globs from the overlay declaration) or `.agents/acceptance/**`, the gate requires the head's acceptance results artifact. It compares every manifest test id with the reported results. A test that is missing, skipped, interrupted or not in its expected state fails the status. In Overhype.me:
- `.agents/acceptance/**` is added to the classifier's heavy paths, so manifest changes run E2E Smoke;
- an `acceptance` job under the E2E Smoke aggregator writes the results artifact;
- a permanent canary spec keeps the job non-empty before the first feature and after the demonstration.

Ordinary lane maintenance stays unlocked; the gate's reconciliation catches any coverage it drops.

### Amendments
The gate requires two comments, `## Astra — acceptance amendment` and `## Fable — acceptance amendment`. Each must:
- be **posted by the repository owner's account**, the builder's established identity, which the gate takes from the event payload (outsiders on a public repo cannot supply one);
- carry `Assessed at <head sha>, locked diff <sha256>` and `Verdict: agree`.

Both must match the current head and locked-diff hash. A disagreement, a failed dispatch, a missing comment or a stale hash fails the status, and David's review-gate waiver does not open the lock.

`review-proxy.mjs --acceptance-amendment` computes the locked diff and its hash with the gate's own function. It records them in the dispatch package, and renders the header from that package record. It refuses to render if the tree or hash changed since dispatch. A change to what a plan item *means* is scope, and stays David's: the brief tells both assessors to refuse such a change and route it to him.

### When the gate runs
- On every existing trigger.
- **On Build completion** (`workflow_run`), for the PR that run belongs to. While the head's Build run is outstanding, the gate posts `pending: waiting for acceptance evidence`. On completion it picks the run and attempt for the current head, refuses stale, failed or incomplete evidence, and a rerun recovers by itself.
- **On every push to `main`.** The gate computes the hash of the locked set. If it changed, the first thing it does is set every open PR's status to `pending`, then it re-evaluates each one.

### Merge baseline: evidence must have run the current lock
- **The evidence names what it tested.** The locked acceptance fixture writes into the results file the hash of the locked set in the merge revision Playwright actually exercised (building on Overhype.me's tested-tree record, `build.yml` 1067–1096, `scripts/ci-reuse.mjs`, whose identical-tree reuse is kept).
- **The gate compares** that hash with the locked set the PR would produce against the current base. A mismatch withdraws success. Re-evaluating or re-running the old Build cannot fix it, because a rerun keeps the original merge commit. Only a fresh Build on an updated merge revision can, and the builder gets one by merging `main` in.
- **Each success names the base lock it was decided against** (base lock hash in the status description), separately from the resulting set the artifact proves. **Close-out step 1 compares that base lock with `main`'s current lock before every merge**, whoever merges. A mismatch, or a gate run that has not yet posted after a lock change, holds the merge until current evidence is in.
- The lock hash covers the whole locked set, strengthening moves included. So every merged increment makes other open PRs' evidence stale, and they re-run Build before merging. The Summary names this cost.
- **Main** runs the acceptance job on every push that changes the locked set or a product path, through the existing main-health job. That catches a regression after a merge. It cannot show that a change to a locked file was authorised.
- **What remains (Q4: 1).** Two ordinary paths can still land a change to a newly locked test with neither agreement. A manual merge can race a lock change after its live comparison, and a self-merging display fix can merge on a stale success (display fixes may update a test). Measured over Overhype.me's last 199 merged PRs: 87 merged behind `main`, and one shared a test file with an intervening merge. So the path is rare, and David chose speed (2026-12-19). **After-merge audit:** on every push to `main`, the gate checks the merged commit's changes to the locked set as it stood on the parent commit. A change that is not a strengthening move and has no valid amendment evidence on its PR opens an issue labelled `acceptance-lock: unauthorised change`, naming the PR and the test. The fix, a revert or an amendment, goes through the normal path.

### Activation
The rule and the gate code ship to every consumer, but act only where the overlay declares *Acceptance lock: enabled* with its product globs and runner job. Overhype.me declares it; DojoOS does not yet, so delivery changes nothing there.

## Data Model and Migration Impact
None in any product database.

## Admin/User UX Impact
None for users. For David: one extra PR per feature, and a merge-report line.

## Security, Permissions, and Validation
The gate reads through the API and writes one status, from default-branch code; it gains `actions: read` to fetch the results artifact, and `issues: write` for the after-merge audit's issue. Amendment evidence is accepted only from the owner's account.

## Testing Plan
`core/scripts/__tests__/review-gate.test.mjs` gets table cases against a synthetic base, PR, comments and results artifact:
- **admission:** complete coverage, a missing id, a missing spec, a wrong digest, the private path;
- **delivery:** a correct increment; an omitted behaviour **without** promotion (fails); a promotion without the behaviour (fails); a skipped increment (fails); a citing PR without the Acceptance line (fails); a product PR with no `Oracle source:` line, or a mistyped plan file (fails); a new-template plan without a manifest (fails); a pre-activation plan and a bugfix tier (both pass); an unrelated PR and a later increment (both pass);
- **locked changes:** an edited assertion, a deleted spec, a mapping dropped, a weakened listed helper, a changed acceptance fixture, `required → pending`, an increment moved later (each fails); the same on a Trivial-class and on a waived PR (fails); the base-derived set with an authorised removal reconciling against the resulting manifest (passes);
- **execution:** missing, skipped and interrupted results, a failure outside the obligation step, an unrelated error inside a pending test, evidence from only one of the parallel and serial Playwright invocations, a manifest-only change (each fails); a gate run before Build completes (pending), then after completion (decided); a superseded head, a failed run, and a recovered rerun;
- **amendments:**
  - two valid agreements (passes);
  - an outsider's comment, a stale hash, an agreement then a refusal, one missing, and a failed dispatch (each fails);
  - Trivial-class and waived PRs editing a locked file (both fail);
- **audit:** a merged unauthorised change to the parent's locked set opens one issue, and a strengthening move or an authorised amendment opens none;
- **baseline:** evidence tested against an old locked set is refused, including after a gate re-evaluation and after a rerun of the old Build, and recovers after a base merge; a base change outside the locked set needs no new Build; a success whose base lock differs from `main`'s is held by the close-out comparison, including when the push-triggered run is delayed; a promoting increment makes other PRs' evidence stale; a spec-only amendment on `main` changes the lock hash;
- **revised acceptance PR:** it can introduce a new digest and its obligations without that digest on the base and without advancing `builtThrough`, and implementation then uses the current revision;
- **plan revision:** a same-filename revision adding a requirement makes the old manifest insufficient until the revised acceptance PR admits it;
- **ordering:** the new triggers run in the same per-PR concurrency group as ordinary events (the PR number resolved from the `workflow_run` and `push` payloads); two Build completions close together, and a base change during an evaluation, each reach the right decision unaided.

`review-proxy` tests cover the amendment package, the binding, and the refusal to render stale answers. The Overhype.me demonstration runs on a throwaway branch against a synthetic feature:
- the acceptance PR merges;
- an implementation PR without the behaviour is red, without and with promotion; with both it is green;
- an unrelated PR stays green;
- two overlapping PRs are handled;
- an overlapping pair with an amended assertion under the same test id: the old evidence and its rerun are refused, and fresh evidence recovers;
- a delayed re-evaluation: another session's close-out recognises the old success as stale;
- an ordinary promoting increment merged while another PR has auto-merge armed: the outcome is recorded, and the audit runs;
- a helper admitted to the lock while a green PR edits it in a way the suite still passes: the PR merges, and the after-merge audit opens its issue;
- one genuine two-assessor amendment is made;
- the synthetic feature is then removed through an amendment.

## Implementation Steps
- **Phase 1 (KITT):**
  - the gate, proxy and tests;
  - the `PLANS.md` numbering and increments;
  - the rule in `planning-contract.md`, the `plan-review-loop` close-out (an acceptance PR before implementation), `working-modes.md` and `close-out` step 1;
  - the overlay declaration;
  - the gate workflow's push trigger;
  - the `docs/decisions.md` entry with the Q2 override and dissent;
  - the prose sweep and the manual chapter.
  Standard loop, full assessment, weighed as merge machinery. Then sync.
- **Phase 2 (Overhype.me):** the overlay declaration, the classifier's heavy paths, the `acceptance` job with its canary, the demonstration and its removal. Standard loop.
- **Readiness** is recorded on #370 after Phase 2. The pilot stays open there until the next real production-phase feature has used it. No feature is invented to close it.

## Risks and Mitigations
- **The builder writes the tests too.** The acceptance PR gets the full review loop before anything is built, and faithfulness to the plan is judged there.
- **A broken locked test blocks unrelated work.** It is repaired by amendment, which needs both assessors; if they cannot run, the review gate's outage path applies and David is told.
- **Artifact or API unavailability.** The gate fails closed and says why; a re-run after recovery re-evaluates.

## Questions for David
- **Q4** — answered by David 2026-12-19. His rule: if overlaps are common, option 2; if rare, option 1, dealing with the rare case when it happens. Measured: 1 of 199 recent merged PRs shared a test file with an intervening merge. Option 1, plus the after-merge audit. Astra's recommendation was 2.

The start test's second line also fails, because this changes merge machinery shared by every repository.

## Completion of a feature
A feature is not complete, and its plan-done line is not written, while any manifest item is still `pending`.

## Definition of Done
- Both phases merged on reviewed heads, and Phase 1 synced.
- Every Testing Plan case green.
- The demonstration ran and was removed, with its PR links on #370.
- Readiness recorded on #370, with the real-feature pilot still open there.
