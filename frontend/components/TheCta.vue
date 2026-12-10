<template>
  <section id="cta" class="cta">
    <div class="container cta__inner">
      <div class="cta__text">
        <h2 class="section__title">{{ title }}</h2>
        <p class="cta__subtitle">{{ subtitle }}</p>
      </div>

      <form class="form" @submit.prevent="onSubmit">
        <input
          v-model="name"
          class="form__input"
          type="text"
          name="name"
          placeholder="Ваше имя"
          required
        />
        <input
          v-model="phone"
          class="form__input"
          type="tel"
          name="phone"
          placeholder="Телефон"
          required
        />
        <button class="btn btn--primary form__submit" type="submit" :disabled="sent">
          {{ sent ? 'Отправлено ✓' : submitLabel }}
        </button>
      </form>
    </div>
  </section>
</template>

<script setup lang="ts">
withDefaults(
  defineProps<{
    title?: string
    subtitle?: string
    submitLabel?: string
  }>(),
  {
    title: 'Оставьте заявку',
    subtitle: 'Менеджер свяжется с вами в течение 15 минут.',
    submitLabel: 'Отправить',
  },
)

const name = ref('')
const phone = ref('')
const sent = ref(false)

async function onSubmit() {
  // Здесь подключите вызов API (useFetch / $fetch)
  sent.value = true
  name.value = ''
  phone.value = ''
  setTimeout(() => (sent.value = false), 3000)
}
</script>

<style scoped>
.cta {
  background: var(--color-surface);
  padding-block: var(--section-gap);
}

.cta__inner {
  display: grid;
  grid-template-columns: 1fr 1fr;
  align-items: center;
  gap: 40px;
}

.cta__subtitle {
  color: var(--color-text-secondary);
}

.form {
  display: grid;
  gap: 12px;
}

.form__input {
  width: 100%;
  padding: 14px 16px;
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  font: inherit;
  background: #fff;
  transition: border-color 0.2s ease;
}

.form__input:focus {
  outline: none;
  border-color: var(--color-primary);
}

@media (max-width: 860px) {
  .cta__inner {
    grid-template-columns: 1fr;
  }
}
</style>
