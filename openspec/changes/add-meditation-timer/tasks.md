## 1. Project Setup & Dependencies

- [ ] 1.1 Add flutter_riverpod, just_audio, and shared_preferences to pubspec.yaml
- [ ] 1.2 Create project folder structure: lib/models/, lib/providers/, lib/screens/, lib/widgets/, lib/constants/
- [ ] 1.3 Add placeholder audio assets directory (assets/audio/) and register in pubspec.yaml
- [ ] 1.4 Wrap app with ProviderScope in main.dart

## 2. Data Models

- [ ] 2.1 Create MantraPhase model (mantra text, om text, total rounds)
- [ ] 2.2 Create PranayamaExercise model (name in Hindi, instructions in Hindi, total rounds, has hold timer flag)
- [ ] 2.3 Create SessionState model (current phase enum, sub-state per phase, paused flag, elapsed time)
- [ ] 2.4 Create CompletedSession model (date, duration) for history storage
- [ ] 2.5 Create constants file with all mantra data (अ-ओम, रा-ओम, मा-ओम, ॐ-ॐ) and pranayama exercise definitions

## 3. State Management (Riverpod Providers)

- [ ] 3.1 Create SessionNotifier (StateNotifier) managing the session state machine: idle → mantra → pranayama → meditation → completed
- [ ] 3.2 Add mantra phase sub-state: current mantra index, current round
- [ ] 3.3 Add pranayama sub-state: current exercise index, current round, hold timer state
- [ ] 3.4 Add meditation sub-state: remaining seconds, ambient sound toggle
- [ ] 3.5 Implement pause/resume logic in SessionNotifier
- [ ] 3.6 Create SessionHistoryNotifier for persisting completed sessions via shared_preferences

## 4. Mantra Ucharan Screen

- [ ] 4.1 Create MantraUcharanView widget displaying current mantra in large Devanagari text
- [ ] 4.2 Add round counter display (e.g., "3/5") and phase indicator (e.g., "Phase 2 of 4")
- [ ] 4.3 Implement tap-to-advance: increment round on tap, advance to next mantra at round 5
- [ ] 4.4 Play transition chime when all 4 mantras are complete

## 5. Pranayama Screen

- [ ] 5.1 Create PranayamaView widget showing current exercise name (Hindi), instructions (Hindi), and round counter
- [ ] 5.2 Implement ExerciseCard widget for each exercise with its specific Hindi instructions
- [ ] 5.3 Add HoldTimer widget for Ujjayi (counts up to 60 seconds during hold phase)
- [ ] 5.4 Implement Bandha Traya sub-flow: sequential display of Mool Bandh → Uddiyana Bandh → Jalandhar Bandh with individual instructions
- [ ] 5.5 Implement tap-to-advance for round completion across all exercises
- [ ] 5.6 Play transition chime between exercises and on pranayama phase completion

## 6. Meditation Timer Screen

- [ ] 6.1 Create MeditationTimerView with countdown timer display (MM:SS)
- [ ] 6.2 Add duration picker allowing 1–60 minutes (default 10)
- [ ] 6.3 Implement countdown logic using Timer.periodic with DateTime comparison
- [ ] 6.4 Play bell/chime on timer completion
- [ ] 6.5 Add ambient sound toggle and playback during meditation

## 7. Session Flow & Navigation

- [ ] 7.1 Create SessionFlowScreen that orchestrates phase transitions (mantra → pranayama → meditation)
- [ ] 7.2 Add SessionProgressBar widget showing current phase (1/3, 2/3, 3/3)
- [ ] 7.3 Add transition screens between phases
- [ ] 7.4 Implement PauseOverlay with Resume and End Session buttons
- [ ] 7.5 Add confirmation dialog when ending session early
- [ ] 7.6 Create CompletionScreen showing session summary (date, total duration)

## 8. Home Screen

- [ ] 8.1 Create HomeScreen with "Start Session" button
- [ ] 8.2 Display recent session history (last 7 days)
- [ ] 8.3 Wire up navigation from HomeScreen to SessionFlowScreen

## 9. Audio Integration

- [ ] 9.1 Add bell/chime audio asset files to assets/audio/
- [ ] 9.2 Create AudioService provider wrapping just_audio for chime and ambient playback
- [ ] 9.3 Integrate audio triggers at phase transitions and timer completion

## 10. Testing

- [ ] 10.1 Write unit tests for SessionNotifier state transitions
- [ ] 10.2 Write unit tests for MantraPhase and PranayamaExercise round logic
- [ ] 10.3 Write widget tests for MantraUcharanView round advancement
- [ ] 10.4 Write widget tests for MeditationTimerView countdown
- [ ] 10.5 Run flutter analyze and fix any issues
