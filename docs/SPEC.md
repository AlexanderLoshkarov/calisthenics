# Specification: 15-Minute Warm-Up (Holistic Mobility Player)

This document is the source of truth for what the app is and how it behaves.
Update it before or together with any feature change.

> Current language of the UI and content: **Russian**. Ukrainian and English are planned (see [Planned i18n](#7-planned-i18n)).

## 1. Purpose

A guided 15-minute mobility warm-up for people who sit for long periods. The
app walks the user through 10 exercises with a countdown timer, an animated
illustration, technique steps, and a short explanation of why the
exercise matters. The user follows the on-screen timer hands-free.

## 2. Stack and constraints

- One HTML file, `src/index.html` (HTML + inline CSS + inline JS), plus the
  media folder `src/webp/`; no other source files.
- Tailwind CSS via CDN, Inter font via web font, vanilla JavaScript (no framework).
- Exercise illustrations are animated WebP images in `src/webp/`, mapped by
  exercise id in the `EXERCISE_MEDIA` object and rendered by
  `getExerciseVisual(ex)` as an `<img>` (400×320, looping). Exercise 9 has no
  WebP yet and falls back to an inline animated SVG from `getExerciseSVG(id)`.
  To add or replace an illustration, put the file in `src/webp/` and add/update
  its `EXERCISE_MEDIA` entry.
- Audio: Web Audio API (`GentleChimeAudio`), no audio files.
- No build step, no backend, no persistence (no `localStorage`; state resets on reload).
- Requires an internet connection for the Tailwind CDN and the font.
- `<html lang="ru" class="dark">`; dark theme only.

## 3. Workout protocol

Total duration is exactly 900 s (15:00). Durations are in seconds.

| #  | Phase | Exercise (RU title)                    | English name                        | Duration | Sides  |
|----|-------|----------------------------------------|-------------------------------------|----------|--------|
| 1  | 1     | Дыхание в ребра стоя                   | Standing rib breathing              | 60       | –      |
| 2  | 1     | Полукруги головой и ретракция шеи      | Head half-circles + neck retraction | 90       | –      |
| 3  | 2     | Кошка-Корова (грудной акцент)          | Cat-Cow (thoracic emphasis)         | 90       | –      |
| 4  | 2     | Вдевание нитки в иголку                | Thread the Needle                   | 90       | 2 × 45 |
| 5  | 2     | Выпад с раскрытием                     | World's Greatest Stretch            | 90       | 2 × 45 |
| 6  | 3     | Ягодичный мост с паузой                | Glute bridge with pause             | 120      | –      |
| 7  | 3     | Мертвый жук                            | Dead Bug                            | 120      | –      |
| 8  | 3     | Пловец / Y-T-W лежа на животе          | Prone Swimmer / Y-T-W               | 90       | –      |
| 9  | 4     | Баланс на одной ноге + вращения        | Single-leg balance + rotations      | 90       | 2 × 45 |
| 10 | 4     | Ролл-даун                              | Standing Roll Down                  | 60       | –      |

Phases:

| Phase | Title (RU)                                  | Exercises | Duration |
|-------|---------------------------------------------|-----------|----------|
| 1     | Дыхание и декомпрессия                      | 1–2       | 2.5 min  |
| 2     | Мобилизация позвоночника и таза             | 3–5       | 4.5 min  |
| 3     | Активация кора и задней цепи                | 6–8       | 5.5 min  |
| 4     | Баланс и фасциальное вытяжение              | 9–10      | 2.5 min  |

Each exercise is a record in the `WORKOUT_EXERCISES` array with: `id`, `phase`,
`phaseTitle`, `phaseDuration`, `title`, `shortTitle`, `subtitle`, `duration`,
`unilateral`, optional `sideLabels` (two strings), `cueCaption`, `technique`
(array of step strings) and `benefit` (string). `TOTAL_WORKOUT_SECONDS` is
derived from the sum of durations.

Unilateral exercises (4, 5, 9) are split into two equal halves (one per side).

## 4. UI

- **Header**: app title, current phase subtitle, total elapsed time
  (`mm:ss`), sound toggle (on/off with icon and label), mobile playlist
  button, and a global progress bar across the whole 15:00.
- **Player stage** (main column):
  - Phase pill and "Exercise N of 10" counter.
  - Side badge ("Side N/2 · label") shown only for unilateral exercises.
  - Exercise title and subtitle.
  - Side-switch banner (see Behavior).
  - Exercise illustration (animated WebP; exercise 9 uses an inline SVG) with
    a status dot and a cue caption. WebP animations loop continuously and are
    not paused with the timer; the exercise 9 SVG animation is paused when the
    timer is not running.
  - Circular progress ring with remaining time and "of mm:ss" label.
  - Controls: Previous, Play/Pause (labels: Start / Pause / Continue),
    Next, Reset.
  - "Technique" card (numbered steps) and "Why it matters" card.
- **Playlist "Workout plan"**: sidebar on desktop (`lg`), slide-in drawer on
  mobile. Grouped by the 4 phases with phase duration; each row shows
  number/check badge, short title, a "2 sides (N s each)" hint for unilateral
  exercises, and the duration. The current item is highlighted; finished
  items show a check mark. Phase group titles in the playlist are separate
  hardcoded (shortened) strings in `renderPlaylist()`.
- **Completion screen**: replaces the player stage when the workout ends.
  Shows a congratulation message, summary tiles (time, exercises 10/10,
  thoracic spine, core and glutes) and a "Restart from exercise 1" button.

## 5. Behavior

- **Timer**: 1-second `setInterval` tick. Counts down the current exercise.
  When it reaches the end the app auto-advances to the next exercise and
  keeps running; after exercise 10 the workout is marked completed.
- **Play/Pause**: starts/pauses the timer (and the exercise 9 SVG animation;
  WebP animations are not affected). First
  start initialises the AudioContext (required by browser autoplay policy).
  Pressing Play on the completion screen resets and starts again.
- **Previous**: if more than 5 s have elapsed in the current exercise it
  restarts that exercise; otherwise goes to the previous one. Disabled at the
  very beginning (exercise 1, nothing elapsed).
- **Next**: jumps to the next exercise (plays the transition sound if the
  timer is running). On the last exercise it completes the workout.
- **Reset**: pauses and returns to exercise 1 with full time.
- **Jump**: clicking a playlist item loads that exercise (paused state kept)
  and closes the mobile drawer.
- **Side switch** (unilateral exercises): at the halfway point a side-switch
  sound plays, the side badge changes to side 2/2, and a banner
  "Switch sides! Go to: …" is shown for 7 s after the midpoint while running.
- **Sound**: gentle chime on exercise transition, a different cue on side
  switch, a completion chime at the end. The toggle mutes everything;
  un-muting plays a short confirmation cue.
- **Hotkeys**: `Space` – play/pause, `ArrowRight` – next, `ArrowLeft` – previous.
  Ignored when focus is in an input or textarea.
- **Progress**: global bar and elapsed time are computed from the sum of
  completed exercise durations plus elapsed time in the current one.

## 6. Limitations

- Requires internet for Tailwind CDN and the Inter font (no offline mode).
- `src/webp/` must be deployed next to `index.html` (relative `webp/...` paths).
- Exercise 9 (single-leg balance) has no WebP illustration yet (SVG fallback).
- No persistence: progress and the sound setting are not saved; a reload
  restarts the workout.
- The timer is based on `setInterval`; it may drift or be throttled in a
  background tab, and the app does not use wake lock, so the screen may sleep.
- No ability to customise duration, exercises or order.
- All content is currently Russian only; strings are mixed into markup and JS
  (see i18n below).
- Not a medical product; no guidance for injuries or contraindications.

## 7. Planned i18n

Status: **not implemented**. Russian (`ru`) is the current default; Ukrainian
(`uk`) and English (`en`) will be added later. Design for it now; do not
implement without an explicit task.

Intended approach:

1. **Per-language dictionaries.** All user-facing strings live in
   dictionaries keyed by language code (`ru`, `uk`, `en`), with identical key
   sets. This includes:
   - UI labels (header, buttons: Start/Pause/Continue/Reset, sound on/off,
     "Technique", "Why it matters", "Workout plan", "Exercise N of M", side
     badge and switch banner templates, completion screen texts, page title).
   - Phase titles (full and shortened playlist variants) and phase durations.
   - Exercise texts: `title`, `shortTitle`, `subtitle`, `cueCaption`,
     `sideLabels`, `technique` steps, `benefit`.
   - Number/time formatting words (e.g. "min", "s", "of").
2. **Language-neutral exercise data.** Exercise records keep only structural
   data (`id`, `phase`, `duration`, `unilateral`) and reference text by key
   (e.g. `exercise.4.title`), so timings and structure are defined once.
   Templates use placeholders (`{n}`, `{total}`, `{side}`), not string
   concatenation, so word order can differ per language.
3. **Language switcher** in the header (RU / UK / EN). Switching re-renders
   all static labels and the current exercise, playlist and completion
   screen without restarting the timer.
4. **`<html lang>`** is updated to the selected language
   (`ru` / `uk` / `en`) and `document.title` is localised.
5. **Persistence.** The chosen language is stored in `localStorage` (the
   first persisted setting). Initial selection order: stored value → browser
   language (`navigator.language`) if supported → `ru`.
6. **Static markup** uses `data-i18n` attributes (or equivalent) for text
   nodes so the HTML contains no untranslatable literals.
7. **Fallback:** a missing key falls back to `ru`, then to the key itself.
8. Pluralisation (Ukrainian/Russian have multiple plural forms) should use
   `Intl.PluralRules`, not hand-rolled rules.

Open decisions (resolve when implementing): keep dictionaries inline in
`index.html` vs. split into separate JS/JSON files (which would introduce a
file layout beyond the current single-file constraint); whether
exercise-name English terms such as "Dead Bug" stay untranslated in `uk`.
