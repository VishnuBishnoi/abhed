## ADDED Requirements

### Requirement: Seven-step pranayama sequence
The system SHALL guide the user through seven pranayama/bandha exercises in fixed order:
1. Anulom Vilom — 20 rounds
2. Kapalbhati — 20 rounds
3. Bhastrika — 10 rounds
4. Ujjayi — 10 rounds
5. Purak Kumbhak Rechak — 10 rounds
6. Bandha Traya (Mool Bandh, Uddiyana Bandh, Jalandhar Bandh)
7. Bhramari — 5 rounds

#### Scenario: Starting pranayama sequence
- **WHEN** the pranayama phase begins (after mantra ucharan)
- **THEN** the system displays Anulom Vilom as the first exercise with instructions and round counter "0/20"

#### Scenario: Completing one exercise
- **WHEN** user completes all rounds of the current exercise
- **THEN** the system plays a transition chime
- **THEN** the next exercise is presented with its instructions and round counter

### Requirement: Anulom Vilom guidance
The system SHALL display instructions for alternate nostril breathing: inhale forcefully through left nostril, exhale forcefully through right nostril, then reverse. 20 rounds total.

#### Scenario: Anulom Vilom round
- **WHEN** the user is performing Anulom Vilom
- **THEN** the screen shows "अनुलोम विलोम" as the title
- **THEN** instructions read: "लेफ्ट नाक से जोर से स्वास खींचना और राइट नाक से जोर से छोड़ देना, फिर राइट से लेफ्ट"
- **THEN** the round counter tracks progress out of 20

### Requirement: Kapalbhati guidance
The system SHALL display instructions for forceful abdominal exhalation. 20 rounds.

#### Scenario: Kapalbhati round
- **WHEN** the user is performing Kapalbhati
- **THEN** the screen shows "कपालभाती" as the title
- **THEN** instructions read: "पेट के ऑक्सीजन को झटके से बाहर फेंकना"
- **THEN** the round counter tracks progress out of 20

### Requirement: Bhastrika guidance
The system SHALL display instructions for forceful inhale and exhale through both nostrils. 10 rounds.

#### Scenario: Bhastrika round
- **WHEN** the user is performing Bhastrika
- **THEN** the screen shows "भस्त्रिका" as the title
- **THEN** instructions read: "दोनों नाक से जोर से स्वास खींचना और झटके से छोड़ना"
- **THEN** the round counter tracks progress out of 10

### Requirement: Ujjayi guidance
The system SHALL display instructions for long inhale, 1 minute hold, and slow exhale. 10 rounds. The system SHALL provide a hold timer counting up to 1 minute.

#### Scenario: Ujjayi round with hold timer
- **WHEN** the user is performing Ujjayi
- **THEN** the screen shows "उज्जायी" as the title
- **THEN** instructions read: "आराम से लंबी स्वांस खींचना, 1 min तक रोकना, फिर धीरे धीरे छोड़ना"
- **THEN** a hold timer counts up to 60 seconds during the retention phase
- **THEN** the round counter tracks progress out of 10

### Requirement: Purak Kumbhak Rechak guidance
The system SHALL display instructions for right nostril inhale, extended hold, left nostril exhale, then reverse. 10 rounds.

#### Scenario: Purak Kumbhak Rechak round
- **WHEN** the user is performing Purak Kumbhak Rechak
- **THEN** the screen shows "पूरक, कुंभक, रेचक" as the title
- **THEN** instructions read: "राइट नाक से स्वांस खींचना, देर तक रोक के रखना, फिर लेफ्ट से धीरे धीरे छोड़ना, ऐसे ही लेफ्ट नाक से"
- **THEN** the round counter tracks progress out of 10

### Requirement: Bandha Traya guidance
The system SHALL guide the user through three bandhas in sequence: Mool Bandh, Uddiyana Bandh, Jalandhar Bandh, with individual instructions for each.

#### Scenario: Mool Bandh instruction
- **WHEN** the Bandha Traya exercise begins
- **THEN** the screen shows "मूल बंध (Moola Bandh)"
- **THEN** instructions read: "गुदा और जननेंद्रिय के बीच के भाग को अंदर की ओर खींचकर ऊपर उठाएँ और रोकें"

#### Scenario: Uddiyana Bandh instruction
- **WHEN** the user advances past Mool Bandh
- **THEN** the screen shows "उड्डियान बंध (Uddiyana Bandh)"
- **THEN** instructions read: "सांस छोड़कर पेट को पूरी तरह अंदर खींचें ताकि नाभि रीढ़ की ओर जाए, कुछ समय रोकें"

#### Scenario: Jalandhar Bandh instruction
- **WHEN** the user advances past Uddiyana Bandh
- **THEN** the screen shows "जालंधर बंध (Jalandhar Bandh)"
- **THEN** instructions read: "सांस रोककर ठोड़ी को छाती की ओर झुकाएँ ताकि गर्दन में लॉक बन जाए"

### Requirement: Bhramari guidance
The system SHALL display instructions for bee-humming breath. 5 rounds.

#### Scenario: Bhramari round
- **WHEN** the user is performing Bhramari
- **THEN** the screen shows "भ्रामरी" as the title
- **THEN** instructions read: "दोनों नाक से लंबी स्वांस खींचना फिर स्वांस छोड़ते समय जोर से भौंरे की तरह गुंजन करना"
- **THEN** the round counter tracks progress out of 5

### Requirement: Round advancement via tap
The system SHALL allow the user to tap to record completion of each round across all exercises.

#### Scenario: User taps to complete a round
- **WHEN** the user taps during any pranayama exercise
- **THEN** the round counter increments by 1
- **THEN** if it was the final round, the exercise is marked complete and the next begins
