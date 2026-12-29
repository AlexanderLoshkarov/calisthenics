# Copilot instructions

## Project

A single-page 15-minute mobility warm-up player. All code lives in
`src/index.html`: Tailwind via CDN, vanilla JS, Web Audio. Exercise
illustrations are animated WebPs in `src/webp/` (mapped in `EXERCISE_MEDIA`),
with an inline SVG fallback for exercise 9. No build, no backend, no
persistence (for now). See `docs/SPEC.md`.

## Rules

- Keep it a single HTML file (plus the `src/webp/` media folder) with no build
  step unless explicitly asked to change that.
- `docs/SPEC.md` is the source of truth. Update it before or together with any
  feature or behavior change (exercises, timings, UI, hotkeys, limitations).
- Russian is the current default language; Ukrainian (`uk`) and English (`en`)
  will be added. Do not hardcode new user-facing strings in a way that blocks
  this: avoid concatenating sentences from fragments, use placeholders for
  numbers/names, and keep new strings collected in one place (data object or
  constants) rather than scattered through logic. Do not implement i18n unless
  asked; follow the "Planned i18n" section of the spec.
- Keep exercise data (`WORKOUT_EXERCISES`) separate from UI logic and
  rendering. Structural data (id, phase, duration, unilateral) should not be
  mixed with presentation code. If durations change, keep the total consistent
  with `TOTAL_WORKOUT_SECONDS` and update phase durations and the spec.
- Match the existing style (2-space indentation, Tailwind utility classes,
  dark theme).

## Verify

There are no automated tests. Open `src/index.html` in a browser and check:
timer counts down, Play/Pause, Prev/Next/Reset, auto-advance, side switch for
exercises 4, 5 and 9, playlist jump, mobile drawer, sound toggle, hotkeys
(Space, ←, →), completion screen, every exercise showing its illustration
(WebP; SVG for 9), and no console errors or failed requests.
