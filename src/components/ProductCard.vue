<script setup>
import { ref } from 'vue'

const props = defineProps({
  product: {
    type: Object,
    required: true
  }
})

const emit = defineEmits(['add-to-cart', 'quick-view'])

const isAdding = ref(false)

function isTiramisu() {
  if (!props.product) return false
  const name = (props.product.name || '').toLowerCase()
  return name.includes('tiramisu') || props.product.id === 2 || props.product.id === '2' || props.product.id === 'tiramisu-shop'
}

function handleCardClick() {
  if (isTiramisu()) {
    emit('add-to-cart', props.product)
  } else {
    emit('quick-view', props.product)
  }
}

function handleAddCart(e) {
  e.stopPropagation()
  if (isTiramisu()) {
    emit('add-to-cart', props.product)
    return
  }
  isAdding.value = true
  emit('add-to-cart', props.product)
  setTimeout(() => {
    isAdding.value = false
  }, 600)
}
</script>

<template>
  <div class="product-card" @click="handleCardClick">
    <!-- Image Header -->
    <div class="card-image-box">
      <img :src="product.image" :alt="product.name" class="card-img" />
    </div>

    <!-- Card Content -->
    <div class="card-content">
      <div class="card-header-row">
        <h3 class="product-title">{{ product.name }}</h3>
        <button class="heart-btn" aria-label="Add to wishlist" @click.stop>
          <svg viewBox="0 0 24 24" width="20" height="20" fill="none" stroke="currentColor" stroke-width="1.5">
            <path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z"></path>
          </svg>
        </button>
      </div>

      <div class="rating-box">
        <span class="star" v-for="n in Math.floor(product.rating)" :key="n">★</span>
        <span class="star empty" v-for="n in (5 - Math.floor(product.rating))" :key="'e'+n">★</span>
      </div>

      <div class="price-box">
        <span class="price-val">{{ product.price }} Birr/{{ product.unit === 'piece' ? 'ea' : product.unit }}</span>
      </div>

      <button 
        class="add-cart-btn" 
        :class="{ added: isAdding }"
        @click="handleAddCart"
      >
        <svg v-if="!isAdding" viewBox="0 0 24 24" width="16" height="16" fill="none" stroke="currentColor" stroke-width="2">
          <path d="M6 2L3 6v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2V6l-3-4z"/>
          <line x1="3" y1="6" x2="21" y2="6"/>
          <path d="M16 10a4 4 0 0 1-8 0"/>
        </svg>
        <span v-if="!isAdding">Add To Cart</span>
        <span v-else>Added! ✓</span>
      </button>
    </div>
  </div>
</template>

<style scoped>
.product-card {
  background: var(--bg-card);
  border-radius: 12px;
  border: 1px solid var(--border-color);
  overflow: hidden;
  box-shadow: var(--shadow-sm);
  display: flex;
  flex-direction: column;
  transition: all var(--transition-normal);
  padding: 12px;
}

.product-card:hover {
  transform: translateY(-4px);
  box-shadow: var(--shadow-md);
}

.card-image-box {
  height: 200px;
  border-radius: 8px;
  overflow: hidden;
  background: var(--bg-subtle);
  margin-bottom: 12px;
}

.card-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.6s ease;
}

.product-card:hover .card-img {
  transform: scale(1.04);
}

.card-content {
  display: flex;
  flex-direction: column;
  flex: 1;
}

.card-header-row {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 4px;
}

.product-title {
  font-size: 13px;
  font-weight: 700;
  color: var(--text-main);
  line-height: 1.2;
}

.heart-btn {
  color: var(--text-muted);
  transition: color var(--transition-fast);
  padding: 0;
}
.heart-btn:hover {
  color: #ef4444;
}

.rating-box {
  display: flex;
  align-items: center;
  gap: 2px;
  font-size: 12px;
  margin-bottom: 10px;
}

.star {
  color: #f59e0b;
}
.star.empty {
  color: #e5e7eb;
}

.price-box {
  margin-bottom: 14px;
}

.price-val {
  font-size: 13px;
  font-weight: 600;
  color: var(--text-main);
}

.add-cart-btn {
  width: 100%;
  padding: 10px;
  border-radius: 8px;
  font-size: 13px;
  font-weight: 600;
  background: #b56727;
  color: white;
  border: none;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  margin-top: auto;
  cursor: pointer;
  transition: background 0.2s;
}
.add-cart-btn:hover {
  background: #9d5921;
}
</style>
