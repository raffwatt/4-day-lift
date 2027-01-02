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
| F32 | P2 | **Weekly volume audit rebuilt** | Active / Approved | Audit tab shows direct sets per muscle, logged this week vs planned, from `ROUTINE`. Day 4 / optional-block toggles only show if the routine has such items (none in Draft 4). RDL counts for Hamstrings and Glutes. Indirect sets shown on a separate line (chest press 0.5 triceps + 0.3 side delts; rows and pull-ups 0.5 biceps; rows 0.5 rear delts). Myo exercises count 1 + 0.5 per myo set. Verified Draft 4 totals: chest 10, back 10, quads 8, hamstrings 6, side delts 5.5 (7.9 incl. indirect), rear delts 3.5 (5.5), biceps 4 (9), triceps 4 (8), calves 4, abs 3.5, glutes 2. |
| F33 | P1 | **Import existing data from the old app** | Active / Approved | See below. |
| F34 | P3 | **Quality-of-life carried forward** | Active / Approved | Sticky rest bar and header pill, warm-up checklist (push-ups, dead hangs, wall angels, neck stretches, cat-cow; resets on finish), session note field for grip/fatigue. (Strap reminder removed with the single-leg RDL in Draft 4.) |
| F35 | P1 | **Draft 4 routine (58.5 counted sets)** | Active / Approved | Day 1 17.5, Day 2 16, Day 3 14, Day 4 11. Day 4 is now primary (no optional-day or optional-block flags). Rest times are the user-confirmed table. Slot IDs are unique and the badge letter (B1a, B2b, E1) comes from position. |
| F36 | P1 | **Myo extension sets** | Active / Approved | `myo: N` on a slot: row 1 = `Act`, rows 2+ = `Myo`. Counts 1 + 0.5 x N sets (1 act + 1 myo = 1.5, 1 act + 2 myo = 2.0). Used on Day 1 chest fly and reverse fly, Day 2 seated leg curl and rear delt fly, Day 4 lateral raise and bicycle crunch. Replaces obsolete F20. Rest: 15 s after the activation and any non-final myo set; the exercise's normal rest after the final set. |
| F37 | P1 | **Warm-up set row** | Active / Approved | `warm: true` gives the exercise its own orange "Warm-up" row above Set 1 (kg/reps + done button that starts the normal rest timer). Stored at `slotId|loc|warm` in `logs` (so backup/restore carries it); never counted in the audit, `week.done`, history or PBs. Done flag clears on finish, values kept. Used on Day 1 incline press, Day 2 leg press, Day 3 goblet squat and machine chest press, Day 4 RDL. |
| F38 | P2 | **Warm-up taps start the session timer** | Active / Approved | Ticking a warm-up button auto-starts the session timer like any other entry. |
| F39 | P3 | **Compact Length buttons** | Active / Approved | Length buttons about 20% shorter vertically; Location buttons unchanged. |
| F40 | P1 | **Short-version stretch prompts** | Active / Approved | Short length only. Each day has 3 stretches (`day.stretches`): a warm-up stretch button before the first set ("Stretch: name", tap to start a 60 s rest-bar timer), then a prompt row plus toast naming the stretch after circuit 1 and after circuit 2 (on the last Block 1 exercise). Medium and Long show none. Short minutes include +2 for stretching (`STRETCH_MIN`). Stretches: D1 doorway pec, child's pose, wrist/forearm; D2 figure 4, deep squat, step calf; D3 pigeon into thread the needle, hero pose, cobra; D4 forward fold, supine bridge, happy baby. |
| F41 | P1 | **Cloud sync (Supabase)** | Active / Approved | Optional sign-in on the Audit tab ("Cloud sync" card). Phone stays the working copy; one row per user in `app_state` (RLS, own-rows-only). Debounced push (4 s) after edits, on hide, on reconnect; pull on open and on resume. Optimistic concurrency on `updated_at`; conflicts show a "Keep phone / Use cloud / Decide later" choice, and the replaced copy is kept as a restore point (downloadable). Never pushes an empty phone over a non-empty cloud row. Works offline and with the library blocked. Header subtitle shows sync status. Password never stored; only the publishable key is in the app. Pinned supabase-js 2.119.2 with SRI. localStorage keys: `four_day_lift_v1_sync`, `four_day_lift_v1_restore_point`, `four_day_lift_sb_auth`. |
| F42 | P2 | **Supabase keepalive job** | Active / Approved | GitHub Actions workflow (`.github/workflows/supabase-keepalive.yml`) calls `public.keepalive()` every 3 days so the free Supabase project never pauses. Publishable key only. Failed runs email the repo owner. Needs the `keepalive` SQL function to exist. |
| F43 | P1 | **Day 2 edits (Draft 5)** | Active / Approved | Leg press 2 sets, chin-up 2 sets, cable curl rest 60 s. Rear delt fly replaced by Face pulls (same 1 act + 2 myo, rear-delt credit), and the extension order is now Face pulls then Seated leg curl (slot IDs unchanged so history and logs carry over). |
| F44 | P1 | **Per-day warm-up checklist, stays open** | Active / Approved | Optional `day.warmup`. Day 2: Jump squats + ankle stretch, Chin tucks + wall angels, Dead hang. Other days keep the original five. Ticks are stored per day (`day2:0`). Ticking an item no longer collapses the checklist (open state survives re-render). |
| F45 | P1 | **AirPods / Bluetooth beep reliability** | Active / Approved | While a rest timer runs a near-silent noise floor keeps the Bluetooth route awake; longer chime lead-in; interrupted audio contexts are resumed or rebuilt; if Web Audio will not start the chime plays through an `<audio>` WAV fallback. Applies to the rest-end beep, the 3-beep and the Test button. Cannot be verified off-device. |
| F46 | P1 | **Load units on the kg field** | Active / Approved | Press and hold a load field (or tap its small unit tag) to choose Kilograms, Plates or Band colour (8 colours). Unit is stored per set (`u`), inherited by later sets, kept in history and backups. Plates and bands never feed kg PBs or volume (reps still count). |
| F47 | P1 | **Form notes under the exercise header** | Active / Approved | Note shows directly beneath the exercise name as small wrapped text (11 px). Tap to edit in a 16 px auto-growing textarea (16 px keeps iOS from zooming). |
| F48 | P1 | **Warm-ups per day + Day 1 myo block (Draft 6)** | Active / Approved | Warm-up lists: Day 1 unchanged; Day 2 Jump squats, Ankle stretch, Chin tucks, Wall angels, Dead hang; Day 3 Push-ups, Jump squats, Chin tucks, Wall angels; Day 4 RDL stretch, Cobra, Neck stretch, Wall angels, Cat-cow. Day 1 Block 3 (seated leg curl, overhead triceps extension) is now Myo, 1 act + 2 myo each, 15 s between myo sets and 45 s after the last. Day 3 Block 3 (DB decline curl, lateral raise) is also Myo, 1 act + 2 myo each, same 15 s / 45 s rests. Leg extension 2 to 3 sets (quads now 8, target met). Week total 57.5 (myo blocks count 2 per exercise, same as before). F44 per-day checklist updated (Day 2 is now five separate items, no '+'). |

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

