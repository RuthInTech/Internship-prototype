<script setup>
import { ref, computed, nextTick } from 'vue'
import AppHeader from './components/AppHeader.vue'
import HeroSection from './components/HeroSection.vue'
import FeatureStrip from './components/FeatureStrip.vue'
import CategorySection from './components/CategorySection.vue'
import ProductCard from './components/ProductCard.vue'
import AppFooter from './components/AppFooter.vue'
import ShopView from './components/ShopView.vue'

// Import Cart Mockup Images
import cartTopImg from './assets/cart top.png'
import cartMiddleImg from './assets/cart middle.png'
import cartBottomImg from './assets/cart bottom.png'

// Import Image Assets
import sourdoughImg from './assets/sourdough_bread.jpg'
import croissantImg from './assets/french_croissant.jpg'
import fruitTartImg from './assets/fruit_tart.jpg'
import cakeImg from './assets/artisan_cake.jpg'
import chocolateCroissantImg from './assets/chocolate croissant.png'
import tiramisuImg from './assets/tiramesu.png'
import sourdoughBreadImg from './assets/sourdough bread.png'
import chocolateCookiesImg from './assets/chocolate cookies.png'
import coffeeImg from './assets/coffee.png'
import cinnamonRollImg from './assets/cinnamon roll.png'
import brownieImg from './assets/brownie.png'

