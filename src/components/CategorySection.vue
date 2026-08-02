<script setup>
import pastriesImg from '../assets/pasteries.png'
import breadImg from '../assets/bread.png'
import cakeImg from '../assets/cake.png'
import coffeeImg from '../assets/coffee.png'

const props = defineProps({
  selectedCategory: {
    type: String,
    default: 'all'
  }
})

const emit = defineEmits(['update:selectedCategory'])

const categories = [
  { id: 'pastries', name: 'Pastries', img: pastriesImg },
  { id: 'breads', name: 'Bread', img: breadImg },
  { id: 'cakes', name: 'Cake', img: cakeImg },
  { id: 'coffee', name: 'Beverages', img: coffeeImg }
]

function handleCategoryClick(catId) {
  if (props.selectedCategory === catId) {
    emit('update:selectedCategory', 'all')
  } else {
    emit('update:selectedCategory', catId)
  }
}
</script>

<template>
  <div id="category-section" class="category-section">
    <div class="container">
      <div class="category-header">
        <h2>Shop by category</h2>
        <button 
          v-if="selectedCategory && selectedCategory !== 'all'" 
          class="clear-category-btn"
          @click="emit('update:selectedCategory', 'all')"
        >
          Reset Filter &times;
        </button>
      </div>

      <div class="category-cards">
        <div 
          v-for="cat in categories" 
          :key="cat.id"
          class="category-card"
          :class="{ active: selectedCategory === cat.id }"
          @click="handleCategoryClick(cat.id)"
        >
          <img :src="cat.img" :alt="cat.name" class="cat-img" />
          <span class="cat-name">{{ cat.name }}</span>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.category-section {
  padding: 40px 0 20px 0;
}

.category-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 24px;
}

.category-header h2 {
  font-size: 18px;
  font-weight: 500;
  color: var(--text-main);
  margin-bottom: 0;
  font-family: var(--font-sans);
}

.clear-category-btn {
  background: var(--bg-subtle);
  border: 1px solid var(--border-color);
  color: var(--text-muted);
  font-size: 13px;
  padding: 4px 12px;
  border-radius: var(--radius-full);
  cursor: pointer;
  transition: all var(--transition-fast);
}

.clear-category-btn:hover {
  background: var(--primary-light);
  color: var(--primary);
  border-color: var(--primary-border);
}

.category-cards {
  display: flex;
  justify-content: space-between;
  align-items: center;
  width: 100%;
}

.category-card {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  background: transparent;
  border: none;
  box-shadow: none;
  padding: 8px;
  transition: transform var(--transition-fast);
}

.category-card:hover {
  transform: translateY(-4px);
}

.category-card.active .cat-name {
  color: var(--primary);
  font-weight: 600;
}

.category-card.active .cat-img {
  outline: 3px solid var(--primary);
  outline-offset: 2px;
}

.cat-img {
  width: 110px;
  height: 110px;
  object-fit: cover;
  border-radius: 15px;
  margin-bottom: 8px;
  transition: outline var(--transition-fast);
}

.cat-name {
  font-size: 15px;
  font-weight: 500;
  color: var(--text-main);
  transition: color var(--transition-fast);
}

@media (max-width: 640px) {
  .category-cards {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 20px;
    justify-items: center;
  }
}
</style>
