<template>
  <header class="header">
    <div class="container header__inner">
      <NuxtLink to="/" class="header__logo">{{ siteName }}</NuxtLink>

      <nav v-if="menu.length" :class="['nav', { 'nav--open': isOpen }]">
        <ul class="nav__list">
          <li v-for="item in menu" :key="item.to">
            <a class="nav__link" :href="item.to" @click="isOpen = false">{{ item.label }}</a>
          </li>
        </ul>
      </nav>

      <div class="header__actions">
        <a href="#cta" class="btn btn--primary header__cta">Оставить заявку</a>
        <button
          class="burger"
          :class="{ 'burger--active': isOpen }"
          aria-label="Открыть меню"
          :aria-expanded="String(isOpen)"
          @click="isOpen = !isOpen"
        >
          <span /><span /><span />
        </button>
      </div>
    </div>
  </header>
</template>

<script setup lang="ts">
const siteName = 'Brand'

// Замените на пункты из дизайна Figma
const menu = [
  { label: 'Главная', to: '#hero' },
  { label: 'Преимущества', to: '#features' },
  { label: 'Услуги', to: '#services' },
  { label: 'Контакты', to: '#footer' },
]

const isOpen = ref(false)

// Закрывать мобильное меню при клике вне его
function onDocumentClick(e: MouseEvent) {
  const target = e.target as HTMLElement
  if (!target.closest('.header')) isOpen.value = false
}
onMounted(() => document.addEventListener('click', onDocumentClick))
onBeforeUnmount(() => document.removeEventListener('click', onDocumentClick))
</script>

<style scoped>
.header {
  position: sticky;
  top: 0;
  z-index: 50;
  background: rgba(255, 255, 255, 0.9);
  backdrop-filter: blur(8px);
  border-bottom: 1px solid var(--color-border);
}

.header__inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 24px;
  height: 72px;
}

.header__logo {
  font-size: 22px;
  font-weight: 800;
  letter-spacing: -0.02em;
}

.nav__list {
  display: flex;
  gap: 28px;
}

.nav__link {
  font-size: 15px;
  font-weight: 500;
  color: var(--color-text-secondary);
  transition: color 0.2s ease;
}

.nav__link:hover {
  color: var(--color-primary);
}

.header__actions {
  display: flex;
  align-items: center;
  gap: 12px;
}

.burger {
  display: none;
  flex-direction: column;
  justify-content: center;
  gap: 5px;
  width: 40px;
  height: 40px;
  padding: 8px;
  background: none;
  border: none;
}

.burger span {
  display: block;
  height: 2px;
  background: var(--color-text);
  border-radius: 2px;
  transition: transform 0.2s ease, opacity 0.2s ease;
}

.burger--active span:nth-child(1) {
  transform: translateY(7px) rotate(45deg);
}
.burger--active span:nth-child(2) {
  opacity: 0;
}
.burger--active span:nth-child(3) {
  transform: translateY(-7px) rotate(-45deg);
}

@media (max-width: 860px) {
  .burger {
    display: flex;
  }

  .header__cta {
    display: none;
  }

  .nav {
    position: absolute;
    inset: 72px 0 auto 0;
    background: #fff;
    border-bottom: 1px solid var(--color-border);
    padding: 16px 20px;
    display: none;
  }

  .nav--open {
    display: block;
  }

  .nav__list {
    flex-direction: column;
    gap: 16px;
  }
}
</style>
