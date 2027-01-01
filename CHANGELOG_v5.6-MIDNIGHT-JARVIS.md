# RISHI NOTES v5.6 — Midnight + JARVIS Personality Update

- Preserves the v5.6 Chemistry/Physics chapter content, formulas, mnemonics and 130-diagram catalogue from the source project.
- Replaces the dark palette with a Midnight Navy theme using cyan, violet and rose accents.
- Midnight is the first-run default; the in-app theme toggle remains available and the selected preference is retained.
- Integrates the stronger Extra Dark JARVIS personality prompt: varied Hinglish/English banter, playful profanity when invited, emotional awareness, meme-style humour and safety boundaries.
- Keeps the v5.6 Android JARVIS client, backend server and existing speech/voice hooks. Spoken output still depends on the configured voice provider and credentials; this archive does not include private API keys.
- Android version metadata: 5.6 / versionCode 38.

Build and run Android tests before treating this as a production APK.


## Original RISHI NOTES navigation preservation
- Restored the six visible primary destinations in the original order: Home, Routine, Study, Plan & Progress, Tools & Formulas, and JARVIS AI.
- Kept the existing Compose screens and their data/feature implementations; this is a navigation/theme-preservation update, not a replacement dashboard.
- Kept the Midnight palette and the in-app light/dark toggle.
- The bundled diagram catalogue contains 130 records in `app/src/main/assets/diagrams.json`; this is the catalogue count in this archive, not a claim that it includes every diagram ever uploaded separately.

## JARVIS Unlimited Bakchodi personality update
- Added an `Unlimited Bakchodi` roast intensity option in the app settings.
- Expanded the backend personality prompt for frequent, varied Hindi/Hinglish/Bhojpuri/English casual profanity and savage banter when selected.
- Kept serious/emotional support, self-harm safety, and anti-hate boundaries intact.
- Backend automated tests: 7/7 passing.


## Extreme Dark / Unlimited Bakchodi personality update

- Expanded the opt-in JARVIS roast vocabulary across Hindi, Hinglish, English and Bhojpuri-style banter.
- Added stronger dark/deadpan humour guidance, fresh creative combinations and varied intensity.
- Preserved emotional safeguards: no roasting during distress, no hate speech or protected-class slurs, no self-harm jokes, and no attacks on real family members.
- Added regression tests for the expanded personality prompt.
