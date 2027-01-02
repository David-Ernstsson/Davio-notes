# Lesson delivery on the phone: the Android baseline (#1237)

The baseline for [Lessons ready before Start](https://github.com/David-Ernstsson/Davio-content/issues/1724): where today's app spends time between the Start tap and the first spoken word on a real Android phone, and how often a Start meets the gate (the loading screen before a lesson that is not whole on the phone). It is measured on the unmodified delivery path, before [the downloader ticket](https://github.com/David-Ernstsson/Davio/issues/1243) changes it, and [verification](https://github.com/David-Ernstsson/Davio/issues/1247) repeats it on the same phone.

**Status, 19 December 2026: the measuring tool is built; no phone run yet.** PC figures from 17 December are in the map. They are not phone figures and do not stand in for them.

## What the tool is

The Davio Test build only; the public build carries none of it (`src/app/ci/check-test-build.mjs` checks its strings are absent). It does not change how delivery behaves unless a measuring aid below is set.

- **A delivery report for each lesson Start.** From the Start tap (Explore's Start, or Start in a place's view) to the lesson's first spoken word, or to leaving before it. The last one shows, as text that can be selected, at the foot of the **Delivery measure** group in Tools. With **Report each Start** on it is also queued as a report like a frame count and arrives on [Field reports](https://github.com/David-Ernstsson/Davio/issues/426); off, nothing is sent. A Continue (the button on a lesson already started) is reported the same way.
- **A background summary on demand.** What the background queue fetched since the app opened, or since the last summary, and what the phone holds of downloads.
- **Downloads during a frame count.** The frame count's report (in a lesson: Tools, **Measure**, **Count frames**) has a line saying how many files and kB the downloader fetched while the frames were counted, and how many of those were the background queue's, then the aids as they were at the end of the count.

### Where the controls are

- **Explore: Tools, group "Delivery measure".** Network, Requests at once for a lesson, Report each Start, Hold download ahead, **Forget downloaded lessons**, **Background summary**, and the last delivery report.
- **In a lesson: Tools, Measure.** Network, Requests at once, Report each Start and Hold download ahead, the last delivery report, and Count frames. Network and Report each Start are read at the next Start's tap. Requests at once applies to each transfer that starts from then on. Hold download ahead empties or refills the background queue at once, during play too. Forgetting is on Explore only: a lesson that is open plays from those files.

### The measuring aids

Off until set. **Report each Start**, **Hold download ahead** and **Requests at once** last until the app is closed (swiped away or the phone restarts), so one left on cannot change a later run unseen. **Network** is kept on the phone. Each report names all four.

| Aid | What it does | Default |
|---|---|---|
| Network | A label for the report: Wi-Fi, Mobile good, Mobile slow, Throttled. Measures nothing itself. | not set |
| Requests at once for a lesson | How many files a waiting screen may fetch at once: 12 (today's), 4 (build 74's) or 24. The background's share stays 4. | 12 |
| Report each Start | Queues each Start's delivery report to Field reports. Off, the report only shows in Tools. The background summary and the frame count are sent by their own buttons either way. | off |
| Hold download ahead | Empties the background queue and keeps it empty. What a screen waits for (Explore's pictures, a lesson's loading screen) still downloads. Turning it off fills the queue again at once. | off |
| Forget downloaded lessons | Deletes, for every lesson of the Edition, its narration, word and item clips, word times, word-clip index, dictionary and its chapter and Hall pictures. It keeps each lesson's Explore picture, the place pictures and the Edition. Clips shared between lessons go too. It says how many files went. | |

## Before the first run

1. Install the Davio Test build to be measured and note its build line (Tools shows it).
2. Profile: **Tester tools** on.
3. Explore, Tools, Reports: the unsent count is 0 (Export if it stays above). Reports wait on the phone until the worker confirms them, so a run with no connection still reports later.
4. Look at the **endpoint** line of the first report: the r2.dev developer address is rate limited. Until [the custom domain](https://github.com/David-Ernstsson/Davio/issues/541) is live every run is on it. The content address is built into the app, so a run on the custom domain needs a Davio Test build made with it; repeat the key runs (scenario 1 and 6 below) on such a build before verification.
5. The reference lesson is German `excursion-0ee0c52940e5`. Where a scenario needs it, it must be offered on Explore. If it is not, use the German lesson Explore offers and write its id in the Results.

## Runs

**Every scenario starts by turning Report each Start on** (Explore, Tools), and again after each relaunch, which turns it off. A run whose report says `report each Start: off` was not sent: copy it from Tools into the Results by hand.

**At least 5 runs a cell, 10 for scenario 1 on Wi-Fi and Mobile slow at 12.** With 5 runs the median is the third and p90 is the slowest, so p90 only means something at 10. A run that fails (a failure line above 0, or "left before open" because it stopped) is kept and counted as a failure, never as a success, and never re-run until it passes.

Between runs, wait until the report has appeared in Tools (about a second after first speech).

### 1. Uncached Start, nothing downloading ahead (German, the reference lesson)

For each network profile, at Requests at once 12, then 4, then 24:

1. Close the app (swipe it away) and open it again: forgetting deletes files, but what the app has read of a lesson stays in memory until it closes (the word dictionary is one), and would make the next run partly warm.
2. Explore, Tools: turn **Report each Start** on, set **Requests at once**, turn **Hold download ahead** on (all three were reset by the relaunch); check **Network**.
3. **Forget downloaded lessons**. Close Tools.
4. Tap the reference lesson's Start (Continue from the second run on: the same files and the same loading screen; leave at first speech each time, so it reopens at the start).
5. When the voice starts, leave the lesson (its Back).
6. Repeat from 1.

Read: `gate ready ms`, `clip transfers ms`, `index available ms`, `fetch ms per file`, `move ms per file`. The difference between asks at once 4, 12 and 24 sets the number for #1243. What fetching the word-clip index early would save is only an estimate here (see What it cannot see).

### 2. Onboarding in flight (German, then Swedish)

The first Start of a new learner, while onboarding's download ahead may still be fetching it.

1. Send the reports (step 3 above), then Android Settings, Apps, Davio Test, Storage, **Clear storage**. This resets everything, the Network label too: write the network in the Results instead.
2. Open the app, pick the language, read the culture moment and answer the level question at an ordinary pace.
3. On Explore, Tools: turn **Report each Start** on, close Tools. Then tap the recommended lesson's Start straight away, and listen until the voice starts.
4. Repeat from 1, 5 times a language. Then 3 runs a language tapping through onboarding as fast as you can.

Read: `met the gate`, `lesson files here at Start`, `clips here at Start`, `requests in flight at Start`, `requests other … background`.

### 3. Returning learner, clips shared with another lesson (German)

1. Relaunch the app as in scenario 1, then Explore, Tools: **Report each Start** on, **Hold download ahead** on, **Forget downloaded lessons**.
2. Start another German lesson offered at the same place; leave at first speech.
3. Start the reference lesson; leave at first speech.
4. Repeat from 1, 5 times.

Read the second report of each pair: `clips here at Start` is what the first lesson left that the reference lesson shares.

### 4. Fully local

1. Explore, Tools: **Report each Start** on, Hold download ahead off. On Wi-Fi, stay on Explore and tap **Background summary** once a minute: when one says `background: 0 files`, the queue has finished.
2. Tap Start on the recommended lesson. The report should say `met the gate: no` and `opened: at once, no loading screen`.
3. Leave at first speech, then tap its Continue: `met the gate: no`, `opened: through the loading screen` (a Continue always shows the loading screen's least time).
4. Repeat 3 for 5 Continues. A new Start at once needs a lesson not started yet: take each one the journey (scenario 6) offers.

### 5. Good against slow network

Scenarios 1 and 3 on **Wi-Fi**, **Mobile good** (full signal), **Mobile slow** (weak signal, or 3G only in the phone's settings) and, if available, **Throttled** (a hotspot or router with a bandwidth limit; write the limit in the Results).

### 6. A realistic journey: how often a Start meets the gate

Hold download ahead off, Requests at once 12. Each day, and after any time the app was closed, turn **Report each Start** on first. Use the app as a learner would over a few days: the first lesson after onboarding, the recommendation, another offered lesson, the next place when it opens. Every Start sends its report; do not leave early. Count `met the gate: yes` against all Starts, and the `gate ready ms` of those that met it. At the end of each day, Explore, Tools, **Background summary**: `phone holds` is what a place's Explore selection has put on the phone.

### 7. The background queue during play

1. Relaunch the app (Hold download ahead is then off). Explore, Tools: **Report each Start** on, **Forget downloaded lessons**; put the app in the background and back, so the queue starts again.
2. Start a lesson; once it plays, Tools, **Measure**, **Count frames**; close Tools, let the voice read for about a minute, then Stop counting.
3. The last line, `Downloads during the count`, says how much the background fetched meanwhile.
4. 5 counts with the queue running, then 5 with **Hold download ahead** on (that line then reads 0 files). Compare `over 17 ms` and `longest` between the two.

## Reading a report

One measure a line, `label: value`; the labels do not change. All `ms` are from the Start tap on the phone's clock, each taken where it happens, never worked out from another; a negative one began before the tap. `-` means it did not happen.

| Line | Meaning |
|---|---|
| `endpoint` | The content address and its kind: `developer address (r2.dev)` or `custom domain`, and the bucket. |
| `network`, `asks at once`, `background at once`, `download ahead`, `report each Start` | The aids as they were at the tap. |
| `outcome` | `first speech`, `left before open` (Back from the loading screen) or `left before speech`. |
| `met the gate` | `yes` when the lesson was not whole on the phone at the tap: a lesson file, the word-clip index or a word or item clip was missing. |
| `opened` | Through the loading screen, or at once. A Continue always opens through it. |
| `lesson files here at Start` | The lesson's own files (narration, word times, word-clip index, dictionary, pictures) on the phone at the tap: the cache hits. |
| `clips here at Start` | Its word and item clips on the phone at the tap: those here at the end that no transfer touched since the tap. `unknown` when its word-clip index was never on the phone. |
| `index available ms` | The word-clip index moved into place. The clips can only be asked for after it. |
| `lesson file transfers ms`, `clip transfers ms` | The first transfer's start to the last one's end. |
| `lesson files on phone ms` | All lesson files on the phone, before the app reads them to check them. At once: the same as `gate ready ms`. |
| `lesson files ready ms` | All lesson files on the phone and read: the dictionary, word times and word-clip index parsed, the narration's sources set. |
| `gate ready ms` | Everything the loading screen waits for is here (or the clip wait gave up): the lesson may open. |
| `loading screen gone ms` | The loading screen lets the lesson open; at least its 1.5 s least time after it shows. |
| `first paint ms` | The frame after the lesson screen is first drawn. |
| `first speech ms` | The narration's player reports it is playing. |
| `requests …` | Transfers started after the tap: the lesson's files, its clips, those already running at the tap, and others (`background` the queue's). |
| `kB …` | Bytes moved onto the phone by those transfers. |
| `failures` | Transfers that failed or were stopped; `absent (404)` the bucket lacks the file, which no retry brings. |
| `clips missing at open` | Clips not on the phone when the lesson opened: those words play silent today. |
| `fetch ms per file` | Each transfer's start to its file being whole: n, sum, p50, p90, max. |
| `move ms per file` | Moving that file into place (the part file renamed). |
| `row` | The same Start on one line, for a table (below). |

**The `row:` columns**, separated by ` | `: lesson, language, network, asks at once, download ahead, met the gate, outcome, lesson files here/all, clips here/all, index available ms, last lesson file ms, last clip ms, gate ready ms, loading screen gone ms, first paint ms, first speech ms, requests (files and clips), kB (files and clips), failures (files and clips), clips missing at open, fetch ms sum, move ms sum, move ms p90.

A background summary: `since`, then `background` and `asked` (files, kB, failed, absent), the aids, and `phone holds` (files and kB in the app's downloads folder).

A frame count's report ends with `Downloads during the count` and the aids (`network`, `asks at once`, `background at once`, `download ahead`, `report each Start`).

## What it cannot see

- **Every time is the script thread's.** A mark is taken when the app's JavaScript hears of the event. A busy script thread hears late, so a mark can be later than the event, never earlier.
- **Fetching and writing are not separable.** Android streams each download straight into its part file on a background thread. `fetch ms` is the network and that write together (plus the file size read the download makes at its end); `move ms` is only the rename into place, on the script thread. The cost of writing hundreds of small files therefore shows as `fetch ms` that does not shrink with the network, and as `move ms`.
- **The early-index saving is not measured.** Fetching the word-clip index before the loading screen's lesson files (#1243) is not built. `index available ms` and the first clip transfer's start (`clip transfers ms`) are two direct marks; any saving read from the gap between them is an estimate, and is written as one in the Results. It is measured when #1243 builds it.
- **Reading the lesson files is timed apart only once.** `lesson files ready ms` includes the app reading and parsing its dictionary, word times and word-clip index; `lesson files on phone ms` is just before. On a Start that opens at once that reading happens before the tap is accepted, inside `gate ready ms`, and is not timed apart.
- **Waiting for a free slot is not timed per file.** A file waits while the requests at once are taken; that time is in `clip transfers ms` and `gate ready ms`, not in `fetch ms`.
- **First paint** is the next frame the script thread sees after the lesson screen is committed, not the moment pixels reach the display.
- **First speech** is the player's first status report saying it plays (every 100 ms), so up to about 100 ms after the sound starts. It is the narration's only: an item's own clip does not count.
- **Audio smoothness is not measured.** A frame count counts frames on the drawing and script threads; a stutter or gap in the voice while the background queue runs is not seen. Listen, and write what you hear in the Results.
- **Clips here at Start** relies on files reaching the phone only through the one downloader (true today).
- **Failures** tell a 404 apart; all others (no connection, a timeout, the loading screen's stop after 20 s without bytes, a move that failed) count together as failures.
- **Phone holds** reads the downloads folder (`content/files`): the file count leaves out part files a cut-off download left, the kB include them. Not the Edition or the learner record.
- **Forget downloaded lessons** deletes files only: what the app has already read stays in memory until it closes (the word dictionary is one). The runs relaunch the app before each uncached Start for that reason.
- **The trace costs a little** in the Davio Test build: a few calls per transfer, a look at the lesson's files at the tap, and, about a second after first speech, reading its word-clip index once to build the report and sending that report (an upload while the voice reads).
- **The web render** reports no bytes and no phone holdings; its numbers are not phone numbers.

## Results

Each run's report is a comment on [Field reports](https://github.com/David-Ernstsson/Davio/issues/426); link the comments here and paste the `row:` lines into the tables. An outlier is kept in the figures: write in its `outlier` cell what was seen (a call, the screen off, a slow tower), and count it under Outliers. The Rows table's `outlier` column is filled by hand; the `row:` line ends before it.

### Runs

| Scenario | Build | Phone, Android | Endpoint | Network | Asks | Runs | Gate ready ms, median (p90) | First speech ms, median (p90) | Met the gate | Failures | Outliers | Reports |
|---|---|---|---|---|---|---|---|---|---|---|---|---|

### Rows

| lesson | lang | network | asks | ahead | met | outcome | files here | clips here | index ms | last file ms | last clip ms | gate ready ms | screen gone ms | paint ms | speech ms | requests | kB | failures | missing | fetch sum | move sum | move p90 | outlier |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|

### The journey (scenario 6)

| Day | Starts | Met the gate | Gate ready ms of those, median (p90) | Phone holds |
|---|---|---|---|---|

### Frames with the queue running (scenario 7)

| Queue | Counts | Downloads during the count | Drawing, voice reading: over 17 ms, longest | Script, voice reading: over 17 ms, longest | Voice heard (gaps, stutters) | Outliers |
|---|---|---|---|---|---|---|

## Index comparison on the retry build (#1243)

Keep the original baseline APK and its results separate. In a separate Test install use the same device, Edition, endpoint and Wi-Fi, 12 requests and **Hold download ahead**. Start the reference lesson through speech once to populate its index. Before each sample wait for all transfers to finish, leave the lesson and reopen Tools on Explore.

- For a warm index press **Forget lessons but keep indexes**. Verify that only the invitation and index are here at Start and no clips are local.
- For a cold index press **Forget downloaded lessons**. Verify only the invitation is here, with no index or clips.

Alternate conditions on the same lesson, at least five runs each. Save each delivery report through speech. Record the index, first clip, ready, paint and speech times, requests, bytes and failures. Report medians and nearest-rank p90. Keep incomplete runs and cache exceptions separate with the reason. The difference in measured ready times estimates the effect of the local index on this device.
