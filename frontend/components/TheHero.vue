<template>
  <section id="hero" class="hero">
    <div class="container hero__inner">
      <div class="hero__content">
        <p v-if="eyebrow" class="hero__eyebrow">{{ eyebrow }}</p>
        <h1 class="hero__title">{{ title }}</h1>
        <p class="hero__subtitle">{{ subtitle }}</p>
        <div class="hero__actions">
          <a href="#cta" class="btn btn--primary">{{ primaryCta }}</a>
          <a href="#features" class="btn btn--outline">{{ secondaryCta }}</a>
        </div>
      </div>

      <!-- Замените на изображение/иллюстрацию из Figma -->
      <div class="hero__media" aria-hidden="true">
        <div class="hero__placeholder">Изображение из Figma</div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
withDefaults(
  defineProps<{
    eyebrow?: string
    title?: string
    subtitle?: string
    primaryCta?: string
    secondaryCta?: string
  }>(),
  {
    eyebrow: 'Добро пожаловать',
    title: 'Заголовок героя из вашего дизайна',
    subtitle:
      'Короткое описание продукта или услуги — два-три предложения, которые объясняют ценность предложения для пользователя.',
    primaryCta: 'Начать',
    secondaryCta: 'Подробнее',
  },
)
</script>

<style scoped>
.hero {
  padding-block: clamp(48px, 8vw, 112px);
  background: var(--color-surface);
}

.hero__inner {
  display: grid;
  grid-template-columns: 1.1fr 1fr;
  align-items: center;
  gap: 48px;
}

.hero__eyebrow {
  text-transform: uppercase;
  letter-spacing: 0.08em;
  font-size: 13px;
  font-weight: 600;
  color: var(--color-primary);
  margin-bottom: 12px;
}

.hero__title {
  font-size: clamp(32px, 5vw, 56px);
  font-weight: 800;
  line-height: 1.1;
  letter-spacing: -0.03em;
  margin-bottom: 20px;
}

.hero__subtitle {
  font-size: clamp(16px, 2vw, 19px);
  color: var(--color-text-secondary);
  max-width: 520px;
  margin-bottom: 32px;
}

.hero__actions {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
}

.hero__media {
  display: flex;
}

.hero__placeholder {
  width: 100%;
  aspect-ratio: 4 / 3;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: var(--radius-lg);
  background: linear-gradient(135deg, #c7d2fe, #e0e7ff);
  color: var(--color-text-secondary);
  font-weight: 500;
}

@media (max-width: 860px) {
  .hero__inner {
    grid-template-columns: 1fr;
  }
}
</style>
