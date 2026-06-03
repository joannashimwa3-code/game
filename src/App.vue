<template>
  <div class="app">
    <div class="scanline-overlay"></div>
    <div v-if="!gameStarted && !isGameOver" class="start-screen">
      <div class="logo-art">
        <svg width="80" height="80" viewBox="0 0 80 80">
          <polygon points="40,5 75,70 5,70" fill="none" stroke="#00ff88" stroke-width="2"/>
          <circle cx="40" cy="42" r="8" fill="#00ff88"/>
          <line x1="40" y1="20" x2="40" y2="34" stroke="#00ff88" stroke-width="2"/>
          <line x1="28" y1="55" x2="37" y2="50" stroke="#00ff88" stroke-width="2"/>
          <line x1="52" y1="55" x2="43" y2="50" stroke="#00ff88" stroke-width="2"/>
        </svg>
      </div>
      <h1 class="title">PIXEL<span>SURVIVOR</span></h1>
      <p class="subtitle">Dodge the hazards. Survive as long as you can.</p>
      <div class="controls-info">
        <p>← → Arrow Keys or A / D to move</p>
        <p>Hazards fall from above — don't get hit!</p>
      </div>
      <button class="btn-start" @click="startGame">LAUNCH MISSION</button>
    </div>

    <template v-else-if="!isGameOver">
      <GameHUD
        :score="score"
        :health="health"
        :elapsed="elapsed"
        :difficulty="difficulty"
      />
      <GameBoard
        :hazards="hazards"
        :player-x="playerX"
        :player-y="playerY"
        :player-hit="playerHit"
        :board-width="BOARD_WIDTH"
        :board-height="BOARD_HEIGHT"
        :particles="particles"
      />
    </template>

    <GameOver
      v-if="isGameOver"
      :score="score"
      :high-score="highScore"
      :elapsed="elapsed"
      @restart="restartGame"
    />
  </div>
</template>

<script setup>
import { ref, reactive, watch, onUnmounted, computed } from 'vue'
import GameHUD from './components/GameHUD.vue'
import GameBoard from './components/GameBoard.vue'
import GameOver from './components/GameOver.vue'

const BOARD_WIDTH = 480
const BOARD_HEIGHT = 520
const PLAYER_WIDTH = 32
const PLAYER_SPEED = 18
const BASE_INTERVAL = 1200
const MIN_INTERVAL = 300

// --- State ---
const gameStarted = ref(false)
const isGameOver = ref(false)
const score = ref(0)
const health = ref(100)
const elapsed = ref(0)
const difficulty = ref(1)
const playerX = ref(BOARD_WIDTH / 2 - PLAYER_WIDTH / 2)
const playerY = ref(BOARD_HEIGHT - 70)
const playerHit = ref(false)
const highScore = ref(0)

const hazards = reactive([])
const particles = reactive([])

let gameLoopId = null
let spawnLoopId = null
let scoreLoopId = null
let hazardId = 0
let particleId = 0

// --- Keyboard Input ---
const keys = reactive({ left: false, right: false })

function onKeyDown(e) {
  if (e.key === 'ArrowLeft' || e.key === 'a') keys.left = true
  if (e.key === 'ArrowRight' || e.key === 'd') keys.right = true
}
function onKeyUp(e) {
  if (e.key === 'ArrowLeft' || e.key === 'a') keys.left = false
  if (e.key === 'ArrowRight' || e.key === 'd') keys.right = false
}

window.addEventListener('keydown', onKeyDown)
window.addEventListener('keyup', onKeyUp)

onUnmounted(() => {
  clearAllLoops()
  window.removeEventListener('keydown', onKeyDown)
  window.removeEventListener('keyup', onKeyUp)
})

// --- Game Control ---
function startGame() {
  gameStarted.value = true
  resetState()
  startLoops()
}

function restartGame() {
  isGameOver.value = false
  resetState()
  startLoops()
}

function resetState() {
  score.value = 0
  health.value = 100
  elapsed.value = 0
  difficulty.value = 1
  playerX.value = BOARD_WIDTH / 2 - PLAYER_WIDTH / 2
  playerHit.value = false
  hazards.splice(0)
  particles.splice(0)
}

function clearAllLoops() {
  clearInterval(gameLoopId)
  clearInterval(spawnLoopId)
  clearInterval(scoreLoopId)
}

function startLoops() {
  clearAllLoops()

  // Score + movement tick (60fps-ish)
  gameLoopId = setInterval(() => {
    if (isGameOver.value) return
    movePlayer()
    moveHazards()
    checkCollisions()
    updateParticles()
  }, 30)

  // Score increment every second
  scoreLoopId = setInterval(() => {
    if (isGameOver.value) return
    score.value++
    elapsed.value++
  }, 1000)

  // Hazard spawning
  scheduleSpawn()
}

function scheduleSpawn() {
  const interval = Math.max(MIN_INTERVAL, BASE_INTERVAL - (difficulty.value - 1) * 80)
  spawnLoopId = setInterval(() => {
    if (isGameOver.value) return
    spawnHazard()
  }, interval)
}