// --- Products Database ---
const products = ref([
  {
    id: 1,
    name: "Chocolate Croissant",
    category: "pastries",
    categoryLabel: "Pastries",
    price: 300,
    unit: "piece",
    image: chocolateCroissantImg,
    tag: "Chef Signature",
    tagType: "tag-accent",
    dietTags: ["Valrhona Dark Chocolate", "Normandy PDO Butter"],
    rating: 5.0,
    reviews: 540,
    shortDesc: "Golden flaky French croissant filled with two batons of 64% Valrhona dark chocolate.",
    fullDesc: "Rich, buttery laminated dough enveloping premium French dark chocolate batons that melt gently into every layer.",
    ingredients: "Unbleached organic flour, Valrhona dark chocolate, Charentes-Poitou butter, fresh yeast, sea salt.",
    fermentation: "18 Hours Slow Proofing",
    calories: "310 kcal"
  },
  {
    id: 2,
    name: "Tiramisu",
    category: "cakes",
    categoryLabel: "Fine Patisserie",
    price: 600,
    unit: "piece",
    image: tiramisuImg,
    tag: "Popular",
    tagType: "tag-primary",
    dietTags: ["Espresso Soaked", "Mascarpone Cream"],
    rating: 4.9,
    reviews: 520,
    shortDesc: "Classic Italian dessert with espresso-soaked ladyfingers and rich mascarpone cream.",
    fullDesc: "Layers of house-made savoiardi ladyfingers dipped in rich single-origin espresso, layered with whipped mascarpone cream and dusted with raw cocoa.",
    ingredients: "Mascarpone cheese, fresh espresso, organic eggs, savoiardi ladyfingers, dark cocoa powder, cane sugar.",
    fermentation: "Chilled 12 Hours",
    calories: "330 kcal"
  },
  {
    id: 3,
    name: "Sourdough Bread",
    category: "breads",
    categoryLabel: "Artisanal Breads",
    price: 350,
    unit: "loaf",
    image: sourdoughBreadImg,
    tag: "Best Seller",
    tagType: "tag-primary",
    dietTags: ["24h Sourdough", "Vegan", "100% Organic"],
    rating: 4.9,
    reviews: 500,
    shortDesc: "Hand-scored artisan loaf with a dark crispy crust and open airy crumb.",
    fullDesc: "Our flagship sourdough is fermented for 24 hours using wild yeast culture nurtured since 2018. Baked on hearth stones for a deep mahogany crust and chewy crumb.",
    ingredients: "Stone-milled organic wheat flour, filtered water, wild sourdough culture, sea salt.",
    fermentation: "24 Hours Cold Fermentation",
    calories: "180 kcal / slice"
  },
  {
    id: 4,
    name: "Chocolate Cookies",
    category: "pastries",
    categoryLabel: "Fresh Baked",
    price: 250,
    unit: "piece",
    image: chocolateCookiesImg,
    tag: "Fresh Baked",
    tagType: "tag-success",
    dietTags: ["Fudge Center", "Sea Salt Flakes"],
    rating: 4.8,
    reviews: 480,
    shortDesc: "Decadent double chocolate cookie with gooey chocolate chunks and sea salt.",
    fullDesc: "Crispy edges with a gooey, fudgy center loaded with Belgian dark and milk chocolate chunks, finished with a pinch of Maldon sea salt.",
    ingredients: "Organic flour, Belgian dark chocolate chunks, butter, brown sugar, organic eggs, Maldon sea salt.",
    fermentation: "Chilled 24h Dough",
    calories: "280 kcal"
  },
  {
    id: 5,
    name: "Pain au Chocolat",
    category: "pastries",
    categoryLabel: "Pastries",
    price: 300,
    unit: "piece",
    image: croissantImg,
    tag: "Hot at 7AM",
    tagType: "tag-primary",
    dietTags: ["Valrhona Chocolate", "PDO Butter"],
    rating: 4.9,
    reviews: 290,
    shortDesc: "Flaky croissant pastry wrapped around two batons of 64% Valrhona dark chocolate.",
    fullDesc: "Rich, buttery laminated dough enveloping premium French dark chocolate batons that melt gently into every layer.",
    ingredients: "Organic wheat flour, 64% Valrhona dark chocolate, Charentes-Poitou butter, fresh yeast, sea salt.",
    fermentation: "18 Hours Slow Proofing",
    calories: "310 kcal"
  },
  {
    id: 6,
    name: "Rustic Olive & Rosemary Focaccia",
    category: "breads",
    categoryLabel: "Artisanal Breads",
    price: 400,
    unit: "loaf",
    image: sourdoughImg,
    tag: "Chef Special",
    tagType: "tag-accent",
    dietTags: ["EV Olive Oil", "Fresh Rosemary", "Vegan"],
    rating: 4.8,
    reviews: 180,
    shortDesc: "Golden Italian focaccia infused with extra virgin olive oil, Kalamata olives, and rosemary.",
    fullDesc: "Dimpled by hand and steeped in cold-pressed Sicilian olive oil, topped with sea salt flakes, fresh rosemary leaves, and plump olives.",
    ingredients: "Wheat flour, cold-pressed extra virgin olive oil, Kalamata olives, fresh rosemary, sea salt, yeast.",
    fermentation: "12 Hours Cold Proof",
    calories: "210 kcal / serving"
  },
  {
    id: 8,
    name: "Parisian Dark Chocolate Eclair",
    category: "pastries",
    categoryLabel: "Fine Patisserie",
    price: 380,
    unit: "piece",
    image: fruitTartImg,
    tag: "Top Rated",
    tagType: "tag-accent",
    dietTags: ["70% Dark Cocoa", "Choux Pastry"],
    rating: 4.9,
    reviews: 310,
    shortDesc: "Classic French choux pastry filled with dark chocolate cream and glossy cocoa glaze.",
    fullDesc: "Light crisp choux pastry filled with rich 70% Guanaja chocolate cremeux and finished with a mirror glaze.",
    ingredients: "Organic eggs, butter, milk, flour, 70% dark chocolate, cocoa butter, sugar.",
    fermentation: "Handcrafted Daily",
    calories: "270 kcal"
  },
  {
    id: 11,
    name: "Cinnamon Roll",
    category: "pastries",
    categoryLabel: "Fresh Baked",
    price: 400,
    unit: "piece",
    image: cinnamonRollImg,
    tag: "Customer Favorite",
    tagType: "tag-primary",
    dietTags: ["Ceylon Cinnamon", "Cream Cheese Glaze"],
    rating: 4.9,
    reviews: 350,
    shortDesc: "Soft, fluffy cinnamon roll swirled with Ceylon cinnamon and cream cheese frosting.",
    fullDesc: "Warm, pillowy dough swirled with aromatic Ceylon cinnamon and topped with a rich cream cheese glaze.",
    ingredients: "Organic wheat flour, Ceylon cinnamon, butter, cream cheese, cane sugar, yeast.",
    fermentation: "Fresh Baked Daily",
    calories: "340 kcal"
  },
  {
    id: 13,
    name: "Fudgy Chocolate Brownie",
    category: "pastries",
    categoryLabel: "Fresh Baked",
    price: 300,
    unit: "piece",
    image: brownieImg,
    tag: "Popular",
    tagType: "tag-success",
    dietTags: ["Belgian Chocolate", "Rich Fudge"],
    rating: 4.8,
    reviews: 280,
    shortDesc: "Rich, dense chocolate brownie with crackly top and fudgy center.",
    fullDesc: "Baked with premium dark Belgian chocolate for a shiny crackled top and an intensely rich, fudgy center.",
    ingredients: "Belgian dark chocolate, organic butter, eggs, unbleached flour, cocoa powder, sugar.",
    fermentation: "Fresh Baked Daily",
    calories: "350 kcal"
  },
  {
    id: 10,
    name: "Custom Birthday Velvet Cake",
    category: "cakes",
    categoryLabel: "Custom Cakes",
    price: 1200,
    unit: "8-inch cake",
    image: cakeImg,
    tag: "Pre-Order",
    tagType: "tag-primary",
    dietTags: ["Cream Cheese Frosting", "Custom Notes"],
    rating: 4.8,
    reviews: 130,
    shortDesc: "Moist velvet cake layers with smooth cream cheese icing and customizable decorations.",
    fullDesc: "Rich velvet cocoa cake layers paired with tangy vanilla bean cream cheese frosting and customizable message piping.",
    ingredients: "Organic flour, cocoa powder, buttermilk, butter, cream cheese, vanilla, sugar.",
    fermentation: "Baked Fresh To Order",
    calories: "360 kcal / slice"
  },
  {
    id: 12,
    name: "Matcha Oat Milk Latte",
    category: "coffee",
    categoryLabel: "Specialty Coffee",
    price: 280,
    unit: "cup",
    image: coffeeImg,
    tag: "Organic",
    tagType: "tag-success",
    dietTags: ["Ceremonial Uji Matcha", "Minor Figures Oat Milk"],
    rating: 4.9,
    reviews: 270,
    shortDesc: "First-harvest Japanese ceremonial matcha whisked with creamy steamed oat milk.",
    fullDesc: "First-harvest Ceremonial grade Uji matcha whisked to order and paired with silky steamed oat milk for an antioxidant-rich morning boost.",
    ingredients: "Organic Uji matcha, Minor Figures oat milk, touch of organic agave.",
    fermentation: "Whisked Fresh",
    calories: "140 kcal"
  }
])

