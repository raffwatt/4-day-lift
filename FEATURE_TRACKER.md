# 4-Day Routine Feature Tracker

Tracker for **`index.html`** in the 4-Day Lift app. Every update to `index.html` must be cross-checked against all **Active / Approved** items below, and the two-part audit (Feature + Bug) must be printed after every change.

Storage key: **`four_day_lift_v1`** (schema version 1). The old app's key `three_day_lift_v3` is **read-only** here and is never written.

## Baseline (done), carried over from the 3-Day app (F01–F24)

Not rebuilt from scratch; the code was carried forward and adapted where the routine changed. Notes on what changed are in the right-hand column.

| ID | Feature | Status | Notes in 4-Day app |
| :--- | :--- | :--- | :--- |
| F01 | Finalized day layouts | Baseline (done), superseded by F31 | Now driven by `ROUTINE` config (4 days) |
| F02 | Weekly fractional set audit | Baseline (done), superseded by F32 | Rebuilt from routine data |
| F03 | Mirrored header rest-timer pill | Baseline (done) | Unchanged |
| F04 | `audioSession.type = 'ambient'` + reliable, louder chime, Test beep | Baseline (done) | Unchanged (`CHIME_VOLUME` 0.5, ducking flag, shared AudioContext, Test beep on Audit tab) |
| F05 | No-zoom 16px (`text-base`) inputs | Baseline (done) | All inputs `text-base` |
| F06 | Visual screen flash cue | Baseline (done) | Unchanged |
| F07 | iOS Home Screen (PWA) meta tags | Baseline (done) | Title now "4-Day Lift" |
| F08 | Set buttons show rest seconds; `Done` on the final set | Baseline (done) | Rest comes from slot config; `Done` is the last visible set of the last visible slot |
| F09 | Final `Done` flow (chime, Yes/No, summary, PBs) | Baseline (done) | Also reachable via a manual **Finish workout** button |
| F10 | Auto scroll-to-top on tab switch | Baseline (done) | Unchanged |
| F11 | Clean `stopRestTimer()` | Baseline (done) | Unchanged |
| F12 | Substitute exercise (Sub button) | Baseline (done), extended by F29 | |
| F13 | Form notes | Baseline (done) | Notes now keyed by exercise + Location (F28) |
| F14 | `Last:` history and pre-fill on finish | Baseline (done) | Now per exercise + Location (F28) |
| F15 | Clickable exercise history and PB modal | Baseline (done) | Shows Location, per-exercise PB or best reps |
| F16 | JSON backup and restore | Baseline (done) | Schema-versioned; restores logs, prev, history, notes, subs, subOptions, oneRm, setCounts, archive, importedKeys |
| F17 | Plain text export | Baseline (done) | Per Location, includes archive |
| F18 | Screen Wake Lock (+ re-request on `visibilitychange`) | Baseline (done) | Unchanged |
| F19 | HTML escaping (`escapeHtml`) | Baseline (done) | Unchanged |
| F20 | Myo-rep `Act` / `Myo` labels | **Obsolete** | The 4-day routine has no myo-rep blocks |
| F21 | 1RM starting-weight guide (kg only, BW-aware) | Baseline (done) | Gym + weighted exercises only; keyed by exercise name; bodyweight exercises show no guide |
| F22 | `+ Set` / `−` with Undo | Baseline (done) | Per slot and Location |
| F23 | Auto-start session timer on first entry | Baseline (done) | Unchanged |
| F24 | Substitute suggestions | Baseline (done), merged into F29 | Pre-mapped defaults first, then custom subs |

## New features (F25+)

