# RISHI NOTES — GitHub + Render setup

## Important
This ZIP is the **complete RISHI NOTES project**, not just the voice backend. It includes the Android app source, backend, notes and other project assets already present in the source archive.

## GitHub upload
1. Create a **new empty GitHub repository** (do not reuse the old repository).
2. Extract this ZIP on your device/computer.
3. Upload the **contents inside** the extracted `RISHI-NOTES-v5.6-MIDNIGHT-JARVIS-ROAST-VOICE` folder to the new repository. Do not upload only this ZIP as a single file.
4. Keep the `backend` folder at the repository root level.

## Render service
- Create a new Web Service and connect the new repository.
- Root Directory: `backend`
- Runtime: Node
- Build Command: `npm install`
- Start Command: `npm start`
- Add private Environment Variables in Render: `ELEVENLABS_API_KEY` (paste your secret key privately) and `ELEVENLABS_VOICE_ID` = `FmBhnvP58BK0vz65OOj7`. Add `GEMINI_API_KEY` too if you use the Gemini backend.
- Never put API keys in GitHub, this ZIP, the Android app, or chat.

## Notes
Render free services may sleep when idle and take time to wake. The API key and voice ID are not embedded as secrets in this ZIP. The selected voice ID is a non-secret configuration value.