// --- View State ---
const currentView = ref('home')

// --- Category Filter State ---
const selectedCategory = ref('all')

const categoryTitles = {
  all: 'Featured Today',
  pastries: 'Pastries',
  breads: 'Artisanal Breads',
  cakes: 'Cakes & Patisserie',
  coffee: 'Specialty Beverages & Coffee'
}

const currentCategoryTitle = computed(() => {
  return categoryTitles[selectedCategory.value] || 'Our Bakery Selection'
})

// --- Cart State ---
const cart = ref([
  {
    id: 'cart-croissant',
    name: 'Chocolate Croissant',
    price: 300,
    quantity: 2,
    image: cartTopImg
  },
  {
    id: 'cart-tiramisu',
    name: 'Tiramisu Cake',
    price: 600,
    quantity: 1,
    image: cartMiddleImg
  },
  {
    id: 'cart-cookies',
    name: 'Chocolate Cookies',
    price: 250,
    quantity: 1,
    image: cartBottomImg
  }
])

const isCartOpen = ref(false)

const isCheckoutSubmitted = ref(false)
const checkoutDetails = ref(null)

// --- Filtered & Displayed Products ---
const filteredProducts = computed(() => {
  return products.value.filter(p => {
    return selectedCategory.value === 'all' || p.category === selectedCategory.value
  })
})

