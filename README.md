# PixelSurvivor

> A browser-based survival game built with Vue 3 + Vite for the PixelForge Studio client brief.

---

## Student Information

- **Name:** [Your Name]
- **Student ID:** [Your Student ID]

---

## Links

- **Live Netlify URL:** _(paste your Netlify URL here after deployment)_
- **GitHub Repository:** _(paste your GitHub repo URL here)_

---

## Interaction Model

I chose a **keyboard dodge mechanic** using the left and right arrow keys (and A/D as alternatives). The player controls a character at the bottom of the screen and must dodge hazards that fall from above. This suits a non-technical audience at a coding camp because the controls are universally familiar — left and right movement is intuitive from classic arcade games like Space Invaders and Galaga. The mechanic requires no instruction beyond "don't get hit", keeping the barrier to play close to zero, which is ideal for participants who may never have played a browser game before.

---

## Hazard Types

| Shape | Colour | Speed | Damage |
|-------|--------|-------|--------|
| Hexagon (Rock) | Red | Slow | 20 HP |
| Triangle (Spike) | Orange | Medium | 15 HP |
| Diamond (Energy) | Purple | Fast | 10 HP |

---

## Difficulty Scaling

Every 10 points scored increases the difficulty level by 1. The hazard spawn interval decreases from 1200ms (Level 1) down to a minimum of 300ms at high levels. Hazard falling speed also increases by 0.6px/tick per level. This is implemented using `watch()` on the score ref, which clears and restarts the spawn interval whenever the difficulty threshold is crossed.

---

## Vue Concepts Used

| Concept | Where |
|---------|-------|
| `ref()` | score, health, elapsed, difficulty, playerX, isGameOver |
| `reactive()` | hazards array, particles array, key input state |
| `watch()` | Difficulty scaling triggered by score changes |
| `computed()` | Health bar CSS class (ok / warn / danger) |
| `v-if` | GameOver overlay, start screen |
| `onUnmounted` | Clearing setInterval to prevent memory leaks |
| `defineProps / defineEmits` | Component communication (HUD props, GameOver restart emit) |
| `setInterval / clearInterval` | Game loop, score tick, hazard spawning |

---

## SASS Features Used

- **`$variables`** — colour palette, typography, spacing tokens in `src/assets/main.scss`
- **Nesting** — `.hud__health-bar`, `.game-over__stats`, `.player--hit`
- **`@mixin`** — three mixins: `glow-border`, `glass-panel`, `retro-button`
- **`@import url()`** — Google Fonts loaded inside SCSS

---

## Component Structure

```
App.vue              ← Root: all game state, game loop, collision detection
├── GameHUD.vue      ← Score, health bar, timer (props: score, health, elapsed, difficulty)
├── GameBoard.vue    ← SVG game area: player character, hazards, particles
└── GameOver.vue     ← Overlay: final score, high score, restart button (emits: restart)
```

---

## Challenge Encountered

**Challenge:** The difficulty scaling initially caused the spawn interval to stack — calling `setInterval` inside `watch()` without clearing the previous interval meant hazards spawned exponentially faster than intended.

**Solution:** I refactored the spawn logic into a `scheduleSpawn()` function that always calls `clearInterval(spawnLoopId)` before setting a new interval. The `watch()` on score now only calls `scheduleSpawn()` when the calculated difficulty level actually changes (compared against the current `difficulty.value`), preventing unnecessary interval restarts.

---

## Build & Deploy

```bash
# Install dependencies
npm install

# Run locally
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

### Netlify Settings

| Setting | Value |
|---------|-------|
| Build command | `npm run build` |
| Publish directory | `dist` |
| Node version | 18 (or 20) |

---

## Bonus Feature

**High-Score Tracker** — The high score is stored in Vue reactive state (`ref(0)`) and persists across game-overs within the same browser session. It resets on page refresh (no backend required). The Game Over screen displays both the final score and the all-time session high score, and shows a "NEW HIGH SCORE" badge if the current run beats the previous best.
