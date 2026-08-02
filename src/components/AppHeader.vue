<script setup>
import { ref, watch } from 'vue'
import logoImg from '../assets/logo.png'

const props = defineProps({
  cartCount: {
    type: Number,
    default: 0
  },
  cartTotal: {
    type: Number,
    default: 0
  },
  activeView: {
    type: String,
    default: 'home'
  }
})

const emit = defineEmits(['open-cart', 'open-search', 'select-category'])

const isMobileMenuOpen = ref(false)
const activeNav = ref(props.activeView)

watch(() => props.activeView, (newVal) => {
  if (newVal) activeNav.value = newVal
})

const navItems = [
  { id: 'home', label: 'Home' },
  { id: 'shop', label: 'Shop' },
  { id: 'about', label: 'About us' },
  { id: 'contact', label: 'Contact' }
]

function handleNavClick(id) {
  if (id === 'about' || id === 'contact') {
    return
  }
  activeNav.value = id
  emit('select-category', id)
  isMobileMenuOpen.value = false
  if (id !== 'shop') {
    const section = document.getElementById('menu-section')
    if (section) {
      section.scrollIntoView({ behavior: 'smooth' })
    }
  }
}
</script>

<template>
  <header class="app-header">
    <!-- Main Navigation Header -->
    <div class="main-nav-bar">
      <div class="container nav-wrapper">
        <!-- Logo -->
        <a href="#" class="brand-logo" @click.prevent="handleNavClick('all')">
          <img :src="logoImg" alt="Crust & Crumbs Logo" class="brand-logo-img" />
          <div class="logo-text">
            <span class="brand-name">Crust & Crumbs</span>
            <span class="brand-sub">ARTISAN BAKERY</span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="desktop-nav">
          <button 
            v-for="item in navItems" 
            :key="item.id"
            class="nav-link"
            :class="{ active: activeNav === item.id }"
            @click="handleNavClick(item.id)"
          >
            {{ item.label }}
          </button>
        </nav>

        <div class="header-actions">
          <button class="action-btn cart-btn" @click="emit('open-cart')" aria-label="View Cart">
            <div class="cart-icon-wrap">
              <svg viewBox="0 0 24 24" width="28" height="28" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
                <circle cx="9" cy="21" r="1"></circle>
                <circle cx="20" cy="21" r="1"></circle>
                <path d="M1 1h4l2.68 13.39a2 2 0 0 0 2 1.61h9.72a2 2 0 0 0 2-1.61L23 6H6"></path>
              </svg>
              <span v-if="cartCount > 0" class="cart-badge">{{ cartCount }}</span>
            </div>
          </button>

          <!-- Mobile Toggle Button -->
          <button class="mobile-toggle" @click="isMobileMenuOpen = !isMobileMenuOpen" aria-label="Toggle Navigation">
            <svg viewBox="0 0 24 24" width="24" height="24" fill="none" stroke="currentColor" stroke-width="2">
              <path v-if="!isMobileMenuOpen" d="M4 6h16M4 12h16M4 18h16"/>
              <path v-else d="M6 18L18 6M6 6l12 12"/>
            </svg>
          </button>
        </div>
      </div>
    </div>

    <!-- Mobile Navigation Drawer -->
    <div v-if="isMobileMenuOpen" class="mobile-menu-overlay" @click="isMobileMenuOpen = false">
      <div class="mobile-menu-content" @click.stop>
        <div class="mobile-menu-header">
          <span class="brand-name">Crust & Crumbs</span>
          <button class="close-btn" @click="isMobileMenuOpen = false">&times;</button>
        </div>
        <nav class="mobile-nav-links">
          <button 
            v-for="item in navItems" 
            :key="item.id"
            class="mobile-nav-item"
            :class="{ active: activeNav === item.id }"
            @click="handleNavClick(item.id)"
          >
            {{ item.label }}
          </button>
        </nav>
      </div>
    </div>
  </header>
</template>

<style scoped>
.app-header {
  position: sticky;
  top: 0;
  z-index: 100;
  background: var(--bg-card);
  box-shadow: 0 4px 20px rgba(44, 24, 16, 0.06);
}

.main-nav-bar {
  border-bottom: 1px solid var(--border-color);
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(10px);
}

