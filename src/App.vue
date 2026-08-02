<script setup>
import { ref, computed } from 'vue'
import AppHeader from './components/AppHeader.vue'
import HeroSection from './components/HeroSection.vue'
import FeatureStrip from '././components/FeatureStrip.vue'
import CategorySection from './components/CategorySection.vue'
import ProductCard from './components/ProductCard.vue'
import AppFooter from './components/AppFooter.vue'
import ShopView from './components/ShopView.vue'

// Import Cart Mockup Images
import cartTopImg from './assets/cart top.png'
import cartMiddleImg from './assets/cart middle.png'
import cartBottomImg from './assets/cart bottom.png'

// Import Image Assets
import heroImg from './assets/bakery_hero.jpg'
import sourdoughImg from './assets/sourdough_bread.jpg'
import croissantImg from './assets/french_croissant.jpg'
import fruitTartImg from './assets/fruit_tart.jpg'
import cakeImg from './assets/artisan_cake.jpg'
import chocolateCroissantImg from './assets/chocolate croissant.png'
import tiramisuImg from './assets/tiramesu.png'
import sourdoughBreadImg from './assets/sourdough bread.png'
import chocolateCookiesImg from './assets/chocolate cookies.png'
import coffeeImg from './assets/coffee.png'

// --- Products Database ---
const products = ref([
  {
    id: 1,
    name: "Chocolate Croissant",
    category: "pastries",
    categoryLabel: "Viennoiserie",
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
    category: "patisserie",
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
    categoryLabel: "Viennoiserie",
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
    id: 7,
    name: "Almond Frangipane Danish",
    category: "pastries",
    categoryLabel: "Viennoiserie",
    price: 350,
    unit: "piece",
    image: croissantImg,
    tag: "Popular",
    tagType: "tag-primary",
    dietTags: ["Almond Cream", "Toasted Flakes"],
    rating: 4.7,
    reviews: 165,
    shortDesc: "Twice-baked butter croissant filled with rich almond frangipane cream and sliced almonds.",
    fullDesc: "Soaked in light vanilla syrup, filled with almond cream, topped with sliced toasted almonds and dusted with powdered sugar.",
    ingredients: "Croissant pastry, almond flour, butter, sugar, eggs, sliced almonds, powdered sugar.",
    fermentation: "Fresh Baked Daily",
    calories: "380 kcal"
  },
  {
    id: 8,
    name: "Parisian Dark Chocolate Eclair",
    category: "patisserie",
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
    id: 9,
    name: "Classic Honey Mille-Feuille",
    category: "patisserie",
    categoryLabel: "Fine Patisserie",
    price: 420,
    unit: "piece",
    image: fruitTartImg,
    tag: "Masterpiece",
    tagType: "tag-success",
    dietTags: ["Lavender Honey", "Crisp Puff Pastry"],
    rating: 4.9,
    reviews: 190,
    shortDesc: "Three crisp caramelized puff pastry layers with bourbon vanilla diplomat cream.",
    fullDesc: "Crispy caramelized inverted puff pastry layered with silky diplomat cream lightly sweetened with organic lavender honey.",
    ingredients: "Puff pastry, vanilla bean, organic honey, heavy cream, egg yolk, butter.",
    fermentation: "Fresh Baked Daily",
    calories: "320 kcal"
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

// --- State Management ---
const selectedCategory = ref('all')
const searchQuery = ref('')
const selectedDiet = ref('all')
const sortBy = ref('popular')

const birrCart = ref([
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

const cart = birrCart

const isCartOpen = ref(false)

const quickViewProduct = ref(null)
const quickViewQuantity = ref(1)
const quickViewNotes = ref('')

const isCustomCakeOpen = ref(false)
const cakeForm = ref({
  flavor: 'Vanilla Berry',
  size: '6-inch (Serves 6-8)',
  frosting: 'Whipped Cream Cheese',
  inscription: '',
  date: '2026-08-03',
  pickupTime: '10:00 AM'
})
const isCakeSubmitted = ref(false)

const isCheckoutSubmitted = ref(false)
const checkoutDetails = ref(null)

// --- Filtered & Sorted Products ---
const filteredProducts = computed(() => {
  return products.value.filter(p => {
    // Category filter
    const matchesCat = selectedCategory.value === 'all' || p.category === selectedCategory.value
    
    // Search query filter
    const query = searchQuery.value.toLowerCase().trim()
    const matchesSearch = !query || 
      p.name.toLowerCase().includes(query) || 
      p.shortDesc.toLowerCase().includes(query) ||
      p.categoryLabel.toLowerCase().includes(query)
    
    // Diet tag filter
    let matchesDiet = true
    if (selectedDiet.value === 'vegan') {
      matchesDiet = p.dietTags.some(t => t.includes('Vegan'))
    } else if (selectedDiet.value === 'sourdough') {
      matchesDiet = p.dietTags.some(t => t.includes('Sourdough'))
    } else if (selectedDiet.value === 'nut-free') {
      matchesDiet = p.dietTags.some(t => t.includes('Nut-Free'))
    } else if (selectedDiet.value === 'signature') {
      matchesDiet = p.tag === 'Chef Signature' || p.tag === 'Masterpiece'
    }

    return matchesCat && matchesSearch && matchesDiet
  }).sort((a, b) => {
    if (sortBy.value === 'price-low') return a.price - b.price
    if (sortBy.value === 'price-high') return b.price - a.price
    if (sortBy.value === 'rating') return b.rating - a.rating
    return b.reviews - a.reviews // popular
  })
})

// --- Cart Actions ---
const cartCount = computed(() => {
  return cart.value.reduce((acc, item) => acc + item.quantity, 0)
})

const currentSubtotal = computed(() => {
  return cart.value.reduce((acc, item) => acc + (item.price * item.quantity), 0)
})

const currentDeliveryFee = computed(() => 100)

const currentTotal = computed(() => {
  return currentSubtotal.value + currentDeliveryFee.value
})

// Compatibility properties for home layout
const cartSubtotal = currentSubtotal
const deliveryFee = currentDeliveryFee
const cartTotal = currentTotal
const cartTax = computed(() => 0)
const appliedDelivery = computed(() => currentDeliveryFee.value)

function addToCart(product, qty = 1, notes = '') {
  if (product.name.toLowerCase().includes('tiramisu') || product.id === 2 || product.id === 'tiramisu-shop') {
    currentView.value = 'shop'
    window.scrollTo({ top: 0, behavior: 'smooth' })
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
  item.quantity += delta
  if (item.quantity <= 0) {
    cart.value.splice(index, 1)
  }
}

function removeCartItem(index) {
  cart.value.splice(index, 1)
}

// Shop Cart Specific Emits
function addToShopCart(product, qty) {
  const existing = birrCart.value.find(item => item.id === product.id)
  if (existing) {
    existing.quantity += qty
  } else {
    birrCart.value.push({
      id: product.id,
      name: product.name,
      price: product.price,
      quantity: qty,
      image: product.image
    })
  }
}

function updateShopCartQty(index, delta) {
  const item = birrCart.value[index]
  item.quantity += delta
  if (item.quantity <= 0) {
    birrCart.value.splice(index, 1)
  }
}

function removeShopCartItem(index) {
  birrCart.value.splice(index, 1)
}

function openQuickView(product) {
  if (product.name.toLowerCase().includes('tiramisu') || product.id === 2 || product.id === 'tiramisu-shop') {
    currentView.value = 'shop'
    window.scrollTo({ top: 0, behavior: 'smooth' })
    return
  }
  quickViewProduct.value = product
  quickViewQuantity.value = 1
  quickViewNotes.value = ''
}

function handleQuickViewAddToCart() {
  if (quickViewProduct.value) {
    addToCart(quickViewProduct.value, quickViewQuantity.value, quickViewNotes.value)
    quickViewProduct.value = null
    isCartOpen.value = true
  }
}

function handleCheckout() {
  if (cart.value.length === 0) return
  checkoutDetails.value = {
    orderId: 'LE-' + Math.floor(100000 + Math.random() * 900000),
    items: [...cart.value],
    total: cartTotal.value,
    date: new Date().toLocaleDateString('en-US', { weekday: 'short', month: 'short', day: 'numeric' })
  }
  isCheckoutSubmitted.value = true
  cart.value = []
  isCartOpen.value = false
}

function handleCustomCakeSubmit() {
  isCakeSubmitted.value = true
  setTimeout(() => {
    isCakeSubmitted.value = false
    isCustomCakeOpen.value = false
  }, 4000)
}
</script>

<template>
  <div class="bakery-app">
    <!-- Header -->
    <AppHeader 
      :cart-count="cartCount"
      :cart-total="cartTotal"
      @open-cart="isCartOpen = true"
      @select-category="cat => {
        if (cat === 'shop') {
          currentView = 'shop'
        } else {
          currentView = 'home'
          selectedCategory = cat
        }
      }"
      @open-custom-cake="isCustomCakeOpen = true"
    />

    <template v-if="currentView === 'home'">
      <!-- Hero Section -->
      <HeroSection 
        @explore-menu="() => {
          currentView = 'shop'
          window.scrollTo({ top: 0, behavior: 'smooth' })
        }"
        @open-custom-cake="isCustomCakeOpen = true"
      />

      <!-- Menu & Products Section -->
      <main class="main-content">
        <CategorySection 
          v-model:selectedCategory="selectedCategory"
        />

        <div class="container products-container">
          <!-- Results count indicator -->
          <div class="results-meta">
            <h2 class="section-title">Featured Today</h2>
            <a href="#" class="view-all-link" @click.prevent="() => { currentView = 'shop'; window.scrollTo({ top: 0, behavior: 'smooth' }) }">View All &rarr;</a>
          </div>

          <!-- Products Grid -->
          <div v-if="filteredProducts.length > 0" class="products-grid">
            <ProductCard 
              v-for="product in filteredProducts.slice(0, 4)" 
              :key="product.id"
              :product="product"
              @add-to-cart="p => addToCart(p, 1)"
              @quick-view="openQuickView"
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
        :cart="birrCart"
        :cart-count="cartCount"
        :cart-subtotal="currentSubtotal"
        :delivery-fee="currentDeliveryFee"
        :cart-total="currentTotal"
        @add-to-cart="addToShopCart"
        @update-cart-qty="updateShopCartQty"
        @remove-cart-item="removeShopCartItem"
        @checkout="handleCheckout"
        @go-home="currentView = 'home'"
      />
    </template>

    <!-- Footer -->
    <AppFooter />

    <!-- QUICK VIEW MODAL -->
    <div v-if="quickViewProduct" class="modal-overlay" @click="quickViewProduct = null">
      <div class="modal-content quick-view-modal" @click.stop>
        <button class="modal-close" @click="quickViewProduct = null">&times;</button>
        <div class="quick-view-grid">
          <div class="quick-view-img-box">
            <img :src="quickViewProduct.image" :alt="quickViewProduct.name" />
            <span v-if="quickViewProduct.tag" class="product-badge tag-primary">{{ quickViewProduct.tag }}</span>
          </div>

          <div class="quick-view-details">
            <span class="category-label">{{ quickViewProduct.categoryLabel }}</span>
            <h2>{{ quickViewProduct.name }}</h2>

            <div class="modal-rating">
              <span class="star">★</span>
              <strong>{{ quickViewProduct.rating }}</strong>
              <span>({{ quickViewProduct.reviews }} customer reviews)</span>
            </div>

            <p class="modal-desc">{{ quickViewProduct.fullDesc }}</p>

            <div class="modal-info-pills">
              <div class="info-pill">
                <strong>Fermentation</strong>
                <span>{{ quickViewProduct.fermentation }}</span>
              </div>
              <div class="info-pill">
                <strong>Nutrition</strong>
                <span>{{ quickViewProduct.calories }}</span>
              </div>
            </div>

            <div class="modal-ingredients">
              <strong>Ingredients:</strong>
              <p>{{ quickViewProduct.ingredients }}</p>
            </div>

            <div class="modal-notes-field">
              <label>Special Instructions (Optional):</label>
              <input 
                v-model="quickViewNotes" 
                type="text" 
                placeholder="e.g. Extra sliced, warm up, candle..." 
                class="notes-input"
              />
            </div>

            <!-- Quantity & Add to Cart Action -->
            <div class="modal-action-bar">
              <div class="qty-selector">
                <button @click="quickViewQuantity = Math.max(1, quickViewQuantity - 1)">-</button>
                <span>{{ quickViewQuantity }}</span>
                <button @click="quickViewQuantity++">+</button>
              </div>

              <button class="btn btn-primary btn-modal-cart" @click="handleQuickViewAddToCart">
                Add to Basket • {{ (quickViewProduct.price * quickViewQuantity) }} Birr
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>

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
                  <button @click="updateCartQty(index, -1)">-</button>
                  <span>{{ item.quantity }}</span>
                  <button @click="updateCartQty(index, 1)">+</button>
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
            <span>{{ appliedDelivery }} Birr</span>
          </div>
          <div class="summary-line total-line">
            <span>Total</span>
            <strong class="total-amount">{{ cartTotal }} Birr</strong>
          </div>
        </div>
      </div>
    </div>

    <!-- CUSTOM CAKE MODAL -->
    <div v-if="isCustomCakeOpen" class="modal-overlay" @click="isCustomCakeOpen = false">
      <div class="modal-content cake-modal" @click.stop>
        <button class="modal-close" @click="isCustomCakeOpen = false">&times;</button>
        <div class="cake-modal-header">
          <span class="badge badge-primary">🎂 Bespoke Atelier</span>
          <h2>Customize Your Celebration Cake</h2>
          <p>Hand-decorated by our master pastry chef for birthdays, weddings, and special events.</p>
        </div>

        <div v-if="!isCakeSubmitted" class="cake-form">
          <div class="form-group">
            <label>1. Select Flavor Profile:</label>
            <select v-model="cakeForm.flavor" class="form-control">
              <option>Vanilla Berry Chantilly</option>
              <option>Valrhona Dark Chocolate Fudge</option>
              <option>Salted Caramel Praline</option>
              <option>Red Velvet & Cream Cheese</option>
              <option>Matcha Green Tea & Yuzu</option>
            </select>
          </div>

          <div class="form-group">
            <label>2. Select Cake Size:</label>
            <select v-model="cakeForm.size" class="form-control">
              <option>6-inch (Serves 6-8) • 480 Birr</option>
              <option>8-inch (Serves 10-12) • 680 Birr</option>
              <option>10-inch (Serves 16-20) • 950 Birr</option>
              <option>2-Tier Celebration (Serves 30+) • 1600 Birr</option>
            </select>
          </div>

          <div class="form-group">
            <label>3. Custom Cake Inscription:</label>
            <input 
              v-model="cakeForm.inscription" 
              type="text" 
              placeholder="e.g. 'Happy 30th Birthday Emma! 🎉'" 
              class="form-control"
            />
          </div>

          <div class="form-row">
            <div class="form-group">
              <label>Pickup Date:</label>
              <input v-model="cakeForm.date" type="date" class="form-control" />
            </div>
            <div class="form-group">
              <label>Pickup Time:</label>
              <select v-model="cakeForm.pickupTime" class="form-control">
                <option>9:00 AM</option>
                <option>11:30 AM</option>
                <option>2:00 PM</option>
                <option>5:00 PM</option>
              </select>
            </div>
          </div>

          <button class="btn btn-primary btn-full" @click="handleCustomCakeSubmit">
            Submit Custom Order Request
          </button>
        </div>

        <div v-else class="cake-success-state">
          <div class="success-icon">🎉</div>
          <h3>Custom Cake Inquiry Received!</h3>
          <p>Our Head Pastry Chef Pierre will contact you within 2 hours to confirm your custom order details for <strong>{{ cakeForm.date }}</strong>.</p>
        </div>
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
}

.section-title {
  font-size: 18px;
  font-weight: 500;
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

/* Quick View Grid */
.quick-view-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
}

.quick-view-img-box {
  position: relative;
  height: 100%;
  min-height: 380px;
}

.quick-view-img-box img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.quick-view-details {
  padding: 36px;
  display: flex;
  flex-direction: column;
}

.quick-view-details h2 {
  font-size: 28px;
  margin: 6px 0 12px 0;
}

.modal-rating {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 13px;
  margin-bottom: 16px;
}

.modal-desc {
  color: var(--text-muted);
  font-size: 14px;
  line-height: 1.5;
  margin-bottom: 20px;
}

.modal-info-pills {
  display: flex;
  gap: 16px;
  margin-bottom: 20px;
}

.info-pill {
  background: var(--bg-subtle);
  padding: 8px 14px;
  border-radius: var(--radius-sm);
  display: flex;
  flex-direction: column;
  font-size: 12px;
}

.info-pill strong {
  color: var(--secondary);
}

.modal-ingredients {
  margin-bottom: 20px;
  font-size: 13px;

}

.modal-ingredients p {
  color: var(--text-muted);
  margin-top: 2px;
}

.modal-notes-field {
  margin-bottom: 24px;
}

.modal-notes-field label {
  font-size: 12px;
  font-weight: 600;
  color: var(--text-muted);
  display: block;
  margin-bottom: 4px;
}

.notes-input {
  width: 100%;
  padding: 10px 14px;
  border-radius: var(--radius-sm);
  border: 1px solid var(--border-color);
  font-family: var(--font-sans);
  font-size: 13px;
}

.modal-action-bar {
  display: flex;
  align-items: center;
  gap: 16px;
  margin-top: auto;
}

.qty-selector {
  display: flex;
  align-items: center;
  gap: 12px;
  background: var(--bg-subtle);
  border-radius: var(--radius-md);
  padding: 6px 12px;
}

.qty-selector button {
  font-weight: 700;
  font-size: 18px;
  color: var(--secondary);
}

.qty-selector span {
  font-weight: 700;
  font-size: 16px;
  min-width: 20px;
  text-align: center;
}

.btn-modal-cart {
  flex: 1;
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

/* Custom Cake Modal */
.cake-modal {
  padding: 36px;
  max-width: 540px;
}

.cake-modal-header {
  text-align: center;
  margin-bottom: 24px;
}

.cake-modal-header h2 {
  font-size: 26px;
  margin: 10px 0 6px 0;
}

.form-group {
  margin-bottom: 18px;
}

.form-group label {
  font-size: 13px;
  font-weight: 700;
  color: var(--secondary);
  display: block;
  margin-bottom: 6px;
}

.form-control {
  width: 100%;
  padding: 12px 14px;
  border-radius: var(--radius-md);
  border: 1px solid var(--border-color);
  font-family: var(--font-sans);
  font-size: 14px;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 16px;
}

.cake-success-state {
  text-align: center;
  padding: 30px 0;
}

.success-icon {
  font-size: 48px;
  margin-bottom: 12px;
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
  .quick-view-grid {
    grid-template-columns: 1fr;
  }
  .quick-view-img-box {
    height: 240px;
    min-height: auto;
  }
}

@media (max-width: 640px) {
  .products-grid {
    grid-template-columns: 1fr;
  }
}
</style>