const displayedProducts = computed(() => {
  return filteredProducts.value
})

// --- Cart Computations ---
const cartCount = computed(() => {
  return cart.value.reduce((acc, item) => acc + item.quantity, 0)
})

const cartSubtotal = computed(() => {
  return cart.value.reduce((acc, item) => acc + (item.price * item.quantity), 0)
})

const deliveryFee = computed(() => 100)

const cartTotal = computed(() => {
  return cartSubtotal.value + deliveryFee.value
})

// --- Tiramisu Navigation Helper ---
function isTiramisuProduct(product) {
  if (!product) return false
  const name = (product.name || '').toLowerCase()
  return name.includes('tiramisu') || product.id === 2 || product.id === '2' || product.id === 'tiramisu-shop' || product.id === 'cart-tiramisu'
}

function goToShopView() {
  currentView.value = 'shop'
  quickViewProduct.value = null
  isCartOpen.value = false
  nextTick(() => {
    window.scrollTo({ top: 0, behavior: 'instant' })
  })
}

// --- Cart Actions ---
function addToCart(product, qty = 1, notes = '') {
  if (product.isShopProduct) {
    const existing = cart.value.find(item => item.id === product.id)
    if (existing) {
      existing.quantity += qty
    } else {
      cart.value.push({
        id: product.id,
        name: product.name,
        price: product.price,
        quantity: qty,
        image: product.image,
        notes: notes
      })
    }
    return
  }

  if (isTiramisuProduct(product)) {
    goToShopView()
    return
  }

  const existing = cart.value.find(item => item.id === product.id)
  if (existing) {
    existing.quantity += qty
    if (notes) existing.notes = notes
  } else {
    cart.value.push({
      ...product,
      quantity: qty,
      notes: notes
    })
  }
}

function updateCartQty(index, delta) {
  const item = cart.value[index]
  if (!item) return
  item.quantity += delta
  if (item.quantity <= 0) {
    cart.value.splice(index, 1)
  }
}

function removeCartItem(index) {
  cart.value.splice(index, 1)
}

function handleCheckout() {
  if (cart.value.length === 0) return
  checkoutDetails.value = {
    orderId: 'LE-' + Math.floor(100000 + Math.random() * 900000),
    items: [...cart.value],
    subtotal: cartSubtotal.value,
    deliveryFee: deliveryFee.value,
    total: cartTotal.value,
    date: new Date().toLocaleDateString('en-US', { weekday: 'short', month: 'short', day: 'numeric' })
  }
  isCheckoutSubmitted.value = true
  cart.value = []
  isCartOpen.value = false
}
</script>

