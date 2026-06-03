<template>
  <div class="board-wrapper">
    <svg
      class="game-board"
      :width="boardWidth"
      :height="boardHeight"
      :viewBox="`0 0 ${boardWidth} ${boardHeight}`"
    >
      <!-- Grid background -->
      <defs>
        <pattern id="grid" width="40" height="40" patternUnits="userSpaceOnUse">
          <path d="M 40 0 L 0 0 0 40" fill="none" stroke="rgba(0,255,136,0.05)" stroke-width="1"/>
        </pattern>
        <filter id="glow">
          <feGaussianBlur stdDeviation="2.5" result="blur"/>
          <feMerge><feMergeNode in="blur"/><feMergeNode in="SourceGraphic"/></feMerge>
        </filter>
      </defs>

      <rect width="100%" height="100%" fill="url(#grid)"/>

      <!-- Ground line -->
      <line :x1="0" :y1="boardHeight - 10" :x2="boardWidth" :y2="boardHeight - 10"
            stroke="rgba(0,255,136,0.2)" stroke-width="1"/>

      <!-- Particles -->
      <circle
        v-for="p in particles"
        :key="p.id"
        :cx="p.x"
        :cy="p.y"
        :r="p.size"
        :fill="p.color"
        :opacity="p.alpha"
      />

      <!-- Hazards -->
      <g v-for="h in hazards" :key="h.id" :filter="'url(#glow)'">
        <!-- Hex shape (rock) -->
        <polygon
          v-if="h.shape === 'hex'"
          :points="hexPoints(h.x + h.size/2, h.y + h.size/2, h.size/2)"
          :fill="h.color"
          :stroke="lighten(h.color)"
          stroke-width="1.5"
          opacity="0.9"
        />
        <!-- Triangle (spike) -->
        <polygon
          v-else-if="h.shape === 'tri'"
          :points="triPoints(h.x + h.size/2, h.y, h.size)"
          :fill="h.color"
          :stroke="lighten(h.color)"
          stroke-width="1.5"
          opacity="0.9"
        />
        <!-- Diamond (energy) -->
        <polygon
          v-else-if="h.shape === 'dia'"
          :points="diaPoints(h.x + h.size/2, h.y + h.size/2, h.size/2)"
          :fill="h.color"
          :stroke="lighten(h.color)"
          stroke-width="1.5"
          opacity="0.9"
        />
      </g>

      <!-- Player SVG character -->
      <g
        :transform="`translate(${playerX}, ${playerY})`"
        :class="['player', { 'player--hit': playerHit }]"
        filter="url(#glow)"
      >
        <!-- Legs -->
        <line x1="6"  y1="24" x2="2"  y2="36" stroke="#00ff88" stroke-width="3" stroke-linecap="round"/>
        <line x1="26" y1="24" x2="30" y2="36" stroke="#00ff88" stroke-width="3" stroke-linecap="round"/>
        <!-- Body -->
        <rect x="4" y="10" width="24" height="16" rx="4" fill="#001a0f" stroke="#00ff88" stroke-width="2"/>
        <!-- Arms -->
        <line x1="4"  y1="14" x2="-4" y2="22" stroke="#00ff88" stroke-width="3" stroke-linecap="round"/>
        <line x1="28" y1="14" x2="36" y2="22" stroke="#00ff88" stroke-width="3" stroke-linecap="round"/>
        <!-- Head -->
        <rect x="8" y="0" width="16" height="12" rx="4" fill="#001a0f" stroke="#00ff88" stroke-width="2"/>
        <!-- Eyes -->
        <rect x="10" y="3" width="4" height="3" rx="1" fill="#00ff88"/>
        <rect x="18" y="3" width="4" height="3" rx="1" fill="#00ff88"/>
        <!-- Hit overlay -->
        <rect v-if="playerHit" x="0" y="0" width="32" height="38" rx="4" fill="rgba(255,50,50,0.5)"/>
      </g>
    </svg>
  </div>
</template>

<script setup>
defineProps({
  hazards:     { type: Array,   required: true },
  particles:   { type: Array,   required: true },
  playerX:     { type: Number,  required: true },
  playerY:     { type: Number,  required: true },
  playerHit:   { type: Boolean, default: false },
  boardWidth:  { type: Number,  required: true },
  boardHeight: { type: Number,  required: true },
})

function hexPoints(cx, cy, r) {
  return Array.from({ length: 6 }, (_, i) => {
    const a = (Math.PI / 3) * i - Math.PI / 6
    return `${cx + r * Math.cos(a)},${cy + r * Math.sin(a)}`
  }).join(' ')
}

function triPoints(cx, ty, size) {
  return `${cx},${ty} ${cx + size},${ty + size} ${cx - size},${ty + size}`
}

function diaPoints(cx, cy, r) {
  return `${cx},${cy - r} ${cx + r},${cy} ${cx},${cy + r} ${cx - r},${cy}`
}

function lighten(hex) {
  return hex + 'aa'
}
</script>

<style lang="scss">
@import '../assets/main.scss';

.board-wrapper {
  position: relative;
  margin-top: 54px;
}

.game-board {
  display: block;
  background: $color-board-bg;
  border: 1px solid rgba($color-accent, 0.2);
  border-radius: 0 0 8px 8px;
  box-shadow: 0 0 40px rgba($color-accent, 0.08), inset 0 0 60px rgba(0,0,0,0.4);
}

.player {
  transition: none;

  &--hit {
    animation: shake 0.2s ease;
  }
}

@keyframes shake {
  0%, 100% { transform: translateX(0); }
  25%       { transform: translateX(-4px); }
  75%       { transform: translateX(4px); }
}
</style>
