# Who notices when the app gets harder to change?

Give an app reviewer four weekly chances to find a problem across PRs before the owner has to. The replay below would have raised a specific lesson-state question on 27 November, four calendar days before [#594](https://github.com/David-Ernstsson/Davio/issues/594), while dismissing another fast-growing file. Try one investigation at most per pass, report only, then stop and judge the benefit on [#869](https://github.com/David-Ernstsson/Davio/issues/869). This is the operating decision and reusable brief for [#1184](https://github.com/David-Ernstsson/Davio/issues/1184) and [#865](https://github.com/David-Ernstsson/Davio/issues/865). **Nothing is scheduled.** Starting requires separate owner approval of the cost and confirmation that spending can be limited.

## What the reviewer could have seen

Take [21 November](https://github.com/David-Ernstsson/Davio/commit/c4b56db7) as the starting inventory. At [27 November](https://github.com/David-Ernstsson/Davio/commit/6aed1e02) compare physical lines with `git diff --numstat c4b56db7 6aed1e02` and count touches per path with `git rev-list --count --no-merges c4b56db7..6aed1e02 -- <path>`. This first comparison uses only the two trees and intervening history.

**Sample finding · lesson builder to investigate.** [Sitting.tsx](https://github.com/David-Ernstsson/Davio/blob/6aed1e02/src/app/Sitting.tsx#L162-L172) grew from 1,049 to 1,268 lines in 17 touches. It mirrors play and viewport in refs. To change leave behaviour a builder has to reconcile [timer cleanup](https://github.com/David-Ernstsson/Davio/blob/6aed1e02/src/app/Sitting.tsx#L215-L230) with [two delayed updates](https://github.com/David-Ernstsson/Davio/blob/6aed1e02/src/app/Sitting.tsx#L411-L460). A judge reply checks controller and question identity. A pair timer accepts whatever play is current after 700 ms and relies on cancellation elsewhere. Trace who owns cancellation before changing either. Hold the clock, leave during the hold, resume and release the old callback. Verify that only the intended question can be accepted, including normal completion. An independent reviewer should repeat the interruption and compare the number of places that must coordinate cancellation before and after. This is a maintenance cost with a testable risk. No stale acceptance was demonstrated.

**Dismiss.** [worlds.ts](https://github.com/David-Ernstsson/Davio/blob/6aed1e02/src/app/worlds.ts) grew from 415 to 589 lines in six touches, faster proportionally. Its selectors take a record and its updates return one. No competing writer or delayed mutation emerged. A large static table would also pass this test.

This is the first actionable comparison sampled, with cases chosen in hindsight. The [owner noticed first](https://github.com/David-Ernstsson/Davio/issues/865#issuecomment-7550882682). We cannot date that discovery from the issue opening on 1 December or claim a live win. The later count of 13 out of 42 sessions reading over 15,000 characters in one read supports looking at context cost. It played no part in selection.

## Baselines to reuse

**Comments.** Replaying today's [parser](../../src/app/comment-count.mjs) over tracked blobs in each tree using its source exclusions gives the following weighted lines / nonblank lines. Count each started 120 characters of comment per line. This measures reading volume imperfectly and says nothing about billing.

| Tree | Weighted share |
| --- | --- |
| 21 Nov · c4b56db7 | 3,596 / 17,996 · 20.0% |
| 27 Nov · 6aed1e02 | 5,432 / 23,513 · 23.1% |
| [1 Dec](https://github.com/David-Ernstsson/Davio/commit/f0727a69) | 6,747 / 29,984 · 22.5% |
| [5 Dec](https://github.com/David-Ernstsson/Davio/commit/72256c57) | 7,625 / 28,385 · 26.9% |
| [16 Dec · trial baseline](https://github.com/David-Ernstsson/Davio/pull/1186) | 5,276 / 33,724 · 15.6% across 325 files, 164 above 15% |

27 November warrants sampling. For example, keep the reason an unchecked answer gives no evidence in Sitting. The next dip and December rebound show why to check the denominator and inspect changes before acting. Keep the [#838 matched survey and quota failures](https://github.com/David-Ernstsson/Davio/issues/838#issuecomment-7753200631) separate. At one month compare against 16 December even if scheduling slips. Review renewed growth, lost rationale and rework under [§9](../code-standards.md#9-comments). Recommend retaining advisory review unless repeated avoidable growth survives it. Test any proposed replacement on useful comments before seeking approval.

**Checks.** The [stored 14 December run](https://github.com/David-Ernstsson/Davio/blob/c27d1aa466ecf9947f23671baa69d9c9135bba91/scripts/health-runs.json) at a7802e18 and [15 December nightly](https://github.com/David-Ernstsson/Davio/blob/7d95eb8a162bee49a59495b87d5da9b80cd77f52/test-times.json) at c3b4c4e1 both report Linux x64, four 2.30 GHz Xeon CPUs and Node 24.22.3. App-unit went from 7.051 s for 1,090 tests to 7.448 s for 1,158, about 6.5 ms/test both times. Count a repeated SHA once. Cache state is unknown. Neither sample contains journey phases. Start a fresh series after the runner change in #1186.

The [old hour-long suite](https://github.com/David-Ernstsson/Davio/issues/865) lacks matched phase history here. Today [#1186](https://github.com/David-Ernstsson/Davio/pull/1186) took 52m38s, about 48m44s waiting for the [shared slot](../../scripts/check-slots.mjs) and 3m54s executing. If repeated, investigate contention first. [#1185](https://github.com/David-Ernstsson/Davio/pull/1185) included two extra journeys in 339 s with a 42 s export. Comparing those totals would misdiagnose the delay.

### New paths under the comment trial

The 16 December table entry covers the whole tree. For a separate comparison, take the paths in `c5704f64` absent at the [#837 merge](https://github.com/David-Ernstsson/Davio/pull/837) (`a3beda93`) within the same parser scope. The 90 new paths contained 744 weighted comment lines / 6,969 nonblank lines (10.7%). Moves and splits can carry old text into new paths, so these figures cannot tell us how much was newly written.

Using the [historical new-file allowance](https://github.com/David-Ernstsson/Davio/blob/c5704f64/src/app/comments.test.ts) of `max(5, floor(0.15 × nonblank lines))` for all 90 files at `c5704f64`, 21 matched it exactly and none exceeded it. In 25 files comments exceeded 15% but fit within the five-line minimum. These groups overlap. The old check also had individual limits. For example, `teaserRules.ts` matched the formula at five but had a recorded limit of seven.

At one month, repeat the path difference from the [#1186 merge](https://github.com/David-Ernstsson/Davio/pull/1186) (`c27d1aa4`) to the reviewed master SHA. Use the same parser, exclusions and uniform allowance on the ending blobs. Record the SHA, path count, weighted totals and share, both group counts and any paths above the allowance. Compare proportions with the 90 paths above and inspect moves or splits before attributing a change to advisory review. The allowance is for comparison only.

## Weekly brief for the app reviewer

1. Read the previous #869 entry and outstanding outcomes. Compare master since that SHA (first week, past seven days). Use git, existing PR output, [nightly timings and available health reports](../agents/working-notes.md#checks). Record gaps. The [c5704f64 inventory](https://github.com/David-Ernstsson/Davio/issues/869) had 7 files over 400 lines, 8 functions over 150, 40 over complexity 15, 139 state findings and zero cycles. Compare only like rules. Keep existing function, ref and dependency checks.
2. Rank growth with frequent edits, complexity, callers changing together or repeated fixes. Two writers to one small state can outrank them all. Include one untouched area in the shortlist, rotating through progress, audio, checks and instructions. Check comment totals with the same parser if available and sample a changed comment. Check existing tickets, owner reports and the [night loop](https://github.com/David-Ernstsson/Davio-content/blob/master/docs/agents/night-loop.md) for prior discovery. Examine **one** strongest new case at most. Drop it if there is no concrete failure path or recurring cost.
3. Use the relevant comparison below. Builders establish it during normal work and reviewers check it against the implementation under the [standards](../code-standards.md). No extra PR form.

| Concern | What to compare and preserve |
| --- | --- |
| State | Name the writer, transitions and interruption guarantees. Design shared ownership across features together before extracting helpers. |
| Checks | Separate queue, install, build, unit, journeys and retries. Match machine, Node, cache, flags, sizes and workload. If the same phase stays slower for two comparable observations, identify the unique failure each expensive test catches. Demonstrate equivalent failure detection before moving it to a cheaper level. Keep browser and device protection where needed. |
| Phone | For [long passages](https://github.com/David-Ernstsson/Davio/issues/576), compare repeated scrolls on the same handset, build mode, passage and warm state across revisions. Record slow frames and response delay when available. Web journey time cannot establish a phone regression. |
| Agent work | Compare task usage if available, otherwise repeated reads, characters and corrective turns. For a migration rediscovered by independent sessions, try one command, diagnostic or link at point of use. Have a fresh session repeat the original task. Remove stale advice or a rule that saves no work. Check requirements such as native keyboard behaviour before unifying patterns. |

4. Leave **one comment** on #869. Include week, SHAs, scope and omissions, compact measurements above with links, earliest source/date (owner, routine, pilot, other or unknown), concern or none, proposed owner and verification, prior outcomes, elapsed time and usage or unknown. Copy key numbers because [nightly history is overwritten](../agents/working-notes.md#checks). No snapshots or logs in git.
5. The app lead deduplicates and routes confirmed work through [normal tickets and independent PR review](../pr-review.md). A fixer supplies before/after evidence and a reviewer verifies behaviour and cost. The next pass checks recurrence. Send the owner a recommendation for product, investment, weaker coverage, raised limits or loop changes. Leave routine repairs with the team. No automatic fixes or changes to shared routines.

## Cost and exit

Propose four isolated subscription sessions, one per week, no retries, subagents, installs, full health runs, check runs or paid API/overage. **Zero incremental model spend allowed.** Stop at ten elapsed minutes per pass including reporting (40 minutes total). Allow one Markdown comment up to 2 KiB per pass (8 KiB payload total). These are proposed limits, unenforced here. Before scheduling, confirm subscription capacity and cost approval with the owner. Stay unscheduled unless the runner can enforce the timeout and disable paid fallback. Stop on exhaustion or loss of controls.

The [November transcript study](https://github.com/David-Ernstsson/Davio-content/blob/6387a6136c9de2505443bfd48c3056b9527ea7d2/docs/research/session-token-cost-805.md#L51-L56) found medians of 18 calls and 110k peak context in 40 other sessions in Davio-content. Four median-sized sessions suggest 72 calls. Peak context is per session. Actual model usage, subscription draw and duration here are unknown. Repairs are outside this allowance. One could add a builder (study median 88 calls), independent review and a local check like #1186, plus any device work or rework. Estimate separately before committing material resources.

Stop after four passes. The lead totals independent discoveries, owner-first misses, false alarms, duplicates, regressions, time and usage including triage and repairs. Divide cost by independently verified useful interventions only when measurable and nonzero. Continue only with approval if at least one new early discovery produced a verified benefit worth more than the work. Revise and reprice if a specific gap explains misses or noise. Otherwise retire, including after four quiet weeks. Keep #869 open through evaluation. Only a separately approved scheduling ticket and tickets for demonstrated problems need follow. Any shared implementation belongs in Davio-content.