<template>
  <div class="bakery-app">
    <!-- Header -->
    <AppHeader 
      :cart-count="cartCount"
      :cart-total="cartTotal"
      :active-view="currentView"
      @open-cart="isCartOpen = true"
      @select-category="cat => {
        if (cat === 'shop') {
          goToShopView()
        } else {
          currentView = 'home'
          selectedCategory = cat
        }
      }"
    />

    <template v-if="currentView === 'home'">
      <!-- Hero Section -->
      <HeroSection 
        @explore-menu="() => {
          currentView = 'shop'
          window.scrollTo({ top: 0, behavior: 'smooth' })
        }"
      />

      <!-- Menu & Products Section -->
      <main class="main-content">
        <CategorySection 
          v-model:selectedCategory="selectedCategory"
        />

        <div class="container products-container">
          <!-- Dynamic Results Header -->
          <div class="results-meta">
            <div class="title-with-badge">
              <h2 class="section-title">{{ currentCategoryTitle }}</h2>
              <span v-if="selectedCategory !== 'all'" class="category-count-badge">
                {{ displayedProducts.length }} {{ displayedProducts.length === 1 ? 'item' : 'items' }}
              </span>
            </div>
            
            <div class="header-actions-right">
              <a 
                href="#" 
                class="view-all-link" 
                @click.prevent="goToShopView"
              >
                View All in Shop &rarr;
              </a>
            </div>
          </div>

          <!-- Products Grid -->
          <div class="products-grid">
            <ProductCard 
              v-for="product in displayedProducts" 
              :key="product.id"
              :product="product"
              @add-to-cart="p => addToCart(p, 1)"
            />
          </div>
        </div>
      </main>

      <!-- Feature Pillars -->
      <FeatureStrip />
    </template>

    <template v-else-if="currentView === 'shop'">
      <!-- Shop View Page -->
      <ShopView 
        :cart="cart"
        :cart-count="cartCount"
        :cart-subtotal="cartSubtotal"
        :delivery-fee="deliveryFee"
        :cart-total="cartTotal"
        @add-to-cart="addToCart"
        @update-cart-qty="(idx, delta) => updateCartQty(idx, delta)"
        @remove-cart-item="removeCartItem"
        @checkout="handleCheckout"
        @go-home="currentView = 'home'"
      />
    </template>

    <!-- Footer -->
    <AppFooter />

    <!-- CART DRAWER MODAL -->
    <div v-if="isCartOpen" class="cart-drawer-overlay" @click="isCartOpen = false">
      <div class="cart-drawer-content" @click.stop>
        <div class="cart-drawer-header">
          <div class="cart-drawer-title">
            <svg viewBox="0 0 24 24" width="22" height="22" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M6 2L3 6v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2V6l-3-4z"/>
            </svg>
            <h3>Your Morning Basket ({{ cartCount }})</h3>
          </div>
          <button class="modal-close" @click="isCartOpen = false">&times;</button>
        </div>

        <!-- Cart Item List -->
        <div class="cart-items-list">
          <div v-if="cart.length === 0" class="cart-empty-state">
            <span class="empty-basket-icon">🥖</span>
            <p>Your basket is currently empty.</p>
            <button class="btn btn-secondary" @click="isCartOpen = false">Explore Fresh Breads</button>
          </div>

          <div v-for="(item, index) in cart" :key="item.id" class="cart-item">
            <img :src="item.image" :alt="item.name" class="cart-item-img" />
            <div class="cart-item-info">
              <div class="cart-item-top">
                <h4>{{ item.name }}</h4>
                <button class="item-remove-btn" @click="removeCartItem(index)">&times;</button>
              </div>
              <p v-if="item.notes" class="item-notes">Note: "{{ item.notes }}"</p>
              <div class="cart-item-bottom">
                <div class="qty-selector small">
                  <button type="button" @click.stop="updateCartQty(index, -1)">-</button>
                  <span>{{ item.quantity }}</span>
                  <button type="button" @click.stop="updateCartQty(index, 1)">+</button>
                </div>
                <span class="cart-item-price">{{ item.price * item.quantity }} Birr</span>
              </div>
            </div>
          </div>
        </div>

        <!-- Cart Summary Footer -->
        <div v-if="cart.length > 0" class="cart-drawer-footer">
          <div class="summary-line">
            <span>Subtotal</span>
            <strong>{{ cartSubtotal }} Birr</strong>
          </div>
          <div class="summary-line">
            <span>Delivery Fee</span>
            <span>{{ deliveryFee }} Birr</span>
          </div>
          <div class="summary-line total-line">
            <span>Total</span>
            <strong class="total-amount">{{ cartTotal }} Birr</strong>
          </div>
          <button class="btn btn-primary btn-checkout" @click="handleCheckout">
            Proceed to Checkout • {{ cartTotal }} Birr
          </button>
        </div>
      </div>
    </div>

    <!-- CHECKOUT SUCCESS MODAL -->
    <div v-if="isCheckoutSubmitted" class="modal-overlay" @click="isCheckoutSubmitted = false">
      <div class="modal-content checkout-modal" @click.stop>
        <button class="modal-close" @click="isCheckoutSubmitted = false">&times;</button>
        <div class="success-badge">Order Confirmed! 🎉</div>
        <h2>Thank You!</h2>
        <p class="order-ref">Order Reference: <strong>#{{ checkoutDetails?.orderId }}</strong></p>

        <div v-if="checkoutDetails" class="order-summary-box">
          <h4>Order Summary</h4>
          <div v-for="item in checkoutDetails.items" :key="item.id" class="receipt-item">
            <span>{{ item.name }} &times; {{ item.quantity }}</span>
            <span>{{ item.price * item.quantity }} Birr</span>
          </div>
          <div class="receipt-total">
            <span>Total Paid</span>
            <span>{{ checkoutDetails.total }} Birr</span>
          </div>
        </div>

        <p class="pickup-info">📍 Your order is being prepared fresh. Estimated pickup/delivery in 30 mins!</p>
        <button class="btn btn-primary" @click="isCheckoutSubmitted = false">Continue Shopping</button>
      </div>
    </div>

  </div>
