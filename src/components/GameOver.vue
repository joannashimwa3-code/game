<template>
  <div class="game-over">
    <div class="game-over__panel">
      <div class="game-over__icon">
        <svg width="60" height="60" viewBox="0 0 60 60">
          <circle cx="30" cy="30" r="28" fill="none" stroke="#ff4444" stroke-width="2"/>
          <line x1="20" y1="20" x2="40" y2="40" stroke="#ff4444" stroke-width="3" stroke-linecap="round"/>
          <line x1="40" y1="20" x2="20" y2="40" stroke="#ff4444" stroke-width="3" stroke-linecap="round"/>
        </svg>
      </div>

      <h2 class="game-over__title">MISSION FAILED</h2>

      <div class="game-over__stats">
        <div class="game-over__stat">
          <span class="game-over__stat-label">FINAL SCORE</span>
          <span class="game-over__stat-value game-over__stat-value--main">{{ score }}</span>
        </div>
        <div class="game-over__stat">
          <span class="game-over__stat-label">TIME SURVIVED</span>
          <span class="game-over__stat-value">{{ formatTime(elapsed) }}</span>
        </div>
        <div class="game-over__stat" v-if="isNewHighScore">
          <span class="game-over__stat-label game-over__stat-label--hs">🏆 NEW HIGH SCORE</span>
          <span class="game-over__stat-value game-over__stat-value--hs">{{ highScore }}</span>
        </div>
        <div class="game-over__stat" v-else>
          <span class="game-over__stat-label">HIGH SCORE</span>
          <span class="game-over__stat-value">{{ highScore }}</span>
        </div>
      </div>

      <button class="btn-start" @click="$emit('restart')">TRY AGAIN</button>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  score:     { type: Number, required: true },
  highScore: { type: Number, required: true },
  elapsed:   { type: Number, required: true },
})

defineEmits(['restart'])

const isNewHighScore = computed(() => props.score > 0 && props.score === props.highScore)

function formatTime(s) {
  const m   = Math.floor(s / 60).toString().padStart(2, '0')
  const sec = (s % 60).toString().padStart(2, '0')
  return `${m}:${sec}`
}
</script>

<style lang="scss">
@import '../assets/main.scss';

.game-over {
  position: fixed;
  inset: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(0, 0, 0, 0.85);
  backdrop-filter: blur(4px);
  z-index: 50;
  animation: fadeIn 0.4s ease;

  &__panel {
    @include glass-panel;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 20px;
    padding: 40px 48px;
    text-align: center;
    min-width: 320px;
    animation: slideUp 0.4s ease;
  }

  &__icon {
    filter: drop-shadow(0 0 10px #ff4444);
  }

  &__title {
    font-family: $font-display;
    font-size: 2rem;
    letter-spacing: 6px;
    color: $color-danger;
    text-shadow: 0 0 20px $color-danger;
    margin: 0;
  }

  &__stats {
    display: flex;
    flex-direction: column;
    gap: 12px;
    width: 100%;
  }

  &__stat {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 8px 16px;
    background: rgba(255,255,255,0.04);
    border-radius: 4px;
    border: 1px solid rgba(255,255,255,0.06);
  }

  &__stat-label {
    font-size: 0.65rem;
    letter-spacing: 3px;
    color: $color-muted;
    text-transform: uppercase;

    &--hs { color: $color-warning; }
  }

  &__stat-value {
    font-family: $font-display;
    font-size: 1.4rem;
    color: $color-text;
    letter-spacing: 2px;

    &--main { color: $color-accent; text-shadow: 0 0 10px $color-accent; font-size: 1.8rem; }
    &--hs   { color: $color-warning; text-shadow: 0 0 10px $color-warning; }
  }
}

@keyframes slideUp {
  from { opacity: 0; transform: translateY(30px); }
  to   { opacity: 1; transform: translateY(0); }
}
</style>
