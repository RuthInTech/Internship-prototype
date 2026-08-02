<script setup>
import logoImg from '../assets/logo.png'
</script>

<template>
  <footer class="app-footer">
    <div class="container footer-grid">
      
      <div class="footer-col brand-col">
        <div class="brand-logo">
          <img :src="logoImg" alt="Crust & Crumbs Logo" class="brand-logo-img" />
          <div class="logo-text">
            <span class="brand-name">Crust & Crumbs</span>
            <span class="brand-sub">ARTISAN BAKERY</span>
          </div>
        </div>
        <p class="brand-desc">
          Bringing you the best of artisan baking<br>with premium ingredients.
        </p>
        <div class="social-links">
          <a href="#" class="social-icon" aria-label="Instagram">
            <svg viewBox="0 0 24 24" width="20" height="20" fill="none" stroke="currentColor" stroke-width="2">
              <rect x="2" y="2" width="20" height="20" rx="5"/>
              <path d="M16 11.37A4 4 0 1 1 12.63 8 4 4 0 0 1 16 11.37z"/>
              <line x1="17.5" y1="6.5" x2="17.51" y2="6.5"/>
            </svg>
          </a>
          <a href="#" class="social-icon" aria-label="Facebook">
            <svg viewBox="0 0 24 24" width="20" height="20" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M18 2h-3a5 5 0 0 0-5 5v3H7v4h3v8h4v-8h3l1-4h-4V7a1 1 0 0 1 1-1h3z"/>
            </svg>
          </a>
          <a href="#" class="social-icon" aria-label="Twitter">
            <svg viewBox="0 0 24 24" width="20" height="20" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M23 3a10.9 10.9 0 0 1-3.14 1.53 4.48 4.48 0 0 0-7.86 3v1A10.66 10.66 0 0 1 3 4s-4 9 5 13a11.64 11.64 0 0 1-7 2c9 5 20 0 20-11.5a4.5 4.5 0 0 0-.08-.83A7.72 7.72 0 0 0 23 3z"/>
            </svg>
          </a>
        </div>
      </div>

      <div class="footer-col">
        <h4 class="col-title">Shop</h4>
        <ul class="footer-links">
          <li><a href="#">All products</a></li>
          <li><a href="#">Saved</a></li>
          <li><a href="#">Pastries</a></li>
          <li><a href="#">Cakes</a></li>
          <li><a href="#">Cookies</a></li>
        </ul>
      </div>

      <div class="footer-col">
        <h4 class="col-title">Company</h4>
        <ul class="footer-links">
          <li><a href="#">About us</a></li>
          <li><a href="#">Our Bakers</a></li>
          <li><a href="#">Blog</a></li>
          <li><a href="#">Contact</a></li>
        </ul>
      </div>

      <div class="footer-col">
        <h4 class="col-title">Help</h4>
        <ul class="footer-links">
          <li><a href="#">FAQ</a></li>
          <li><a href="#">Shipping & Delivery</a></li>
          <li><a href="#">Terms & Conditions</a></li>
          <li><a href="#">Privacy Policy</a></li>
        </ul>
      </div>

    </div>
  </footer>
</template>

<style scoped>
.app-footer {
  background: #2b1c10;
  color: white;
  padding: 60px 0;
  margin-top: 40px;
}

.footer-grid {
  display: grid;
  grid-template-columns: 1.5fr 1fr 1fr 1fr;
  gap: 40px;
}

.brand-col {
  padding-right: 40px;
}

.brand-logo {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 16px;
}

.brand-logo-img {
  height: 42px;
  width: auto;
  object-fit: contain;
  border-radius: 8px;
}

.logo-text {
  display: flex;
  flex-direction: column;
}

.brand-name {
  font-family: var(--font-serif);
  font-size: 20px;
  font-weight: 700;
  color: white;
  line-height: 1;
}

.brand-sub {
  font-size: 8px;
  font-weight: 700;
  letter-spacing: 1.5px;
  color: #bd7334;
  margin-top: 2px;
}

.brand-desc {
  color: #a8988a;
  font-size: 13px;
  line-height: 1.5;
  margin-bottom: 24px;
}

.social-links {
  display: flex;
  gap: 16px;
}

.social-icon {
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: color var(--transition-fast);
}

.social-icon:hover {
  color: #bd7334;
}

.col-title {
  color: white;
  font-size: 16px;
  font-weight: 700;
  margin-bottom: 24px;
}

.footer-links {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 16px;
  padding: 0;
  margin: 0;
}

.footer-links a {
  color: white;
  font-size: 14px;
  font-weight: 500;
  text-decoration: none;
  transition: color var(--transition-fast);
}

.footer-links a:hover {
  color: #bd7334;
}

@media (max-width: 992px) {
  .footer-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 640px) {
  .footer-grid {
    grid-template-columns: 1fr;
  }
}
</style>
