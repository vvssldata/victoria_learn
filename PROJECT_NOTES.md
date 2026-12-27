# Study Trail — Project Notes

Live app: https://vvssldata.github.io/victoria_learn/
Repo: https://github.com/vvssldata/victoria_learn
Progress log (Google Sheet): https://docs.google.com/spreadsheets/d/120T9AJJTgE9pzX21jtseQQj1PO733ubD_MxHDZVJ86o/edit

Victoria's (6th grade) study app: a single self-contained `index.html` with two
subjects — **Language Arts** (Vocabulary, Reading Comprehension, Writing) and
**Pre-Algebra** — organized as a "trail" of topics. Each topic has an untimed
**Practice** quiz and a scored **Assessment** quiz (need 80%+ to master and
unlock the next topic). Progress is stored in the browser's `localStorage`
(no login), plus a best-effort backup of each completed quiz to the Google
Sheet above via a Google Apps Script webhook.

## Curriculum source material

Pre-Algebra content is pulled from the Kumon math worksheets in
`H:\my drive\kids_education_lower school\Math\Kumon\` (scanned PDFs, Levels
B–K, no extractable text — sampled visually page by page).

Kumon Level **G** matches 6th-grade pre-algebra best (it's Kumon's own
pre-algebra level: integer/negative-number operations, exponents, one-variable
equations). Level F/E are fraction/ratio review, already covered by the
original topics below.

## Pre-Algebra topics (11 total)

Original 8:
1. Ratios & Rates
2. Unit Rates & Proportions
3. Fractions & Decimals
4. Negative Numbers & Absolute Value
5. Expressions
6. Equations & Inequalities
7. Geometry: Area, Surface Area & Volume
8. Statistics: Center & Data

Added 2026-09-20, sourced from Kumon Level G (converted from Kumon's
fill-in-the-blank format to this app's multiple-choice format; every answer
hand-verified):
9. **Multiplying & Dividing Negative Numbers** (Kumon G61–G63)
10. **Exponents & Powers of Negative Numbers** (Kumon G65)
11. **Writing & Solving Equations from Words** (Kumon G191–G192)

New topics were appended to the *end* of the list (not inserted in the
middle) so existing progress — which is keyed by topic position — didn't
get scrambled.

To add more later: sample further Kumon G pages (or Level F for
ratio/fraction depth) with a PDF page-image read, convert a handful of real
problems per concept to multiple-choice with computed answers + plausible
distractors, and append new topic objects to `CURRICULUM.math.areas.prealg.topics`
in `index.html`.

## Progress-seeding fix (2026-09-20)

The app never actually reads the Google Sheet — it only writes to it as a
backup log, and progress that drives unlocking/mastery lives only in
`localStorage` on whichever device was used. A new/cleared browser would
show everything locked even though Victoria had already mastered most
topics.

Fix: reconstructed each topic's mastery status from the sheet's activity
log and baked it into the app as `SHEET_PROGRESS_SEED`, a snapshot as of
2026-09-20. `loadLocal()` now uses this seed **only when localStorage is
completely empty** (first load on a device) — it never overwrites existing
local progress.

Four topics had no "Mastered" row in the sheet (a save button/step was
missed that day), but topics later in the same unlock chain were reached
the same day, which is only possible if these were mastered first —
confirmed by the user:
- Ratios & Rates
- Unit Rates & Proportions
- Fractions & Decimals
- Synonyms & Antonyms

As of this snapshot, 25 of 28 topics are mastered (all of Language Arts;
8 original Pre-Algebra topics). The 3 new Kumon-sourced Pre-Algebra topics
and the "Writing Task: Take a Stand" writing exercise are not yet attempted.

This snapshot is stale as of 2026-09-27 — a lot has been added since (7 SAT
vocabulary batches, more Kumon sessions, long division / decimal topics, a
"Log Activity" journal feature, and a standalone 6th Grade Math Test — see
below). Check the actual CURRICULUM/topic list in `index.html` rather than
trusting the topic counts stated earlier in this file.

## Features added after this file was last fully updated

**Log Activity** (topbar button): a form for logging time on
non-curriculum activities (Math/Reading/Music/Golf/Vocabulary/Chinese/
Chore/Other) — subject, date, start/end time (duration auto-computed),
intensity (100% down to 10%, default 100%), and free-text details.
Saves straight to the Progress Sheet using the same 9-column row shape as
quiz results (no Apps Script changes needed): intensity goes in the Score
column, *effective* time (duration × intensity) goes in Minutes, raw
duration stays visible in the Topic field alongside the time range.

**Auto-save on every practice/assessment** (no button click): originally
results only reached the sheet if the student clicked "Save My Results",
which the user found meant only 100%-score attempts tended to get saved.
`finishQuiz()` now posts to the Apps Script automatically the instant a
quiz finishes, regardless of score. The old manual button was replaced
with a live status line; "Copy Row instead" remains as a manual fallback.

**6th Grade Math Test** (topbar button, Victoria-only): a standalone
30-question, 60-minute timed test, separate from the topic trail —
10 categories × 3 fresh questions (Ratios & Rates, Fractions & Decimals,
Negative Numbers, Exponents & Powers, Expressions, Equations &
Inequalities, Geometry, Statistics, Long Division, Decimal Operations).
Real-test conditions (no immediate feedback, live countdown, auto-submits
at zero). On submission, auto-saves 11 rows to the sheet (one per
category + one OVERALL row, area: "6th Grade Math Test", mode: "Test").
The question bank (`MATH_TEST_6TH`) is a separate flat array, not part of
`CURRICULUM` — the generic `rebalance_choices.js` script does NOT shuffle
it; use `rebalance_mathtest.js` (in the scratchpad from that session) if
more questions are added later.

All three were verified with jsdom-driven tests (real DOM, mocked
`fetch`) before pushing, not just a syntax check — see conversation
history for the specific test scripts if extending this further.

**Passcode gate** (added 2026-10-11): the site is public on GitHub
Pages, so a client-side lock screen (passcode `7777`) now blocks the
app until unlocked; unlock persists per-device via localStorage. Also
added `robots.txt` + a `noindex` meta tag so it drops out of search
results. This is a deterrent, not real security — the code lives in
plain client-side JS like the rest of the app.

**Home page: Tasks + Calendar widgets** (added 2026-10-11): the home
screen now shows two widgets above the subject cards (subject cards
are still there, navigation unchanged):
- **Tasks** — a simple parent-typed to-do list (add/check off/delete),
  stored locally in the same `localStorage` blob as progress (new
  `tasks` array). Not synced to the Google Sheet — local-only per
  device.
- **Calendar** — a month view where days get a background tint based
  on activity that day, built from existing `progressData` attempts
  (practice/assessment timestamps) plus a new `activityLog` array
  that records each "Log Activity" save locally (previously that
  feature only posted to the Sheet, with no local trace — now it also
  shows up on the calendar). Prev/next month navigation.

**Combining Like Terms + Distributive Property** (added 2026-10-13):
two new Pre-Algebra topics appended at indices 18 and 19, sourced from
Kumon G121–G130 (Combining Like Terms, 190 problems: 165 practice / 25
assessment) and G141–G144 (Distributive Property, 70 problems: 45
practice / 25 assessment) — every problem transcribed from the actual
worksheets, not invented. Unlike earlier Kumon content (hand-authored
multiple choice), these were generated by a small Python harness
(`gen_algebra_topics.py` in the scratchpad) that represents each
problem as exact `Fraction` coefficients per variable, computes the
correct simplified form programmatically, and derives 3 distractors
via rule-based mutations (sign-flip on the last term, partial/missed
distribution, dropped term, off-by-one coefficient) — avoiding manual
arithmetic errors across 260 problems. Answer-choice positions came
out already shuffled (`random.seed(42)`, A/B/C/D roughly balanced),
so `rebalance_choices.js` wasn't needed this time. Verified by running
every single question through a real jsdom quiz flow (not samples)
before pushing — see `test_algebra_topics.js` in the scratchpad.

## Commit history for this work

- `261fc72` Add Study Trail practice app
- `902038a` Auto-save results to Google Sheet via Apps Script
- `650746b` Point Progress Sheet link at the actual live sheet
- `24dfe95` Add pre-algebra topics sourced from Kumon Level G
- `6dedccf` Label new Pre-Algebra topics with their Kumon source pages
- `734a9f7` Seed first-load progress from the Google Sheet activity log
- ... (many content batches in between — SAT vocab, Kumon sessions,
  decimal/long-division topics — see `git log` for the full list)
- `3d0896b` Add "Log Activity" feature
- `12d4dd4` Add intensity to the Activity Log
- `82cbf30` Auto-save every practice/assessment result automatically
- `f47194b` Add the 1-hour 6th Grade Math Test with per-topic scoring

## Kumon negative-number sessions, grouping, one-page quiz (2026-11)

- **Grouping:** topics with `parent:<index>` are shown nested under that main topic on the trail; `hidden:true` hides a topic but keeps its slot (indexes and saved progress are never changed). Main topics: 7 in Pre-Algebra.
- **Kumon G book map (Chinese edition):** G36-50 add/subtract signed numbers, G51-60 multiplication/powers, G61-70 division, G71-80 mixed ops I, G81-89+ mixed ops 2. Page = 2n-1 (a) and 2n (b) in `Kumon G.pdf`. The `Kumon G_answer` PDF is a different edition and does NOT match these worksheets.
- **Full sessions now in the app (every problem, answers computed with exact fractions):** Session 1 G56-60, Session 2 G61-65, Session 3 G51-55 (92 problems), Session 4 G66-70 (50), Session 5 G71-75 (51), Session 6 G76-80 (54), Session 7 G81-85 (62), plus G191-192 equations from words (26, rebuilt in place at index 10). The early 4+6 samples for G61-63 and G65 (indexes 8, 9) are hidden because Session 2 covers them fully. Not yet done: G86+ and G36-50.
- **Quiz changes (both apps):** "All on one page" layout, auto-saved drafts with Resume, missed-question numbers saved per set (`progress.missed`, `progress.draft`) with "Retry only these", and the missed numbers go in the sheet's Notes column. Subset retries are scored as practice and never count toward mastery.
- **Time analysis:** a "Time by subject" panel under the calendar reads the Minutes column of each Progress Sheet live.

## Kumon equations G151-G190, topic pages, practice sets (2026-12)

- **Signed-number add/subtract:** G21-30 (360 problems), G31-40 (208), G41-50 (163) appended under Negative Numbers (parent 3), indexes 29-31, setSize 25; built with `gen_session.py`.
- **Equations:** four full units appended under Equations & Inequalities (parent 5), indexes 25-28: G151-160 (162 equations), G161-170 (98), G171-180 (72), G181-190 (69). Every problem transcribed from `Kumon G.pdf` (page 2n-1 / 2n); answers solved exactly with Fractions (`gen_eq.py` in the session scratchpad). G193-G200 (word problems) not done yet.
- **Practice sets:** `setSize:25` on a topic splits its practice bank into Set 1 (Q1-25), Set 2, ... with a "Next set" button; missed questions are tracked per question across sets. Used on Combining Like Terms and the four equation units.
- **Topic pages (Pre-Algebra only):** a main topic opens an overview listing its sets; its own built-in questions appear as "Core practice & assessment" (`state.own`). Progress keys unchanged.
- **Sheet snapshot:** `mergeSheetSeed()` adds SHEET_PROGRESS_SEED to devices that already have saved progress (mastery/best only go up). `update_progress.js` skips unlock-chain inference while UNLOCK_ALL is true.

## Kumon G completed (2026-12)
- All of Kumon G now in Pre-Algebra except **G64** (not in the PDF sampling): G1-G4, G5-G10, G11-G15, G16-G20 (parent 2, indexes 44-47); G86-G100 (parent 3, 34-36); G101-G120 and G131-G150 (parent 4, 37-43); G193-G200 (parent 5, 33). Extra Practice (index 32) is a practice-only set of 60 first-attempt misses.
- Each unit: 25 evenly spaced assessment questions, rest practice. Questions are generated from transcribed worksheets with exact-arithmetic answers; fill-in-the-box steps and number-line pages are skipped.
- Generators and transcriptions are saved in `H:\my drive\2026\child_study\tools\` (`build_g_units.py`, `gen_eval.py`, `gen_sub.py`, `gen_poly.py`, `g_src/`). Run `python build_g_units.py ../victoria_learn/index.html --from N --to M --write`.
- Daily tasks (piano, app math, vocabulary, reading) reset each day and log to the progress sheet when checked.
- Valerie's `kumon.html` Kumon Map was regenerated with the new G rows (static list; update when G changes).
