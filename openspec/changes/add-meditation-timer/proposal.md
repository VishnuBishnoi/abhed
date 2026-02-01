## Why

Abhed needs a structured daily meditation session flow that guides users through the traditional sequence: mantra chanting (ucharan), pranayama (breathing exercises with bandhas), and silent meditation. This is the core feature — without it the app has no purpose.

## What Changes

- Add a guided daily meditation session with a fixed sequence of phases
- Phase 1 — Mantra Ucharan: sequential chanting of अ-ओम, रा-ओम, मा-ओम, ॐ-ॐ (5 repetitions each) with audio/visual cues
- Phase 2 — Pranayama & Bandha: seven yoga/breathing exercises in order:
  1. Anulom Vilom (alternate nostril breathing) — 20 rounds
  2. Kapalbhati (forceful exhalation) — 20 rounds
  3. Bhastrika (forceful inhale + exhale through both nostrils) — 10 rounds
  4. Ujjayi (long inhale, 1 min hold, slow exhale) — 10 rounds
  5. Purak Kumbhak Rechak (right nostril inhale, hold, left exhale, then reverse) — 10 rounds
  6. Bandha Traya (Mool Bandh, Uddiyana Bandh, Jalandhar Bandh) — guided hold sequence
  7. Bhramari (bee humming breath) — 5 rounds
- Phase 3 — Silent Meditation: configurable timer with ambient sound option
- Session progress tracking with timer display for each phase
- Ability to pause/resume the session

## Capabilities

### New Capabilities
- `mantra-ucharan`: Mantra chanting phase with sequential अ-ओम, रा-ओम, मा-ओम, ॐ-ॐ repetitions, audio playback, and visual round counter
- `pranayama-session`: Seven-step pranayama and bandha sequence with per-exercise timers, round counters, and instructional guidance in Hindi
- `meditation-timer`: Silent meditation timer with configurable duration and optional ambient sound
- `session-flow`: Orchestration of the full daily meditation session (mantra → pranayama → meditation) with progress, pause/resume, and completion tracking

### Modified Capabilities

(none — this is a greenfield app)

## Impact

- New screens: SessionFlowScreen, MantraUcharanScreen, PranayamaScreen (per exercise), MeditationTimerScreen
- New models: MeditationSession, MantraPhase, PranayamaExercise, SessionProgress
- Audio assets: mantra audio clips, bell/chime sounds, ambient tracks
- Hindi/Devanagari text support required throughout the UI
- Dependencies: audio playback package (e.g., just_audio), timer utilities
