# Slow frames in the lesson screen and the cost of the whole record (#611)

A measurement for findings 8 and 9 of the [architecture note](learner-app-architecture-594.md). No fix: performance changes wait for this.

**Status, 3 December 2026: measured.** The owner ran both measurements on Davio Test build 54 (this branch at `918c0e2`, a OnePlus CPH2653, Android 17), reported on [#426](https://github.com/David-Ernstsson/Davio/issues/426) ([frames](https://github.com/David-Ernstsson/Davio/issues/426#issuecomment-7372914036), [record timing](https://github.com/David-Ernstsson/Davio/issues/426#issuecomment-7374398165)). That build predates four changes on master, so each verdict says what the phone number still tells about today's app.

**Re-run, 3 December 2026: record timing on today's code.** After #611 closed the owner ran **Record timing** again on build 57 (`cdce6b3`, the same phone, 21:55 UTC), which has #625 and #615's `try` entries. Its numbers ([below](#phone-build-57-todays-code-median-and-longest-ms)) replace the estimates this note first gave for today's code, which were too high (#817). The frames were not counted again.

## In short

- **Neither needs work before launch.** No learner will have more than a few dozen lessons by then.
- **On today's code none of the three reaches two frames before about 1000 finished lessons** (build 57 on the phone). Saving the whole record, which a lesson does at every step, takes 14 ms at 200 lessons and 29 ms (longest 32) at 1000; the launch read 12 ms at 200 and 68 ms at 1000, once; all six progress replays 8 ms at 200 and 23 ms at 1000. With the `try` entries #615 added a lesson adds about 4.5 kB, so the save is the one that grows with every lesson; it comes to two frames (33 ms) past 1000 lessons. This note's first estimates (a two-frame save at 350 to 450 lessons, about 75 ms at 1000, half a second's launch read) were too high. The phone's 3-second replays were the band rule's, which #625 removed.
- **The lesson screen, while the voice reads: about one frame in 35 skips two or more frames, the longest 83 ms.** It does not depend on the record's size. It was taken on the screen before #615 and #576's rules 4 to 6, and the reading without the voice lasted 2 seconds, too short to judge alone. Count again on a current build.

## Question 2: saving and replaying the whole record

### How it was taken

[`tester/recordTiming.ts`](../../src/app/tester/recordTiming.ts) grows the tester's real record (`tester/records/three-lessons-in.json`, 3 lessons) to 50, 200 and 1000 finished lessons with the app's own steps (`learner.ts finishLesson`, `worlds.ts finishedLesson`), each lesson with that record's ten answers, in a catalogue of four bands and ten lessons a place (always the 1000 lessons and 100 places of the largest size, so even the 3-lesson record replays against a full catalogue). Since #615 (slice 4) each answer is also written as a first try (`worlds.ts givenTries`) before the finish, as the lesson screen does, so a lesson is eleven entries. The phone run (build 54) had no `try` entries: they came later. It then times, through `safeStore.ts`:

- **save**: one whole-record save as `App.tsx keep` does it: `JSON.stringify`, write `.part`, move the file to `.last`, move the part into place. A lesson saves this way at every step it records (`keepSitting`, #502).
- **launch read**: the launch's read: read the file, `JSON.parse`, `checkRecord`, `restore`, `leftovers`, `launch`.
- **replays**: the progress replays `App.tsx` runs from the record. `placeMoment` and `ranOutAt` run on every render of `App` (not memoised); `levelsOf` and `levelUpAt` when the record changes; `teachOnce` while a place moment waits; `worldView` when World opens.

On the phone: Tools in a lesson, **Measure**, **Record timing** (5 runs each, Hermes, the app's cache folder through `expo-file-system`, as the record is written). On a computer: `node --no-warnings src/app/measure-record.mjs 15`, on Node's file system with the phone's file steps (`storage.ts shelfIn`).

### Phone, build 54 (before #625 and #615 slice 4; median and longest ms)

| Finished lessons | Record | Save | Launch read | All six replays |
|---|---|---|---|---|
| 3 (real) | 3 kB | 4.9 (5.6) | 3.5 (3.6) | 12.9 (31.0) |
| 50 | 64 kB | 5.2 (7.0) | 8.6 (20.7) | 31.3 (106.3) |
| 200 | 257 kB | 3.4 (6.9) | 6.9 (9.6) | 162.1 (169.8) |
| 1000 | 1290 kB | 9.9 (37.9) | 42.0 (70.4) | 3068.6 (6362.6) |

Each replay alone, median: about 26 ms at 200 lessons and about 1050 ms at 1000, all six alike. (At 1000 the median for all six together is less than six times one alone, and its longest is about six times: 5 runs on a busy script engine wander that much.)

### The same code on the computer: how much slower the phone is

The computer baseline of the same code (2 December, Node 26.13.1, Windows 11, Intel Core Ultra 7 255U, 15 runs, median ms):

| Finished lessons | Record | Save | Launch read | All six replays |
|---|---|---|---|---|
| 3 (real) | 3 kB | 0.3 | 0.3 | 1.0 |
| 50 | 64 kB | 0.3 | 0.9 | 7.0 |
| 200 | 257 kB | 0.6 | 2.4 | 34.8 |
| 1000 | 1290 kB | 3.0 | 12.8 | 281.7 |

So the phone took about **3 times** the computer's time to save and read at 1000 lessons (9.9 against 3.0, 42 against 12.8), and **5 to 11 times** for the replays (162 against 35 at 200, 3069 against 282 at 1000). A small save also costs the phone about 4 to 5 ms of file steps, whatever the size. The estimates for today's code below use these multiples: a phone save as about 3 times the computer's plus 4 ms, and a replay as 5 to 11 times. That is an extrapolation: the replay multiple was measured on the band rule's work, which grew faster than the record, and the save multiple on a record of 1.3 MB, not 4.5 MB.

### Today's code on the computer (3 December, master with this branch, same machine, 15 runs, median and longest ms)

| Finished lessons | Record | Save | Launch read | All six replays |
|---|---|---|---|---|
| 3 (real) | 3 kB | 1.4 (1.7) | 0.4 (3.7) | 1.7 (8.2) |
| 50 | 213 kB | 2.2 (2.5) | 6.9 (11.2) | 3.3 (10.8) |
| 200 | 888 kB | 4.2 (5.8) | 35.7 (44.0) | 7.1 (17.6) |
| 1000 | 4498 kB | 22.7 (29.8) | 169.4 (198.3) | 20.3 (25.3) |

Each replay alone, median ms: at 200 lessons `worldView` 1.4, `levelsOf` 1.9, `levelUpAt` 0.0, `placeMoment` 0.4, `ranOutAt` 0.4, `teachOnce` 0.5; at 1000 lessons 4.3, 4.7, 0.1, 4.4, 4.0 and 5.2. The laptop's numbers wander by up to two times from run to run; the shape does not.

Two changes on master since build 54 show here:

- **#625 removed the band rule, and with it the cost that grew faster than the record.** The same records without `try` entries now replay in about 3 ms at 1000 lessons, against 282 ms on build 54's code: the phone's 3 seconds no longer exist. (A 9-run comparison the same day, without and with `try` entries, all six replays at 1000 lessons: 2.7 ms and 27.7 ms; save 4.0 and 25.1 ms; launch read 35 and 175 ms.)
- **#615's `try` entries make the record about 3.5 times as large**: about 4.5 kB a finished lesson, against 1.3 kB. Ten first tries carry the same answers as the lesson's own entry, so they are about 70 % of the record. The replays walk them: most readers check each entry's kind and skip `try`, and scoring (`firstResponses`, which the mix and Stages use) reads each as a sitting of its own. That makes the replays about 7 to 10 times as slow at 1000 lessons (about 3 ms without them, 20 to 28 ms with them over the two runs), and the save and launch read grow with the size.

### Phone, build 57: today's code (median and longest ms)

Build 57 (`cdce6b3`, CPH2653, Android 17, 3 December 2026 21:55 UTC, 5 runs each), after #611 closed: #625 and #615's `try` entries are in it, so its records are as large as the computer's today.

| Finished lessons | Record | Save | Launch read | All six replays |
|---|---|---|---|---|
| 3 (real) | 3 kB | 4.0 (5.9) | 3.5 (4.8) | 12.7 (36.2) |
| 50 | 213 kB | 6.9 (7.9) | 10.5 (25.7) | 13.9 (38.5) |
| 200 | 888 kB | 14.0 (19.6) | 12.2 (39.9) | 8.3 (20.8) |
| 1000 | 4498 kB | 28.7 (32.2) | 68.3 (80.2) | 23.2 (40.6) |

Each replay alone, median ms:

| Finished lessons | `worldView` | `levelsOf` | `levelUpAt` | `placeMoment` | `ranOutAt` | `teachOnce` |
|---|---|---|---|---|---|---|
| 3 | 5.0 | 9.1 | 0.4 | 7.1 | 7.3 | 5.8 |
| 50 | 6.9 | 7.9 | 0.9 | 6.7 | 8.3 | 7.2 |
| 200 | 10.9 | 7.1 | 0.8 | 12.5 | 10.8 | 8.2 |
| 1000 | 3.9 | 5.8 | 0.4 | 3.8 | 3.9 | 4.4 |

Against today's computer the phone took about 1.3 times as long to save at 1000 lessons (28.7 against 22.7) and less than half as long to read at launch (68 against 169): the computer's numbers wander by up to two times, and build 54's multiples, taken on a smaller record and the band rule's work, do not carry over. Each replay alone is quicker at 1000 lessons than at 200, and all six together are not the sum of each alone: 5 runs on Hermes wander that much, so the replays say only that they stay well under two frames.

### Verdict

From build 57's phone numbers.

- **Saving the whole record: not before launch, and not at 1000 lessons either.** 14 ms a save at 200 lessons and 29 ms (longest 32) at 1000, at every step of a lesson: under two frames (33 ms) at the largest size measured. It is the one that grows with every lesson, so a save of two frames comes past 1000 lessons of the synthetic record, and sooner for a real one, which is larger (see Not measured). The `try` entries are most of that size. The fix would be in what is kept (shorter tries, or tries dropped once the lesson's entry holds the same answers) or in not writing the whole record at each step. The first estimate, about 75 ms at 1000 lessons and two frames at 350 to 450, was too high.
- **Launch read: not before launch.** 12 ms at 200 lessons and 68 ms (longest 80) at 1000, once at launch. The first estimate was about 0.1 s and 0.5 s.
- **The replays: not before launch.** `placeMoment` and `ranOutAt` together, on every render of `App`, take about 23 ms at 200 lessons and 8 ms at 1000 (the run wanders; see above), and all six 8 and 23 ms. The first estimate was 4 to 9 ms at 200 and 40 to 90 ms at 1000. A memo kept beside the record would end what there is.

## Question 1: slow frames in the lesson screen

### How it was taken

Tools in a lesson, **Measure**, **Count frames** ([`tester/Measure.tsx`](../../src/app/tester/Measure.tsx)): it counts the real lesson screen's frames while the tester reads, on both threads, split by whether the voice is reading (narration's `text`):

- the drawing thread's, with Reanimated's frame callback, as the read-along check counts them (#576);
- the script thread's, with `requestAnimationFrame`.

Frames over 17 ms (one 60 Hz frame missed) and over 34 ms (#576's slow frame) are counted, with the longest. A slow drawing frame with a steady script thread is native layout and drawing; a slow script frame is React's own work.

### Phone, build 54 (a lesson of *En lagom byrå*, text size 1)

| Thread, voice | Frames | Time | Over 17 ms | Over 34 ms | Longest |
|---|---|---|---|---|---|
| Drawing, silent | 121 | 2 s | 7.4 % | 0.8 % | 44 ms |
| Drawing, reading | 2707 | 46 s | 3.3 % | 2.8 % | 83 ms |
| Script, silent | 127 | 2 s | 22.0 % | 1.6 % | 44 ms |
| Script, reading | 2590 | 47 s | 34.5 % | 4.6 % | 90 ms |

- **These are the screen before #615 and #576's rules 4 to 6.** #615 moved both lesson screens onto `@davio/lesson-engine` (`excursionPlay.ts`, `practicePlay.ts`), and #576 added read-along rules 4 to 6, both after build 54. Today's screen may be faster or slower.
- **The silent window is 2 seconds** (the voice was started about 2 seconds after counting began), about 120 frames: too few to judge alone or to compare with the voice. The comparison it was meant for (does the voice cost frames?) is open.
- **While the voice reads, the drawing thread holds about 59 frames a second, and 2.8 % of its frames (about one in 35) skip two frames or more**, the longest 83 ms (five frames). On #576's own check screen, before #593, a 171-word passage gave 5.4 % slow frames, longest 67 ms.
- **The script thread is slow more often**: about 55 frames a second, 4.6 % over 34 ms, longest 90 ms. Its 34.5 % over 17 ms is mostly a frame landing just after 16.7 ms, not a missed frame; the count over 34 ms and the frame rate say more. That some script frames are slow without a slow drawing frame says React's work on the word steps is part of it, not only drawing; the two counts cannot be matched frame by frame.

### Verdict

**Not before launch on this evidence; count again on a current build.** About one stutter in 35 frames while the voice reads, with no frame near a tenth of a second, is visible but small. It does not depend on the record's size, except that the save at each lesson step (above) adds to the script thread at a few hundred lessons. The recount, on a current Davio Test build: 30 seconds of reading without the voice before starting it, then 30 seconds with it, on the same kind of long passage.

## The phone step

About 10 minutes on the phone, on a Davio Test build that has this branch's Tools. Phone charged or plugged in, no battery saver.

1. Open a lesson with a long passage (Explore, a lesson of 18 or more beats, such as *Pepparkakor i fel ugn*). Read until the longest passage is on the screen.
2. **Tools**, **Measure** (beside Close), **Count frames**. The sheet closes. Scroll and read the passage for about 30 seconds without the voice: start it only after that.
3. Start the voice on that passage and let it read for about 30 seconds with the words brightening.
4. **Tools**, **Stop counting**. The numbers show in the sheet and go as a report.
5. In the same sheet (the row stays open), **Record timing**. Leave the phone on the sheet, touching the screen now and then so it stays on, until the numbers show (a few minutes; the 1000-lesson record takes longest). They go as a report too.

## Not measured

- The lesson screen's frames on today's code: counted on build 54 only. Record timing was re-run on build 57.
- A record with practice answers (`responses`), harder texts or many places opened: the synthetic records hold finished lessons and their first tries only, so a real record of the same length can be larger. The synthetic one is smaller than the app's in three more ways: lesson ids of about 10 characters against the app's 22 (`excursion-969d825ce299`, three times in each entry), no Edition id on each entry, and no Evaluations on the finished lesson. Real ids alone add about 10 %; the 4.5 kB a lesson is a lower bound.
- `introAt`, `stageAt` and the levels view's own replays; the replays inside the lesson screen.
- Frames during an answer's feedback, the Hall or World; only reading, with and without the voice.
- The rest of a lesson step's work besides the save: `givenTries` adds the tries through `add`, which builds a set of every entry's id at each step (about 11,000 at 1000 lessons).
- What `JSON.stringify` costs on the script thread inside a running lesson, against the timing here, which runs with the app idle.
