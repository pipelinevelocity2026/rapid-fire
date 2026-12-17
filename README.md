# Rapid Fire Friday

A multiplayer quiz game for remote teams. The host creates a room and shares the link. Everyone joins with a name and avatar. 3 rounds, one question per player per round, 10 seconds to type 3 answers. Answers are checked by Gemini for correctness and spelling.

Scoring per turn: each correct answer is worth 2 points, a correct answer with a spelling mistake is worth 1, wrong answers are worth 0, plus up to +4 speed bonus. Points are added only after the answers are checked.

## Files
- `server.js` is the whole backend (no npm packages needed, Node 18 or newer)
- `public/index.html` is the game screen
- `render.yaml` is the Render configuration
- `package.json` is the project info

## Deploy on Render
1. Get a free API key at https://aistudio.google.com (Get API key). Answer checking uses Gemini.
2. Create a new GitHub repository and upload all these files, keeping the `public` folder.
3. On https://render.com choose New > Web Service, connect that repository.
4. Use these settings: Runtime Node, Build Command `npm install`, Start Command `npm start`.
5. Under Environment, add `GEMINI_API_KEY` with your key. Optional: `MODEL` (default `gemini-3.5-flash-lite`).
6. Deploy. Open the Render URL, create a room, and send the room link (it ends with `#` and 5 letters) to your team.

## Notes
- Rooms are kept in memory. If Render restarts the service, running games end.
- On the free plan Render sleeps the app when idle, so the first visit can take about a minute. Open it a few minutes before the game.
- Players with the page closed or in the background are treated as offline and skipped.
- Try it locally: put `GEMINI_API_KEY=your_key` in a `.env` file, run `node server.js`, then open http://localhost:3000
