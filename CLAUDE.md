# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

# Claude Context

## Personal context
For preferences and working style, always read these files from the
skips-brain repo before starting work:
- about-skip.md
- preferences.md

## Commands

```bash
npm install        # Install dependencies
npm run dev        # Dev server at http://localhost:5173
npm run build      # Production build → dist/
npm run preview    # Preview production build locally
```

There is no test runner or linter configured.

## Architecture

This is a React 18 + Vite PWA for Ultimate Tic-Tac-Toe (local pass-and-play + online multiplayer via Supabase).

### View routing (App.jsx)

Three views managed by `App.jsx` with no router library:
- **Landing** — create/join game menu
- **LocalGame** — pass-and-play; owns all game state via `useState`
- **OnlineGame** — multiplayer; syncs state to/from Supabase `games` table

`?g={gameId}` in the URL triggers online mode on load.

### Separation of concerns

- **`gameLogic.js`** — pure functions only; no React, no side effects. `applyMove(game, mb, c, rules)` validates a move and returns new state. `calcScores(game, rules)` computes points. This is the single source of truth for rules enforcement.
- **`GameUI.jsx`** — pure presentation; receives full game state + callbacks as props, contains zero game logic. Both `LocalGame` and `OnlineGame` render `GameUI`.
- **`LocalGame.jsx` / `OnlineGame.jsx`** — controllers that own state, timers, and Supabase I/O respectively, then pass everything down to `GameUI`.

### Game state shape

```js
{
  cells: Array(9).fill(board),  // 9 mini-boards, each an Array(9) of null/"X"/"O"
  currentPlayer: "X" | "O",
  activeBoard: number | null,   // which mini-board must be played; null = free choice
  gameOver: boolean,
  megaOwners: Array(9)          // used by the "steal" rule to override board ownership
}
```

### Supabase schema (`games` table)

| column | type |
|---|---|
| `id` | varchar (6-char game ID) |
| `x_player_id` | varchar |
| `o_player_id` | varchar |
| `state` | jsonb: `{ game, sessionScores, sessionTotalPts, lastMove, rules, names }` |
| `created_at` | timestamp |

Online games have a 24-hour TTL. Player identity is an anonymous UUID persisted to `localStorage` under the key `uttt-player-id`. The first player to load a game URL claims X; the second claims O.

### Rules system (rules.js)

Eight configurable rules live in `rules.js`. Each has a set of allowed values:

| rule | values |
|---|---|
| `completedBoard` | `"end"` \| `"free_turn"` |
| `megaBonus` | `"first"` \| `"all_unique"` |
| `timeLimit` | `null` \| `30` \| `60` (seconds per turn) |
| `steal` | `false` \| `true` |
| `sessionPoints` | `null` \| number |
| `sessionMinutes` | `null` \| 1–5 |
| `swapSides` | `false` \| `true` |

`UNLOCK_ALL = true` in `rules.js` makes all rules editable (development mode). Set to `false` to re-enable the unlock/coming-soon gating in production.

### Theme system (themes.js)

Four themes: `chalkboard`, `neon`, `parchment`, `space`. Each is a plain object with a fixed set of color/font keys consumed directly by `GameUI` inline styles. Theme preference persists to `localStorage` under `uttt-theme`. Add a new theme by extending the `THEMES` object with the same keys.

### Styling convention

All styles are inline style objects — no CSS framework, no CSS modules. The only global CSS is in `index.css` (reset + safe-area insets). CSS keyframe animations (`popIn`, `rulesUnlock`) are injected as `<style>` tags inside `GameUI`. Use `clamp()` for fluid sizing/typography to match existing patterns.

### localStorage keys

| key | purpose |
|---|---|
| `uttt-theme` | selected theme name |
| `uttt-player-id` | anonymous player UUID |

---

## App Store Deployment (Capacitor) — IN PROGRESS

The plan is to wrap this PWA with **Capacitor** (by Ionic) for submission to the Apple App Store and Google Play Store. No code changes have been made yet.

### What Capacitor is

A free npm tool — no account needed. It takes the Vite build output (`dist/`) and packages it in a native iOS/Android shell. Install via npm, no login required.

### External accounts needed (user must set these up)

| Account | Where | Cost |
|---|---|---|
| Apple Developer Program | developer.apple.com/enroll | $99/year |
| Google Play Developer | play.google.com/console | $25 one-time |

User has a MacBook, which is required for iOS builds (Xcode).

### Pending code tasks (next session)

1. **Install packages**
   ```bash
   npm install @capacitor/core @capacitor/ios @capacitor/android
   npm install -D @capacitor/cli @capacitor/assets
   ```

2. **Create `capacitor.config.ts`** at repo root:
   ```ts
   import type { CapacitorConfig } from '@capacitor/cli';
   const config: CapacitorConfig = {
     appId: 'com.skip.ultimatettt',
     appName: 'Ultimate TTT',
     webDir: 'dist',
   };
   export default config;
   ```

3. **Add scripts to `package.json`**:
   ```json
   "cap:sync": "npm run build && npx cap sync",
   "cap:ios": "npm run cap:sync && npx cap open ios",
   "cap:android": "npm run cap:sync && npx cap open android"
   ```

4. **Add native platforms**: `npx cap add ios && npx cap add android`

5. **Provide a 1024×1024 source icon** at `assets/icon.png` and splash at `assets/splash.png`, then run `npx capacitor-assets generate` to produce all required sizes.

6. **Update `.gitignore`** with native build artifact paths (Pods, .gradle, build dirs).

7. **Supabase CORS**: In the Supabase dashboard → Auth → URL Configuration, add `capacitor://localhost` (iOS) and `http://localhost` (Android) to allowed origins so online multiplayer works from the native app.

### Notes

- The existing PWA setup (`vite-plugin-pwa`, `viewport-fit=cover`, Apple meta tags) is already compatible with Capacitor — no changes needed there.
- The Vite `base` is already `/` (default), which is correct for Capacitor's local file serving.
- `localStorage` (theme, player ID) works normally in Capacitor's WebView.
