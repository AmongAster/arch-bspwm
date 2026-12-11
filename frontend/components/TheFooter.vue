<template>
  <footer id="footer" class="footer">
    <div class="container footer__inner">
      <div class="footer__col footer__brand">
        <span class="footer__logo">{{ siteName }}</span>
        <p class="footer__copy">© {{ year }} Все права защищены.</p>
      </div>

      <div v-for="col in columns" :key="col.title" class="footer__col">
        <h4 class="footer__title">{{ col.title }}</h4>
        <ul>
          <li v-for="link in col.links" :key="link.label">
            <a class="footer__link" :href="link.to">{{ link.label }}</a>
          </li>
        </ul>
      </div>

      <div class="footer__col">
        <h4 class="footer__title">Контакты</h4>
        <ul>
          <li><a class="footer__link" href="tel:+70000000000">+7 (000) 000-00-00</a></li>
          <li><a class="footer__link" href="mailto:hello@example.com">hello@example.com</a></li>
        </ul>
      </div>
    </div>
  </footer>
</template>

<script setup lang="ts">
const siteName = 'Brand'
const year = new Date().getFullYear()

// Замените ссылки на пункты из футера в Figma
const columns = [
  {
    title: 'Навигация',
    links: [
      { label: 'Главная', to: '#hero' },
      { label: 'Преимущества', to: '#features' },
      { label: 'Заявка', to: '#cta' },
    ],
  },
]
</script>

<style scoped>
.footer {
  background: var(--color-text);
  color: #d1d5db;
  padding-block: 56px 40px;
}

.footer__inner {
  display: grid;
  grid-template-columns: 1.5fr 1fr 1fr 1fr;
  gap: 32px;
}

.footer__logo {
  font-size: 22px;
  font-weight: 800;
  color: #fff;
  display: block;
  margin-bottom: 12px;
}

.footer__copy {
  font-size: 14px;
  color: #9ca3af;
}

.footer__title {
  color: #fff;
  font-size: 15px;
  font-weight: 600;
  margin-bottom: 14px;
}

.footer__col ul {
  display: grid;
  gap: 10px;
}

.footer__link {
  font-size: 14px;
  color: #9ca3af;
  transition: color 0.2s ease;
}

.footer__link:hover {
  color: #fff;
}

@media (max-width: 860px) {
  .footer__inner {
    grid-template-columns: 1fr 1fr;
  }
}

@media (max-width: 520px) {
  .footer__inner {
    grid-template-columns: 1fr;
  }
}
</style>
