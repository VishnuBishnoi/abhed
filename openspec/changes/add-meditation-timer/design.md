## Context

Abhed is a greenfield Flutter meditation app. This is the first feature — a structured daily session flow covering mantra chanting, pranayama exercises, and silent meditation. The app is offline-first; no backend is needed for this initial feature. All content is in Hindi (Devanagari script).

## Goals / Non-Goals

**Goals:**
- Deliver a complete guided session flow: mantra → pranayama → meditation
- Hindi/Devanagari UI for all exercise instructions
- Offline-first — everything works without network
- Clean, minimal UI that doesn't distract during practice
- Audio cues for transitions and timer completion

**Non-Goals:**
- User accounts or authentication (future)
- Cloud sync or backend (future)
- Custom exercise ordering or configuration (future)
- Video/animation demonstrations of exercises (future)
- Multi-language support beyond Hindi (future)

## Decisions

### Decision: State management — Riverpod
Using Riverpod (flutter_riverpod) for state management.
- **Why over Provider**: Better testability, compile-safe, no BuildContext dependency for reading state
- **Why over Bloc**: Less boilerplate for this size of app; Riverpod's StateNotifier covers our needs
- **Alternative considered**: Provider — simpler but harder to test and lacks Riverpod's auto-dispose

### Decision: Audio — just_audio package
Using `just_audio` for all audio playback (mantra audio, chimes, ambient sounds).
- **Why**: Well-maintained, supports background audio, works on both iOS and Android
- **Alternative considered**: audioplayers — less reliable background audio support

### Decision: Session state machine
Model the session flow as a simple state machine:
```
idle → mantra_ucharan → pranayama → meditation → completed
```
Each phase has its own sub-state (current round, current exercise). A single `SessionNotifier` (Riverpod StateNotifier) orchestrates transitions.

### Decision: Widget hierarchy
```
App
└── SessionFlowScreen (orchestrator)
    ├── MantraUcharanView (phase 1)
    │   └── MantraCard (current mantra + round counter)
    ├── PranayamaView (phase 2)
    │   ├── ExerciseCard (current exercise instructions)
    │   └── HoldTimer (for Ujjayi hold phase)
    ├── MeditationTimerView (phase 3)
    │   └── CountdownTimer + AmbientToggle
    ├── SessionProgressBar (persistent, top)
    └── PauseOverlay (modal)
```

### Decision: Local storage — shared_preferences
Using `shared_preferences` for storing completed session history (date + duration). Lightweight and sufficient for v1.
- **Alternative considered**: Hive/Isar — overkill for simple date+duration records at this stage

### Decision: Audio assets bundled in app
Mantra audio clips, bell/chime, and ambient tracks are bundled as assets (not streamed). Keeps the app fully offline.

## Risks / Trade-offs

- [App size from bundled audio] → Keep audio assets compressed (OGG/MP3), limit to essential sounds. Can move to on-demand download later.
- [Devanagari font rendering] → Flutter handles Devanagari natively on both platforms. Test on older Android devices.
- [Timer accuracy during background] → Use `Timer.periodic` with `DateTime` comparison rather than pure countdown to handle app backgrounding. On iOS, use background audio session to keep timer alive.
- [No skip/reorder exercises] → Fixed sequence matches the traditional practice. Can add customization in a future change.
