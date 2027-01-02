# Progress storage at scale and after interruption

[Verification #1501](https://github.com/David-Ernstsson/Davio/issues/1501) measured a **3.417 ms median and 10.362 ms maximum completion at 10,000 sittings** on Android. The 295 ms Node completion did not recur in the phone sample. Both synthetic recovery checks passed. The destination swipe could make the app ignore the next Continue tap. Its [repair](#destination-turn) passed on an emulator and still needs one check on a phone. The late frames in that swipe do not block the cutover. The normal learner flow still needs verification before [cutover #1496](https://github.com/David-Ernstsson/Davio/issues/1496).

## Reproduce

From the repository root with Node 24.22.3 and the usual pnpm installs, run

```sh
node --no-warnings src/app/measure-sqlite.mjs
node --no-warnings --test src/app/tester/sqliteRecovery.test.ts src/app/progressStore/*.test.ts
```

[The workload](../../src/app/tester/sqliteScenario.ts) uses the production SQLite adapter, schema 4, WAL, FULL synchronization, progress store and lesson scoring. Node supplies the file connection via node:sqlite. Native uses expo-sqlite. Neither opens the app database. The Node runner uses a new temporary directory and removes it on exit. On native, timing uses Cache/davio-sqlite-timing and restart checks use Documents/davio-sqlite-recovery. Each contains only synthetic data. Results stay local.

Each five sittings include a new success, a failure, its successful retry, another new success and a replay. At 10,000 that gives 6,000 distinct stories. Ten answers per sitting, twenty active offers, one place, one memory per new success and a single starter benefit. The fixed inventory and synthetic release rule isolate storage cost. These are repository operations. They exclude player plans, catalogue indexing, reconciliation, downloads, rendering and app startup outside the repository.

[Timing](../../src/app/tester/sqliteTiming.ts) grows one database. Each row measures the last 15 sittings ending at the stated size. A checkpoint saves eight answers and awaits the transaction, including commit. Resume reads that session. Progress reads the world, standings for its released IDs, visits and ownership for three subjects. Completion awaits commitOnce. Screen acknowledgements run outside the timer. File sizes are observed after acknowledgement with the connection open. Then 15 launches each open a new connection, check the schema and boot the selected learner at that exact size. OS caches remain warm. Every cell reports median / maximum in milliseconds.

## Node results

Linux 6.18.64 cloud worker, AMD EPYC 9V74, Node 24.22.3, SQLite 3.54.1. Production code at 9808126f with the diagnostic in 0f6a5e59. The first run preceded the row counter and helper extraction. Other work shared the machine.

| Sittings | Main bytes | WAL bytes | SHM bytes | Journal bytes | Checkpoint | Completion | Launch | Resume | Progress |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1,000 | 6,668,288 | 4,202,432 | 32,768 | 0 | 0.990 / 5.207 | 2.862 / 6.783 | 1.082 / 9.143 | 0.066 / 0.817 | 0.656 / 1.613 |
| 5,000 | 34,570,240 | 4,280,712 | 32,768 | 0 | 1.827 / 3.980 | 4.934 / 13.111 | 1.439 / 5.885 | 0.087 / 0.530 | 0.892 / 4.799 |
| 10,000 | 69,140,480 | 4,280,712 | 32,768 | 0 | 3.393 / 21.873 | 7.488 / 294.834 | 4.467 / 23.502 | 0.082 / 0.168 | 0.787 / 8.851 |

[The #611 whole-record study](lesson-frames-and-record-cost-611.md) at 1,000 finished lessons reported 4,498 kB, save 22.7 / 29.8 ms, launch 169.4 / 198.3 and six replays 20.3 / 25.3 on Windows Node. Android build 57 on OnePlus CPH2653 reported 28.7 / 32.2, 68.3 / 80.2 and 23.2 / 40.6 respectively. SQLite uses more space here, including a reusable WAL. Node operations have lower medians at 1,000. Hardware, histories and operations differ, so these numbers cannot predict a phone speedup. #611 has no 5,000 or 10,000 row.

### Repeat with the Node row counter

File sizes matched exactly. Maxima count rows returned to JavaScript and rows changed by statements in one transaction across each interval. The first interval includes world entry with 20 offers.

| Through | Max returned / changed | Checkpoint | Completion | Launch | Resume | Progress |
|---:|---:|---:|---:|---:|---:|---:|
| 1,000 | 22 / 25 | 1.494 / 2.298 | 5.165 / 24.813 | 1.208 / 9.528 | 0.081 / 0.402 | 0.821 / 1.491 |
| 5,000 | 22 / 13 | 1.178 / 5.751 | 5.005 / 11.020 | 0.981 / 4.731 | 0.083 / 0.370 | 0.650 / 1.667 |
| 10,000 | 22 / 13 | 0.767 / 1.251 | 1.919 / 4.822 | 0.781 / 1.521 | 0.040 / 0.177 | 0.502 / 42.880 |

No history-wide rewrite appeared on these paths. [Checkpoint and boot](../../src/app/progressStore/store.ts) use keyed rows. [Completion](../../src/app/progressStore/completion.ts) appends the current receipt and updates projections, grants and offers. The Node runner fails above 64 returned or 32 changed rows per transaction for this fixed fixture. This counts neither internal SQLite scans nor bytes inside a row. Larger offer lists or collections, first-time journal reconciliation and full Test snapshots need separate interpretation. The long completion did not recur, but a progression read exceeded two 60 Hz frames. The cause remains unproven. Check scheduling, WAL checkpoints and JS-thread work on the device before attributing either tail to storage growth.

### Investigating the long completion

A separate Node probe ran the same sitting mix and sampled the last 30 checkpoints and completions at each size. It kept the connection open and omitted progression, resume and launch. It timed SQLite's COMMIT separately inside the Node connection and serialized returned lists and write arguments to count characters. That extra work falls inside total completion time, so use this run only to investigate where time goes. The two maxima in a row can come from different sittings.

| Sittings | Longest completion, ms | Longest SQL COMMIT, ms | Median serialized write arguments, characters (upper middle) |
|---:|---:|---:|---:|
| 1,000 | 7.84 | 4.43 | 4,905 |
| 5,000 | 56.76 | 7.74 | 4,938 |
| 10,000 | 57.68 | 13.27 | 4,942 |

For the observed record reads and deletes, `EXPLAIN QUERY PLAN` showed primary-key searches. The scans were over supplied JSON arrays. A scope-only search can return a whole section within a scope, such as the timing workload's 20 offers. Together with the row counts this argues against rewriting history in these saves. It does not explain the 295 ms sample. On Android trace BEGIN IMMEDIATE, transaction work and COMMIT separately, alongside scheduling, garbage collection, storage I/O and WAL checkpoint activity.

## Android results

Davio Test build 100 ran its embedded code from clean [master 697f99f7](https://github.com/David-Ernstsson/Davio/commit/697f99f768ed3dd91f919f8d2da52565a87ad842) on a OnePlus CPH2653 with Android 17, 1 January 2027 at 22:25 UTC. The phone had 199 GB free and reported thermal status 0 before and after the benchmark. A separate Android user ran the APK offline with the Test bucket selected and over-the-air updates disabled. All data was synthetic.

The phone used the same workload and 15 samples per operation and size as Node. Times are median / maximum in milliseconds. Launch measures the SQLite connection and learner boot with warm OS caches.

| Sittings | Main bytes | WAL bytes | SHM bytes | Journal bytes | Checkpoint | Completion | Launch | Resume | Progress |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1,000 | 6,668,288 | 4,202,432 | 32,768 | 0 | 0.578 / 1.091 | 2.496 / 4.548 | 1.619 / 2.152 | 0.212 / 0.411 | 1.266 / 2.867 |
| 5,000 | 34,570,240 | 4,280,712 | 32,768 | 0 | 0.520 / 0.763 | 2.351 / 3.149 | 1.723 / 3.267 | 0.179 / 0.236 | 1.101 / 1.529 |
| 10,000 | 69,140,480 | 4,280,712 | 32,768 | 0 | 0.753 / 1.024 | 3.417 / 10.362 | 2.221 / 2.855 | 0.251 / 0.708 | 1.591 / 1.845 |

File sizes matched Node at all three sizes. At 1,000, SQLite used 10,903,488 bytes including the reusable WAL and shared memory. [Build 57 on the same phone model](lesson-frames-and-record-cost-611.md) used 4,498 kB for the whole record. Its five samples gave 28.7 / 32.2 ms for save and 68.3 / 80.2 ms for launch. SQLite took more space and showed lower latencies here. Different histories, save operations and sample counts prevent a direct speedup estimate. With ten times as many sittings, median completion rose by 0.921 ms. The phone results and Node row counts give no sign of history-wide rewrites in the measured paths. Fifteen samples cannot exclude rare stalls.

### Responsiveness and recovery

The report sheet scrolled during timing as the counter advanced from 400 to 3,900. Android `gfxinfo`, reset before the tap, counted one janky frame in 504 and reported 5 / 9 / 9 / 11 ms at p50 / p90 / p95 / p99. In a separate 16-second Perfetto window during scrolling, Davio Test had 162 normal frames, one non-animating frame and no missed app deadline. On a 360 × 640 emulator, scrolling with the keyboard open exposed Send. No report was sent.

All seven [recovery passes](#repeat-on-android) succeeded, including process death on both sides of COMMIT, rollback, duplicate delivery, interrupted celebration and switching worlds. Force-stopping mid-turn with no artwork returned to Hill with only the destination screen pending. Holding, reversing and then swiping reached Lake. The final restart at 22:30 UTC confirmed both worlds intact, one grant and nothing pending.

The [foreground journey](#android-foreground-journey) also persisted checkpoint 1, showed the failed tile save and kept checkpoint 2 after retry. The failed completion showed a retry before any award. Force-stops after retry, after Continue and after Revisit respectively restored Progress saved, just level 2, then level 2 with nothing pending. An uninterrupted pass on the same build went through both failures and retries to level 2 with nothing pending. Android Back, pressed once after the journey had opened, and one reopen gave no lock error.

An emulator tried Back during opening (API 37, 1080 × 2400, offline, APK built from [master fa7a424c](https://github.com/David-Ernstsson/Davio/commit/fa7a424c), 2 January 2027). A script pressed Back as the journey's window appeared and reopened it at once. All 20 idle rounds and 9 rounds under CPU load reopened at checkpoint 1 without a lock error. The database was seen still loading when Back arrived in only one of them, so this is weak evidence for Back during loading itself. An uninterrupted pass and all seven recovery passes also succeeded on that build.

### Destination turn

In Perfetto, six of 71 Davio Test frames missed their app deadline during the hold, reversal and swipe. The longest took 68.3 ms. Five missed frames included RenderThread Vulkan pipeline compilation after cache misses. The `CreateGraphicsPipeline-CompileAfterCacheMiss` slices totalled 48.94, 25.94, 10.16, 21.34 and 12.53 ms within those frames. The first draw took 59.11 ms elapsed. The following frame spent 52.18 ms in `postAndWait` while the first draw was still running. These stalls occurred during the page turn, before the final acknowledgement write.

Two later phone traces suggest that this is mostly a first-use cost:

| Trace | Frames | Missed app deadline | Pipelines compiled |
|---|---:|---:|---:|
| First hold, reversal and swipe after a restart | 71 | 6 | 17 |
| Same gesture, already run once in that process | 71 | 2 | 1 |
| A forward swipe alone, in a later app run | 71 | 0 | 0 |

The repeat still had one 68.0 ms frame, as long as the worst in the first trace, with a 60.8 ms compilation inside it. A single late frame can therefore still appear after the first turn. The third trace is a simpler gesture, so it is not a direct repeat. With one trace each, this is an indication and not a measured rate. No write was involved and no saved state was lost. This is a rendering matter that does not block #1496. Track it separately if the first turn looks uneven to a learner.

After reaching Lake, an adb tap at (530, 2102) inside Continue’s bounds (60, 2028)–(1020, 2184), followed by a scroll after 550 ms, left Lake visible. A second tap at (540, 2106) followed by a two-second wait succeeded. The swipe trace ended before the taps, so it cannot explain the first result.

**Cause.** Two later phone traces repeated the miss with the tap held for about 100 ms, more than two seconds after the swipe. A forward swipe re-rendered the page and removed the view under the finger. React Native 0.88 then had no target for that touch's cancel and dropped it, so whatever had claimed the touch kept it. The next tap only released that claim. The diagnostic always claims the touch because it sits in a React Native `Modal`. On the learner's destination screen the same happens when the swipe starts on **Find on map**.

**Repair.** [StoryTurnPaper](../../src/app/StoryTurnPaper.tsx) keeps the touched page mounted, hidden, until the turn ends. An API 37 emulator ran the real destination screen in a small probe, with React Native's touch events logged:

| Swipe starts on | First Continue before | First Continue after |
|---|---|---|
| The page, inside a `Modal` | missed, 2 of 2 | worked, 1 of 1 |
| Find on map, no `Modal` | missed, 2 of 2 | worked, 2 of 2 |
| The page, no `Modal` | worked, 2 of 2 | not run |

Turning forward, back and forward again also left the next Continue working. Runs where the emulator was too slow to turn the page are left out. On the fa7a424c emulator build, the recovery tool's swipe from Hill to Lake was followed by one 100 ms tap on Continue. The first tap worked in 2 of 2 runs with normal motion and 5 of 5 with reduced motion, three of those under CPU load. With reduced motion the page stayed still during the drag and changed on release. Starting on **Find on map** with reduced motion was not run.

A newly earned level-up book no longer has a page to turn. It is used only with Worlds off, and since [ddcf9be6](https://github.com/David-Ernstsson/Davio/commit/ddcf9be6) that path adds no landmark, so the book holds at most one destination. With Worlds on, the level and destination screens replace it, and the destination screen still turns when several places open together. On the same build, with Worlds off, a swipe on its level or destination page turned nothing, and the next single tap worked on both, once with normal and once with reduced motion. Its two-page turn was therefore not run. Test it if a second reward returns to the book.

The repair has not run on a phone. To check it, use a build or update from master that contains [dff7ce7d](https://github.com/David-Ernstsson/Davio/commit/dff7ce7d), with reduced motion off. Follow [recovery](#repeat-on-android) passes 1 to 3. In pass 4 complete the swipe to Lake instead of stopping mid-drag, then tap Continue once. Expect **Destinations still pending** at once. Force-stop and finish passes 5 to 7, which remove the synthetic data.

## Repeat on Android

Use a disposable Android profile with its own clean Davio Test installation from merged master and an APK containing expo-sqlite. Verify the package is `com.davio.trial.expo.test`, the expected build and update are running, and keep them fixed across restarts. Never clear personal app storage. With Tester tools on (default), stay on Welcome, open **Report a problem**, and scroll below Send. No need to send a report, select a language, use a feed, download a lesson or enable Davio Worlds. Keep the device offline to avoid update changes. On a short screen type a note, check that Send is reachable above the keyboard and dismiss the keyboard without sending. The timing table must scroll to its last line. The public and web builds have no diagnostic.

1. Tap **SQLite timing**. Expect immediate pressed feedback and a running count. Keep the sheet open until the table appears. Copy the full text before starting recovery. Record model, Android release, build, update, available space, thermal state and any stalls. Check scrolling and touch feedback during the run. Capture frame times separately with Android Studio or Perfetto.
2. Tap **SQLite recovery**. At each stop below, use Android Settings → Apps → Davio Test → Force stop, or on the dedicated test device run `adb shell am force-stop com.davio.trial.expo.test`. Relaunch, reopen the same sheet and press **SQLite recovery** again. A warm background/resume does not exercise process loss.

| Pass | Expected observation and stop |
|---|---|
| 1 | A temporary trigger refuses the session delete late in completion. Rollback and all eight checkpoint answers are checked. Force-stop at **Before COMMIT** on retry. |
| 2 | The saved session and its eight answers survived without an award. Force-stop at **After COMMIT** before the caller receives confirmation. |
| 3 | The pending receipt opens **Progress saved**. Continue to level 2. Tap **See what’s new** and force-stop at **Level acknowledged**. |
| 4 | Only the two destinations return, without artwork. Start swiping from Hill to Lake and force-stop with adb mid-drag. Do not acknowledge. |
| 5 | Destinations restart at Hill. Hold, reverse and release a swipe. Check that the page follows the finger, turns smoothly and allows Continue without artwork. Continue and force-stop at **Final acknowledgement saved**. |
| 6 | Nothing pending. Force-stop at **Second world started**. |
| 7 | The second session survives. Switching back restores the first world at level 2 with no active session, one memory and one benefit. The second world still has its own resumable session. Expect **Passed recovery** and automatic cleanup. |

[The restart check](../../src/app/tester/sqliteRecovery.ts) resubmits the same completion on each committed restart and checks durable grants and unchanged state version. The native modal uses ResultOverlay's presentation with the saved receipt. A separate marker tells the tester which state to expect. Stop only at the specified points. On failure retain the step and error, then discard only the synthetic recovery data with its named button to start again. Node exits six child processes at these boundaries and reopens the same database. It simulates presentation callbacks without a gesture or native UI.

### Android foreground journey

On the same offline Davio Test build, open **SQLite journey** from Welcome’s report sheet. The button appears only there on Android Test. It uses Documents/davio-sqlite-journey, separately from both other diagnostics. Reopen this tool after each force-stop. It boots through [WorldSession](../../src/app/WorldProvider.tsx), subscribes to the learner record and shows pending results automatically. There is no step marker. Do not send a report or clear app storage.

If Android stops the app during first setup, the directory may exist before SQLite commits the schema. The tool refuses to overwrite an incomplete database. Record the error, tap **Discard synthetic journey** on the report sheet, then reopen **SQLite journey** to start over.

1. Tap **Start story** and check for **Checkpoint 0**. Tap **Save answer** and wait for **Checkpoint 1**. Force-stop and reopen. Check that the first answer survived at checkpoint 1.
2. Tap **Fail tile save**. Expect **Couldn’t save your progress**. Tap **Try again** and check for **Checkpoint 2**. Force-stop and reopen. Check for checkpoint 2 again.
3. Tap **Fail completion**. Expect the same failure message with no celebration. Tap **Try again**. Force-stop at **Progress saved**. Reopen and check that the result returns without another answer or retry.
4. Tap **Continue**. Force-stop at level 2. Reopen and verify that only level 2 returns. Tap **Revisit**. The diagnostic ends at **Level 2 · nothing pending**. Force-stop and reopen once more. Expect the same level with no pending result. Close the journey, then use **Discard synthetic journey** to remove only this fixture.
5. Repeat without interruption. Check immediate press feedback, responsive retries and smooth navigation from the result to level 2 and back to the diagnostic. Check Android Back during open and reopen without a locked database.

The [scripted turns](../../src/app/tester/sqliteJourney.ts) use the lesson-plan package’s synthetic example, the real lesson engine and a SQLite rollback before each injected failed commit. [Node coverage](../../src/app/tester/sqliteJourney.test.ts) checks cold reopens and the same earning event. The tool uses the learner retry sheets and result overlay with no artwork. It replaces the regular Sitting controls with diagnostic buttons and keeps exits inside the modal. It neither downloads an Edition nor runs the full tab, Sitting, Hall, reminder or media flows. Verify these separately during [composed play activation](../composed-play-check.md).

The phone and emulator results cover Android Test diagnostics, plus the level-up book on the emulator. iOS and the full activated learner journey remain untested. Verify normal foreground saves, failure and retry, navigation and automatic pending-screen restoration before cutover. Record any repeated grant, dropped checkpoint, missed tap or slow tail on #1501 with the build and reproduction.
