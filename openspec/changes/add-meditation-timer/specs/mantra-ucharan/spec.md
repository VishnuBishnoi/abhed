## ADDED Requirements

### Requirement: Sequential mantra chanting phases
The system SHALL present four mantra phases in fixed order: अ-ओम, रा-ओम, मा-ओम, ॐ-ॐ. Each phase SHALL repeat 5 times before advancing to the next.

#### Scenario: User starts mantra ucharan
- **WHEN** the mantra ucharan phase begins
- **THEN** the system displays the first mantra pair "अ - ओम" with a round counter showing "1/5"
- **THEN** audio plays for the current mantra

#### Scenario: Completing repetitions of a mantra
- **WHEN** user completes 5 repetitions of the current mantra (e.g., अ-ओम)
- **THEN** the system automatically advances to the next mantra (e.g., रा-ओम)
- **THEN** the round counter resets to "1/5"

#### Scenario: Completing all four mantras
- **WHEN** user completes 5 repetitions of ॐ-ॐ (the final mantra)
- **THEN** the system marks the mantra ucharan phase as complete
- **THEN** a chime sound plays to signal transition

### Requirement: Visual display of current mantra
The system SHALL display the current mantra in large Devanagari text with the corresponding ओम/ॐ pairing, along with the current round number and total rounds.

#### Scenario: Mantra display during chanting
- **WHEN** the user is on round 3 of रा-ओम
- **THEN** the screen displays "रा - ओम" prominently in Devanagari script
- **THEN** the round indicator shows "3/5"
- **THEN** the overall progress shows "Phase 2 of 4"

### Requirement: Manual round advancement
The system SHALL allow the user to tap to advance to the next round after completing a chant.

#### Scenario: User taps to advance round
- **WHEN** the user taps the screen or a "Next" button during mantra ucharan
- **THEN** the round counter increments by 1
- **THEN** if this was the last round of the current mantra, the next mantra begins