* **F20 Myo-rep `Act` / `Myo` labels**: superseded by F36 (myo sets are back in Draft 4).

## Assumptions to confirm / change in `ROUTINE`

* **Rest times** are now the user-confirmed Draft 4 table. Myo: 15 s rest between activation and myo sets, normal rest after the final set.
* **Home versions** of Draft 4 exercises were not specified; I reused existing home exercises where they fit.
* **Bicycle crunch** is used for the user's "bicycle kicks"; **Triceps extension** is the existing Overhead triceps extension; **Day 2 leg curl** is the same exercise as Day 1 Seated leg curl (shared history).
* **Warm-up sets** are a note, not a row: use + Set for the warm-up so it never counts.
* **Minutes** are computed as `sets × minPerSet + 3 min` per day, tuned so each Length lands near the brief (Day 1 ~9 / 25 / 45; Day 2 ~11 / 26 / 37; Day 3 ~13 / 27 / 37). A flat 1.5 min/set would give only ~27 min for Day 2 Long, not ~38.
* **Day 4 Long = Medium** (Day 4 has only two blocks).
* **"Next up"**: after you finish a day the app opens on the next one (this is an addition; easy to remove).

## Change log

* **2026-12-31, 4-Day Lift created** from 3-Day Lift (`raffwatt/3-Day-Lift_V1`, commit `37d1373`). F25–F34 implemented. Tested in jsdom against the real 2026-12-23 backup.

* **2026-12-31, Draft 4**: new routine and confirmed rest times (F35–F37), warm-up taps start the timer (F38), compact Length buttons (F39), new warm-up list. Old slot IDs for removed exercises are left orphaned in saved logs (harmless). Backup `workout-backup-2026-12-31_1741.json` taken before the push.
* **2026-12-31, later**: myo rest 15 s except after the final set; captain's chair leg raise warm-up note removed.
* **2027-01-01**: F40 short-version stretch prompts added. Home sub change: Day 2 triceps pushdown home = Band triceps kickback (other home exercises unchanged, confirmed via the home-subs form).
* **2027-01-01**: F37 changed from a note to a real warm-up row.
* **2027-01-02**: F41 Supabase cloud sync added (tested against a mock client; live sign-in to be confirmed on the phone).
* **2027-01-02**: F42 keepalive workflow added (no change to index.html).
* **2027-01-02, later**: F43–F47 (Day 2 edits, per-day warm-up, beep reliability, load units, notes under header). Weekly totals now 56.5: back 9 and quads 7 are 1 under target.
* **2027-01-02, evening**: F48 Draft 6 (warm-ups per day, Day 1 Block 3 myo, leg extension 3 sets). Tested against the live cloud data; snapshot taken in Supabase before push.
