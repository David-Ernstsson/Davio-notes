# App reading cost: what a fresh agent reads for a typical app task (#1264)

Research for [#1264](https://github.com/David-Ernstsson/Davio/issues/1264), 18 December 2026, master `ba07eb29`. It repeats section 6 of the Studio review ([Davio-content#1675](https://github.com/David-Ernstsson/Davio-content/issues/1675), report in draft [Davio-content#1764](https://github.com/David-Ernstsson/Davio-content/pull/1764)) on the learner app, so the numbers compare.

**[O]** is observed: counted from git, GitHub or the session logs. **[E]** is an estimate, with its method. Tokens are given as a range from characters ÷ 4 (low) to characters ÷ 3.06 (high).

## Answer

- **The app's sessions start 13k tokens heavier than Studio's, on the same PC in the same week [O].** From 8 to 14 December the median first call was 71.3k in Davio against 58.4k in Davio-content. The start load is 36% of all tokens processed in app sessions [O].
- **The cause is the tool list [O].** An app session's first request carries 57 tools (119,885 characters) against Davio-content's 43 (84,707). The extra tools are the ones Davio-content's `.claude/settings.json` denies. Davio has no such file, and app sessions call those tools 26 times in 28,115 tool calls.
- **Docs are a small share of spend, as in Studio.** Docs are 3.8–5.0% of app spend [E], against Studio's 3–4%. Code search, file dumps and reads of code are 47% of tool output [O], against Studio's 54%.
- **The README is 0.30–0.40% of spend [E].** Agents opened it with Read 4 times in 114 transcripts, each time a slice, and grepped it 219 times [O]. Splitting it saves about a fifth of a percent.
- **Three docs cost more than the README:** the product-experience records (1.0–1.3%), `working-notes.md` (0.9–1.2%) and `code-standards.md` (0.6–0.8%) [E]. Working notes reach 214 of 342 transcripts [O].
- **#1263 should give way.** The first cut is a `.claude/settings.json` for Davio like Davio-content's. It is about 4.5% of spend [E], one file, and it is checked with one session. Second, fewer and lighter contexts per task, which is a session-model change. Then a short must-read card for working notes. Then one sentence per line in the long product-experience records and the README. The README split, if kept, should shrink to that: wrap its long lines and move rules restated from product-experience records back to them.

## Method

The steps are those of the Studio report, section 6 ("Repeating the method"). The scripts were throwaway Python and were not kept.

- **Session logs [O].** Local Claude Code transcripts under `%USERPROFILE%\.claude\projects\`, every folder for a Davio checkout or worktree (63 folders). Usage is summed once per message id, and tool output is counted once per tool call.
  - **Start load:** the context size of a transcript's first call.
  - **Fresh:** input plus cache-creation tokens.
  - **Processed:** context size summed over every call.
  - Only totals are reported here.
- **Window.** Transcripts modified since 19 October. The oldest record is from 22 November, so the logs cover 22 November to 18 December. That is 342 transcripts: 220 sessions, 122 subagents and 23,039 calls.
- **Excluded.** The #1675 Studio investigation ran from the Davio folder and was taken out of every figure: one session and its 10 subagents.
- **Carry.** How many later calls a piece of tool output stays in context. It is counted from the output to the end of the transcript, or to the first call whose context is under half the previous one (a compaction).
- **Spend.** Priced against input = 1: cache read 0.1, cache write 1.25, output 5. A doc's share of spend is its tokens × 1.25 for the write, plus its tokens × carry × 0.1 for the reads.
- **Docs.** A doc read is a Read of the file, or a shell or Grep call that names it. When one call names two docs, its output is split between them. `git diff` and `git log` output is left out, as in Studio's figure; it would add about a quarter (all docs 4.8–6.3%, the README 0.43–0.56%).
- **Tasks.** The `gitBranch` field follows the orchestrator's shared checkout, so subagents were matched to a task by their `.meta.json` description and the ticket their first message names. Only the numbers and descriptions were read.
- **Static sizes [O].** Measured with `git show <base>:<path>` at each PR's base commit.

## Where app tokens go

| Measure | Davio app | Studio (#1675) |
| --- | ---: | ---: |
| Session first call, median [O] | 71.4k (p10 69.5k, p90 77.2k; n = 220); 71.3k for 8–14 Dec (n = 111) | 56.0k; 58.4k for 8–14 Dec [O, same PC] |
| Subagent first call, median [O] | 45.6k (n = 122); 44.5k for 8–14 Dec (n = 12) | 33.9k; 35.5k for 8–14 Dec |
| Start load as a share of processed [O] | 36% of 4.19 billion | 42% of 8.5 billion |
| Spend by token kind [O counts, E prices] | cache reads 69%, cache writes 17%, output 14% | 64%, 20%, 16% |
| Calls a tool output stays in context, mean [O] | 54 | 32 |
| Tool output: code search 19%, dumps (`cat`, `sed`) 16%, Read of code and tests 12% [O] | **47%** | 54% |
| Tool output: Read of docs [O] | 3.7% | 16% |
| Tool output: shell or Grep calls that name a doc [O] | 12.4% | 3% |
| Tool output: test and check output, `git diff` and `log`, `gh` [O] | 13%, 13%, 8% | 2%, 9%, 6% |
| Docs as a share of spend, without `git` output [E] | **3.8–5.0%** | 3–4% |

App agents grep docs rather than read them. App output also stays in context longer, because app sessions run to a larger context before compacting (peak median 181k). 17% of app sessions peak above 250k tokens; Davio-content caps its sessions there with `autoCompactWindow`, and Davio does not. So a token read early in an app session costs about 54 processed tokens, not 32. 10k tokens not read early save about 0.5M processed.

### The start load

What the repository puts in the start load is small. `AGENTS.md` is 5,535 characters, the memory index 242 and the four app skills' descriptions about 760. Together they are about 6.5k characters, or 1.6–2.1k tokens of the 71k [O sizes, E tokens]. The rest is the desktop app's instructions and tool definitions.

The 13k gap to Davio-content is not repository text: Davio's instructions are shorter. It is the tool list and the skill list, read from the first request of each session from 8 to 14 December [O]:

| First request | Davio | Davio-content |
| --- | ---: | ---: |
| Tools | 57, 119,885 characters | 43, 84,707 characters |
| Skill list | 21.3k characters | 10.8k characters |
| Repository instructions | 5.8k characters | 18.4k characters |
| System prompt | 34.8k characters | 34.2k characters |

The net is 33–38k characters, about 9–12k tokens. The tools only Davio sessions carry are those Davio-content's `.claude/settings.json` denies: the Artifact tools (the `Artifact` tool alone is 37.5k characters, present in 31% of app sessions), plugin and skill suggestions, `ScheduleWakeup`, and the visualize and terminal servers. The file also turns off three artifact skills and dataviz, sets a smaller skill-list budget and caps the context at 250k. App sessions called those tools 26 times in 28,115 tool calls: `ScheduleWakeup` 18, artifacts 5 and terminal 3 [O]. Both repositories' sessions ran in the desktop app, mostly on Opus 5.5, with no start hook adding context. The tool-list, skill-list, prompt and model figures were measured by the review and the tool counts checked again here.

Davio-content added its denies in #809 on 19 November. Its start fell from 72.6k to 56k around then, but `AGENTS.md` also changed, so that fall is not a controlled measure.

### Docs

Every doc that cost more than 0.1% of spend, over the 342 transcripts:

| Doc | Transcripts | Read / grep / dump calls | Characters | Carry | Share of spend [E] |
| --- | ---: | --- | ---: | ---: | ---: |
| `docs/product-experience/*` | 127 | 148 / 490 / 205 | 3.61M | 51 | 1.0–1.3% |
| `docs/agents/working-notes.md` | 214 | 76 / 54 / 129 | 2.86M | 67 | 0.9–1.2% |
| `docs/code-standards.md` | 134 | 26 / 144 / 87 | 1.75M | 75 | 0.6–0.8% |
| `src/app/README.md` | 114 | **4** / 219 / 69 | 1.08M | 55 | **0.30–0.40%** |
| `docs/pr-review.md` | 168 | 20 / 196 / 119 | 1.05M | 47 | 0.26–0.34% |
| `.scratch`, ADRs, `FINDINGS-*`, `NARRATION.md`, `PHONE-CHECKLIST.md`, skills | 33–50 each | mostly grep | 0.4–0.5M each | 29–48 | 0.08–0.17% each |
| `CONTEXT.md`, `AGENTS.md`, session model | 34–52 each | mostly grep | 0.2–0.3M each | 58–67 | 0.06–0.13% each |
| **All docs** | | | 13.1M | | **3.8–5.0%** |

`git diff` and `git log` output that names a doc adds 4.3M characters more, a quarter of it the README's: its diffs carry about 40% of its cost.

The four docs every task meets, at master:

| Doc | Words | Characters | How a task reaches it |
| --- | ---: | ---: | --- |
| `src/app/README.md` | 17,650 | 113,873 | Only through its `#checks` anchor (10.7k characters), from code standards, PR review and working notes. 471 lines, average 239 characters; 3 lines over 2,000 |
| `docs/product-experience/sitting.md` | 17,747 | 113,778 | Linked from `AGENTS.md` for play. As large as the README |
| `docs/code-standards.md` | 6,527 | 39,737 | `AGENTS.md`: code is written to it and reviewed against it |
| `docs/agents/working-notes.md` | 2,625 | 17,019 | `AGENTS.md`: read before the first shell command. Most of it is pnpm stores, phone builds and a new PC. Read or dumped before the first shell call in 142 of 342 transcripts [O, review] |

The README is edited by 124 of 649 merged PRs [O]. Agents meet it mostly as a grep hit or in a diff, where one hit prints a whole table cell of up to 2,105 characters. Its 4 Reads each took a slice of 10–120 lines; none read it whole.

## Four tasks

**Choosing.** There were 649 PRs merged from 19 October to 18 December, each tagged by the paths it touches and counted once [O]:

| Kind | PRs | With a local log |
| --- | ---: | ---: |
| Sitting, lesson or Practice | 142 | 47 |
| Other: archived prototypes, design pictures, `src/web` | 136 | — |
| World, Explore or another screen | 120 | 45 |
| Check, journey or script | 71 | 20 |
| Docs only | 67 | — |
| Packages (mostly #942's comment trims) | 57 | 4 |
| Davio Test tester tool or worker | 43 | 7 |
| Night fix | 13 | 3 |

The traced tasks are a recent typical PR of each of the four app kinds that recur, each with local logs:

1. **Sitting fix:** [#1079](https://github.com/David-Ernstsson/Davio/pull/1079), two narrator faults, 2 files, +43/−2. It was built in one session and reviewed in a second; there was no orchestrator.
2. **Explore and World screen:** [#1248](https://github.com/David-Ernstsson/Davio/pull/1248), Explore keeps the level with no next place, 20 files, +118/−75. It had a builder subagent and a reviewer subagent, under an orchestrator that served two tickets.
3. **Tester tool:** [#1215](https://github.com/David-Ernstsson/Davio/pull/1215), Davio Test's Tools laid over the lesson title, 5 files, +14/−5. It had a builder and a reviewer, under an orchestrator that served five tickets.
4. **Night-loop repair:** [#1213](https://github.com/David-Ernstsson/Davio/pull/1213), the night review's #1212, 5 files, +90/−9. The cloud night fixer opened it; a local finisher and reviewer repaired it. It stands in for the check and journey kind, since it is the repair the nightly loop leads to.

**Matching logs.** The `gitBranch` field in the logs follows the orchestrator's shared checkout, not the subagent's work. So subagents were matched by the ticket or PR their first message names; only the numbers were read. Orchestrator cost is shown apart and split evenly over the tickets it served [E].

### Totals per task

The estimate excludes the start load; the observed figures include it.

| Task | Docs | Find the rule | Make | Verify and review | **Estimate, fresh** | Observed [O] |
| --- | --- | --- | --- | --- | --- | --- |
| 1 Sitting fix #1079 | 10–63k | 2–22k | 2–41k | 28–36k | **41–161k** | 2 sessions, 67 calls, 177k fresh (37k own output), **7.7M processed**; 71k start each; 62% of processed is start load |
| 2 Screen #1248 | 29–137k | 1–10k | 20–71k | 58–76k | **108–294k** | 2 subagents, 128 calls, 347k fresh (75k output), **19.2M processed**; orchestrator share about 5.0M [E] |
| 3 Tester tool #1215 | 14–114k | 1–16k | 3–6k | 30–39k | **48–175k** | 2 subagents, 91 calls, 336k fresh (45k output), **10.3M processed**; orchestrator share about 2.9M [E] |
| 4 Night repair #1213 | 10–66k | 1–5k | 4–51k | 33–43k | **48–165k** | local part: 2 subagents, 56 calls, 215k fresh, **5.0M processed**. Cloud fixer and night reviewer not covered |

Studio's traced tasks were 5.5–35.8M processed. App tasks cost the same order.

Observed fresh is above the high estimate in all four tasks. It counts what the estimate leaves out: the start load, each context's brief, and context written to the cache again after a pause, such as a 28-minute check [E].

**What the processed tokens were [E]** (tool output × calls carried, at 3.5 characters per token):

| Task | Start load | Docs | of which README | Code read and searched | Checks | `git` and `gh` | Own output, briefs, rest |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 #1079 | 62% | 7% | 0% | 10% | 0.3% | 3% | 17% |
| 2 #1248 | 31% | 4% | 1.2% | 23% | 2.6% | 6% | 32% |
| 3 #1215 | 40% | 13% | 2.3% | 4% | 5% | 3% | 33% |
| 4 #1213 | 51% | 9% | 0% | 11% | 0.4% | 4% | 25% |

The two orchestrators were 81 and 113 calls, 55–56% start load. `git diff`, `git log` and `gh` output was 36–37% of their processed tokens, against 3–6% for the builders [E].

### Task notes

How the ranges were built:

- **Docs low:** the sections a task needs, and the edited lines of docs in the diff.
- **Docs high:** every linked doc whole.
- **Make low:** code hunks with ±10 lines of context, plus the lines written.
- **Make high:** the changed code files whole.
- **Verify and review:** observed check output plus the reviewer's whole tool output.

**1 Sitting fix #1079** (base `e5355a87`).

- **Docs:** low is working notes 15.9k characters, code standards sections about 10k, PR review 2.9k and sitting "Reading on" 9.7k. High adds code standards whole (39.2k), `sitting.md` whole (109.1k), learning philosophy (11.3k), session model and README Checks.
- **Observed reads:** the builder read working notes and code standards (30k characters). The reviewer grepped `sitting.md` (21k) and code standards (17k). Neither opened the README.
- **The rule:** it lives in `narrator.ts` and is restated in `sitting.md` and three narration mockups.
- **Checks:** `pr:check` passed once in 301 s, with no reruns [O, PR body].
- **After merge:** `narrator.ts` was changed by 9 more PRs in the next three days, 8 of them Codex's. One was the night repair #1213, task 4. Whether #1079 caused #1212 was not traced.

**2 Screen #1248** (base `f818abd0`).

- **The rule:** "the level stays in its spot when there is no next place" lives in `nextPlaceRules.ts`. The PR also edited it in place in six docs: `explore-flow.md`, `world.md`, `screen-consistency.md`, `progress-unlock.md`, the README and `PHONE-CHECKLIST.md`. Their edited lines alone are 42.5k characters of diff, because each paragraph is one line. Those six docs are 337k characters whole.
- **Observed reads:** the builder read code (56k characters) and product-experience sections (30k), and 0.7k of the README. The reviewer read working notes, `CONTEXT.md`, code standards, voice and PR review (48k).
- **Checks:** the builder ran `app:check --only=world` three times (104–180 s) and `app:static` twice. The orchestrator ran the full `pr:check` twice [O].
- **After merge:** four later PRs touched the same files within a day (#1250, #1251, #1259, #1260). They are new work, not repairs.

**3 Tester tool #1215** (base `f54c109c`).

- **The change:** 17 changed lines of code in `LessonHeader.tsx` and `sittingTools.ts`. The rule is restated in the README's "Davio Test build" section, which is 24.4k characters and was edited by one line.
- **Observed reads:** docs were 42% of the task's tool output. The builder read PR review, code standards, working notes and the README (19k characters of README between the two contexts).
- **Checks:** `pr:check -- --also=lesson-rules` ran in 1,708 s, plus throwaway harness scripts to measure the overlay at two sizes. Check output was 39k characters [O].
- **Cost:** 10.3M processed plus the orchestrator's share, for 17 changed lines of code. The Sitting fix #1079, a change of similar size with no orchestrator, was 7.7M.

**4 Night repair #1213** (base `f54c109c`).

- **Rule and review:** the rule lives in `narrator.ts`. The review found that the opening decision was untested, and the repair moved it into the narrator with three tests. 6 commits.
- **Checks:** `pr:check -- --also=lesson-rules` ran in 830 s [O].
- **Not covered:** the cloud night reviewer and fixer, which read Davio-content's night-loop doc (25.8k characters) and Davio's working notes [E].

### Check reruns and nightly repairs

- From 19 October to 18 December the night loop opened 2 `nightly-red`, 5 `nightly-flaky` and 8 `nightly-review` issues [O].
- None of the five flaky issues is about the narrator, Explore's level or the lesson header [O, titles].
- One review issue, #1212, became task 4. Its local repair cost 5.0M processed, about 0.1% of the window's 4.19 billion, plus the cloud sessions that found and first fixed it.
- In the traced tasks, check reruns were targeted runs during the build, not failed full checks. Check output was 0.3–5% of a task's processed tokens [E].

## Cuts, ranked by tokens saved

| Cut | What it saves [E] | Confidence |
| --- | --- | --- |
| **1. A `.claude/settings.json` for Davio like Davio-content's**: the same denies, skill overrides, skill-list budget and `autoCompactWindow` | 12.9k of each session's 71.3k start and about 9k of each subagent's 44.5k. That is about 18% of the start load, which is 36% of processed: about 6.5% of processed tokens, or **about 4.5% of spend**. The context cap also shortens the 17% of sessions that run past 250k; not measured. One file, no workflow change | **High.** The gap, its tools and their disuse are observed. One session opened with the file would confirm the size |
| **2. Fewer and lighter contexts per task** (session model, shared with Davio-content) | Each context pays a 45–71k start again; start load is 31–62% of each task's processed tokens. The orchestrators spent 36–37% of their processed tokens carrying `git diff` and `gh` output. Reading a PR with `--stat` and the builder's own summary, and briefing the reviewer with a file and line map, would cut most of that. Likely larger than cut 1 in total, but not measured on a change | **Medium.** Owned by the [session model](../agents/session-model.md) and Davio-content's shared rules, not by the app |
| **3. A short must-read card for working notes** | 214 of 342 transcripts read it, 17k characters (4.3–5.6k tokens), carried about 67 calls. A card of the few lines every task needs, with pnpm, phone builds and a new PC behind links, saves about three quarters: **0.7–0.9% of spend** | **High.** Measured on 214 transcripts; mechanical |
| **4. One sentence per line in `sitting.md`, `screen-consistency.md`, `explore-flow.md`, `world.md`, `progress-unlock.md` and the README; each rule stated in one record** | Greps and diffs then print a sentence, not a paragraph. #1248 printed 42.5k characters to edit one rule in six docs. Perhaps half of the product-experience and README cost: **about 0.6–0.8% of spend** | **Medium.** The share is observed; the saving is a design estimate |
| 5. Split the README (#1263) as written | At most half of 0.30–0.40%: **about 0.15–0.2% of spend**. Agents grep the README and rarely open it, so smaller files help only where a grep hits | **High** that it is small |

For scale: all docs together are 3.8–5.0% of spend. Cut 1 alone is about the size of every doc in the repository.

## Is #1263 the right first cut?

No. The README is 0.30–0.40% of spend, and splitting it would save about half of that. Another 40% of its cost is its own diffs, which a split does not remove. It is the fourth-largest doc cost, after the product-experience records, working notes and code standards. #1263 should give way to cut 1, then cut 3. Of the doc work, only cut 4 should include the README:

- wrap its lines to one sentence per line, so a grep prints one sentence;
- move the screen and tester rules it restates back to their product-experience records, so a screen change edits one doc, not six.

A split into files can follow if the README still grows after that. Its cost is editing churn (124 PRs in 60 days), not reading.

## Not covered

- **Codex sessions.** 49 of the 649 PRs came from `codex/` branches, among them the narration series #1170–#1180 and #1210. Their logs are not in Claude's folders.
- **Cloud sessions:** the night loop's review and fix routines, the nightly check and cloud builds. #1213's first fix was a cloud session.
- **Logs before 22 November.** Older transcripts are no longer on the PC, so the 60-day PR window has logs for its last 26 days only.
- **Orchestrator apportioning.** Orchestrators were split evenly over the tickets they served. Their briefs to builders were not separated.
- **Token conversion.** Characters ÷ 4 and ÷ 3.06 are estimates, not a tokenizer. Carry treats any halving of context as a compaction.
- **Doc attribution.** A command that names two docs is split evenly. `git` output is left out of doc figures, which understates docs a little where agents read a doc through its diff.
- **Not measured:** the start load with a Davio settings file, and any "after" size in the cuts.
- **Davio-content logs end on 15 December**, so the like-for-like start comparison is 8–14 December only.
