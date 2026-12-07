# Learner app architecture and code quality

Research for [#594](https://github.com/David-Ernstsson/Davio/issues/594), 2 December 2026. A proposed direction for the owner to approve. Nothing was refactored.

File and line references are to master at [9c9447e6](https://github.com/David-Ernstsson/Davio/commit/9c9447e69ccbe2c4482bf0de8ad8858a50f3e9ba) (after #593). Each claim was read in the code or the cited document; what was not checked is listed at the end. An earlier note for the same issue is on the branch `research/594-learner-architecture-review`; [where the two differ](#the-earlier-note) is stated below.

## Brief

The app's foundations are right and stay: one Expo app, the published Edition pipeline, rules written as plain TypeScript with unit tests, a native kit. No new framework is needed: no Redux, no navigation library.

What is wrong is narrower than "the lesson file is too big":

1. **The learner's record can be lost.** A file that cannot be read is treated as a new learner and saved over at once.
2. **A lesson is not tied to the Edition it was started on.** A lesson changed by a newer Edition can be marked finished without being played.
3. **Practice results never reach the progress record**, though the product documents say they count.
4. **Lesson rules are written twice**, once for Excursions and once for Practice, and have drifted apart in small ways nobody decided.
5. **The checks are thin** where the faults actually appear: no lint, the app's typecheck runs when a phone build is made but not in the check before a merge, no crash visibility, and an emulator walk that has not run since 19 November.
6. **The record is not shaped for the server yet** (no learner id, no "sent" state, Evaluations dropped at finish).

The recommended shape is four layers with one lesson engine. The route is six steps. The first three fix real faults and are worth doing whatever direction is chosen; they need only a few small decisions (4, 5, 8, 10 and 13 below).

Words used here: a **reducer** is one function that takes the lesson's state and one event (a tap, a typed answer) and returns the new state; it does nothing else, so it can be tested without a screen. Its **effects** are the things it asks the screen to do, such as play a sound. A **store** holds data outside the screens, so every screen reads the same copy. A **storage interface** is one small set of functions (read, write) that the rest of the app uses, so what is behind it (a file, a database) can change. An **outbox** is a saved list of things still to send to the server.

## Findings, ranked by cost now and later

### 1. The learner record can be lost or pruned (high now, higher at launch)

- Any failure to read or parse the file returns nothing (`src/app/storage.ts:12-23`).
- Nothing becomes a fresh learner (`src/app/learner.ts:110-112`).
- The fresh learner is saved over the old file at launch, before the learner does anything (`src/app/App.tsx:149`, `:220`).
- The write is in place: no temporary file, no backup (`storage.ts:32-34`). The Edition file already does this properly, written beside and moved (`src/app/contentStore.ts:67-75`).
- A record that reads but is not fully understood loses the parts not understood, and the rest is saved back: a course with an unknown level is dropped (`learner.ts:116`), entries that fail the shape check are dropped and a progress record with another version is emptied (`src/packages/progress/lib/record.ts:270-276`, reached from `learner.ts:142`). An older build opening a newer build's record deletes data without a word.
- The record's `v: 1` is never read.
- The record is written on every lesson step and when the app goes to the background, which is when Android stops apps. A stop during an in-place write is the likely way to get an unreadable file. This is inference: `File.writeSync`'s behaviour on a kill was not tested.
- There are no over-the-air updates, so a fix to the record format reaches a phone only by a new install.

### 2. A lesson is not tied to its Edition (high later, real now)

- The saved lesson (`Play`, `src/app/Sitting.tsx:59-84`) carries no Edition id or lesson revision.
- A newer Edition is written to disk even while a lesson is open (`contentStore.ts:114`); the hold that keeps the old one is in memory only and is released when the lesson is left (`App.tsx:437-442`). So Continue can resume on a newer Edition, in the same session or after a relaunch (`contentStore.ts:78`).
- Nothing guards the resume. If the lesson got shorter, it is marked finished on opening (`Sitting.tsx:290-292`). If its asks changed, the saved draft is applied to another ask, and answers whose ask is gone are dropped from the evidence (`src/app/evidence.ts:65-67`). If the lesson was removed, its row cannot be opened or is gone (`App.tsx:313-315`, `:328`), the saved lesson stays in the record with no way to open or clear it, and while it stays no other lesson is marked Recommended (`App.tsx:324`).
- A finished lesson records `editionId: null` (`src/app/worlds.ts:164`).
- No test covers a saved lesson meeting a different Edition.

### 3. Practice results do not reach the progress record (medium now, high later)

- `docs/product-experience/progress-unlock.md:15` says Practice feeds the same stream of Item results; `:87` says it "counts as evidence for band".
- The band rule reads practice entries (`src/packages/progress/lib/band.ts:156-175`).
- Nothing in `src/app` writes one: `practiceEntry` (`record.ts:204`) has no caller outside tests and the archived web code (`src/web/src/grammar-practice/progress-record.ts:12`). Practice first tries go to `courses[lang].responses` only (`App.tsx:600`, `learner.ts:333`), which only Practice reads.
- No ticket or document defers this. It looks like an omission when Practice was ported from the web playable. Strictly, intent is unknown.
- Help is not recorded from either screen: an Excursion writes `help: false` always (`evidence.ts:69`), and Practice's spelling nudge reaches no Item result, though `progress-unlock.md:43` says a right answer after help counts half.

### 4. Lesson rules exist twice and have drifted (medium now, grows with every ask type)

Excursions are played by functions inside the `Sitting` component (`check` at `Sitting.tsx:515-538` and its neighbours). Practice is played by the `Lesson` class (`src/packages/grammar-practice/lib/lesson.ts:132-294`). A comparison of 31 points found about ten where the two already match or where only one screen has the thing at all (pairs, own words). The rest:

- About a dozen are **decided different** in the product documents: tries on a typed answer (`feedback.md:113`), missed Items coming back and the progress line (`feedback.md:126`), the dim behind the bar (`feedback.md:14`), a right in-story answer going on without a bar (`feedback.md:30`), no resume in Practice (`practice-tab-working-spec.md:41`), the end screen.
- Several are **left open for the owner** by the documents themselves: the build differences (`build.md:28`) and where the answer shows after the last try (`feedback.md:100`).
- Five are **drift nobody decided**:
  1. Two answer normalisers. `normalize` (`Sitting.tsx:93`) lower-cases by locale and does not collapse spaces; `norm` (`lesson.ts:42-43`) does the opposite on both. "ja. " with a trailing space is right in an Excursion and wrong in Practice.
  2. The typed-slip rule. `sitting.md:230` gives a near miss the bar and a try; `sitting.md:21` and `feedback.md:31` say a typed slip is a note that is not a try. The Excursion follows the first, Practice the second.
  3. After Try again, an Excursion clears the typed answer (`Sitting.tsx:565`) and Practice keeps it (`lesson.ts:263-268`).
  4. What a right first try is, and when it is recorded: at finish for an Excursion (a left lesson records nothing), at each try for Practice.
  5. Help (finding 3).

Only the first two sit in typed-answer judging. The other three sit in the lesson loop: where the learner is, how tries are counted, when an ask is accepted, what is written as evidence. A shared judging module alone would leave those three written twice.

### 5. The lesson screen holds too many concerns in one component (medium now)

- `Sitting` is one function of 957 lines (`Sitting.tsx:137-1093`) that keeps 23 values in `useState` and 24 in refs, and has 25 effects.
- Five hand-kept values say "something covers the page": `barUp` (287), `shut` (418), `over` (424), `covering` (488), `covered`/`behind`/`still` (746-749). `covering` and `covered` are the same expression; `shut` and `behind` are equal.
- Twelve past faults in the lesson were checked in their diffs. Six were one concern breaking another, four were plain bugs, one was partly an owner wish, and one (#596) had no known cause when checked. Three passed through the "covers" values outright and three partly. Two other clusters: the voice keeps its own hold flags in `src/app/narrator.ts`, apart from the lesson's; and work is put off and done later by hand (`uncover`, the Back effect, the bar's measured rise). #598 has since shown #596 to be of that last kind: the voice's first word arrived before the scroll it was waiting for.
- Android Back has no owner: 18 handlers in 16 files, and which one answers depends on which registered last.
- The rules that were moved out are well tested (`narrator.test.ts` is over a thousand lines). The wiring between them has no test.

### 6. Checks do not catch what goes wrong (medium now)

- Of those twelve faults, review rounds found six by reading, the owner's phone found three, a journey found one (as a 1-in-5 flake), the nightly one, and one was found twice: by a review, and again on the phone after the review's fix broke it. Unit tests found none.
- There is no ESLint, yet 24 `eslint-disable` comments for the react-hooks rule.
- The app typechecks cleanly today (`npx tsc --noEmit` in `src/app`). The phone build runs that check (`src/app/ci/build-local.ps1:247`), but `npm run check` and `npm run app:check`, the checks before a merge, do not. The app uses TypeScript ~6.0 and the root ^5.9.
- `PR checks` is disabled on GitHub; local checks and the nightly are the gate.
- The Maestro emulator walk last passed on 19 November (run 44601668070). The flows were edited on 26 November and have not run since, so the player, the lesson header and read-along have never been walked there.
- The manual phone pass is about 50 minutes (`src/app/PHONE-CHECKLIST.md`, 47 checks).
- No error boundary, no global error handler, no crash report. Storage failures, Edition fetch failures and fact-memory reads are swallowed without a trace. A record that makes the app throw would mean a crash loop with clearing app data as the only way out (inference).

### 7. The record is not shaped for the server (nothing now, the whole cost of #148 later)

[ADR-0010](../adr/0010-learner-state-authority.md) puts a signed-in learner's finished lessons on the server. Today:

- no learner id or installation id (`account` is `"google" | null`);
- no "sent" or "confirmed" state per entry;
- `finished` is a list of titles, and sign-in merges by title (`learner.ts:218`);
- Evaluations are dropped when a lesson finishes, though `accounts-and-progress.md:18` says they go to the server;
- the judge is reached with one shared token inside the Davio Test build (`src/app/judge.ts:24`, `:129`). A public build cannot check an own-words ask at all. Per-learner sign-in has to carry this before launch.

What already fits: entries are add-only with ids made on the phone (`record.ts`), `judge.ts` is a good model for a network call (timeout, request id, never throws, injected `fetch`), and the tester report queue (`src/app/tester/reporting.tsx`) is a working outbox, except that it is stored through the same unsafe write.

### 8. Slow frames on long passages (unknown cause)

On the phone, a 171-word passage gave 5.4 % slow frames (longest 67 ms) against 0.1 % at 57 words (#576). #593 answered with per-word subscription and cached words. Nobody has measured the real lesson screen since, and the one run does not tell a JavaScript redraw from native paragraph layout: both threads were slow in the same count. Measure before changing anything.

### 9. Smaller findings

- `pickHallLine` in `src/app/hall-line.mjs` is dead; the live one is in `hallLine.ts`. The rest of that file is in use.
- The markup packages `feedback`, `sheet`, `play-header`, `answer` and `list-card` are imported only by the archived `src/web`. Removing them means removing `src/web` from the build too, which is the owner's call.
- Core files still say "Throwaway trial code" in their headers, against ADR-0012.
- [ADR-0011](../adr/0011-native-expo-commercial-client.md) names EAS Build and EAS Update; the app builds with `expo prebuild` and Gradle and has neither. The ADR or the build should change.
- Every change serialises and writes the whole record on the JavaScript thread; several whole-record replays run on each render of `Journey`. Not measured; grows with use.

## Proposed shape

Four layers, each allowed to use only the ones below it:

| Layer | Holds | Today |
|---|---|---|
| **Shell** | start-up, navigation, Back, overlays, error boundary | `Journey` in `App.tsx`, with lesson start and finish mixed in |
| **Features** | lesson, Practice, Explore, World, onboarding, tester | screens that also hold rules |
| **Services** | learner store, storage, content, API client, sync outbox, sign-in | `storage.ts`, `contentStore.ts`, `judge.ts`, the report queue |
| **Rules** | pure TypeScript, no React, unit-tested | `src/packages`, `narrator.ts`, `readAlong.ts`, `learner.ts` |

Three things are new in it.

**One lesson engine.** One pure reducer plays every lesson: events in, new state and a list of effects out (play a sound, pause the voice, ask the judge, save).

- It holds the loop (step, tries, accepted, first-try evidence, help, progress) and every ask kind (choice, gap, typed, build, pairs, own words, story beat).
- Which ask kinds a lesson contains is content. If the generator puts pairs or own words into Practice, they play with no change to the rules.
- The decided differences are named settings a lesson starts with: typed tries, missed Items coming back, the progress rule, resume, a bar on a right answer. Changing one later, such as turning resume on in Practice, means changing a setting, not code.
- Presentation stays with the screens: header, end screen, the dim, where the answer shows. A screen draws what the engine says and decides nothing.
- A screen states which ask kinds it can draw. A lesson with another kind is refused when the content loads, with a recorded reason, as the Practice pool loader already does for formats. So an ask kind a screen does not offer costs no UI work until it is wanted.
- The test of the design: the engine's code never names Practice or an Excursion. A difference that is not content, a setting or presentation goes to the owner as a decision.

**One learner store outside the screens**, built the way `contentStore.ts` already holds content (React's `useSyncExternalStore`), behind a storage interface with one safe writer.

**One answer to "what covers the page"**, and one owner for Back, in the shell.

### Alternatives

1. **Do little.** Fix the record (finding 1), the Edition tie (2) and Practice evidence (3), add the checks (6), and leave the structure. This is steps 1 to 3 of the route and worth doing whatever else is chosen. It leaves the drift (4) and the lesson screen (5) to keep costing review time, and leaves #148 to meet an unready record.
2. **A shared judging module and a reducer for each screen.** Cheaper than one engine and it does not touch Practice's tested model. It fixes two of the five drifts and keeps the lesson loop written twice. The earlier note recommends this.
3. **One engine (recommended).** Costs more: Practice's working model is replaced, and lessons saved on phones must be read or migrated. It is the only one that removes the drift for good and makes a new ask kind one piece of work.
4. **A state library or navigation library.** Not recommended. Nothing found here is a problem those solve, and both add a dependency to learn and upgrade.

## Route

Each step keeps the app playable when it merges. Step 1 needs decision 8; step 2 needs decisions 4, 5 and 10; step 3 needs only decision 13, for the emulator walk; step 5 is several merges; step 6 waits for the owner's go on #148. Size: small is one building session, medium is two or three, large is a map with child tickets.

| # | Step | Size | Risk | Test first |
|---|---|---|---|---|
| 1 | **Record durability.** Write beside and move; keep the last good copy; an unreadable or newer record is set aside, never written over (decision 8); no save at launch; a visible note when a write fails. Behind a storage interface, which the tester report queue then uses too. | medium | low | unit tests with a fake file: cut-off write, unreadable file, newer version |
| 2 | **Edition and evidence.** Record the Edition when a lesson starts and finishes; guard resume when it changed; write Practice first tries and help to the progress record; keep Evaluations at finish. | small to medium | medium: touches the record | a saved lesson against a changed lesson (shorter, changed asks, removed) |
| 3 | **Checks.** App typecheck in the check before a merge, and one TypeScript version; the react-hooks lint rule; an error screen that offers a way on without wiping the record; the last error kept for a field report; swallowed failures recorded; run the emulator walk again. | small, in two or three merges | low | the error screen: a thrown error in a test screen |
| 4 | **Narrator jump, then read-along rules 4 to 6.** One "go to text, clip, time" in `narrator.ts`, and a marker so the 400 ms "behind" rule (`readAlong.ts:66`, `:115`) does not swallow a short jump back. | medium | medium | narrator unit tests; rule 4 waits on the neighbouring-word question in #576 |
| 5 | **One lesson engine.** (a) Settle the five undecided rules. (b) The loop and typed asks, on both screens. (c) The other ask kinds, one merge each; own words last. Separately, and possible earlier: "what covers the page" and Back get one owner. | large | high: the most-changed files | first write tests that pin down today's behaviour per ask kind; a Practice lesson with a pairs ask and an own-words ask as an engine test |
| 6 | **Record shape for sync, then the backend proof (#148).** Learner and installation id, sent state per entry, finished lessons by id; SQLite on the phone at this point, since entries and outbox must commit together; one API client and config module. | large | high | after the owner's go on #148 |

**Before read-along rules 4 to 6:** only the narrator jump (step 4). Rules 4 to 6 add no new "covers the page" value and do not need the lesson screen reshaped. Step 1 touches other files and can run beside them. Step 2's Edition guard, step 3's lint rule and all of step 5 edit `Sitting.tsx`, so each runs before or after rules 4 to 6, not at the same time.

**Order inside steps 1 to 3.** Their tickets all edit the launch and finish paths in `App.tsx`, `restore` in `learner.ts` and the entry shapes in `record.ts`, so they run one at a time: durability first, then the Edition tie, then Practice evidence (its entry carries the Edition), with the error screen after durability (it saves the last error).

**On SQLite.** `expo-sqlite` has synchronous calls and a key-value store, and works on the web render with extra bundler and header set-up, though a synchronous open on web fails while its worker loads ([Expo SDK 58 docs](https://docs.expo.dev/versions/v58.0.0/sdk/sqlite/)). The safe write in step 1 needs no database. The database earns its place when finished lessons and their "sent" state must be saved together, which is step 6, still before launch. The storage interface from step 1 keeps that swap small, and the web render keeps `localStorage` behind it.

**Other changes to the app meanwhile.** Copy, colours, layout, content, World, Explore, the Practice list and the tester tools are unaffected. A change to how a lesson behaves, what is saved, or how a lesson starts and finishes should wait for its step or be decided as part of it.

## Decisions for the owner

All thirteen were answered by the owner on 2026-12-02; each answer follows its question.

1. **Direction.** One engine (alternative 3), the shared module with two reducers (2), or do little (1). **Decided:** One engine.
2. **The typed-slip rule.** A note under the answer that costs no try, or the bar and a try. The documents say both. **Decided:** The bar and a try, for now. To come back to: a slip might be accepted outright, depending on the case.
3. **After Try again**, does the typed answer stay or clear? **Decided:** It stays.
4. **A saved lesson whose Edition changed**: start it again with a short note, or keep playing the version it was started on. **Decided:** Start again with a short note. This holds until launch. In #145 (2026-10-16) the owner confirmed that a lesson in progress keeps the content version it was started on; that stays the goal for launch and is built with the backend work.
5. **Old Practice results**: write them into the progress record too, or count only from now on. Writing them could raise a level on an existing record. **Decided:** Count only from now on.
6. **Does an unfinished Excursion count as evidence** for the asks already answered? Today a learner who leaves a lesson halfway gets no credit towards their level for what they answered; in Practice every first try counts at once. **Decided:** Yes, they count, as in Practice.
7. **PR checks on GitHub**: on again, or stay with local checks and the nightly. **Decided:** Stay as today. Step 3's typecheck and lint go into the local check script.
8. **When the record cannot be read, or was written by a newer build.** Recommended: the file is set aside untouched, the app starts as new and says so, and a field report can carry the file. For a newer record the alternative is to stop and ask for an update. **Decided:** Set aside and start as new, for both cases, after the last good copy has been tried. To look at again before launch, when the server also holds the record.
9. **Which answer clean-up is the one rule**: lower-casing by the lesson's language, collapsing spaces, or both (recommended: both). **Decided:** Both.
10. **What counts as help.** Practice's spelling nudge is recorded but not counted. In an Excursion nothing is defined: a word card opened before answering could count, or nothing. **Decided:** Nothing counts yet. The spelling nudge stays recorded.
11. **The archived web code** (`src/web` and the five packages only it uses): remove it from the build, or keep it. **Decided:** Remove it.
12. **ADR-0011 names EAS Build and EAS Update**; the app uses neither. Change the ADR to match the build, or plan the move. Without over-the-air updates every fix needs a new install. **Decided:** Correct the ADR to the real build now; over-the-air updates are decided with the backend work (#148), before launch.
13. **The emulator walk** costs about 50 GitHub Actions minutes a run. Run it again now, and how often? **Decided:** Once now, then before each build that goes to a tester.

## Tickets

Created on 2026-12-02, after the owner approved the direction. #603 to #608 run one at a time, in this order; each is blocked by the one before.

- #603 The learner's record survives a cut-off write and an unreadable file (step 1).
- #604 Tell the learner when the record could not be read or saved (step 1). Needs approved copy.
- #605 A lesson records its Edition, and a saved lesson restarts when its Edition changed (step 2).
- #606 Practice answers count towards the learner's level (step 2). Closed as not planned: Practice first tries go to the record's `responses` (`src/app/learner.ts` `addResponse`), and the unused `practiceEntry` and its scoring branch were removed in #655.
- #607 The local check runs the app's typecheck and the react-hooks lint rule (step 3).
- #608 An error screen with a way on, and the last error kept for a field report (step 3). Needs a mockup.
- #609 Run the emulator walk again and bring its flows up to date (step 3).
- #610 The narrator can jump to a text, clip and time (step 4). The one piece rules 4 to 6 of #576 need first.
- #611 Measure slow frames in the lesson screen and the cost of saving the whole record (findings 8 and 9).
- #612 Map: one lesson engine (step 5). Children so far: #613 the five decided rules written into their documents, #614 tests that pin down today's behaviour, #615 the loop and typed asks on both screens. One child per remaining ask kind follows.
- #616 One owner for what covers the page and for Back (step 5).
- #617 Tidy: the archived web code, dead code, ADR-0011 (finding 9).

Two things on the proposed list did not become tickets. The five lesson rules were all decided, so the decision ticket became #613, which writes them down. The input to #148 (step 6) is a comment on #148.

## The earlier note

The note on `research/594-learner-architecture-review` reaches the same view on the foundations, on ranking the record's durability first, on tying a lesson to its Edition, on measuring before performance changes, and on no navigation library now. It is better on sync mechanics (one completion id per play, pending work tied to the identity, a test seam with a fake repository). Those should go into the #148 input.

This note differs in three places:

- **One engine, not two.** The earlier note keeps the Practice and Excursion engines apart. The comparison here shows three of the five undecided drifts live in the lesson loop, which two engines keep twice.
- **Practice evidence is a fault**, against `progress-unlock.md`. The earlier note does not raise it.
- **Not found there:** pruning of a partly readable record, the missing version guard, Evaluations dropped at finish, the shared judge token, no crash visibility, and Back without an owner.

On the database the two agree: harden the file now, add a database when entries and outbox must commit together.

## Not verified

- Whether `File.writeSync` can leave a cut-off file when the app is stopped.
- The cause of the slow frames.
- Audio behaviour on a call, with other media, and in the background (expo-audio defaults).
- Whether the emulator walk has been run locally since 19 November.
- Whether any current Edition contains an own-words ask.
- Synchronous SQLite on Android with the New Architecture: the documents state no restriction, and nothing was run.
- Whether two phones could each write a band change that is counted twice.
- The classification of the twelve faults rests on diffs and PR text; none was reproduced.
- Line numbers are for `9c9447e6`. #598 has since changed `Sitting.tsx` and `following.ts`.
