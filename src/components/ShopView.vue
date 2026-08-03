<script setup>
import { ref, computed } from 'vue'

// Import Shop Assets
import tiramisuTortaImg from '../assets/tiramisu torta.png'
import var1Img from '../assets/var1.png'
import var2Img from '../assets/var2.png'
import var3Img from '../assets/var3.png'
import redVelvetImg from '../assets/red velvet.png'
import cinnamonRollImg from '../assets/cinnamon roll.png'
import brownieImg from '../assets/brownie.png'
import footerImg from '../assets/footer.png'

const props = defineProps({
  cart: {
    type: Array,
    required: true
  },
  cartCount: {
    type: Number,
    required: true
  },
  cartSubtotal: {
    type: Number,
    required: true
  },
  deliveryFee: {
    type: Number,
    required: true
  },
  cartTotal: {
    type: Number,
    required: true
  }
})

const emit = defineEmits(['add-to-cart', 'update-cart-qty', 'remove-cart-item', 'checkout', 'go-home'])

// State for Gallery
const mainImage = ref(tiramisuTortaImg)
const galleryThumbnails = [
  tiramisuTortaImg,
  var1Img,
  var2Img,
  var3Img
]

function selectImage(img) {
  mainImage.value = img
}

function scrollToTop() {
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

// State for Tiramisu Details
const detailQuantity = ref(2)
const isAdded = ref(false)
const isFavorite = ref(false)

function handleAddMainProduct() {
  isAdded.value = true
  // Emit Tiramisu add event
  emit('add-to-cart', {
    id: 'tiramisu-shop',
    name: 'Tiramisu Cake',
    price: 600, // Matching the cart middle.png item price (or we can use 1600 Birr from the main product details, let's add it with 1600 Birr or custom price!)
    image: mainImage.value,
    isShopProduct: true
  }, detailQuantity.value)

  setTimeout(() => {
    isAdded.value = false
  }, 1000)
}

function toggleFavorite() {
  isFavorite.value = !isFavorite.value
}

// Recommendation Products
const recommendations = [
  {
    id: 'rec-redvelvet',
    name: 'Red Velvet Cake',
    image: redVelvetImg,
    price: 500,
    rating: 4,
    isFav: ref(false)
  },
  {
    id: 'rec-cinnamon',
    name: 'Cinnamon Roll',
    image: cinnamonRollImg,
    price: 400,
    rating: 5,
    isFav: ref(false)
  },
  {
    id: 'rec-brownie',
    name: 'Brownie',
    image: brownieImg,
    price: 300,
    rating: 3,
    isFav: ref(false)
  }
]
</script>

<template>
  <div class="shop-page">
    <div class="container shop-container">
      
      <!-- Breadcrumb Navigation -->
      <div class="shop-breadcrumbs">
        <span class="crumb-link" @click="emit('go-home')">Home</span>
        <span class="crumb-separator">&gt;</span>
        <span class="crumb-link">Cake</span>
        <span class="crumb-separator">&gt;</span>
        <span class="crumb-active">Tiramisu</span>
      </div>

      <!-- Main Layout Grid (Content on Left, Cart Drawer on Right) -->
      <div class="shop-layout-grid">
        
        <!-- Left Side: Product Gallery + Details & "You May Also Like" -->
        <div class="shop-content-col">
          
          <!-- Product Showcase Block -->
          <div class="product-details-card">
            <div class="product-gallery-box">
              <div class="main-image-wrapper">
                <img :src="mainImage" alt="Tiramisu Cake" class="gallery-main-img" />
              </div>
              <div class="gallery-thumbnails">
                <div 
                  v-for="(thumb, idx) in galleryThumbnails" 
                  :key="idx" 
                  class="thumb-item" 
                  :class="{ active: mainImage === thumb }"
                  @click="selectImage(thumb)"
                >
                  <img :src="thumb" :alt="'Tiramisu Variation ' + (idx + 1)" />
                </div>
              </div>
            </div>

            <div class="product-info-box">
              <h1 class="product-title">Tiramisu Cake</h1>
              
              <!-- Review Star Line -->
              <div class="product-rating-row">
                <div class="stars">
                  <span class="star-fill">★</span>
                  <span class="star-fill">★</span>
                  <span class="star-fill">★</span>
                  <span class="star-fill">★</span>
                  <span class="star-fill">★</span>
                </div>
                <span class="reviews-count">503 Reviews</span>
              </div>

              <!-- Price -->
              <div class="product-price">1600 Birr</div>

              <!-- Description -->
              <p class="product-description">
                Layers of espresso-soaked sponge and silky mascarpone cream, finished with a light dusting of cocoa. Rich, smooth, and perfectly balanced in every bite.
              </p>

              <!-- Quantity selector -->
              <div class="quantity-section">
                <span class="qty-label">Quantity</span>
                <div class="qty-control">
                  <button class="qty-btn" @click="detailQuantity = Math.max(1, detailQuantity - 1)">-</button>
                  <span class="qty-value">{{ detailQuantity }}</span>
                  <button class="qty-btn" @click="detailQuantity++">+</button>
                </div>
              </div>

              <!-- Action Buttons -->
              <div class="action-buttons-row">
                <button class="btn-add-cart" @click="handleAddMainProduct">
                  <svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="currentColor" stroke-width="2" class="cart-icon">
                    <path d="M6 2L3 6v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2V6l-3-4z"/>
                    <line x1="3" y1="6" x2="21" y2="6"/>
                    <path d="M16 10a4 4 0 0 1-8 0"/>
                  </svg>
                  <span>{{ isAdded ? 'Added! ✓' : 'Add To Cart' }}</span>
                </button>
                
                <button class="btn-wishlist" :class="{ favorite: isFavorite }" @click="toggleFavorite">
                  <svg viewBox="0 0 24 24" width="20" height="20" :fill="isFavorite ? '#ef4444' : 'none'" :stroke="isFavorite ? '#ef4444' : 'currentColor'" stroke-width="1.5">
                    <path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z"></path>
                  </svg>
                </button>
              </div>
            </div>
          </div>

          <!-- "You may also like" Section -->
          <div class="recommendations-section">
            <h2 class="recommendations-title">You may also like</h2>
            <div class="recommendations-grid">
              
              <div v-for="item in recommendations" :key="item.id" class="rec-card">
                <div class="rec-image-box">
                  <img :src="item.image" :alt="item.name" class="rec-img" />
                  <button class="rec-heart-btn" @click="item.isFav.value = !item.isFav.value">
                    <svg viewBox="0 0 24 24" width="18" height="18" :fill="item.isFav.value ? '#ef4444' : 'none'" :stroke="item.isFav.value ? '#ef4444' : 'currentColor'" stroke-width="2">
                      <path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z"></path>
                    </svg>
                  </button>
                </div>
                <div class="rec-content">
                  <h3 class="rec-product-title">{{ item.name }}</h3>
                  <div class="rec-meta-row">
                    <span class="rec-price">{{ item.price }} Birr</span>
                    <span class="rec-rating">⭐ {{ item.rating }}</span>
                  </div>
                </div>
              </div>

            </div>
          </div>

        </div>

        <!-- Right Side: Persistent Cart Panel -->
        <div class="shop-cart-col">
          <div class="sidebar-cart-panel">
            
            <!-- Cart Header -->
            <div class="cart-panel-header">
              <h2 class="cart-panel-title">Your Cart ({{ cartCount }})</h2>
              <button class="cart-close-btn" @click="emit('go-home')">✕</button>
            </div>

            <!-- Cart Items List -->
            <div class="cart-panel-items">
              <div v-if="cart.length === 0" class="cart-empty-panel">
                <span class="empty-emoji">🥖</span>
                <p>Your cart is empty.</p>
              </div>

              <div v-for="(item, index) in cart" :key="item.id || index" class="cart-panel-item">
                <img :src="item.image" :alt="item.name" class="cart-panel-item-img" />
                <div class="cart-panel-item-info">
                  <div class="cart-panel-item-top">
                    <h4 class="cart-panel-item-title">{{ item.name }}</h4>
                    <button class="cart-panel-remove" @click="emit('remove-cart-item', index)">✕</button>
                  </div>
                  <div class="cart-panel-item-bottom">
                    <span class="cart-panel-price">{{ item.price * item.quantity }} Birr</span>
                    <div class="cart-panel-qty">
                      <button class="qty-small-btn" type="button" @click.stop="emit('update-cart-qty', index, -1)">-</button>
                      <span class="qty-small-val">{{ item.quantity }}</span>
                      <button class="qty-small-btn" type="button" @click.stop="emit('update-cart-qty', index, 1)">+</button>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Cart Summary calculations -->
            <div v-if="cart.length > 0" class="cart-panel-summary">
              <div class="summary-line">
                <span>Subtotal</span>
                <span>{{ cartSubtotal }} Birr</span>
              </div>
              <div class="summary-line">
                <span>Delivery fee</span>
                <span>{{ deliveryFee }} Birr</span>
              </div>
              <div class="summary-line total-line">
                <span>Total</span>
                <span class="total-price">{{ cartTotal }} Birr</span>
              </div>

              <button class="btn-checkout-now">
                Proceed to payment ➔
              </button>
              
              <!-- Badges -->
              <div class="checkout-footer-badges">
                <div class="badge-item">
                  <svg class="badge-icon" viewBox="0 0 24 24" width="16" height="16" fill="none" stroke="currentColor" stroke-width="2">
                    <rect x="1" y="3" width="15" height="13"/>
                    <polygon points="16 8 20 8 23 11 23 16 16 16 16 8"/>
                    <circle cx="5.5" cy="18.5" r="2.5"/>
                    <circle cx="18.5" cy="18.5" r="2.5"/>
                  </svg>
                  <div class="badge-texts">
                    <span class="badge-title">Fast Delivery</span>
                    <span class="badge-sub">Quick & Reliable</span>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>

      </div>

      <!-- Footer Banner Component -->
      <div class="shop-footer-banner">
        <div class="banner-content">
          <h2 class="banner-heading">Warm Bread, Sweet Moment</h2>
          <p class="banner-subheading">Treat yourself or someone you love</p>
          <button class="banner-btn" @click="scrollToTop">Order now</button>
        </div>
        <div class="banner-image-wrapper">
          <img :src="footerImg" alt="Delicious Cream Puffs" class="banner-img" />
        </div>
      </div>

    </div>
  </div>
</template>

<style scoped>
.shop-page {
  background-color: #fcf9f5;
  min-height: 100vh;
  padding: 30px 0 60px 0;
  font-family: var(--font-sans);
}

.shop-container {
  display: flex;
  flex-direction: column;
  gap: 24px;
}

/* Breadcrumbs */
.shop-breadcrumbs {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 14px;
  color: var(--text-muted);
  font-weight: 500;
}

.crumb-link {
  cursor: pointer;
  transition: color var(--transition-fast);
}

.crumb-link:hover {
  color: var(--primary);
}

.crumb-separator {
  color: var(--text-light);
  font-size: 12px;
}

.crumb-active {
  color: var(--text-main);
  font-weight: 700;
}

/* Layout Grid */
.shop-layout-grid {
  display: grid;
  grid-template-columns: 1fr 380px;
  gap: 30px;
  align-items: start;
}

@media (max-width: 1024px) {
  .shop-layout-grid {
    grid-template-columns: 1fr;
  }
}

.shop-content-col {
  display: flex;
  flex-direction: column;
  gap: 40px;
}

/* Product details card */
.product-details-card {
  background: white;
  border-radius: 16px;
  padding: 30px;
  display: grid;
  grid-template-columns: 1fr 1.1fr;
  gap: 36px;
  border: 1px solid var(--border-color);
  box-shadow: 0 4px 20px rgba(44, 24, 16, 0.02);
}

@media (max-width: 768px) {
  .product-details-card {
    grid-template-columns: 1fr;
    padding: 20px;
  }
}

.product-gallery-box {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.main-image-wrapper {
  background-color: #f6f0ea;
  border-radius: 12px;
  overflow: hidden;
  aspect-ratio: 1 / 1;
  display: flex;
  align-items: center;
  justify-content: center;
}

.gallery-main-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.5s ease;
}

.main-image-wrapper:hover .gallery-main-img {
  transform: scale(1.03);
}

.gallery-thumbnails {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 10px;
}

.thumb-item {
  aspect-ratio: 1 / 1;
  border-radius: 8px;
  overflow: hidden;
  border: 2px solid transparent;
  cursor: pointer;
  background-color: #f6f0ea;
  transition: all var(--transition-fast);
}

.thumb-item img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.thumb-item.active {
  border-color: var(--primary);
  transform: scale(0.96);
}

.product-info-box {
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.product-title {
  font-size: 40px;
  font-weight: 700;
  color: #33261d;
  margin-bottom: 8px;
  line-height: 1.1;
}

.product-rating-row {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 20px;
}

.stars {
  display: flex;
  color: #f59e0b;
  font-size: 14px;
}

.reviews-count {
  font-size: 13px;
  color: var(--text-light);
  font-weight: 500;
}

.product-price {
  font-family: var(--font-serif);
  font-size: 28px;
  font-weight: 700;
  color: var(--primary);
  margin-bottom: 20px;
}

.product-description {
  font-size: 15px;
  color: var(--text-muted);
  line-height: 1.6;
  margin-bottom: 28px;
}

.quantity-section {
  margin-bottom: 28px;
}

.qty-label {
  display: block;
  font-size: 14px;
  font-weight: 700;
  color: var(--text-main);
  margin-bottom: 10px;
}

.qty-control {
  display: inline-flex;
  align-items: center;
  background-color: #faf6f0;
  border: 1px solid #ebdcd0;
  border-radius: 8px;
  padding: 4px;
}

.qty-btn {
  width: 36px;
  height: 36px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 18px;
  font-weight: 700;
  color: var(--secondary);
  border-radius: 6px;
  transition: background var(--transition-fast);
}

.qty-btn:hover {
  background-color: #ebdcd0;
}

.qty-value {
  font-size: 16px;
  font-weight: 700;
  min-width: 32px;
  text-align: center;
  color: var(--secondary);
}

.action-buttons-row {
  display: flex;
  gap: 12px;
}

.btn-add-cart {
  flex: 1;
  background-color: #b56727;
  color: white;
  border: none;
  border-radius: 8px;
  padding: 14px 24px;
  font-size: 15px;
  font-weight: 700;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  cursor: pointer;
  box-shadow: 0 4px 12px rgba(181, 103, 39, 0.2);
  transition: all var(--transition-fast);
}

.btn-add-cart:hover {
  background-color: #9d5921;
  transform: translateY(-1px);
  box-shadow: 0 6px 16px rgba(181, 103, 39, 0.3);
}

.btn-add-cart:active {
  transform: translateY(0);
}

.btn-wishlist {
  width: 50px;
  height: 50px;
  border: 1px solid var(--border-color);
  border-radius: 8px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--text-muted);
  cursor: pointer;
  background: white;
  transition: all var(--transition-fast);
}

.btn-wishlist:hover {
  border-color: #ef4444;
  color: #ef4444;
  background-color: #fef2f2;
}

.btn-wishlist.favorite {
  border-color: #fecaca;
  background-color: #fef2f2;
}

/* Recommendations */
.recommendations-section {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.recommendations-title {
  font-size: 22px;
  font-weight: 700;
  color: var(--text-main);
  font-family: var(--font-sans);
}

.recommendations-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
}

@media (max-width: 640px) {
  .recommendations-grid {
    grid-template-columns: 1fr;
  }
}

.rec-card {
  background: white;
  border-radius: 12px;
  border: 1px solid var(--border-color);
  overflow: hidden;
  transition: all var(--transition-normal);
  padding: 12px;
  display: flex;
  flex-direction: column;
}

.rec-card:hover {
  transform: translateY(-4px);
  box-shadow: var(--shadow-md);
}

.rec-image-box {
  height: 180px;
  border-radius: 8px;
  overflow: hidden;
  background-color: #f6f0ea;
  position: relative;
  margin-bottom: 12px;
}

.rec-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.6s ease;
}