| ID | Priority | Feature | Status | Acceptance criteria and implementation |
| :--- | :--- | :--- | :--- | :--- |
| F25 | P1 | **Format selector under the Day buttons** | Active / Approved | Location (Gym / Home) and Length (Short / Medium / Long) are always-visible segmented controls above the workout. Opens on last-used Location; Length defaults to Long for a day with no saved choice, then last-used per day. Each Length button shows computed minutes (`estMinutes`). The app opens on the day after the last finished one, or the last-viewed day. |
| F26 | P1 | **Switching Location never loses data** | Active / Approved | Logs keyed `slotId\|location`. Switching restores both. Badge "N sets logged in Gym/Home" shows when the other Location has completed sets. No confirmation dialogs. Finishing saves both Locations. |
| F27 | P1 | **Length tiers change the sets shown** | Active / Approved | Short = Block 1 with 2 rounds; Medium = Blocks 1+2; Long = all blocks including optional and Day 1's extension. Optional blocks tagged **Optional** in UI and audit. Switching Length keeps logged data (a logged set is never hidden). |
| F28 | P1 | **Separate history per exercise and per Location** | Active / Approved | History, prev/PBs and notes keyed `location\|exercise-slug` of the exercise actually performed. Last values and PBs come from the same exercise and Location, not the slot. |
| F29 | P2 | **Sub button across both Locations** | Active / Approved | Subs saved per slot and Location (`slotId\|loc`). The Sub chip list shows the slot's Gym and Home defaults first, then custom subs for that slot and Location. A custom sub gets its own history key. Typed names reuse the spelling of an existing option. |
| F30 | P1 | **Bodyweight-first tracking** | Active / Approved | `mode: 'bw'` exercises put reps first, load optional (free text such as `+10` or `band`), tempo/form notes. PBs: best reps, and best reps at a given load (`bestRepsAtLoad`). Weighted exercises keep kg and volume PBs. A sub keeps bw/weighted behaviour via the registry or a name check. |
| F31 | P1 | **Dynamic 4-day routine data** | Active / Approved | One `ROUTINE` config block at the top of the script: days, blocks (tier, optional, ext), slots (sets, reps, rest, gym + home exercise, mode, muscle map). Tabs, rendering, minutes and audit are all generated from it. |
| F32 | P2 | **Weekly volume audit rebuilt** | Active / Approved | Audit tab shows direct sets per muscle, logged this week vs planned, from `ROUTINE`. Toggles for Day 4 and optional blocks. RDL counts for Hamstrings and Glutes. Indirect sets (0.5) shown on a separate line. Verified totals: 57 / 69 / 81. |
| F33 | P1 | **Import existing data from the old app** | Active / Approved | See below. |
| F34 | P3 | **Quality-of-life carried forward** | Active / Approved | Sticky rest bar and header pill, strap reminder on Day 3 single-leg RDL, warm-up checklist (chin tucks, wall angels, band pull-aparts, cat-cow; resets on finish), session note field for grip/fatigue. |

### F33 details (verified against the old app's real export schema)

Old schema: `{ logs, prev, history, notes, subs, oneRm, setCounts, subOptions }` with `history[exId] = [{ date: 'd Mon', sets: [{kg, reps}] }]`, `prev[exId] = { maxKg, pbReps, vol }`, `notes[exId]`, `subs[exId]`.

- Sources: "Read 3-Day data on this device" (read-only look at `three_day_lift_v3`) or "Choose old JSON file" / paste. Own-schema backups restore by merge.
- Preview (dry run) shows new sessions, sessions already imported, PBs found, matched and unmatched exercises and flagged subs, with **Confirm / Cancel**. Cancel changes nothing.
- Everything imports as **Gym**. Home starts empty. Matching is by exercise name via `OLD_NAME_ALIASES`; anything else is kept in `state.archive` under its old name and listed.
- Old subs import as-is on the matched gym slot and are flagged in the preview.
- De-duplication key: `oldExerciseId | date | sets`. Importing the same file twice adds 0 sessions.
- Old exercises that were deliberately **not** matched (kept in archive): Barbell RDL, Hamstring Curls, EZ Bar Triceps Pushdown, Cable Biceps Curl, Band Lateral Raise (a home exercise), Weighted Leg Raises (captain's chair), Dips.
- Known limitation: the old app stored dates as "d Mon" with no year or time, so there is no true session timestamp. Imported sessions get an estimated timestamp (noon, year inferred walking back from today) used only for ordering.
- Exports carry `schemaVersion: 1`.

## Not Possible (iOS WebKit limitations)

* **Background audio/timer alarm when the app is closed or the phone is locked**: iOS Safari suspends JS timers and audio when backgrounded.
* **True silent-mode-bypassing alarm sound**: Web Audio respects the hardware mute switch; mitigated by the visual flash (F06).
* **Direct file downloads inside sandboxed iframe viewers**: mitigated by Copy JSON / Restore Pasted.

## Obsolete

* **F20 Myo-rep `Act` / `Myo` labels**: no myo-rep blocks in the 4-day routine.

## Assumptions to confirm / change in `ROUTINE`

* **Rest times** are my starting values (90 s incline press/pull-up, 120 s leg press, 45–60 s accessories); the PDF only gives 2–3 min on heavy compounds.
* **Minutes** are computed as `sets × minPerSet + 3 min` per day, tuned so each Length lands near the brief (Day 1 ~9 / 25 / 45; Day 2 ~11 / 26 / 37; Day 3 ~13 / 27 / 37). A flat 1.5 min/set would give only ~27 min for Day 2 Long, not ~38.
* **Day 4 Long = Medium** (Day 4 has only two blocks).
* **"Next up"**: after you finish a day the app opens on the next one (this is an addition; easy to remove).

## Change log

* **2026-12-31, 4-Day Lift created** from 3-Day Lift (`raffwatt/3-Day-Lift_V1`, commit `37d1373`). F25–F34 implemented. Tested in jsdom against the real 2026-12-23 backup.
