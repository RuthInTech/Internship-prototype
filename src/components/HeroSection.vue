<script setup>
import heroImg from '../assets/image.png'

const emit = defineEmits(['explore-menu', 'open-custom-cake'])
</script>

<template>
  <section class="hero-section">
    <div class="container hero-container">
      <!-- Left Content Column -->
      <div class="hero-content">
        <div class="hero-subtitle font-serif">
          Baked with love, everyday
        </div>

        <h1 class="hero-title">
          Freshly Baked<br />
          Every Morning
        </h1>

        <p class="hero-description">
          Handcrafted breads, pastries, and cakes<br/>
          made with the finest ingredient.
        </p>

        <div class="hero-actions">
          <button class="btn btn-primary btn-hero" @click="emit('explore-menu')">
            <span>Order now &rarr;</span>
          </button>
        </div>
      </div>

      <!-- Right Visual Image Showcase -->
      <div class="hero-visual">
        <div class="image-wrapper">
          <img :src="heroImg" alt="Artisanal Bakery Display" class="hero-image" />
          <div class="image-overlay"></div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.hero-section {
  padding: 60px 0 40px 0;
  background: linear-gradient(180deg, #fdfaf6 0%, #f6f0ea 100%);
  position: relative;
  overflow: hidden;
}

.hero-container {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 60px;
  align-items: center;
}

.hero-content {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
}

.hero-subtitle {
  font-size: 22px;
  color: #c48c5c;
  font-style: italic;
  margin-bottom: 24px;
}

.hero-title {
  font-size: 58px;
  font-weight: 400;
  margin-bottom: 24px;
  line-height: 1.1;
  font-family: var(--font-serif);
  color: #33261d;
}

.hero-description {
  font-size: 16px;
  color: var(--text-muted);
  margin-bottom: 36px;
  line-height: 1.6;
  max-width: 540px;
}

.hero-actions {
  display: flex;
  align-items: center;
  gap: 16px;
  width: 100%;
}

.btn-hero {
  padding: 16px 28px;
  font-size: 16px;
}

/* Visual Image Box */
.hero-visual {
  position: relative;
}

.image-wrapper {
  position: relative;
  width: 100%;
  height: 100%;
  min-height: 440px;
  border-radius: 20px;
  overflow: hidden;
}

.hero-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

.image-overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(90deg, #fdfaf6 0%, rgba(253, 250, 246, 0.75) 30%, rgba(253, 250, 246, 0) 85%);
  pointer-events: none;
}

@media (max-width: 1024px) {
  .hero-container {
    grid-template-columns: 1fr;
    gap: 40px;
  }
  .hero-title {
    font-size: 40px;
  }
}

@media (max-width: 640px) {
  .hero-actions {
    flex-direction: column;
  }
  .btn-hero {
    width: 100%;
  }
}
</style>