// --- Difficulty Scaling ---
watch(score, (newScore) => {
  const newDiff = Math.floor(newScore / 10) + 1
  if (newDiff !== difficulty.value) {
    difficulty.value = newDiff
    clearInterval(spawnLoopId)
    scheduleSpawn()
  }
})

// --- Player Movement ---
function movePlayer() {
  if (keys.left) playerX.value = Math.max(0, playerX.value - PLAYER_SPEED)
  if (keys.right) playerX.value = Math.min(BOARD_WIDTH - PLAYER_WIDTH, playerX.value + PLAYER_SPEED)
}

// --- Hazard Spawning ---
const HAZARD_TYPES = [
  { type: 'rock',   color: '#ff4444', size: 22, speed: 4, damage: 20, shape: 'hex' },
  { type: 'spike',  color: '#ff8800', size: 18, speed: 6, damage: 15, shape: 'tri' },
  { type: 'energy', color: '#cc44ff', size: 14, speed: 8, damage: 10, shape: 'dia' },
]

function spawnHazard() {
  const template = HAZARD_TYPES[Math.floor(Math.random() * HAZARD_TYPES.length)]
  const speedBoost = (difficulty.value - 1) * 0.6
  hazards.push({
    id: hazardId++,
    x: Math.random() * (BOARD_WIDTH - template.size),
    y: -template.size,
    ...template,
    speed: template.speed + speedBoost
  })
}

function moveHazards() {
  for (let i = hazards.length - 1; i >= 0; i--) {
    hazards[i].y += hazards[i].speed
    if (hazards[i].y > BOARD_HEIGHT + 40) {
      hazards.splice(i, 1)
    }
  }
}

// --- Collision Detection ---
function checkCollisions() {
  const px = playerX.value
  const py = playerY.value
  const pw = PLAYER_WIDTH
  const ph = 36

  for (let i = hazards.length - 1; i >= 0; i--) {
    const h = hazards[i]
    const hs = h.size
    if (
      px < h.x + hs &&
      px + pw > h.x &&
      py < h.y + hs &&
      py + ph > h.y
    ) {
      health.value = Math.max(0, health.value - h.damage)
      spawnParticles(h.x + hs / 2, h.y + hs / 2, h.color)
      hazards.splice(i, 1)

      // Flash hit
      playerHit.value = true
      setTimeout(() => { playerHit.value = false }, 200)

      if (health.value <= 0) {
        endGame()
        return
      }
    }
  }
}

// --- Particles ---
function spawnParticles(x, y, color) {
  for (let i = 0; i < 8; i++) {
    particles.push({
      id: particleId++,
      x, y,
      vx: (Math.random() - 0.5) * 6,
      vy: (Math.random() - 0.5) * 6,
      alpha: 1,
      color,
      size: Math.random() * 5 + 2
    })
  }
}

function updateParticles() {
  for (let i = particles.length - 1; i >= 0; i--) {
    particles[i].x += particles[i].vx
    particles[i].y += particles[i].vy
    particles[i].alpha -= 0.06
    if (particles[i].alpha <= 0) particles.splice(i, 1)
  }
}

// --- Game Over ---
function endGame() {
  clearAllLoops()
  isGameOver.value = true
  if (score.value > highScore.value) highScore.value = score.value
}
</script>

<style lang="scss">
@import './assets/main.scss';

.app {
  position: relative;
  width: 100vw;
  height: 100vh;
  background: $color-bg;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  font-family: $font-mono;
  color: $color-text;
}

.scanline-overlay {
  position: fixed;
  inset: 0;
  background: repeating-linear-gradient(
    0deg,
    transparent,
    transparent 2px,
    rgba(0,0,0,0.08) 2px,
    rgba(0,0,0,0.08) 4px
  );
  pointer-events: none;
  z-index: 100;
}

.start-screen {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 16px;
  text-align: center;
  animation: fadeIn 0.6s ease;

  .logo-art {
    filter: drop-shadow(0 0 12px $color-accent);
    animation: pulse 2s ease-in-out infinite;
  }

  .title {
    font-family: $font-display;
    font-size: 3.2rem;
    letter-spacing: 6px;
    color: $color-text;
    text-shadow: 0 0 20px $color-accent;
    margin: 0;

    span { color: $color-accent; }
  }

  .subtitle {
    color: $color-muted;
    font-size: 0.85rem;
    letter-spacing: 2px;
    text-transform: uppercase;
  }

  .controls-info {
    border: 1px solid rgba($color-accent, 0.3);
    padding: 12px 24px;
    border-radius: 4px;
    background: rgba($color-accent, 0.04);

    p {
      margin: 4px 0;
      font-size: 0.78rem;
      color: $color-muted;
      letter-spacing: 1px;
    }
  }
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(20px); }
  to   { opacity: 1; transform: translateY(0); }
}

@keyframes pulse {
  0%, 100% { opacity: 1; }
  50%       { opacity: 0.6; }
}
</style>
