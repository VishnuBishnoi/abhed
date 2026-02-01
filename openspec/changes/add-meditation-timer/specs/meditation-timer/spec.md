## ADDED Requirements

### Requirement: Configurable silent meditation timer
The system SHALL provide a countdown timer for silent meditation with a default duration of 10 minutes. The user SHALL be able to adjust the duration before starting.

#### Scenario: Starting meditation with default duration
- **WHEN** the meditation phase begins (after pranayama)
- **THEN** the timer displays 10:00 and begins counting down
- **THEN** the screen shows a minimal, distraction-free UI

#### Scenario: Adjusting meditation duration
- **WHEN** the user adjusts the timer before meditation starts
- **THEN** the system accepts durations from 1 minute to 60 minutes
- **THEN** the timer reflects the chosen duration

### Requirement: Meditation timer completion
The system SHALL play a bell/chime sound when the meditation timer reaches zero.

#### Scenario: Timer reaches zero
- **WHEN** the countdown timer reaches 0:00
- **THEN** a bell/chime sound plays
- **THEN** the system displays a completion message
- **THEN** the session is marked as complete

### Requirement: Ambient sound during meditation
The system SHALL optionally play ambient background sound during silent meditation.

#### Scenario: User enables ambient sound
- **WHEN** the user toggles ambient sound on before or during meditation
- **THEN** ambient audio plays softly in the background
- **THEN** the completion bell plays over the ambient sound when time is up
