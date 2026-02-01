## ADDED Requirements

### Requirement: Three-phase session flow
The system SHALL orchestrate a daily meditation session in three fixed phases: (1) Mantra Ucharan, (2) Pranayama & Bandha, (3) Silent Meditation. The phases SHALL execute sequentially.

#### Scenario: Starting a new session
- **WHEN** the user taps "Start Session" on the home screen
- **THEN** the system begins Phase 1 (Mantra Ucharan)
- **THEN** a session progress bar shows 3 phases with Phase 1 highlighted

#### Scenario: Transitioning between phases
- **WHEN** the user completes Phase 1 (Mantra Ucharan)
- **THEN** the system shows a brief transition screen and advances to Phase 2 (Pranayama)
- **WHEN** the user completes Phase 2 (Pranayama)
- **THEN** the system advances to Phase 3 (Silent Meditation)

### Requirement: Pause and resume session
The system SHALL allow the user to pause the current session at any point and resume from where they left off.

#### Scenario: Pausing mid-session
- **WHEN** the user taps the pause button during any phase
- **THEN** timers stop, audio pauses, and a "Paused" overlay appears
- **THEN** the user can tap "Resume" to continue from the same point

#### Scenario: Exiting a paused session
- **WHEN** the user taps "End Session" while paused
- **THEN** the system asks for confirmation
- **THEN** partial progress is discarded (session not counted as complete)

### Requirement: Session completion tracking
The system SHALL record completed sessions with date, total duration, and a completion flag.

#### Scenario: Completing a full session
- **WHEN** the user finishes all three phases
- **THEN** the system records the session as complete with the current date and total elapsed time
- **THEN** a completion summary screen is displayed

### Requirement: Session progress display
The system SHALL show a persistent progress indicator during the session showing the current phase and overall progress.

#### Scenario: Viewing progress during pranayama
- **WHEN** the user is on exercise 4 of 7 in the pranayama phase
- **THEN** the progress bar shows Phase 2 of 3 active
- **THEN** a sub-indicator shows exercise 4/7 within the current phase