</template>

<style scoped>
.bakery-app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.main-content {
  flex: 1;
}

.products-container {
  padding-bottom: 60px;
}

.results-meta {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 24px;
  flex-wrap: wrap;
  gap: 12px;
}

.title-with-badge {
  display: flex;
  align-items: center;
  gap: 12px;
}

.category-count-badge {
  background: var(--primary-light);
  color: var(--primary);
  font-size: 12px;
  font-weight: 600;
  padding: 4px 10px;
  border-radius: var(--radius-full);
  border: 1px solid var(--primary-border);
}

.header-actions-right {
  display: flex;
  align-items: center;
  gap: 16px;
}

.btn-text-reset {
  background: none;
  border: none;
  color: var(--text-muted);
  font-size: 14px;
  cursor: pointer;
  text-decoration: underline;
  transition: color var(--transition-fast);
}

.btn-text-reset:hover {
  color: var(--primary);
}

.section-title {
  font-size: 20px;
  font-weight: 600;
  color: var(--text-main);
  font-family: var(--font-sans);
}

.view-all-link {
  color: #bd7334;
  font-weight: 500;
  font-size: 14px;
}

.products-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 20px;
}

.empty-products {
  text-align: center;
  padding: 60px 20px;
  background: var(--bg-card);
  border-radius: var(--radius-lg);
  border: 1px solid var(--border-color);
}

.empty-icon {
  font-size: 48px;
  margin-bottom: 12px;
}

.empty-products h3 {
  font-size: 22px;
  margin-bottom: 8px;
}

.empty-products p {
  color: var(--text-muted);
  margin-bottom: 20px;
}

/* Modals */
.modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.6);
  backdrop-filter: blur(6px);
  z-index: 300;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
}

.modal-content {
  background: white;
  border-radius: var(--radius-lg);
  max-width: 800px;
  width: 100%;
  position: relative;
  box-shadow: var(--shadow-lg);
  overflow: hidden;
  animation: modalIn 0.3s ease;
}

@keyframes modalIn {
  from { opacity: 0; transform: scale(0.95); }
  to { opacity: 1; transform: scale(1); }
}

.modal-close {
  position: absolute;
  top: 16px;
  right: 20px;
  font-size: 28px;
  color: var(--text-muted);
  z-index: 10;
}

/* Cart Drawer */
.cart-drawer-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.5);
  backdrop-filter: blur(4px);
  z-index: 300;
  display: flex;
  justify-content: flex-end;
}

.cart-drawer-content {
  width: 440px;
  max-width: 90%;
  background: white;
  height: 100%;
  display: flex;
  flex-direction: column;
  box-shadow: -4px 0 30px rgba(0, 0, 0, 0.2);
}

