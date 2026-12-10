<template>
  <section id="features" class="section">
    <div class="container">
      <h2 class="section__title">{{ title }}</h2>
      <p class="section__subtitle">{{ subtitle }}</p>

      <ul class="grid">
        <li v-for="item in items" :key="item.title" class="card">
          <span class="card__icon" aria-hidden="true">{{ item.icon }}</span>
          <h3 class="card__title">{{ item.title }}</h3>
          <p class="card__text">{{ item.text }}</p>
        </li>
      </ul>
    </div>
  </section>
</template>

<script setup lang="ts">
withDefaults(
  defineProps<{
    title?: string
    subtitle?: string
    items?: { icon: string; title: string; text: string }[]
  }>(),
  {
    title: 'Преимущества',
    subtitle: 'Замените этот блок на карточки преимуществ из макета Figma.',
    items: () => [
      { icon: '⚡️', title: 'Быстро', text: 'Короткое описание преимущества — замените текстом из дизайна.' },
      { icon: '🛡️', title: 'Надёжно', text: 'Короткое описание преимущества — замените текстом из дизайна.' },
      { icon: '💡', title: 'Умно', text: 'Короткое описание преимущества — замените текстом из дизайна.' },
      { icon: '🚀', title: 'Растём', text: 'Короткое описание преимущества — замените текстом из дизайна.' },
    ],
  },
)
</script>

<style scoped>
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 24px;
}

.card {
  background: var(--color-bg);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  padding: 28px 24px;
  transition: box-shadow 0.2s ease, transform 0.2s ease;
}

.card:hover {
  box-shadow: 0 12px 32px rgba(17, 24, 39, 0.08);
  transform: translateY(-2px);
}

.card__icon {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 48px;
  height: 48px;
  font-size: 24px;
  border-radius: var(--radius-sm);
  background: var(--color-surface);
  margin-bottom: 16px;
}

.card__title {
  font-size: 18px;
  font-weight: 700;
  margin-bottom: 8px;
}

.card__text {
  color: var(--color-text-secondary);
  font-size: 15px;
}
</style>
