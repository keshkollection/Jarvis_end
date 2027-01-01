# JARVIS Adaptive Voice Update

- Added context-sensitive delivery profiles for the configured ElevenLabs speech endpoint (calmer/caring, playful/comedic, confident/motivational, and quieter/late-night).
- Added corresponding Android TextToSpeech fallback rate/pitch profiles when the server voice is unavailable.
- Existing voice button, microphone input, app theme, navigation, study content, notes, diagrams, and routine were not intentionally changed.

## Important setup limitation
The app already supports ElevenLabs MP3 speech, but a real high-quality server voice requires `ELEVENLABS_API_KEY` and `ELEVENLABS_VOICE_ID` to be configured as private backend host secrets. This archive cannot create an account, choose a licensed voice, or insert private credentials. Without those secrets, Android's installed TextToSpeech voice is used; its actual timbre and language quality depend on the phone's installed speech engine. Pitch/rate profiles adjust delivery but do not create a new voice identity.

## Validation
Backend syntax and existing backend tests should be run before deployment. Android build and on-device playback were not verified in this environment.