.cart-drawer-header {
  padding: 20px 24px;
  border-bottom: 1px solid var(--border-color);
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.cart-drawer-title {
  display: flex;
  align-items: center;
  gap: 10px;
  color: var(--secondary);
}

.delivery-progress-bar {
  background: var(--primary-light);
  padding: 12px 24px;
  border-bottom: 1px solid var(--primary-border);
  font-size: 13px;
  color: var(--primary);
  text-align: center;
}

.free-unlocked {
  color: #059669;
}

.cart-items-list {
  flex: 1;
  overflow-y: auto;
  padding: 20px 24px;
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.cart-empty-state {
  text-align: center;
  padding: 40px 0;
}

.empty-basket-icon {
  font-size: 44px;
  display: block;
  margin-bottom: 12px;
}

.cart-item {
  display: flex;
  gap: 14px;
  padding-bottom: 16px;
  border-bottom: 1px solid var(--border-color);
}

.cart-item-img {
  width: 70px;
  height: 70px;
  object-fit: cover;
  border-radius: var(--radius-sm);
}

.cart-item-info {
  flex: 1;
  display: flex;
  flex-direction: column;
}

.cart-item-top {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
}

.cart-item-top h4 {
  font-size: 15px;
  color: var(--secondary);
}

.item-remove-btn {
  font-size: 18px;
  color: var(--text-light);
}

.item-notes {
  font-size: 12px;
  color: var(--text-muted);
  font-style: italic;
  margin-top: 2px;
}

.cart-item-bottom {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 10px;
}

.cart-item-price {
  font-weight: 700;
  font-size: 15px;
  color: var(--secondary);
}

.qty-selector {
  display: inline-flex;
  align-items: center;
  background: var(--bg-subtle);
  border: 1px solid var(--border-color);
  border-radius: var(--radius-sm);
  padding: 2px 6px;
  gap: 8px;
}

.qty-selector button {
  width: 26px;
  height: 26px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  background: white;
  border: 1px solid var(--border-color);
  border-radius: 4px;
  font-size: 14px;
  font-weight: 700;
  color: var(--secondary);
  cursor: pointer;
  transition: all var(--transition-fast);
  padding: 0;
  line-height: 1;
}

.qty-selector button:hover {
  background: var(--primary);
  color: white;
  border-color: var(--primary);
}

.qty-selector span {
  font-weight: 700;
  font-size: 14px;
  min-width: 18px;
  text-align: center;
  color: var(--secondary);
}

.cart-drawer-footer {
  padding: 24px;
  border-top: 1px solid var(--border-color);
  background: var(--bg-main);
}

.summary-line {
  display: flex;
  justify-content: space-between;
  font-size: 14px;
  color: var(--text-muted);
  margin-bottom: 8px;
}

.free-text {
  color: #059669;
  font-weight: 700;
}

.total-line {
  border-top: 1px solid var(--border-color);
  padding-top: 12px;
  margin-top: 12px;
  font-size: 18px;
  color: var(--secondary);
}

.total-amount {
  font-family: var(--font-serif);
  font-size: 24px;
  color: var(--primary);
}

.btn-checkout {
  width: 100%;
  margin-top: 16px;
  padding: 14px;
}

/* Checkout Modal */
.checkout-modal {
  padding: 40px;
  max-width: 480px;
  text-align: center;
}

.success-badge {
  display: inline-block;
  background: #ecfdf5;
  color: #059669;
  padding: 6px 16px;
  border-radius: var(--radius-full);
  font-weight: 700;
  font-size: 14px;
  margin-bottom: 16px;
}

.checkout-modal h2 {
  font-size: 32px;
}

.order-ref {
  color: var(--text-muted);
  margin-bottom: 24px;
}

.order-summary-box {
  background: var(--bg-subtle);
  border-radius: var(--radius-md);
  padding: 20px;
  margin-bottom: 24px;
  text-align: left;
}

.order-summary-box h4 {
  font-size: 15px;
  margin-bottom: 12px;
}

.receipt-item {
  display: flex;
  justify-content: space-between;
  font-size: 13px;
  margin-bottom: 6px;
}

.receipt-total {
  display: flex;
  justify-content: space-between;
  border-top: 1px solid var(--border-color);
  padding-top: 10px;
  margin-top: 10px;
  font-weight: 700;
  font-size: 16px;
}

.pickup-info {
  font-size: 13px;
  color: var(--primary);
  margin-bottom: 24px;
}

@media (max-width: 992px) {
  .products-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 640px) {
  .products-grid {
    grid-template-columns: 1fr;
  }
}
</style>