.nav-wrapper {
  display: flex;
  align-items: center;
  justify-content: space-between;
  height: 76px;
}

.brand-logo {
  display: flex;
  align-items: center;
  gap: 12px;
  text-decoration: none;
}

.brand-logo-img {
  height: 48px;
  width: auto;
  object-fit: contain;
  border-radius: 15px;
}

.logo-icon {
  width: 44px;
  height: 44px;
  background: var(--primary-light);
  color: var(--primary);
  border-radius: var(--radius-md);
  display: flex;
  align-items: center;
  justify-content: center;
  border: 1px solid var(--primary-border);
}

.logo-text {
  display: flex;
  flex-direction: column;
}

.brand-name {
  font-family: var(--font-serif);
  font-size: 24px;
  font-weight: 700;
  color: var(--secondary);
  line-height: 1;
  letter-spacing: -0.5px;
}

.brand-sub {
  font-size: 9px;
  font-weight: 700;
  letter-spacing: 1.8px;
  color: var(--primary);
  margin-top: 3px;
}

.desktop-nav {
  display: flex;
  align-items: center;
  gap: 8px;
}

.nav-link {
  padding: 8px 0px;
  margin: 0 14px;
  border-radius: 0;
  font-weight: 600;
  font-size: 15px;
  color: var(--text-main);
  transition: all var(--transition-fast);
  border-bottom: 2px solid transparent;
}

.nav-link:hover, .nav-link.active {
  color: var(--text-main);
  border-bottom: 2px solid var(--primary);
}

.header-actions {
  display: flex;
  align-items: center;
  gap: 14px;
}

.custom-cake-btn {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 10px 16px;
  border-radius: var(--radius-md);
  border: 1px solid var(--primary-border);
  color: var(--primary);
  background: var(--primary-light);
  font-weight: 600;
  font-size: 14px;
  transition: all var(--transition-fast);
}

.custom-cake-btn:hover {
  background: var(--primary);
  color: white;
  border-color: var(--primary);
}

.cart-btn {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 8px;
  background: none;
  color: var(--text-main);
  border-radius: var(--radius-full);
  transition: all var(--transition-fast);
}

.cart-btn:hover {
  transform: translateY(-1px);
  color: var(--primary);
}

.cart-icon-wrap {
  position: relative;
}

.cart-badge {
  position: absolute;
  top: -8px;
  right: -10px;
  background: var(--accent);
  color: white;
  font-size: 11px;
  font-weight: 700;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  border: 2px solid var(--secondary);
}

.cart-info {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
}

.cart-label {
  font-size: 10px;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  opacity: 0.8;
}

.cart-amount {
  font-size: 14px;
  font-weight: 700;
  color: #f7e6d7;
}

.mobile-toggle {
  display: none;
  background: none;
  border: none;
  color: var(--secondary);
  padding: 6px;
}

/* Mobile Menu Overlay */
.mobile-menu-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.5);
  backdrop-filter: blur(4px);
  z-index: 200;
  display: flex;
  justify-content: flex-end;
}

.mobile-menu-content {
  width: 300px;
  max-width: 80%;
  background: white;
  height: 100%;
  display: flex;
  flex-direction: column;
  padding: 24px;
  box-shadow: -4px 0 20px rgba(0, 0, 0, 0.15);
}

.mobile-menu-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 24px;
  padding-bottom: 16px;
  border-bottom: 1px solid var(--border-color);
}

.close-btn {
  font-size: 28px;
  line-height: 1;
  color: var(--text-muted);
}

.mobile-nav-links {
  display: flex;
  flex-direction: column;
  gap: 12px;
  flex: 1;
}

.mobile-nav-item {
  text-align: left;
  padding: 12px;
  border-radius: var(--radius-sm);
  font-size: 16px;
  font-weight: 600;
  color: var(--text-main);
}

.mobile-nav-item.active, .mobile-nav-item:hover {
  background: var(--primary-light);
  color: var(--primary);
}

.mobile-menu-footer {
  margin-top: auto;
  padding-top: 16px;
  border-top: 1px solid var(--border-color);
}

.btn-full {
  width: 100%;
}

@media (max-width: 992px) {
  .desktop-nav {
    display: none;
  }
  .mobile-toggle {
    display: block;
  }
}
</style>