.rec-card:hover .rec-img {
  transform: scale(1.04);
}

.rec-heart-btn {
  position: absolute;
  top: 10px;
  right: 10px;
  background: white;
  border-radius: 50%;
  width: 32px;
  height: 32px;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
  color: var(--text-muted);
  cursor: pointer;
  transition: all var(--transition-fast);
}

.rec-heart-btn:hover {
  color: #ef4444;
  transform: scale(1.05);
}

.rec-content {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.rec-product-title {
  font-size: 14px;
  font-weight: 700;
  color: var(--text-main);
  margin-bottom: 2px;
}

.rec-meta-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.rec-price {
  font-size: 13px;
  font-weight: 600;
  color: var(--text-muted);
}

.rec-rating {
  font-size: 12px;
  font-weight: 600;
  color: #f59e0b;
}

/* Sidebar Cart Panel */
.sidebar-cart-panel {
  background: white;
  border: 1px solid var(--border-color);
  border-radius: 16px;
  box-shadow: 0 4px 20px rgba(44, 24, 16, 0.02);
  position: sticky;
  top: 100px;
  display: flex;
  flex-direction: column;
  max-height: calc(100vh - 120px);
}

.cart-panel-header {
  padding: 18px 20px;
  border-bottom: 1px solid var(--border-color);
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.cart-panel-title {
  font-size: 17px;
  font-weight: 700;
  color: var(--secondary);
  font-family: var(--font-sans);
}

.cart-close-btn {
  font-size: 18px;
  color: var(--text-light);
  cursor: pointer;
  transition: color var(--transition-fast);
}

.cart-close-btn:hover {
  color: var(--primary);
}

.cart-panel-items {
  padding: 16px 20px;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: 16px;
  flex: 1;
}

.cart-empty-panel {
  text-align: center;
  padding: 30px 0;
}

.empty-emoji {
  font-size: 36px;
  display: block;
  margin-bottom: 8px;
}

.cart-panel-item {
  display: flex;
  gap: 12px;
  padding-bottom: 14px;
  border-bottom: 1px solid var(--border-color);
}

.cart-panel-item:last-child {
  border-bottom: none;
  padding-bottom: 0;
}

.cart-panel-item-img {
  width: 64px;
  height: 64px;
  object-fit: cover;
  border-radius: 8px;
  background-color: #f6f0ea;
}

.cart-panel-item-info {
  flex: 1;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

.cart-panel-item-top {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 6px;
}

.cart-panel-item-title {
  font-size: 14px;
  font-weight: 700;
  color: var(--secondary);
  line-height: 1.2;
}

.cart-panel-remove {
  font-size: 15px;
  color: var(--text-light);
  cursor: pointer;
  transition: color var(--transition-fast);
}

.cart-panel-remove:hover {
  color: #ef4444;
}

.cart-panel-item-bottom {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 6px;
}

.cart-panel-price {
  font-size: 14px;
  font-weight: 700;
  color: var(--text-main);
}

.cart-panel-qty {
  display: flex;
  align-items: center;
  gap: 8px;
  background-color: #f6f0ea;
  border-radius: 6px;
  padding: 2px 6px;
}

.qty-small-btn {
  font-size: 14px;
  font-weight: 700;
  color: var(--secondary);
  cursor: pointer;
}

.qty-small-val {
  font-size: 12px;
  font-weight: 700;
  min-width: 14px;
  text-align: center;
  color: var(--secondary);
}

.cart-panel-summary {
  padding: 20px;
  border-top: 1px solid var(--border-color);
  background-color: #fdfaf6;
  border-radius: 0 0 16px 16px;
}

.summary-line {
  display: flex;
  justify-content: space-between;
  font-size: 13px;
  color: var(--text-muted);
  margin-bottom: 6px;
}

.total-line {
  border-top: 1px solid var(--border-color);
  padding-top: 10px;
  margin-top: 10px;
  font-size: 16px;
  color: var(--secondary);
  font-weight: 700;
}

.total-price {
  font-size: 18px;
  color: var(--primary);
}

.btn-checkout-now {
  width: 100%;
  background-color: #b56727;
  color: white;
  border: none;
  border-radius: 8px;
  padding: 12px;
  font-size: 14px;
  font-weight: 700;
  margin-top: 14px;
  cursor: pointer;
  transition: background-color var(--transition-fast);
}

.btn-checkout-now:hover {
  background-color: #9d5921;
}

.checkout-footer-badges {
  display: flex;
  flex-direction: column;
  gap: 10px;
  margin-top: 14px;
  border-top: 1px solid #ebdcd0;
  padding-top: 14px;
}

.badge-item {
  display: flex;
  align-items: center;
  gap: 8px;
}

.badge-icon {
  color: var(--text-muted);
  flex-shrink: 0;
}

.badge-texts {
  display: flex;
  flex-direction: column;
}

.badge-title {
  font-size: 12px;
  font-weight: 700;
  color: var(--text-main);
  line-height: 1;
}

.badge-sub {
  font-size: 10px;
  color: var(--text-light);
  margin-top: 2px;
}

/* Footer Banner */
.shop-footer-banner {
  background-color: #eeded1;
  border-radius: 16px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  overflow: hidden;
  min-height: 200px;
  padding: 0 40px;
  position: relative;
  margin-top: 30px;
}

@media (max-width: 640px) {
  .shop-footer-banner {
    flex-direction: column;
    padding: 30px 20px;
    text-align: center;
    gap: 20px;
  }
}

.banner-content {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  max-width: 480px;
  z-index: 2;
}

@media (max-width: 640px) {
  .banner-content {
    align-items: center;
  }
}

.banner-heading {
  font-family: var(--font-serif);
  font-size: 32px;
  color: #553b27;
  font-weight: 700;
  margin-bottom: 6px;
  line-height: 1.2;
}

.banner-subheading {
  font-size: 15px;
  color: #735945;
  margin-bottom: 20px;
  font-weight: 500;
}

.banner-btn {
  background-color: #b56727;
  color: white;
  border: none;
  border-radius: 8px;
  padding: 12px 24px;
  font-size: 14px;
  font-weight: 700;
  cursor: pointer;
  transition: background-color var(--transition-fast);
}

.banner-btn:hover {
  background-color: #9d5921;
}

.banner-image-wrapper {
  height: 220px;
  width: 340px;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  position: relative;
  overflow: hidden;
  margin-right: -40px;
}

.banner-image-wrapper::before {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(90deg, #eeded1 0%, rgba(238, 222, 209, 0.5) 30%, rgba(238, 222, 209, 0) 70%);
  z-index: 2;
  pointer-events: none;
}

.banner-img {
  height: 100%;
  width: 100%;
  object-fit: cover;
  object-position: center;
  mask-image: linear-gradient(to right, transparent 0%, black 25%, black 100%);
  -webkit-mask-image: linear-gradient(to right, transparent 0%, black 25%, black 100%);
}
</style>
