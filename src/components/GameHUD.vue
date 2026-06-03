<template>
  <div class="hud">
    <div class="hud__stat">
      <span class="hud__label">SCORE</span>
      <span class="hud__value hud__value--score">{{ score }}</span>
    </div>

    <div class="hud__center">
      <div class="hud__health-bar">
        <div class="hud__health-label">HP</div>
        <div class="hud__health-track">
          <div
            class="hud__health-fill"
            :style="{ width: health + '%' }"
            :class="healthClass"
          ></div>
        </div>
        <div class="hud__health-value">{{ health }}</div>
      </div>
    </div>

    <div class="hud__right">
      <div class="hud__stat">
        <span class="hud__label">TIME</span>
        <span class="hud__value">{{ formatTime(elapsed) }}</span>
      </div>
      <div class="hud__diff">
        <span class="hud__label">LVL</span>
        <span class="hud__value hud__value--diff">{{ difficulty }}</span>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  score:      { type: Number, required: true },
  health:     { type: Number, required: true },
  elapsed:    { type: Number, required: true },
  difficulty: { type: Number, required: true },
})

const healthClass = computed(() => {
  if (props.health > 60) return 'hud__health-fill--ok'
  if (props.health > 30) return 'hud__health-fill--warn'
  return 'hud__health-fill--danger'
})

function formatTime(s) {
  const m = Math.floor(s / 60).toString().padStart(2, '0')
  const sec = (s % 60).toString().padStart(2, '0')
  return `${m}:${sec}`
}
</script>

<style lang="scss">
@import '../assets/main.scss';

.hud {
  @include glass-panel;
  position: absolute;
  top: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 480px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 10px 16px;
  gap: 12px;
  z-index: 10;
  border-top: none;
  border-radius: 0 0 8px 8px;

  &__stat {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 2px;
  }

  &__label {
    font-size: 0.6rem;
    letter-spacing: 3px;
    color: $color-muted;
    text-transform: uppercase;
  }

  &__value {
    font-family: $font-display;
    font-size: 1.3rem;
    color: $color-text;
    letter-spacing: 2px;

    &--score { color: $color-accent; text-shadow: 0 0 8px $color-accent; }
    &--diff  { color: $color-warning; }
  }

  &__center {
    flex: 1;
  }

  &__health-bar {
    display: flex;
    align-items: center;
    gap: 8px;
  }

  &__health-label {
    font-size: 0.6rem;
    letter-spacing: 3px;
    color: $color-muted;
    min-width: 16px;
  }

  &__health-track {
    flex: 1;
    height: 8px;
    background: rgba(255,255,255,0.08);
    border-radius: 4px;
    overflow: hidden;
    border: 1px solid rgba(255,255,255,0.1);
  }

  &__health-fill {
    height: 100%;
    border-radius: 4px;
    transition: width 0.3s ease, background-color 0.3s ease;

    &--ok     { background: $color-accent; box-shadow: 0 0 6px $color-accent; }
    &--warn   { background: $color-warning; box-shadow: 0 0 6px $color-warning; }
    &--danger {
      background: $color-danger;
      box-shadow: 0 0 6px $color-danger;
      animation: pulse-danger 0.5s ease-in-out infinite;
    }
  }

  &__health-value {
    font-size: 0.7rem;
    color: $color-muted;
    min-width: 24px;
    text-align: right;
  }

  &__right {
    display: flex;
    gap: 12px;
  }
}

@keyframes pulse-danger {
  0%, 100% { opacity: 1; }
  50%       { opacity: 0.5; }
}
</style>
