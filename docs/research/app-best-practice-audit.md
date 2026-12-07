# Learner app: best-practice audit

5 December 2026. This audit compares the learner app (`src/app`, Expo SDK 58, React Native 0.88, React 19.3, Reanimated 4.7) with how a modern, excellent Expo and React Native phone app is built. Its yardstick is the standards page `docs/code-standards.md` (branch `claude/code-standards`, [PR #739](https://github.com/David-Ernstsson/Davio/pull/739)). Every ADR and written decision was treated as open. Nothing was changed in the app and no tickets were opened; the owner decides what to fix.

All file and line references are to master at `be7ea1b2`. The audit is a reading of the code, the ADRs, the research notes, and the issues and PRs from 19 November to 5 December. Nothing was run on a phone, so every "what the learner feels" comes from reading the code, not from watching it. The places where this matters are flagged, and everything that was not checked is listed [at the end](#not-checked).

## Re-check, 7 December 2026

The findings below were checked again against master at `fb08ceea` and the merged [standards page](../code-standards.md), by reading the code; nothing was run. Since the audit, 12 PRs merged, the standards were rewritten after the owner's decisions of 5 and 6 December, and [#759](https://github.com/David-Ernstsson/Davio/issues/759) ticketed the loading and download work. The rest of this document is unchanged, so where it and this section differ, this section is right. `App.tsx`, `World.tsx`, `storage.ts`, `safeStore.ts`, `keyboardRoom.ts` and `narration.ts` have not changed, so their line numbers still hold.

| # | Finding | Now | Note |
|---|---|---|---|
| 1 | No native navigation, Back or tab memory | Still true | No ticket. |
| 2 | Buttons show nothing while pressed | Still true | 18 of 70 `Pressable`s show a pressed state; about 43 real controls show nothing, the answer options (`answerParts.tsx`), the voice player and the lesson header among them. #759 covers only cards and rows in Explore, Practice and World. |
| 3 | Drags do not follow the finger | Half fixed | The carousel is a native snapping row now (`Carousel.tsx`). The World map is unchanged and listed under "later" in #759. |
| 4 | Explore pictures are seen arriving | In #759, parts 3 and 4 | Still true in code. `Sitting.tsx:138` also fetches the Hall picture mid-lesson, which #759 does not name. |
| 5 | A lesson start can spin forever | In #759, part 2 | Still true in code. The Edition check at `contentStore.ts:96` has no bounded wait either. |
| 6 | The keyboard covers the field, then the screen jumps | Still true | No ticket. |
| 7 | Sheets pop in and cannot be pulled down | Still true | No ticket. |
| 8 | White splash, then a blank page | Still true | The missing startup measure is no longer a rule. |
| 9 | Verdicts by colour alone; TalkBack hears none | Partly fixed | #715 and #757 gave marks one rule (`answerMarks.ts`), but a mark is still only a colour and the feedback bar is not announced. The code basics in §10 apply now. |
| 10 | No crash reporting; a bad Edition throws at load | Still true | No ticket. |
| 11 | No over-the-air updates | Still true | Not a standards matter. |
| 12 | The record's cost grows with history | Partly in #759 | The synchronous writes are in #759. The replays on every shell render (`App.tsx:290`, `:349`) are not. |
| 13 | Narration plays over music; gaps between clips | Still true | `narration.ts:19` swallows an error. |
| 14 | State is set on every scroll event | Still true | `GrammarPage.tsx:41`, `WordCard.tsx:187`. No ticket. |
| 15 | Predictive back off; large screens | Still true | Not a standards matter. |
| 16 | Very large files | Partly in #759 | `Sitting.tsx` (1,649 lines) is part 7 of #759. `Practice.tsx` (1,143), `App.tsx` (937) and `World.tsx` (918) wait for a change that reworks them. |
| 17 | Tests cannot see the phone | No longer a breach | The owner chose unit tests for rules and six smoke journeys. The audit's "about 40 journeys" is out of date. |
| 18 | Shared tester token; the public build cannot judge | Still true | Before launch. |
| 19 | Three animation systems | No longer a breach | The standards accept existing `Animated` on the native driver. |
| 20 | Trial name and package | Still true | Before launch. |

**The section-by-section breaches** still stand, except:

- §2 "tests cannot see the phone", §6 "no startup measure", §8 import styles and the flat folder, and §9 long headers on existing files are not breaches of the merged page.
- §10: the audit's "no `allowFontScaling={false}`" is no longer true (below).

**Found in this pass, not in the audit:**

1. `StoryTurn.tsx` has ten `allowFontScaling={false}`, added since by #714. The text is scaled by hand, so it follows the system size, but it breaks the wording of §10.
2. "A lesson plays with everything or not at all" (§7) is not what the code does: a lesson plays without its word times (`contentStore.ts:268`), goes on past a clip that cannot play (`Sitting.tsx:332`), and never stops for a failed picture (`pictures.ts`). #759 records the decision; no part builds it yet.
3. `Carousel.tsx:30` is new code with a reduced-motion read that does not ignore a late result (§3).
4. Two smoke journeys wait a fixed time: `playwright/check-lessons.mjs:99` (400 ms) and `check-word-card.mjs:52` (250 ms). §2 says a journey never does.
5. Tests that sleep or read the real clock remain in `tester/report.test.ts`, `tester/send.test.ts` and `speech/speech.test.ts`.

**The standards page's two misfitting examples** are still cited there: PR #736 under history growth and PR #735 under swallowed errors. The audit's replacements were #611 and #520.

**Not checked in this pass:** anything on a phone or in the web render; contrast; the recurring-fault table and the ADR verdicts below; the generated Android files.

## Summary

**The verdict.** The rules layer is good: pure TypeScript with unit tests, a content store built the React way, a safe record writer, and Hermes with the New Architecture on. The shell around it is not. It is a single-page web app moved onto a phone.

- **Screens.** They swap one tree for another with no native transition, no swipe-back and no predictive back. Tabs are thrown away on every switch.
- **Motion.** Gestures run on the JavaScript (JS) thread, or wait for the finger to lift. No gesture library is installed.
- **Sheets and keyboard.** Sheets are plain views that pop in and out. The keyboard is handled by hand and catches up only after it has finished opening.
- **Presses and waits.** Most buttons show nothing while the finger is down. A lesson start on a dead connection spins with no end.
- **Public build.** It reports no crash, gets no over-the-air fix, and opens on a white splash.

None of these came from an ADR that weighed the choice. They came from [ADR-0012](../adr/0012-one-learner-app.md), which made the throwaway Expo trial the product without an architecture pass. They also came from the #594 research, which ruled out a navigation library on 2 December.

**The top ten, by what the learner feels.**

| # | What the learner feels | Fix | Size | Overturns |
|---|---|---|---|---|
| [1](#1-screens-swap-with-no-native-motion-back-or-memory) | Screens cut with no slide. There is no swipe-back and no predictive back, and tabs forget where they were. | Expo Router on a native stack, with real tabs | large | #594 "no navigation library"; ADR-0012's missing architecture pass |
| [2](#2-most-buttons-show-nothing-while-the-finger-is-down) | Most buttons, the answer options among them, show nothing while the finger is down. | One kit pressable with a ripple or pressed state | medium | — |
| [3](#3-drags-do-not-follow-the-finger) | The Places carousel moves only on release. The World map's pan, pinch and fling stutter when the app is busy. | `react-native-gesture-handler` with Reanimated worklets | medium | — (the standards page already asks for it) |
| [4](#4-pictures-are-seen-arriving) | An opened Explore entry shows an empty field, then the picture pops in. | Prefetch when the card is on screen, and hold the reveal until it is loaded | small | 1 Dec decision in `pictures.ts` (already overturned by the page) |
| [5](#5-a-lesson-start-can-spin-forever) | On a dead connection, Start spins forever with no note and no way on. | Bound the download, then show a no-connection note and progress | medium | — |
| [6](#6-the-keyboard-covers-the-field-then-the-screen-jumps) | The keyboard covers the answer field while it slides up, then the screen jumps. | `react-native-keyboard-controller` | medium | — |
| [7](#7-sheets-pop-in-and-cannot-be-pulled-down) | Sheets appear and vanish at once and cannot be pulled down. | Native form sheets, or a Gesture Handler sheet | medium | ADR-0008's CSS-still kit, as applied to sheets |
| [8](#8-startup-opens-on-a-white-flash-then-a-blank-page) | A white splash, then a blank dark page, then the app. | Configure the splash plugin and hold it until boot is done | small | — |
| [9](#9-right-and-wrong-are-said-by-colour-and-talkback-hears-no-verdict) | TalkBack hears no verdict. A wrong pair is only a red ring when reduced motion is on. | Announce the verdict, add a mark beside the colour, and give options their state | small–medium | — |
| [10](#10-a-crash-in-the-public-build-is-invisible-and-a-bad-edition-is-a-launch-crash) | A crash closes the app and the owner never hears about it. A bad bundled Edition crashes the app at launch. | A crash reporter in both builds, and a boot that cannot throw | medium | README "only an own-words answer leaves the phone" |

Next by impact:

- No over-the-air code fixes ([11](#11-every-code-fix-needs-a-new-apk)).
- A whole-record write on the JS thread at every step, and the record replayed on every render of the shell ([12](#12-the-record-costs-more-with-every-lesson)).
- Narration that plays over the learner's music ([13](#13-narration-plays-over-the-learners-music-with-gaps-between-clips)).

**Behind most recurring faults** are two findings that rank lower by feel. One is a shell that holds all app state in one 780-line component, with a lesson screen of 30 `useState` and 30 effects ([16](#16-all-app-state-lives-in-one-component-and-the-big-screens-are-monoliths)). The other is a merge gate that runs on the web render, with no component tests ([17](#17-the-tests-cannot-see-what-breaks-on-the-phone)). In the issues and PRs from 19 November to 5 December, about 24 faults were found on the owner's phone and about 3 real app bugs were caught by a check ([recurring faults](#recurring-fault-patterns)).

**What stays.**

- The content store (`useSyncExternalStore`) and the safe record writer.
- Pure rules behind package `index.ts` files.
- The Test and public build split, with its bundle check.
- Expo versions current for SDK 58, Hermes, the New Architecture and edge-to-edge.
- Preloaded answer sounds, and the read-along's own store.
- No haptics: that is a [product decision](../product-experience/feedback.md), not a gap.

## Findings, ranked by learner impact

Each finding gives: what the learner feels, best practice with its source, the evidence, the fix, the size, and what it overturns. Size: small is one building session, medium is two or three, large is a map with child tickets.

### 1. Screens swap with no native motion, Back or memory

- **The learner feels:**
  - Moving between Explore, a World, Levels, a lesson, the Hall and Practice is a cut. The old screen vanishes and the new one appears, with no push or slide.
  - On iOS there would be no swipe-back. On Android there is no predictive-back peek.
  - Switching tabs throws away Explore, Practice or Profile. Scroll position and open cards survive only where someone wrote restore code for them.
  - No link or future notification can open a screen.
- **Best practice:**
  - A native stack uses the platform's own transitions, swipe-back and system Back ([react-native-screens native stack](https://github.com/software-mansion/react-native-screens/blob/main/native-stack/README.md)).
  - Expo Router puts that stack, tabs, typed routes and deep links on the file structure ([Expo Router, SDK 58](https://docs.expo.dev/versions/v58.0.0/sdk/router/)).
  - Tab navigators keep visited tabs mounted.
  - Android 15 and later preview Back by default ([predictive back](https://developer.android.com/guide/navigation/predictive-back-gesture)). On Android 16 the opt-out is documented as temporary ([Android 16 behaviour changes](https://developer.android.com/about/versions/16/behavior-changes-16)).
- **Evidence:**
  - `App.tsx:133`: the screen is one value, not a stack.
  - `App.tsx:184-187`: route, tab and screen are three `useState`s.
  - `App.tsx:800-841`: an `if (screen === …) return` chain picks the screen.
  - `App.tsx:194`: `levelsFrom` hand-tracks where Levels was opened from.
  - `App.tsx:873`, `:889`, `:911`: each tab renders only while it is selected.
  - `App.tsx:189-191`: Practice's scroll and open card are kept in a ref "because the list is not mounted".
  - `App.tsx:875`: Explore's `key` joins every entry's status, so a status change remounts the screen.
  - `back.ts` and `backStack.ts`: a hand-made Back stack, called from 16 files (#616).
  - `app.json:18`: `predictiveBackGestureEnabled: false`, kept from the Expo template rather than decided.
  - `app.json`: no `scheme` and no `ios` block.
  - `package.json`: no router, navigation or `react-native-screens` dependency.
- **Fix:** move the shell to Expo Router with a root native `Stack`. Tabs for Explore, Practice and Profile; World → Levels, lesson → Hall and the Practice lesson as stack routes; sheets as `formSheet` routes. Then delete `back.ts`, `backStack.ts`, `levelsFrom`, Practice's restore path and the composite key, and turn predictive back on. Expo Router supports the web, so the journey checks keep running.
- **Size:** large. It touches every screen's entry and exit, so it is best done with or after the shell split in finding 16.
- **Overturns:**
  - The #594 research, [alternative 4](learner-app-architecture-594.md#alternatives): "A state library or navigation library. Not recommended. Nothing found here is a problem those solve." Transitions, swipe-back, predictive back, tab memory and deep links are exactly what a navigation library solves. The 18 hand-kept Back handlers of #616 are the cost of not having one.
  - ADR-0012, which promoted the trial without an architecture pass.
  - ADR-0011, which listed native modules for #284 to decide but never named navigation.

### 2. Most buttons show nothing while the finger is down

- **The learner feels:** pressing an answer option, a pair cell, a clip's play button, a Practice card or the voice player's controls shows nothing until the press ends and the screen re-renders. On a busy frame the press can look ignored. A native Android control shows a ripple, and an iOS control dims, the moment the finger lands.
- **Best practice:**
  - A press shows its pressed state on the next frame, drawn from `Pressable`'s `pressed` style or `android_ripple` ([Pressable](https://reactnative.dev/docs/pressable)).
  - Material's pressed state layer is the Android norm ([Material 3 states](https://m3.material.io/foundations/interaction/states)).
- **Evidence:**
  - Of 62 learner `Pressable`s (scrims and tester screens left out), 18 draw a `pressed` style, and none uses `android_ripple`.
  - Answer options: `answerParts.tsx:39-46`, with a fixed style.
  - Pair cells: `answerParts.tsx:161`.
  - The clip play button: `Sitting.tsx:1583`.
  - Practice's card toggle: `Practice.tsx:596`.
  - The voice player: `VoicePlayer.tsx:61`, `:98`.
- **Fix:** give the kit one pressable wrapper with a pressed state (a ripple on Android, dimming on iOS), and use it for every learner control.
- **Size:** medium. The change is mechanical, but it touches many files.
- **Overturns:** none. It breaks the page's first §1 rule, which the page does not list as a known breach.

### 3. Drags do not follow the finger

- **The learner feels:**
  - **Places carousel:** nothing moves while the finger drags. On release it jumps one card in 280 ms, and a fast flick counts the same as a slow drag.
  - **World map:** pan, pinch and fling run on the JS thread, so they stall or arrive in a burst whenever the app is busy. The file says so itself (`World.tsx:407-408`). The fling is a JS animation loop that stutters with them.
- **Best practice:**
  - With Reanimated installed, Gesture Handler runs gesture callbacks as worklets on the UI thread, and Pan and Pinch can run together ([Gesture Handler and Reanimated](https://docs.swmansion.com/react-native-gesture-handler/docs/fundamentals/reanimated-interactions), [Pinch](https://docs.swmansion.com/react-native-gesture-handler/docs/gestures/pinch-gesture)).
  - Release speed carries into `withDecay` or a spring, and a moving object can be grabbed again mid-motion ([WWDC18 *Designing Fluid Interfaces*](https://developer.apple.com/videos/play/wwdc2018/803/)).
  - A paged row is best as a `ScrollView` with snapping ([ScrollView](https://reactnative.dev/docs/scrollview)).
- **Evidence:**
  - `Places.tsx:202-217`: `PanResponder` with only `onPanResponderRelease` and a `dx > 40` test, and no move handler.
  - `Places.tsx:194`: old `Animated.timing`.
  - `World.tsx:427`: `PanResponder.create` with a hand-made pinch.
  - `World.tsx:312-323`: every move calls `setCam` from JS, which can also set React state (`setSeen`) and start the tile pump.
  - `World.tsx:350-377`: the glide and fling are `requestAnimationFrame` loops on JS.
  - `package.json`: no `react-native-gesture-handler`.
- **Fix:** add Gesture Handler (a native dependency, which needs the owner's go-ahead under the page's §6). Drive the World camera from simultaneous Pan, Pinch and double-tap gestures in worklets, with the fling as `withDecay`, and tell JS only about scene and tile changes. Remake the carousel as a snapping `ScrollView`, or a Pan with a velocity spring.
- **Size:** medium. The World map is most of it, and the carousel is small once the library is in. The web journey checks of World drags (#532) need redoing.
- **Overturns:** no ADR. The standards page already names the carousel. The World map is a breach the page does not name.

### 4. Pictures are seen arriving

- **The learner feels:** opening an Explore entry shows a quiet empty field, then the picture pops in with no fade. Every picture in the app shows with no transition, so any late picture lands as a jump.
- **Best practice:** start loading before the reveal. With expo-image that means `Image.prefetch` into memory and disk, or the same source already mounted in the small card, plus a placeholder and a short cross-fade that is skipped on a cache hit ([expo-image, SDK 58](https://docs.expo.dev/versions/v58.0.0/sdk/image/); [Apple HIG, Loading](https://developer.apple.com/design/human-interface-guidelines/loading)).
- **Evidence:**
  - `Explore.tsx:328-335`: `OpenEntry` starts `pictures.fetch` in an effect after it has opened. The comment calls the empty field the design.
  - `transition={0}` in 7 places, among them `Explore.tsx:377`, `Hall.tsx:35` and `LessonHeader.tsx:97`.
- **Fix:** run `pictures.fetch` for each invitation when its card first comes on screen, and prefetch it into memory before the panel opens. Keep the panel shut a moment, or show its no-picture layout for the whole viewing. Add a 150 ms fade that is skipped on a cache hit.
- **Size:** small.
- **Overturns:** the 1 December decision in `pictures.ts` that a screen shows a picture "as soon as it is here". The page already overturns it. Keep `pictures.ts` as the offline store.

### 5. A lesson start can spin forever

- **The learner feels:** on a connection that reaches nothing (a train, a captive Wi-Fi page), tapping Start on a lesson whose media is not on the phone shows a spinner. Start stays disabled with no end, no progress and no note that the connection is the problem.
- **Best practice:**
  - Every request has a bounded wait, and no connection is an outcome the code handles. The page's §5 says this; see also [`AbortSignal.timeout`](https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal/timeout_static).
  - A wait past a few seconds shows how far it has got ([Material progress indicators](https://m3.material.io/components/progress-indicators/guidelines); [Apple HIG, Loading](https://developer.apple.com/design/human-interface-guidelines/loading)).
- **Evidence:**
  - `contentStore.ts:163`: `File.downloadFileAsync` with no timeout or abort.
  - `Explore.tsx:403-412`: Start disabled with an `ActivityIndicator` while waiting.
  - `contentStore.ts:97`: the Edition check's `fetch` has no timeout either, but it runs in the background.
- **Fix:** bound the media download, show a no-connection note with Try again when it runs out, and show the download's progress past about 10 seconds.
- **Size:** medium.
- **Overturns:** none.

### 6. The keyboard covers the field, then the screen jumps

- **The learner feels:** on Android, when they tap to type an answer, the keyboard slides up over the field. The screen moves only once the keyboard has finished opening. The Sitting and Practice both do this (inferred from the event used; not watched on a phone).
- **Best practice:** Expo's guide notes that edge-to-edge Android no longer resizes for the keyboard. It recommends `react-native-keyboard-controller`, whose handlers give the keyboard's height on every frame of its animation ([Expo keyboard handling](https://docs.expo.dev/guides/keyboard-handling/)).
- **Evidence:**
  - `keyboardRoom.ts:13-18` listens to `keyboardDidShow` and `keyboardDidHide` on Android, which fire after the animation. It then measures with `measureInWindow` and sets React state.
  - Used at `Sitting.tsx:287`, `Practice.tsx:424` and `Practice.tsx:710`.
  - `tester/reporting.tsx:505` has a second copy.
  - It caused two of the window's faults (#430, #480).
- **Fix:** add `react-native-keyboard-controller` (a native dependency) and drive the foot's padding and the sheet's lift from its per-frame height in a Reanimated style. Keep `sheetRoom.ts` as the maths.
- **Size:** medium.
- **Overturns:** none.

### 7. Sheets pop in and cannot be pulled down

- **The learner feels:** the leave sheet, Tools, the filter and the facts sheets appear and vanish with no motion. The learner cannot drag them down, which phone users expect. They close only on a tap on the dim area or on Back. TalkBack is not held inside them, because `accessibilityViewIsModal` works only on iOS, as `App.tsx:739` notes.
- **Best practice:**
  - A native-stack `formSheet` (react-native-screens, available through Expo Router) gives the system sheet with detents, drag-to-dismiss and modal focus.
  - Otherwise use a Gesture Handler and Reanimated sheet, such as `gorhom/bottom-sheet`.
  - React Native's [`Modal`](https://reactnative.dev/docs/modal) also traps focus on Android.
- **Evidence:**
  - `kit.tsx:317-350`: `Sheet` is an absolute `View` over a dim `Pressable`.
  - `kit.tsx:185-192`: the leave sheet is built the same way.
  - The same pattern appears in `LessonHeader.tsx:160`, `Levels.tsx:127` and `App.tsx:916-929`.
- **Fix:** after findings 1 and 3, make sheets native form sheets, or give the kit's `Sheet` a rise and a pan-to-close.
- **Size:** medium. It changes a learner surface, so it goes through a mockup and the owner's approval.
- **Overturns:** [ADR-0008](../adr/0008-commercial-implementation-gate.md)'s kit, whose references are CSS stills (`sheet.css`, #289). They led to a drawn sheet rather than the platform's own. ADR-0011 left open whether the kit's reference should move to native renders; it should, and platform presentation for sheets and transitions should be allowed.

### 8. Startup opens on a white flash, then a blank page

- **The learner feels:** a white splash flashes before a dark app (inferred from the generated config, not watched). A plain dark page follows while three fonts load, then the first screen appears.
- **Best practice:** configure the splash plugin with the app's own background and icon. Call `preventAutoHideAsync()` at load and `hideAsync()` once fonts and the first screen are ready, or have failed ([expo-splash-screen](https://docs.expo.dev/versions/latest/sdk/splash-screen), [expo-font](https://docs.expo.dev/versions/latest/sdk/font)).
- **Evidence:**
  - No `expo-splash-screen` in `package.json` and no splash config in `app.json`. The generated `colors.xml` has a white splash under a `#1b2428` activity.
  - `App.tsx:104` shows an empty `View` while fonts load.
  - `contentStore.ts:47` checks the whole bundled Edition, and `App.tsx:171-173` reads the record, both before the first frame.
  - There is no cold-start measure.
- **Fix:** add the splash plugin with `#1b2428` and hold it until fonts are loaded or failed. Keep the existing rule that a failed font never holds the app. Add a time-to-first-screen mark to the Test build's measures.
- **Size:** small.
- **Overturns:** none.

### 9. Right and wrong are said by colour, and TalkBack hears no verdict

- **The learner feels:**
  - A TalkBack learner taps an answer, the feedback bar rises, and nothing is spoken. Only the two gap-by-gap cases are announced.
  - In pairs, a wrong pair is a red ring, a shake and a sound; a matched pair is green. With reduced motion on there is no shake, so a colour-blind learner sees only the ring.
  - In Practice, TalkBack never hears that an option is selected or disabled.
  - In a lesson, the bar says the verdict in words, but the option itself is marked by colour only.
- **Best practice:**
  - Meaning is never carried by colour alone ([WCAG 1.4.1](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html)).
  - A status that appears without a screen change is announced ([WCAG 4.1.3](https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html)) with `announceForAccessibility` or a live region.
  - Every control carries its role and state ([RN accessibility](https://reactnative.dev/docs/accessibility)).
- **Evidence:**
  - `kit.tsx:82` (`FeedbackBar`): no live region, no announcement, no focus move.
  - `Sitting.tsx:629` and `:663`: the only two `announceForAccessibility` calls.
  - `answerParts.tsx:153-162`: the pair ring colours, with the shake skipped when `still`.
  - `Sitting.tsx:684-686`: a wrong pair is not announced.
  - `Sitting.tsx:1513` and `Practice.tsx:863`: option ring colours.
  - `Practice.tsx:866-875`: `OptionBox` has no `accessibilityState`.
  - `answerParts.tsx:44`: each option is a `button` inside a `radiogroup` (`Sitting.tsx:1507`).
  - In all, 23 of 84 Pressables carry a state.
- **Fix:** announce the bar's verdict when it rises, or move focus to it. Add a mark (a tick or a cross) beside the ring colours. Announce a wrong pair. Give options `radio` roles with their state.
- **Size:** small to medium.
- **Overturns:** none. These break the page's §10 rules.

### 10. A crash in the public build is invisible, and a bad Edition is a launch crash

- **The learner feels:**
  - A render error shows the error screen with a way on, which is good.
  - A fatal JS error outside React, a native crash or an ANR (the app not responding) just closes the app, and the owner learns nothing.
  - If the bundled Edition fails its check, the app throws while loading, before any boundary exists. The app then dies on every launch.
- **Best practice:** use a crash and error reporter in every build, with source maps uploaded for each build and update. Sentry's Expo plugin is the current route; `sentry-expo` is retired ([Expo: using Sentry](https://docs.expo.dev/guides/using-sentry), [Sentry for Expo](https://docs.sentry.io/platforms/react-native/guides/expo/)).
- **Evidence:**
  - `failures.ts:8`: `noteFailure` is `() => {}` in the public build.
  - The global JS handler and the unhandled-rejection hook exist only in the Test build (`tester/errors.tsx:45-54`).
  - No reporting package is installed.
  - `contentStore.ts:47-48`: `throw` at module scope when the bundled Edition does not make every course.
  - The decided product says the opposite of today's code: crash and performance monitoring "run for everyone" (`docs/product-experience/onboarding.md:108`). The app README says that in the public build only an own-words answer leaves the phone (`src/app/README.md:59`).
- **Fix:** add a reporter to both builds. Route `noteFailure`, the boundaries' `onError` and a global handler to it. Show the onboarding's legal line. Make the bundled-Edition failure a visible error screen, not a throw at load.
- **Size:** medium, because of the privacy line and the source-map step in both build routes.
- **Overturns:** the README line above, which the onboarding decision already contradicts.

### 11. Every code fix needs a new APK

- **The learner feels:** a JS fix reaches them only when they install a new build. Today that is Obtainium following a GitHub pre-release. A broken record format, or a crash on launch, stays broken on every phone until then. Content alone updates over the air, from the bucket.
- **Best practice:** use `expo-updates` with a `runtimeVersion` policy (`appVersion` is the recommended start), a launch check that falls back to the embedded bundle, and one channel per build ([expo-updates, SDK 58](https://docs.expo.dev/versions/v58.0.0/sdk/updates/), [runtime versions](https://docs.expo.dev/eas-update/runtime-versions/)). It can be self-hosted ([custom updates server](https://docs.expo.dev/distribution/custom-updates-server/)).
- **Evidence:**
  - No `expo-updates` and no `eas.json`.
  - Builds come from the owner's PC (`ci/build-local.ps1`) and are published as rolling pre-releases (`ci/publish-build.mjs`).
  - #594 already noted the gap (`learner-app-architecture-594.md:35`).
- **Fix:** add `expo-updates` with Test and Live channels, an `appVersion` runtime and the embedded fallback, served by EAS Update or from the existing bucket.
- **Size:** medium. It needs an owner decision on hosting, and updates are published from the PC like the builds.
- **Overturns:** none. ADR-0011 names over-the-air updates as a V1 job.

### 12. The record costs more with every lesson

- **The learner feels:** a hitch on each answer and each leave, and on many taps in the shell. It grows with the learner's history. #611 measured a whole-record save at about two frames from 350–450 lessons, and the replays at about 3 s at 1,000 lessons. PR #627 has since removed the band rule's replays.
- **Best practice:**
  - SDK 58's file API has async `write` and `move` next to the sync ones ([expo-file-system](https://docs.expo.dev/versions/v58.0.0/sdk/filesystem/)).
  - A growing record belongs in a store that writes only what changed, such as [expo-sqlite](https://docs.expo.dev/versions/latest/sdk/sqlite) with write-ahead logging, or an append-only log.
  - A derived view is memoised on its inputs, not rebuilt on every render ([React `useMemo`](https://react.dev/reference/react/useMemo)).
- **Evidence:**
  - Writes:
    - `App.tsx:250-257` and `App.tsx:523-527` call `keep`, which runs `save`.
    - `safeStore.ts:120`: `JSON.stringify` of everything.
    - `storage.ts:25-31`: delete, create, `writeSync`, then `moveSync`.
    - `Sitting.tsx:380-391`: saves on each change and on going to the background.
  - Replays:
    - `App.tsx:290` and `App.tsx:349` call `placeAt` twice on every render of the shell, unmemoised.
    - Each call runs `worldsOf`, which rebuilds the catalogue and replays the progress record (`worlds.ts:206-207`).
    - Practice replays every response once per pool (`Practice.tsx:147`), so its cost is pools × history.
- **Fix:**
  - Measure with `tester/recordTiming.ts` on a mid-range phone first.
  - Memoise the world state on the record and the day.
  - Move to async writes, with a single write in flight that replaces older pending ones.
  - Then move the record to SQLite, as #594's step 6 plans.
- **Size:** medium.
- **Overturns:** the sync choice in `storage.ts`. The page already names it as a known breach with its own ticket. The replays are a breach the page does not name.

### 13. Narration plays over the learner's music, with gaps between clips

- **The learner feels:**
  - Narration plays over the learner's podcast or music instead of lowering it.
  - On Android a phone call does not pause it, because a mixing session gets no audio-focus callback.
  - Each clip's player is made only when the last one ends, so there may be a gap between sentences. This was not measured.
- **Best practice:** set an interruption mode that ducks or stops other audio while narration plays. Preload the next clip, using `preload` or a second player ([expo-audio, SDK 58](https://docs.expo.dev/versions/v58.0.0/sdk/audio/)).
- **Evidence:**
  - `narration.ts:19`: only `playsInSilentMode` is set, and its failure is swallowed (`.catch(() => {})`).
  - `narrator.ts:277` and `narrator.ts:305-310` create a player per clip, on demand.
  - Answer sounds mix on purpose (`answerSound.ts:1-4`) and are preloaded, which is fine.
- **Fix:** duck other audio for the length of a narration and go back to mixing after. Create the next clip's player while the current one plays.
- **Size:** small. Whether narration should duck or stop other apps is an owner call.
- **Overturns:** none.

### 14. Two screens re-render on every scroll event

- **The learner feels:** scrolling the Grammar page and the word card is slightly heavier than it should be. The whole component re-renders on every scroll event, only to show or hide a "more" hint.
- **Best practice:** nothing sets React state per scroll event. Keep the value in a shared value (`useAnimatedScrollHandler`), or set state only when the flag flips ([Reanimated scroll handler](https://docs.swmansion.com/react-native-reanimated/docs/scroll/useAnimatedScrollHandler)).
- **Evidence:** `GrammarPage.tsx:41,52` and `WordCard.tsx:187,210` call `setScrolled(y)` on every event. Sitting already gates this (`Sitting.tsx:1146`).
- **Fix:** keep a boolean, and call `setState` only when it changes.
- **Size:** small.
- **Overturns:** none. It breaks the page's §1 Motion rule.

### 15. Android 16: the Back opt-out is temporary, and large screens ignore the portrait lock

- **The learner feels:**
  - Back has no preview.
  - On a tablet or an unfolded foldable, Android 16 ignores `orientation: portrait` for apps targeting SDK 36, so the app rotates into landscape layouts nobody has tested.
- **Best practice:** opt into predictive back ([Android](https://developer.android.com/guide/navigation/predictive-back-gesture)). Plan for large screens, where the orientation and resizability limits no longer hold from Android 16 ([adaptive apps](https://developer.android.com/develop/adaptive-apps/guides/app-orientation-aspect-ratio-resizability)).
- **Evidence:** `app.json:18`, `app.json:6`, and the target SDK 36 in the generated Gradle files.
- **Fix:** turn predictive back on with finding 1. Cap content width on wide windows and check one large-screen size.
- **Size:** small to medium.
- **Overturns:** this touches [ADR-0003](../adr/0003-mobile-first-phone.md)'s phone-only scope. Large screens cannot be locked out any more; they can only be made acceptable.

### 16. All app state lives in one component, and the big screens are monoliths

- **The learner feels:** nothing directly. Indirectly, this is where the most frequent fault class comes from: flags out of step, and Back or error paths that do not reset (#616, #646, #489, #499, #356). Any of `Journey`'s 26 states re-renders the visible screen.
- **Best practice:**
  - App state lives outside the screens, in an external store with selector hooks, the way `contentStore.ts` already works. Zustand or Jotai do the same.
  - Derived values are computed, not synced through effects ([React, *You might not need an effect*](https://react.dev/learn/you-might-not-need-an-effect)).
  - Screens are small components, each with a focused hook.
- **Evidence:**

  | File | Lines | `useState` | Effects | Refs |
  |---|---|---|---|---|
  | `App.tsx` (`Journey`, 157–937) | 937 | 26 | 7 | 7 |
  | `Sitting.tsx` (`SittingPlay` alone, 128–1331) | 1,649 | 30 | 30 | 38 |
  | `Practice.tsx` (list and lesson in one file) | 1,109 | 15 | 13 | 28 |
  | `World.tsx` (`WorldMap`, 220–580) | 918 | 8 | 4 | 8 |

  - The learner record is `useState` plus a mirrored ref (`App.tsx:182-183`, `:251-255`), passed down as props.
  - `Sitting.tsx:332` and `Sitting.tsx:352` copy derived values into state through effects.
  - `src/app` holds 119 `.ts` and `.tsx` files flat, mixing screens, rules, tests and tools.
- **Fix:**
  - Move the record into a `learnerStore` beside `contentStore`.
  - Finish the lesson engine (#612 chain) so `Sitting` becomes a view of the reducer.
  - Split Practice into list and lesson, World's gestures into a hook (finding 3), and Sitting's measuring, keyboard and narration into hooks.
  - With finding 1, Expo Router's `app/` folder forces a split by feature.
- **Size:** large, partly under way through the lesson engine.
- **Overturns:** the same #594 alternative 4, for the state half: "no state library" is fine, but it has to mean an external store, not a component.

### 17. The tests cannot see what breaks on the phone

- **The learner feels:** faults in layout, audio, the keyboard and Back reach the phone, and the owner finds them there. In the window, about 24 faults came from the owner's phone or field reports. Of the faults that journeys and the nightly found, only about 3 were real app bugs; the rest were faults in the checks themselves.
- **Best practice:** a testing trophy for React Native has three layers:
  - Component tests with [React Native Testing Library](https://callstack.github.io/react-native-testing-library/) under [`jest-expo`](https://docs.expo.dev/develop/unit-testing/), for wiring such as Back, sheets and screen states.
  - A few end-to-end flows on a real Android build ([Maestro](https://docs.maestro.dev/), already present).
  - Unit tests for rules.
  - The web render can check layout, never native behaviour.
- **Evidence:**
  - About 45 unit test files (`node --test` and Vitest) and about 40 Playwright journeys on react-native-web (`check.mjs`).
  - 6 Maestro flows, run on demand on the owner's PC (`src/app/README.md:429`).
  - No RNTL or `jest-expo` in either lockfile.
  - The README lists what the web render drops (`src/app/README.md:365`). Gestures, worklets, native audio, the file system (the web uses `localStorage`, `storage.ts:35-46`), keyboard insets and startup are hidden too.
  - #594 counted no unit-test finds among 12 lesson faults.
- **Fix:** add `jest-expo` with RNTL for screen wiring. Run the Maestro walk before each Live build and on a schedule (#654). Make "nothing else moved after a tap" a shared journey helper (#429).
- **Size:** medium.
- **Overturns:** ADR-0012's choice to keep Playwright on react-native-web as the main flow check, and ADR-0011's rule that agents check on the web render while the owner checks on the phone. Together they make the owner's phone the test suite for everything native.

### 18. The Test build carries a shared token, and the public build cannot judge own words

- **The learner feels:**
  - A public-build learner gets "couldn't be checked" for every own-words answer, because that build carries no credential.
  - In the Test build, the one tester token that gates the judge and the report inbox can be pulled out of the APK.
- **Best practice:** `EXPO_PUBLIC_` values are public by definition ([Expo environment variables](https://docs.expo.dev/guides/environment-variables/)). Per-user credentials are issued by the server and kept in the Keystore through [SecureStore](https://docs.expo.dev/versions/v58.0.0/sdk/securestore/), with a spending cap on the server.
- **Evidence:**
  - `judge.ts:24` inlines `EXPO_PUBLIC_DAVIO_TESTER_TOKEN` in the Test build only.
  - `judge.ts:129`: the public build's outcome without it.
  - `worker/hosted-worker.mjs:17-31` and `:104-108`: one token for both routes, with per-isolate rate limits only.
  - No `expo-secure-store`.
  - `android:allowBackup="true"` (generated manifest), so Android backs up the record.
- **Fix:** before launch, have the worker issue per-install or per-learner credentials, kept in SecureStore, with a global cap. Decide whether the record should be in the backup.
- **Size:** large, because it ties into sign-in (#148, [ADR-0010](../adr/0010-learner-state-authority.md)). The present token is acceptable for Test.
- **Overturns:** none.

### 19. Three animation systems

- **The learner feels:** nothing noticeable today.
- **Best practice:** one system, Reanimated, with layout transitions ([Reanimated layout transitions](https://docs.swmansion.com/react-native-reanimated/docs/layout-animations/layout-transitions)). `LayoutAnimation` is still marked experimental on Android ([RN](https://reactnative.dev/docs/layoutanimation)).
- **Evidence:**
  - Old `Animated` in `LevelUp.tsx:57-66` and `Places.tsx:194`.
  - `LayoutAnimation` in `Practice.tsx:97`, `:975` and `:1040`.
- **Fix:** move these to Reanimated when the files are next touched.
- **Size:** small.
- **Overturns:** none.

### 20. Dependency health is good; the upgrade path is not checked

- **The learner feels:** nothing.
- **Best practice:** run `npx expo install --check` and `expo-doctor` before every SDK bump ([Expo: upgrading](https://docs.expo.dev/workflow/upgrading-expo-sdk-walkthrough/)).
- **Evidence:**
  - Versions match SDK 58's list; two are a patch ahead (`expo-file-system`, `react-native-view-shot`).
  - No patches.
  - The app is still named "Davio Expo trial" and `com.davio.trial.expo` (`app.json:3-4`, `:11`). Only the Test build is renamed (`app.config.js`).
- **Fix:** add both checks to the build script. Give the public build its real name and package before any store upload, because the package cannot change after the first upload.
- **Size:** small.
- **Overturns:** none.

### Lists: no change now

The Explore, Practice and Levels lists are `ScrollView` plus `.map` with stable keys (`Explore.tsx:224`, `Practice.tsx:580-591`, `Levels.tsx:83`). They are short today: 28 Activities in the pinned Edition, and Profile is capped at 3. Revisit with [FlashList v2](https://shopify.github.io/flash-list/docs/v2-migration) when a list passes about 100 rows, for example a full course's Practice pools.

## Breaches of the standards page

The page names four known breaches: the Places carousel, Explore's fill-in, `Sitting.tsx`'s size, and sync record writes. These are the others, by section. Where a breach is a finding above, the section points to it. Paths are under `src/app/`. Counts come from grep sweeps that were then checked by hand.

**§1 Feels instant.**

- Missing press feedback is [finding 2](#2-most-buttons-show-nothing-while-the-finger-is-down).
- The World map's JS-thread gestures are [finding 3](#3-drags-do-not-follow-the-finger).
- State set on every scroll event is [finding 14](#14-two-screens-re-render-on-every-scroll-event).
- The keyboard catching up late is [finding 6](#6-the-keyboard-covers-the-field-then-the-screen-jumps).
- Clean:
  - No `await` stands between a press and its first change. The judge shows "Checking…" first (`Sitting.tsx:643-645`), and a lesson start shows its waiting state at once (`App.tsx:469-472`).
  - Kit targets are 48 dp. The only small ones are the inline text links in `DataSources.tsx:28`.

**§2 Tests.**

- Tester tests use real time:
  - `tester/report.test.ts:270` races a 5 or 50 ms timer against a 30 ms timeout.
  - The same file sleeps at `:172`, `:188` and `:200`.
  - `tester/send.test.ts:59` reads `new Date()`.
- Clean: no unseeded randomness, no module mocking, and package tests import only through `index.ts`.
- The bigger gap, no component tests, is [finding 17](#17-the-tests-cannot-see-what-breaks-on-the-phone).

**§3 State and effects.**

- **Handler work done in effects, which then chain:**
  - An effect advances the lesson after a handler changed `play` (`Sitting.tsx:555-559`). That drives further effects (`:332`, `:581`).
  - The shell writes the record from an effect: `setVisit` → `update` → `keep` (`App.tsx:282-287`).
  - Onboarding tells its parent through an effect (`Onboarding.tsx:165`).
- **Derived state synced by effects:**
  - `Sitting.tsx:332` shows a stale note for one frame.
  - `Sitting.tsx:352` copies `roomAt`.
  - `Practice.tsx:352` closes a sheet from props.
  - `World.tsx:174` makes a double render.
- **Three copies of reduced-motion state** (`Explore.tsx:103`, `LevelUp.tsx:48`, `Places.tsx:49`), each reading `isReduceMotionEnabled()` with no guard against a late result. The other screens use Reanimated's `useReducedMotion`.
- **14 react-hooks lint disables**, all with reasons. Two (`App.tsx:273`, `:279`) hide that `ownWorlds` is rebuilt on every render.

**§4 Saving the record.** Every write goes through `safeStore`. Versioning and migration were not checked here.

**§5 Offline.** The unbounded lesson download is [finding 5](#5-a-lesson-start-can-spin-forever). The Edition check's `fetch` has no timeout (`contentStore.ts:97`), but it is out of the learner's way.

**§6 Performance.**

- The replays on every shell render are [finding 12](#12-the-record-costs-more-with-every-lesson).
- There is no startup measure ([finding 8](#8-startup-opens-on-a-white-flash-then-a-blank-page)).
- No `console.log` in learner code.
- No virtualised list, but the lists are short ([Lists](#lists-no-change-now)).

**§7 Errors.**

- Silent catches, out of 47 in learner code:
  - `evidence.ts:70` and `:87` drop answers the record cannot take, with no trace at all.
  - `contentStore.ts:270`: word times that fail to load lose read-along, traced only in Test.
  - `pictures.ts:53` swallows a failed download with `() => {}`. The no-picture layout is designed; the missing trace is not.
  - `narration.ts:19` swallows a failed audio-mode call, so narration could be silent with no word.
  - `answerSound.ts:41`, `:57` and `:60` only call `console.warn`.
  - `DataSources.tsx:28` swallows a link that fails to open.
  - `edition.ts:123` is an empty catch.
- Every screen goes through `frame()` with a boundary and a way back (`App.tsx:727`), with an outer boundary at `App.tsx:110`.
- What a boundary cannot catch, the public build does not report ([finding 10](#10-a-crash-in-the-public-build-is-invisible-and-a-bad-edition-is-a-launch-crash)).

**§8 Structure.** No app file imports a package's `lib/`. The breaches:

- The monoliths ([finding 16](#16-all-app-state-lives-in-one-component-and-the-big-screens-are-monoliths)).
- Mixed import styles: `@davio/grammar-practice` beside `../packages/build/index.ts` in `practicePlay.ts:5-8`.
- Packages resolved through the root workspace rather than declared in the app's `package.json`.
- A flat `src/app` of 119 files.

**§9 Comments.**

- 78 of 84 non-test modules have headers longer than three lines. Among the longest: `tester/reporting.tsx` 28 lines, `narrator.ts` 27, `Sitting.tsx` 22.
- 32 comments point at `app.js` from the archived web playable, which is no longer in the repo (`App.tsx` ×10, `Sitting.tsx` ×9).
- No commented-out code.

**§10 Accessibility.**

- The silent verdict and colour-only pairs are [finding 9](#9-right-and-wrong-are-said-by-colour-and-talkback-hears-no-verdict).
- 76 of 84 Pressables have a role; the other 8 are hidden scrims or carousel steps. Only 23 carry a state; Practice's filter chips (`Practice.tsx:465`) have no expanded or selected state.
- Reduced motion is handled almost everywhere. Two places ignore it: Practice's `LayoutAnimation` (`Practice.tsx:97`) and an animated scroll at `Sitting.tsx:710`.
- No `allowFontScaling={false}`. Each of the 8 `maxFontSizeMultiplier` uses in learner code needs its "layout truly breaks" reason.
- Not checked: contrast, and focus return when a sheet closes.

## Recurring fault patterns

These are the issues from #350 to #738 and the merged PRs from #374 to #737 (19 November to 5 December 2026). They were sorted by keyword and about 60 bodies were read, so the counts are estimates within about 20%.

| Class | Count | Examples | Shared cause | What stops it |
|---|---|---|---|---|
| Layout jumps, late fill, blank frames | ~15 | #431/PR #435, #555/PR #567, #665/PR #671, #683/PR #687, #664/PR #672 | Sizes measured after first paint; elements that render `null` instead of reserving space | Reserved slots, opacity instead of unmounting, Reanimated layout transitions; a shared "nothing else moved" journey helper (#429) |
| Faults in the lesson's state | ~12 | #616/PR #652, #646/PR #649, #356, #489/PR #493, #499/PR #501 | Many hand-kept flags in one screen; each exit resets its own subset | The lesson engine's reducer (#612 chain), with tests that every exit returns to idle; navigation that owns Back (finding 1) |
| Flaky timing tests | ~12 (#599, #700, #738 open) | #423/PR #445, #532/PR #568, #633/PR #636, #738 | Journeys on wall-clock time and real audio under load | An injected narrator and audio clock on the web render; CPU throttle by default (#600) |
| Swallowed failures | ~10 | #520/PR #533, #524/PR #534, #484/PR #486, #608/PR #630 | `catch` that falls back to a default, and no crash reporting | A lint rule against empty or default-only catches, plus a reporter (finding 10) |
| Motion and stutter | ~9 | PR #468, PR #494, #658/PR #659, PR #593 | JS or React work on every gesture move or voice tick | Gesture Handler and worklets (finding 3); frame counts as a check on phone builds |
| Web passes, phone fails | ~8 | #488/PR #491, #430/PR #435, #674/PR #675 | The merge gate runs on the web render | Component tests plus a short emulator walk per phone build (finding 17) |
| Audio late, wrong or not stopping | ~8 | #356, #553, #674, #658, #596 | The voice keeps its own hold flags apart from lesson state | Fold the narrator's lifecycle into the engine's transitions; set the audio mode (finding 13) |
| Record writes | ~8 | #603/PR #618, #647/PR #651, #655/PR #656 | A hand-made whole-record JSON store with a three-step rename | A transactional store; a test that cuts the write at every step (finding 12) |
| Work that grows with history | ~4 | #611/PR #623, PR #627, #655 | Replays and whole-record saves on every render or step | Incremental projections; `measure-record.mjs` at 1000 lessons as a budget check |
| Back, and the keyboard | ~4 and 2 | #616, #489, #441; #430, #480 | A hand-made Back stack; each screen measures the keyboard itself | Findings 1 and 6 |

**Where faults are found.** The ~24 faults found on the owner's phone or in field reports are mostly layout and audio faults. The ~13 found by journeys or the nightly were mostly faults in the checks themselves; only about 3 were real app bugs (#364, #596, #683). About 6 were caught in review. In #594's sample of 12 lesson faults, unit tests found none.

**Where they land.** About 68 of the window's 135 non-design issues and 87 of its 200 merged PRs are about the lesson. World and Places come next, then Practice, then Explore. Tickets queue behind the #612 chain because they touch `Sitting.tsx` (#616, #720).

**Two examples on the standards page do not fit their rules.**

- PR #736 builds judging into the engine. Its link to growth is only that the build journey runs over its time budget.
- PR #735 refuses a broken pool with a recorded reason. That is a failure made visible, not one hidden.

The page should cite other examples, such as #611 for growth and #520 for a swallowed failure.

## ADRs and decisions, judged

| Decision | Verdict |
|---|---|
| [ADR-0001](../adr/0001-responsive-web-v1.md), [0003](../adr/0003-mobile-first-phone.md), [0007](../adr/0007-phone-web-commercial-client.md): responsive web, phone first | Superseded. Their legacy is a web-shaped shell: one state value for the screen, absolutely placed sheets, a hand-made Back (findings 1, 7). 0003's phone-only scope meets Android 16's large-screen rules (finding 15). |
| 0002, 0004, 0005, 0006 | Content and product, with no native effect. |
| [ADR-0008](../adr/0008-commercial-implementation-gate.md): the kit before implementation | The gate is right. Its CSS-still references pushed drawn sheets and chrome over platform ones (finding 7). Move the kit's reference to native renders. |
| 0009 | Process only. |
| [ADR-0010](../adr/0010-learner-state-authority.md): the server holds signed-in progress | Sound. It is a reason to move the record into a store (finding 16) and to issue credentials per learner (finding 18). |
| [ADR-0011](../adr/0011-native-expo-commercial-client.md): a native Expo client | The right decision. It never named navigation among the native modules #284 had to decide. Its checking rule (agents on the web render, the owner on the phone) is what makes hand-made native behaviour so costly (findings 1, 17). |
| [ADR-0012](../adr/0012-one-learner-app.md): one learner app | **The weak one.** It turned the trial into the product without an architecture pass on navigation, state and file layout, and kept the web render as the main flow check. Findings 1, 7, 16 and 17 follow from it. |
| [#594 research](learner-app-architecture-594.md), alternative 4: no navigation or state library | **Overturned** for navigation (finding 1). For state, "no library" holds only if the record moves into an external store (finding 16). The rest of #594 stands: record durability, the Edition tie and one lesson engine. |
| `pictures.ts`, 1 December 2026: a picture shows "as soon as it is here" | Overturned already by the standards page (finding 4). |
| `storage.ts`: synchronous record writes | Named by the page; finding 12 gives the route. |
| `src/app/README.md:59`: only an own-words answer leaves the public build | Contradicted by the onboarding decision; finding 10. |
| `app.json`: `predictiveBackGestureEnabled: false` | Never decided; inherited from the Expo template (finding 15). |
| [Feedback](../product-experience/feedback.md): no haptics | Kept. It is a product choice, not a gap. |

## Not checked

- Nothing was run on a phone or emulator. There are no frame counts, cold-start times, clip-gap timings or #611 record numbers. The white splash and the keyboard jump are inferred from config and events, not watched.
- iOS was not looked at. There is no iOS config, and iOS audio-session effects of `expo-speech-recognition` were not checked.
- Native generated files were read from a gitignored `android/` folder made by `expo prebuild` on 4 December, so they are indicative.
- `expo-doctor` and `expo install --check` were not run because they need the network. Versions were compared with the installed Expo package's own list.
- Narration under a phone call, in the background, or with a headset unplugged was not tested.
- Picture file sizes against display size, and decode time, were not checked.
- The `tester/` code and the worker's GitHub inbox handling were looked at only where authentication happens.
- Play Console readiness (signing, AAB, data-safety form) was not checked.
- Field reports: only two comments remain on #426, so the fault counts rest on issue bodies that quote them.
- Fix diffs were not read. The fault classes come from titles and bodies.
